<!-- Load when: several sessions share one checkout; worktrees, resource locks, claim-guard, "it keeps reverting" -->
# Concurrent Sessions on the Same Repo

Several agent sessions can run in your home directory at once, often with permission prompts disabled, and often sharing one checkout per repo. Collisions keep coming back, and each detection fix narrows the window without closing it.

**They keep coming back because there are two problems here, and one mechanism was being asked to solve both.**

| | Problem A: shared working tree | Problem B: singletons |
|---|---|---|
| What | N sessions, one checkout. The index and working tree are mutable shared state with no owner. | A deployed web root, a process-manager service, a live browser extension, a shared skills directory, a remote server. Exactly one of each exists. |
| Symptom | `git add -A` commits someone else's uncommitted work; two sessions commit the same file seconds apart. | One session's deploy overwrites another's; two extension reloads tear down each other's service worker. |
| Right fix | **Remove the sharing** (a git worktree per session). | **Serialize** (a real lock) or **partition** (one owner per path). |
| Wrong fix | Detection. It can only narrow the race. | Advisory warnings. You can carry on past them, so nothing gets serialized. |

A detection guard (a hook that records which session touched which file and warns or denies when another session's claim overlaps) does catch real hazards. It is still detection applied to both columns, so keep it as the backstop and not the strategy.

## Problem A: use a worktree per session

```
EnterWorktree                 # creates .claude/worktrees/<name> on a new branch
... do the work, commit ...
ExitWorktree { action: keep|remove }
```

**`EnterWorktree` is often unavailable.** The tool requires the session's cwd to be inside a git repo. Sessions launched from a non-repo directory, or sessions that span several repos, can't use it. An instruction that can't be followed is worse than none: it gets skipped quietly, and that weakens the rest of the file.

The underlying mechanism is git worktrees, and `EnterWorktree` is only one wrapper around it. This works from anywhere:

```bash
git -C $HOME/<repo> worktree add .claude/worktrees/<n> -b <n>
# then edit via $HOME/<repo>/.claude/worktrees/<n>/...
git -C $HOME/<repo> merge --no-ff <n> && git -C $HOME/<repo> push
```

It works across repos from a non-repo cwd, provided your guards key on the target file path and not on cwd. Once you are in a worktree, no other session's uncommitted work is in your tree, so `git add -A` is safe **by construction** and the whole class of bug goes away.

It's cheaper than you might expect. Worktrees live under `.claude/worktrees/`, so the canonical `$HOME/<repo>` **stays exactly where it is**. Crontab lines and process-manager configs that hardcode the canonical path keep working without changes. They actually get better: crons run against a clean committed tree instead of one that several sessions are halfway through editing.

The real costs:
- Each session ends with a merge back to the default branch. That's extra ceremony for solo work.
- Git refuses to check out the same branch in two worktrees. That's a feature (it forces per-session branches), but it changes behavior.
- It does nothing for Problem B.
- Separate clones (for example a second checkout on another filesystem used to load a browser extension) are unaffected either way. They still have to be pulled before you use them.

Make `.claude/worktrees/` ignored globally (in your global git excludes file, `git config --global core.excludesFile`) so you don't need a per-repo step.

## Problem B: take a real lock

Wrap every operation on a named singleton in a lock. A small wrapper script around `flock` works:

```bash
with-resource-lock.sh <resource> [--timeout N] -- <command...>
with-resource-lock.sh --list          # who holds what right now

# minimal equivalent:
flock -w 600 "/tmp/locks/<resource>.lock" <command...>
```

Keep the resource names stable, because the string IS the lock:

| Resource | Covers |
|---|---|
| `deploy:<app>` | the app's deployed directory and its service |
| `browser-extension` | the live browser extension: reload, debugging protocol, tab state |
| `remote:skills` | a shared skills or config directory on a remote host |

Where to wire it in:

| Resource | Where |
|---|---|
| `browser-extension` | the extension-reload command wraps itself in the lock (with an env-var opt-out) |
| `remote:skills` | the one sync script that replaces hand-run rsync commands. It should also count the files in every copy and fail on a mismatch. |
| `deploy:<app>` | the shared deploy and staging procedures, not each repo's `deploy.sh`, as long as all deploys go through those procedures |

## Diagnostic order when something "keeps reverting"

Before you blame a cache or a cron, check these in order:
1. `stat` the origin file and compare its mtime with your deploy time.
2. `git log -- <path>` to look for foreign commits.
3. Map the live sessions from whatever liveness markers your sessions write (for example `/tmp/<agent>-session-alive-*` files).

**Don't kill a live session to win a race.** It's usually the operator's own session. Check whether its tree is clean and pushed, then ask.

## Deploy from the merged default branch, not from your worktree

A worktree isolates your edits, which is the point. But its generated output (`dist/`, a build directory, an artifact) only reflects your branch. If you deploy from it, you publish a build that's missing whatever landed on the default branch while you worked, and that silently reverts another session's shipped feature. Neither side notices, and if the clobber gets fixed, it's by luck.

To avoid it, do it in this order:

1. Merge to the default branch (`git merge --no-ff <branch>`).
2. **Regenerate** the generated files there instead of resolving them as text. A conflict in `dist/` isn't a real conflict, it's a stale artifact.
3. Run the test suites against the merged output, not the branch's.
4. Deploy, then compare the live build stamp with the one you shipped.

If the live build stamp is one you don't recognise, before or after your deploy, someone else deployed while you worked. This is the cheapest detector there is, and it only works if the build carries a stamp.

## A relative-path shell edit runs in the shared checkout, not your worktree

A worktree protects you from a stage-everything commit. It **doesn't** protect you from a shell command that resolves its own path.

The failure mode: you edit a file correctly in the worktree using an absolute path. Then a follow-up `perl -0pi -e 's/.../.../' src/server.js` uses a **relative** path. The shell's cwd reset to the repo root between tool calls, so the substitution rewrote the **shared main checkout**, which now references a constant that only exists in the worktree. The worktree file never got the edit.

It looks green twice:
- A syntax check (`node --check` or similar) passes on the contaminated file. It parses syntax and never resolves identifiers, so a reference to an undefined constant only fails at runtime.
- The confirming `grep` finds the substitution, but in the wrong tree.

The failure shows up much later, as an error that looks unrelated, from a test that should have picked up the change.

Rules:
1. **Use absolute paths for every scripted edit in a worktree** (`perl`, `sed`, `awk`, `mv`, `cp`), not just for the editor tool. A relative path is only safe when the same command sets cwd itself.
2. **After any scripted in-place edit, check that the shared checkout is still clean.** Run `git -C <worktree> diff --stat` for what you meant to change and `git -C <main-checkout> status --short` for what you didn't mean to change. It's one command, and it's the only check that catches this.
3. **Revert a leak surgically** by running the inverse substitution. `git checkout -- <file>` in a shared checkout would also throw away another live session's uncommitted work in that file.

## Rule Digest

One line per lesson.

**Landing and merging**
- **Never merge from the shared checkout.** `cd <primary> && git merge <my-branch>` merges into **whatever branch is checked out right now**, which may not be the one that was there when you started. Land from a dedicated landing worktree.
- **Don't check out the default branch name inside the landing worktree.** It defeats the point. Use a detached HEAD at `origin/<default>`, merge, then `git push origin HEAD:<default>`.
- **`git worktree add <path> <branch> --detach` can resolve to a stale LOCAL ref, even right after `git fetch origin <branch>`.** Name `origin/<branch>` explicitly.
- **A push from the landing worktree doesn't fast-forward a different long-lived checkout of the same repo.** If the thing reading that checkout is a cron job, run it from an immutable snapshot of `origin/<default>` instead of trusting the checkout to be current.
- **On a fast-moving shared default branch, land with a remote fast-forward push** and deploy the file from the latest `origin/<default>`.
- **A branch that predates a concurrent session's additions deletes them on merge** if you resolve conflicts by taking your side. Rebase or merge the latest default first and diff what the merge removes.
- **Before you resolve conflicts, check for duplicate dispatches.** If a request was sent twice, or a follow-up "troubleshoot" request arrived while the first was still running, two agents may be racing on the same deliverable. A peer can merge a competing PR for the same task and reset the shared checkout under you.
- **When a guard blocks you from resolving a merge conflict in the canonical checkout, resolve it in your worktree branch instead.**
- **When a guard fires because a LIVE session is mid-edit on your exact file, branch from committed HEAD and push a branch.** Don't merge under the active writer.
- **When a guard fires, check whether the other side's change is committed or uncommitted before you pick a path.** Under concurrency, deploy only the files you changed. A guard can also keep firing on its claim ledger after the sibling has committed, so check `git status` before assuming a live conflict.
- **A worktree can't host an edit that exists only in a sibling's uncommitted working tree.** Wait for the sibling to commit, or ask.

**Staging, committing, resetting**
- **`git add` uses a shared staging area.** A pre-commit secret gate can block YOUR commit over a peer session's staged content. Commit with `git commit --only <paths>` so you don't sweep up a sibling's staged files.
- **If you revert a sibling's `git add`-ed work by mistake, recover it from the dangling blob** (`git fsck --lost-found`, then `git show <blob>`).
- **`git reset --hard` in a shared checkout throws away a peer's uncommitted work on ANY tracked file**, not just the one causing your conflict. Never run it there.
- **If a peer has already reset the shared checkout and wiped your uncommitted work,** rebuild from your scratchpad copies and commit from a worktree. Keep scratchpad copies of anything non-trivial for this reason.
- **`git pull --rebase --autostash` in a shared checkout can conflict and commit another session's files or conflict markers.** Commit your explicit paths BEFORE you pull. On an autostash-reapply conflict, resolve the markers and run `git show --stat HEAD` to confirm only your files landed before you push. Never drop the leftover autostash entry.
- **A "stray" uncommitted change in a shared checkout may be a live peer's in-flight edit.** It can commit while you're mid-task and move HEAD. Don't stage it, revert it, or "clean it up".
- **If the main checkout is left on a stray, already-merged branch, it serves stale `CLAUDE.md` content,** which looks like a false "undocumented gap". Check the current branch of every repo a sweep touches.

**Deploying**
- **Deploying by rsync from the shared checkout can ship a file with conflict markers in it.** Grep for `^<<<<<<<` before you sync, or deploy from a clean ref.
- **A deploy without a lock that runs at the same time as another deploy of the same app can stop production and wipe or rebuild a shared staging directory mid-build.** The result is a production outage with a partial build. Always take `deploy:<app>`.
- **The DEPLOYED file can be a third, divergent state** that matches neither your branch nor the default branch. Build the deploy artifact from the deployed file plus only your hunks.
- **A Next.js standalone build inside a worktree nests its output** under the worktree's relative path. Never deploy those artifacts, and before you call a missing `.next/standalone/server.js` a build defect, check where `server.js` actually landed. If you build from a worktree outside the repo to avoid the nesting, you still have to hardlink-copy `node_modules` in (`cp -al`). A symlink can make the bundler abort the build.
- **A `node_modules/` gitignore rule (trailing slash) doesn't match a `node_modules` symlink,** so symlinking deps into a worktree makes them stageable by `git add -A`. Use `node_modules` without the slash.

**Locks and liveness**
- **A runner's own lock file doesn't stop a second, manually launched invocation** unless the manual path takes the same lock.
- **Before you clear a running/liveness flag to start a fresh run, poll until it's actually false.** Don't clear it unconditionally. Clearing it early bypasses the guard it exists for, and lets the old run and the new one drive the same shared resource (a named browser window, a worker, a lock file) at the same time and corrupt it.
- **When a lock-holder's child process runs a "check for a duplicate runner" step, it finds itself.** Exclude your own PID ancestry before you report BLOCKED.
- **Hygiene and monitoring:** reap stale session ledgers on a schedule, with a hard minimum age so the guards never go blind. Alert on how often a guard is overridden, not on how often it denies.

**Shared external state**
- **Before you start work in a shared working folder, check for a parallel workstream:** run `git log --since` on the folder, check the matching deliverables directory in your private context repo, and list idle peer agents.
- **Two agents on one browser profile must claim targets in a shared claims file before the first form fill.** Read the claims file first, or you'll duplicate a sibling's submissions.
- **A recurring or scheduled reply over shared mutable records (a watcher, a heartbeat) can restate an item a peer session already resolved.** If you carry an open item forward from your own earlier draft instead of re-reading the shared record, you re-surface a decision the user already made. Before you repeat any open item, re-read the record and check its recent history for a newer decision.
- **If a peer moves a spreadsheet column mid-session, every later write addressed by column letter goes to the wrong place.** Re-reading before writing protects rows, not columns, and a write to a moved column still returns success. Re-read the header immediately before any write addressed by column letter (not just at session start). Prefer contiguous whole-row writes over scattered single-cell writes, because they correct themselves when a column moves.
- **Two sessions extending one single-file app can pick the same URL-fragment or storage key on the same day.** A clean text merge proves nothing about key collisions. Grep the merged file for every new key or id you introduced and confirm nobody else claimed it.
- **Before you point a job's cwd or path at a new destination, check whether the destination already holds stale copies of the job's own state files.** The risk is what's ALREADY there under the same filenames, not what you move. Diff which files the app actually reads, and prove the migration with a check that can only pass if the job read the migrated state, not a stale copy with the same name.

**Tooling**
- **Bridging a local session to a web UI can silently drop the permission-bypass mode.** Re-check the mode after bridging.
- **Verify an agent settings change with a headless A/B run** (one run with the setting, one without). Reading the transcript isn't enough.
