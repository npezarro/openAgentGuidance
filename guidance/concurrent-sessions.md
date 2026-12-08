<!-- Load when: several sessions share one checkout; worktrees, resource locks, claim guards, "it keeps reverting" -->
# Concurrent Sessions on the Same Repo

You may run several agent sessions on one machine at the same time, often with permission prompts disabled and often sharing one checkout per repo. Collisions keep coming back. Each fix narrows the window but never closes it.

**It keeps coming back because there are two separate problems, and one mechanism was being asked to solve both.**

| | Problem A: shared working tree | Problem B: singletons |
|---|---|---|
| What | N sessions, one checkout. The index and working tree are mutable shared state that nobody owns. | Things that exist exactly once: a deploy target directory, a process-manager service, a live browser extension, a shared skills/config directory, a remote server. |
| Symptom | `git add -A` commits someone else's uncommitted work; two sessions commit the same file seconds apart. | One session's deploy overwrites another's; two extension reloads tear down each other's service worker. |
| Right fix | **Remove the sharing** (a git worktree per session). | **Serialize** (a real lock) or **partition** (one owner per path). |
| Wrong fix | Detection. It can only narrow the race. | Advisory warnings. You can carry on past them, so nothing is actually serialized. |

A claim guard (a hook that records which session touched which file and warns or blocks on overlap) is useful and does catch real hazards. But it is detection, applied to both columns. Keep it as the backstop, not the strategy.

## Problem A: use a worktree per session

If your harness has a worktree tool (for example `EnterWorktree` / `ExitWorktree`), use it:

```
EnterWorktree                 # creates .claude/worktrees/<name> on a new branch
... do the work, commit ...
ExitWorktree { action: keep|remove }
```

**The wrapper tool is often unavailable, so the rule must not depend on it.** Such tools usually need the session's cwd to be inside a git repo. Sessions launched from a non-repo directory, or sessions that span several repos, cannot use them. A rule that cannot be followed is worse than no rule: people skip it quietly, and that weakens the rest of the file.

The real mechanism is git worktrees. The wrapper is just a convenience. From anywhere:

```bash
git -C "$HOME/<repo>" worktree add .claude/worktrees/<n> -b <n>
# then edit via $HOME/<repo>/.claude/worktrees/<n>/...
git -C "$HOME/<repo>" merge --no-ff <n> && git -C "$HOME/<repo>" push
```

This works from a non-repo cwd and across repos. Any guard hooks you run should decide isolation from the **target file path**, not the cwd, so this pattern is recognized as isolated. An unpushed-commit check should also scan worktrees, so a commit left behind there gets caught.

With a worktree, no other session's uncommitted work is in your tree. `git add -A` is then safe **by construction**, and the whole class of collision goes away.

Why this costs less than you might expect: the worktrees live under `.claude/worktrees/`, so the canonical checkout **stays exactly where it is**. Cron jobs and process-manager configs that hardcode the canonical path keep working without changes. They actually improve: they now run against a clean committed tree instead of one that several sessions are halfway through editing.

The real costs:
- Every session ends with a merge back to the default branch. That is extra ceremony for solo work.
- Git refuses to check out the same branch in two worktrees. This is a feature (it forces a branch per session), but it changes behavior.
- It does nothing for Problem B.
- Separate clones are unaffected either way. If a tool runs from its own clone elsewhere on disk, you still have to pull that clone before using it.

## Problem B: take a real lock

Serialize every operation on a named singleton through a lock. A minimal portable wrapper uses `flock`:

```bash
# with-resource-lock <resource> [timeout] -- <command...>
mkdir -p /tmp/resource-locks
flock -w "${TIMEOUT:-600}" "/tmp/resource-locks/${RESOURCE//[:\/]/_}.lock" "$@"
```

Add a `--list` mode (who holds what right now) by writing the holder's PID and command into the lock file after acquiring it.

Keep the resource names stable. The string **is** the lock:

| Resource | Covers |
|---|---|
| `deploy:<app>` | the app's deploy directory and its service |
| `browser-extension` | the live browser extension: reload, debugging protocol, tab state |
| `remote:skills` | a shared skills/config directory on a remote host |

Put the lock where every caller already goes through:
- The extension reload command wraps itself in the lock, with an env var to opt out.
- The sync script for a shared config directory takes the lock. It should also count files across every copy and fail on a mismatch.
- Deploys take `deploy:<app>` in the shared deploy entry point (the skill or script every deploy already goes through), not in a dozen separate per-repo deploy scripts.

## Diagnostic order when something "keeps reverting"

Before you blame a cache or a cron:
1. `stat` the origin file and compare its time with your deploy time.
2. Run `git log -- <path>` and look for commits from other sessions.
3. List the live sessions (session-alive markers, `ps`, or your harness's agent list).

**Do not kill a live session to win a race.** It usually belongs to the user. Check whether its tree is clean and pushed, then ask.

## Deploy from the merged default branch, not from your worktree

A worktree isolates your edits, which is the point. But its generated output (`dist/`, a build directory, an artifact) only reflects your branch. If you deploy from it, you publish a build that lacks whatever landed on the default branch while you worked. That silently reverts another session's shipped feature, and neither side notices.

Do it in this order:

1. Merge to the default branch (`git merge --no-ff <branch>`).
2. **Regenerate** generated files on the merged branch. Do not resolve them as text. A conflict in `dist/` is not a real conflict; it is a stale artifact.
3. Run the test suites against the merged output, not the branch output.
4. Deploy, then compare the live build stamp with the one you shipped.

If you see a live build stamp you do not recognize, before or after your deploy, someone else deployed while you were working. This is the cheapest detector you have, and it only works if every build carries a stamp.

## A relative-path shell edit runs in the shared checkout, not your worktree

The worktree protects you from a commit that stages everything. It does **not** protect you from a shell command that resolves a relative path.

What goes wrong: a file is edited correctly in the worktree using an absolute path. A follow-up `perl -0pi -e 's/.../.../' src/file.js` uses a **relative** path. The shell's cwd has reset to the repo root between tool calls, so the substitution rewrites the **shared main checkout**. The worktree file is never touched.

Both checks then pass, which is misleading:
- A syntax check (`node --check` and similar) passes on the damaged file. It checks syntax only and never resolves identifiers, so a reference to an undefined constant fails only at runtime.
- The confirming `grep` finds the substitution, but in the wrong tree.

The failure shows up much later, as an error that looks unrelated.

Rules:
1. **Use absolute paths for every scripted edit in a worktree** (`perl`, `sed`, `awk`, `mv`, `cp`), not just in the editor tool. A relative path is safe only when the same command sets the cwd itself.
2. **After any scripted in-place edit, confirm the shared checkout is clean.** Run `git -C <worktree> diff --stat` to see what you meant to change, and `git -C <main-checkout> status --short` to see anything you changed by accident. This is the only check that catches the leak.
3. **Undo a leak surgically** by running the inverse substitution. Running `git checkout -- <file>` in a shared checkout would also throw away another live session's uncommitted work in that file.

## Rule Digest

### Landing and merging
- **Never merge from the shared checkout.** `cd <primary> && git merge <my-branch>` merges into whatever branch is checked out *right now*. That may not be the branch that was there when you started. Land from a dedicated landing worktree or by fast-forward push to the remote.
- **Do not check out the default branch name inside the landing worktree.** Git then refuses the same branch in the primary checkout, or you end up operating on the shared branch again, which defeats the isolation.
- **A push from a landing worktree does not fast-forward a different long-lived checkout of the same repo.** If a cron job reads that checkout, run the job from an immutable snapshot of `origin/<default>` instead of trusting the checkout to stay current.
- **`git worktree add <path> <branch> --detach` can resolve to a stale *local* ref, even right after `git fetch origin <branch>`.** Name `origin/<branch>` explicitly.
- **A branch created before a concurrent session's additions deletes them on merge** if it touched the same files. Rebase onto the current default branch before merging, and check the merge diff for removals you did not make.
- **Shared default branch moving fast:** land with a fast-forward push to the remote. Deploy each file from the latest `origin/<default>`, not from your branch.
- **The deployed file can be a third version, different from both your branch and the default branch.** Build the deploy artifact from the deployed version plus only your hunks.
- **A main checkout left on an old, already-merged branch serves stale content** (including stale `CLAUDE.md`) and looks like an "undocumented gap". Check the current branch of every repo a sweep touches.

### Shared staging area and destructive git
- **`git add` uses a shared staging area.** A pre-commit secret scan can block your commit because of a peer session's staged content. Commit with `git commit --only <paths>` so you do not pick up a sibling's staged files.
- **`git reset --hard` in a shared checkout throws away a peer's uncommitted work on every tracked file**, not just the file causing your conflict. Never run it there. If a peer already did, rebuild your changes from scratch copies and commit from a worktree. A sibling's work that was `git add`ed and then reverted can often be recovered from a dangling blob (`git fsck --lost-found`).
- **`git pull --rebase --autostash` in a shared checkout can conflict and commit another session's files or conflict markers.** Commit your own paths explicitly *before* pulling. If the autostash reapply conflicts, resolve the markers and run `git show --stat HEAD` to confirm only your files landed before you push. Never drop the leftover autostash entry; it may be someone else's work.
- **An uncommitted "stray" change in a shared checkout may be a live peer's edit in progress.** It can commit partway through your task and move HEAD. Leave it alone.
- **Rsync deploys from the shared checkout can ship a file that contains conflict markers.** Grep the deploy set for `^<<<<<<<` / `^>>>>>>>` before you ship.

### Worktree mechanics
- **Set the worktree ignore rule globally** (add `.claude/worktrees/` to the global gitignore on every host), so no per-repo step is needed.
- **A `node_modules/` gitignore rule (with the trailing slash) does not match a `node_modules` *symlink*.** If you link dependencies into a worktree, `git add -A` will stage the link. Add a slash-less `node_modules` rule as well.
- **A Next.js standalone build inside a worktree nests its output.** Do not deploy those artifacts. If a check like `test -f .next/standalone/server.js` fails, find out where `server.js` actually ended up before calling it a build defect. If you build outside the repo to avoid the nesting, hardlink-copy `node_modules` in (`cp -al`); a symlink makes some bundlers abort.
- **A worktree cannot hold an edit that exists only in a sibling's uncommitted working tree.** Wait for the sibling to commit, or coordinate.
- **A claim guard can block you from resolving a merge conflict in the canonical checkout.** Resolve it on your worktree branch instead.
- **A claim guard can keep firing on the claim ledger after the sibling has already committed.** Check committed versus uncommitted state before you choose a path. Under concurrency, deploy only the files you changed.
- **If the guard fires because a live session is editing your exact file right now,** branch from the committed HEAD and push a branch. Do not merge while the other session is still writing.

### Singletons, runners and locks
- **A runner's own `.running.lock` does not stop a second invocation launched by hand.** Have manual launches take the same lock.
- **Before you clear a running/liveness flag to start a fresh run, poll until it is actually false.** Do not clear it unconditionally. Clearing it early bypasses the guard it exists for, and the old run and the new one then drive the same shared resource (a named browser window, a worker, a lock file) at the same time and corrupt it.
- **A lock holder's own child process can detect itself as a duplicate** when it runs a "check the runner lock for a duplicate" step. Exclude your own PID ancestry before you report BLOCKED.
- **Two lock-free deploys of the same app can stop production and wipe/rebuild a shared staging directory mid-build.** Production then serves errors from a partial build. Every deploy path must take the `deploy:<app>` lock.
- **Two agents on one browser profile must claim targets in a shared claims file before the first form fill.** Otherwise they duplicate each other's submissions. This also applies to two jobs that share one browser profile and one scratch directory.

### Duplicate dispatch and parallel workstreams
- **A message sent twice can start two concurrent agents** that race on the same deliverable in a shared checkout. A parallel session may merge a competing PR for the same task and reset the checkout, and your uncommitted edits are lost. Commit early and work from a worktree.
- **A "troubleshoot" or retry trigger can race the original request handler on the same file.**
- **Before you start in a shared working folder, check for a parallel workstream:** run `git log --since` on the folder, check the matching deliverables directory in your private context repo, and look for idle peer agents.
- **A recurring or scheduled reply over shared records (a watcher, a heartbeat) can repeat an item a peer session already resolved.** If you carry an open item forward from your own earlier draft instead of re-reading the shared record, you bring back a decision the user already made. Before repeating any open item, re-read the record and check its recent history for a newer decision.
- **If a peer moves a spreadsheet column during your session, every later write addressed by column letter goes to the wrong place.** The write still reports success. Re-read the header immediately before every write that uses a column letter, not just at session start. Prefer contiguous whole-row writes, which stay correct when a column moves.

### Config, monitoring and migrations
- **Bridging a local session to a web UI can silently drop permission-bypass settings.** Confirm the mode after you bridge.
- **To verify a settings change, run a headless A/B test (for example `claude -p` with and without the change).** Reading the transcript is not proof.
- **Hygiene and monitoring:** clean up stale session ledgers on a schedule, with a hard minimum age so the guards never lose sight of live sessions. Alert on how often a guard is overridden, not on how often it denies.
- **Before you point a job's cwd or path at a new destination, look for old copies of its state files already there.** The risk is what already sits at the destination under the same filenames, not what you move. Diff which files the app actually reads. Prove the migration with a check that can only pass if the app read the migrated state, not an old copy with the same name.
