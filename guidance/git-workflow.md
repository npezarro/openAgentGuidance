<!-- Load when: branching, PRs, merge procedures, commit messages -->
# Git Workflow

## Branch Rules
- Never commit directly to `main`.
- Use the branch assigned to you. If none exists, create one: `agent/<task-name>` or `claude/<task-name>`.
- **Don't use `test-` as a branch prefix.** Some repos have GitHub rulesets or branch protection that silently reject pushes to `test-*` branches: you get no error, and the branch never shows up on the remote. Use descriptive names like `add-tests-<module>` or `<module>-tests-<run>`.
- Commit messages explain **why**, not just what. Large commits are fine; don't split work artificially.
- Before committing:
  1. `git status` to verify no unintended files are staged.
  2. `git diff` to review the actual changes.
  3. Confirm no `.env`, secrets or key files are included.
  4. **Update `context.md`** (current state of the project for the next agent). This is mandatory on the final commit of a branch (before creating a PR) or during session wrap-up. It is not required on every intermediate commit.
  5. **Update `progress.md`**: add an entry for the work being committed.
- Push: `git push -u origin HEAD`. Retry network failures up to 4x with backoff (2s, 4s, 8s, 16s). Do not retry auth failures.

## All Deliverables Go in Repos
When you create scripts, tools, project assets, analysis docs, reference files or any other output, **ALWAYS put them in a git repo** (for example under `$HOME/repos/`) and push to GitHub. Never leave files as loose filesystem artifacts. GitHub is the source of truth. If a new project or tool set doesn't have a repo yet, create one with `gh repo create`.

**This is the most common mistake.** Sessions routinely create useful files (summaries, configs, scripts, reference docs) and then forget to commit, forget to push, or save them outside a repo. The user can't get at local-only files between sessions. A `Write` or `Edit` call isn't finished until the file is committed and pushed.

## Every Repo Gets a README and Description
Every repo must have a `README.md` and a GitHub repo description. When you create a new repo, or work in one that's missing either, add them.

- **README.md**: what it does (1-2 sentences), how to set it up, and how to run or use it. A developer should understand the project in 60 seconds.
- **GitHub description**: set it with `gh repo edit <owner>/<repo> --description "one-line summary"`. It should be a single sentence.

Both are required when running `gh repo create`. Use the `--description` flag at creation and add the README in the initial commit.

## Always Commit and Push Written Files
When you create or modify files in any repo, **ALWAYS commit and push in the same step**. Don't move on to other work while untracked or uncommitted files sit in a repo. The Write tool doesn't commit; you have to do it explicitly.

**ALWAYS push every commit to the GitHub remote branch.** Never leave commits unpushed. Other sessions, collaborators and the deploy pipeline can't see unpushed commits. Treat file creation, `git commit` and `git push` as one atomic operation: if any step fails, diagnose and fix it before moving on.

**Common gap:** when working across several repos in one session, it's easy to push some and forget others. After a multi-repo task, run `git status` in each repo and confirm every one is clean.

## Staging Hygiene (ANY repo with in-flight work)

Several agents may work the same repo at once (interactive sessions, scheduled agents, doc-sync jobs). **This rule applies to ANY repo, not just the obviously shared ones.** Any checkout can hold uncommitted work from a previous session, and a blanket add silently ships that work under your commit message. Lesson: a blanket `git add -A` in a repo nobody thought of as "shared" swept a half-finished feature, a scratch script and a settings change into an unrelated commit. A `git show --stat` review before pushing caught it.

The check is cheap and unconditional: **run `git status` BEFORE staging.** If the tree holds anything you didn't touch, stage your paths by name.

- **Stage explicit paths, never `git add -A` / `git add .`**, in any repo. A blanket add sweeps whatever another agent left uncommitted into *your* commit, possibly including secrets. Name the files you touched: `git add guidance/foo.md scripts/bar.sh`.
- **Never use `--no-verify` on a public repo.** A pre-commit sensitive-identifier scanner is the last line of defence before a username, internal path or token reaches a public GitHub repo. Bypassing it is how leaks ship. If the scanner blocks you, sanitize the content (using the identifier list in your private context repo). Don't override it.
- **Before committing, run `git status` and confirm ONLY your files are staged.** If you see files you didn't touch, unstage them (`git restore --staged <path>`); they belong to another agent.

## Creating PRs (with retry)

After `git push`, GitHub may take a few seconds to register the branch. Check that the branch exists on the remote before creating the PR, and retry on failure:

```bash
# 1. Wait for GitHub to register the pushed branch
for i in 1 2 3 4 5; do
  if gh api "repos/{owner}/{repo}/branches/$(git branch --show-current)" --silent 2>/dev/null; then
    break
  fi
  echo "Waiting for GitHub to register branch (attempt $i)..."
  sleep $((i * 2))
done

# 2. Check for existing PR on this branch
EXISTING=$(gh pr list --state all --head "$(git branch --show-current)" --json number --jq '.[0].number')
if [ -n "$EXISTING" ]; then
  echo "PR #$EXISTING already exists for this branch"
  # Update the existing PR if needed, or merge it
else
  # 3. Create the PR with retry
  for i in 1 2 3; do
    if gh pr create --title "<task>" --body "<context>"; then
      break
    fi
    echo "PR creation failed (attempt $i), retrying in $((i * 3))s..."
    sleep $((i * 3))
  done
fi
```

**Never fall back to a "create manually" URL.** If `gh pr create` still fails after 3 retries, diagnose the error (auth, branch not found, network) and fix it. Don't tell the user to create the PR by hand.

- Do **not** enable auto-merge unless explicitly asked.

## GitHub API PR Creation: Qualify the Head Parameter

When creating PRs through the GitHub REST API (Octokit) rather than `gh pr create`, the `head` parameter must be fully qualified as `owner:branch`.

```js
// WRONG: causes "invalid head" errors, especially on newly-pushed branches
await octokit.rest.pulls.create({ head: branch, ... });

// CORRECT: qualify with the repo owner
await octokit.rest.pulls.create({ head: `${owner}:${branch}`, ... });
```

**Why:** GitHub needs a few seconds to index a newly pushed branch. Unqualified branch names fail more often in that window, and qualifying with the owner removes the ambiguity in the ref lookup.

**Also:** add a 3s delay before calling `pulls.create` after a push event, raise `maxAttempts` to 5, and retry on "invalid head" errors. `gh pr create` qualifies the head for you; this only applies when calling the REST API directly (for example from a merge bot).

## Working With an Auto-Merge Bot

If your setup runs a bot that opens and squash-merges PRs on push, these rules apply.

- **The default is usually opt-out, not opt-in.** Expect any pushed non-draft branch to be merged within seconds, including one-off design or WIP branches that were never meant for `main`. Pushing a branch you don't want merged is not safe by default.
- **Converting to draft after the push is not a reliable guard.** The bot can open and merge a PR before a follow-up `gh pr create --draft` even runs. Use one of these instead:
  - A repo-level denylist in the bot's config. Add any repo with real human or design branches, or with parallel agents pushing WIP checkpoints, **before its first push**, not after the first incident.
  - A per-commit opt-out marker in the head commit message, if the bot supports one.
  - For a CI-only check of unfinished work, don't push at all: run tests locally or trigger CI with `workflow_dispatch`.
- **If it merges anyway** and the squash tree matches your work, `git rebase --onto origin/main <first-pushed-sha>` and continue. Don't fight the squash. If only some paths should have landed, put the real content on `main` yourself (`git checkout origin/<branch> -- <owned paths>`).
- **Opt-out markers may match anywhere in the message.** If the bot regex-matches the whole commit message, a commit body that merely *describes* the marker (for example in docs about the feature) triggers it. Don't write the literal bracketed marker in prose; break the brackets. If a push silently produced no PR for this reason, `gh pr create` followed by `gh pr merge` still works.
- **After pushing a bot-handled branch, "No commits between main and `<branch>`" or "Head sha can't be blank" from `gh pr create` means SUCCESS**: the bot already landed it. Find its PR with `gh pr list --state all --head <branch>` and reuse that number. Don't re-push or retry, which can produce a second merged PR for one logical change.
- **Protected paths may be held for a human.** If the bot holds PRs touching core rule files, hooks, harness settings or `.github/workflows/**`, the push will not vanish. The PR staying `OPEN` is expected, not a failure.
- **Pushes touching `.github/workflows/**` can be rejected outright.** A token with `repo` but no `workflow` scope gets "refusing to allow an OAuth App to create or update workflow without `workflow` scope". Retrying won't help. SSH is not a safe fallback either: if `~/.gitconfig` has a `url.https://github.com/.insteadOf git@github.com:` rewrite, the SSH remote turns back into HTTPS, and bypassing that just trades the error for `Permission denied (publickey)`. Check `gh auth status` for `workflow` scope BEFORE building a workflow change. If it's missing, do other work and write the exact diff needed into the PR or commit message so someone can apply it by hand.
- **Verify by content, not ancestry.** The squash commit is NOT an ancestor of your local commit (`git merge-base --is-ancestor <mine> origin/main` is false), and `git branch --merged` reports your branch as unmerged. Check `git diff origin/main <mine> -- <file>` (empty means landed). When grepping added lines, use `grep -Fqx -- "$line"`. Without `--`, a line starting with `-` (a markdown bullet) is parsed as an option and silently gives a false negative.
- **Automated agents must confirm their own PRs merged.** Logging "PR: <link>" isn't enough. As the last step, run `gh pr view <n> --json state,mergeable`, and merge right then if it is MERGEABLE with green CI. Otherwise verified fixes can sit unmerged for days.
- **Bot-handled checkouts can switch branches mid-operation** if concurrent jobs share them. For a clean single-file commit, build it through a temp index (`GIT_INDEX_FILE=<tmp> git read-tree` + `git commit-tree`) and push with an explicit refspec (`git push origin <sha>:refs/heads/<branch>`).

## Branch Hygiene

Open PRs that sit unmerged cause cascading merge conflicts across every other branch. **This is the #1 cause of stuck work.**

- **Merge PRs promptly.** When a PR is ready and needs no review, merge it in the session that created it: `gh pr merge <number> --merge --delete-branch`. If the merge fails (conflict, pending checks), retry once after 5s. If it still fails, report the specific error.
- **Rebase before opening a PR.** `git fetch origin && git rebase origin/main`, then resolve conflicts before pushing. A PR should be mergeable when it's created.
- **One branch per task.** Don't create several branches for one feature or leave abandoned branches behind.
- **Clean up stale branches.** At session start, check `gh pr list --state open` and `git branch -a`. If a branch has been idle for more than a few days, rebase and merge it or close it.
- **Prune remote-tracking refs before scanning.** Run `git remote prune origin` before `git branch -a` / `git branch -r`. Otherwise refs for branches already deleted on GitHub inflate "open branch" counts.
- **Automation cap/dedup gates MUST use `git ls-remote`, not `git branch -r`.** Remote-tracking refs are only as fresh as the last `fetch --prune`, and pruning in the same script still races with other processes. Query the remote directly: `git ls-remote --heads origin 'claude/auto-*'`. Lesson: stale tracking refs for already-merged branches tripped a "backlog cleanup" mode several runs in a row with zero real open branches.
- **In a forked checkout, always pass `--repo <owner>/<name>` to `gh`.** With both `origin` (your fork) and `upstream` remotes, bare `gh pr view <n>` can resolve against `upstream`, so a PR number that exists there looks valid even though you don't own it. The danger is acting on a repo outside your control at all, not a bad merge decision. If the bare `gh` call runs inside a loop or inventory generator, fix the generator to pass `--repo` (derived from `git remote get-url origin`) so phantom entries never enter the inventory. Don't leave a recurring consumer-side skip as the permanent fix.
- **Don't leave PRs for someone else to merge** unless the task explicitly needs review. Unmerged PRs are invisible debt that grows with every new branch.
- **Never modify `context.md` or `progress.md` on a branch that other branches also modify.** These files conflict constantly. If you must update them, make it the very last commit before merging, after rebasing on main.
- **If a merge fails with code conflicts on a stale branch:** close the PR, delete the branch, and redo the work on a fresh branch from main. Don't sink time into complex conflicts on stale branches.
- **Follow-up fixes after an auto-merge go on a FRESH branch off main.** Once a branch has been squash-merged and deleted, a second commit pushed to it conflicts every time (main has one squashed commit; your branch has the originals). Do this: `git checkout -b <new> origin/main`, `git checkout <old-branch> -- <only the changed files>`, commit, push the new branch, close the stale PR. Verify a push actually landed with `git ls-remote --heads origin <branch>`, not the local `origin/<branch>` ref, which goes stale the moment the branch is deleted.
- **MERGEABLE does not mean non-redundant.** A feature PR can show MERGEABLE while its whole patch is already on `main` (for example when another PR branched off it and merged first). Before merging, rebase it in a throwaway checkout. If the commit is dropped ("patch contents already upstream") or `git diff origin/main <tip>` is empty, close it as superseded: `gh pr close <N> --delete-branch --comment "Superseded by ..."`.
- **A merged PR's "out of scope / follow-up" note sanctions the follow-up.** When candidate work looks like a duplicate of a recently merged PR, read that PR's body first. An explicit follow-up note turns it into pre-vetted work, and the merged PR often ships helpers the follow-up should reuse. Cite the note in the new PR body.

## Staging Changes in Hook-Executing Repos: Use Worktrees, Not Branch Checkouts

**Never run `git checkout <branch>` in the main checkout of a repo whose working copy is read by live hooks, SessionStart scripts or a process manager config.** The harness executes straight from those paths. Switching branches silently reverts every rule, hook and config to whatever the target branch holds, for every concurrent session, with no error or warning. Lesson: an agent checked out a staging branch in the guidance repo's main checkout; newly added rules vanished, hooks disappeared, and the live harness ran in the wrong state for the whole session.

**Safe pattern:**

```bash
git -C "$HOME/repos/<repo>" worktree add /tmp/wt-<repo> -b claude/<task>
# ... edit, commit, push, open PR from inside /tmp/wt-<repo> ...
git -C "$HOME/repos/<repo>" worktree remove /tmp/wt-<repo>
# Main checkout stays on main throughout; hooks keep running from live state
```

**A worktree that pushes directly to the default branch** (for example an append-only log) must stay detached. Never `checkout -B <default-branch>` inside it, because that collides with the primary checkout's branch.

## Merging a Worktree Branch

- `git checkout main` INSIDE a worktree fails ("'main' is already used by worktree at ...") because the primary checkout holds it. Running `git worktree remove` while your cwd is inside that worktree leaves the shell with no working directory. **Merge from the primary checkout:** commit in the worktree, run `COMMIT=$(git rev-parse HEAD)`, `cd` to the primary checkout, `git merge --ff-only $COMMIT`, push, then `git worktree remove` from the primary.
- **Gate teardown on the commit existing, not on the next line running.** A hook can block `git commit` and leave the work staged but uncommitted. `git merge --ff-only` of a branch with no new commit exits 0, so a chain that continues to `git worktree remove --force` deletes the only copy. Make teardown conditional:
  ```bash
  [ "$(git rev-parse <branch>)" != "$(git rev-parse <base>)" ] && git merge --ff-only <branch> && git push && git worktree remove <wt>
  ```
- **Gate teardown on the remote actually holding the commit.** Never pipe `git push` through `grep` (or anything) in a teardown chain: the pipe's exit status is grep's, so a rejected push still "succeeds".
  ```bash
  git push origin HEAD:main && [ "$(git ls-remote origin main | cut -f1)" = "$(git rev-parse HEAD)" ] && git worktree remove --force <wt> && git branch -D <branch>
  ```
- **Join every step with `&&` (or `set -e`), never `;`.** A conflict resolver whose own internal check failed (leaving the file untouched) was followed by `; git add && git rebase --continue && git push`, which published raw conflict markers to main. Gate `git add` on an explicit positive check, not just the resolver's exit code: `git diff --check` or `! grep -nE '^(<<<<<<<|=======|>>>>>>>)' <file>`.
- **Recovery:** if teardown already destroyed staged work, staged files survive as dangling blobs: `git fsck --unreachable | grep blob`, then `git cat-file -p <sha>`. A committed but unpushed commit survives in the shared object store: `git cherry-pick <sha>` onto a fresh worktree from `origin/main` and push again.

## Commit Identity and Email Privacy

- **Never hardcode an email with `-c user.email=...`.** If GitHub email privacy is on, a commit authored or committed with a real address is rejected at **push** time with `GH007: Your push would publish a private email address` (or "push declined due to email privacy restrictions"). A session that only checks the commit succeeded will report work that never landed.
- Commit as `<username>@users.noreply.github.com`. Run `git log -3 --format=%ae` in an unfamiliar repo to see which identity its history uses.
- **Recover:** `git -c user.email=<username>@users.noreply.github.com commit --amend --no-edit --reset-author`, then push again.
- **The global config itself can drift** off the noreply address. If the ambient identity is wrong, set `GIT_AUTHOR_EMAIL`/`GIT_COMMITTER_EMAIL` for the commit, or amend with `--author='<name> <noreply-email>'`. Fixing the global config is the owner's call.
- The check covers the **committer** email of every commit being pushed, not just the author, so pushing replayed commits from another machine doesn't get around it.
- General rule: verify the operation that actually publishes, not the local step before it.

## Remote Checkouts May Hold Commits That Exist Nowhere Else

Before `git pull` or `git reset` in a checkout you don't own (a server, a container, another machine), check whether it is **ahead** of origin:

```bash
git fetch origin <branch>
git rev-list --count origin/<branch>..HEAD   # non-zero => LOCAL-ONLY commits live here
```

A non-zero count means the checkout may hold commits that exist nowhere else, and `git reset --hard origin/<branch>` destroys them permanently. A conflicting `git pull` is a signal to investigate, not a nuisance to force past.

When you find divergence:

1. **Back it up before touching anything.** `git branch -f <name>-backup HEAD`, then `git bundle create /tmp/x.bundle <name>-backup`, and copy the bundle off the machine. A branch on a single host is not a backup.

2. **Establish whether those commits contain unique content. Do NOT trust commit subjects.**

   ```bash
   git diff --stat origin/main..<backup-branch>     # net direction of the delta
   comm -13 <(git ls-tree -r --name-only origin/main | sort) \
            <(git ls-tree -r --name-only <backup-branch> | sort)   # files ONLY on that side
   git diff origin/main..<backup-branch> -- src/ | grep -E "^\+[^+]"  # its unique source lines
   ```

   Then check each feature the subjects claim **in the upstream tree**: `git grep -n "<feature>" origin/main -- src/`. A branch can be several commits "ahead" and still be strictly poorer: early work that upstream later reimplemented properly, often through squashed or re-authored PRs whose SHAs never match. A large negative net diff with zero unique files is the tell.

3. **Choose based on the evidence:**
   - *Superseded fork* (no unique content): `git reset --hard origin/<branch>`. This is safe when runtime state is gitignored; check what the code writes (`output/`, `*.log`, caches) and confirm any tracked data file is read-only config, not state.
   - *Genuinely unique content*: port it onto a branch off `origin/main`, commit under a valid identity, push, and only then reset the remote checkout.
   - *Need one fix now, reconcile later*: cherry-pick onto that checkout's HEAD (`git fetch origin main && git cherry-pick <sha>`). Conflicts are usually files that didn't exist on the older HEAD; `git add` the incoming version and `--continue`. This is a stopgap, not an outcome.

   Afterwards, run that repo's tests **on that host**. A jump in test count is a good sign you recovered real work.
4. **Record the outcome in that checkout's own `context.md`** and commit it there. Docs committed upstream are invisible to a checkout that is far behind.
5. **Surface the divergence as an open item.** Reconciling it is the owner's call.

Restore from a bundle with:
```bash
git fetch /path/to/x.bundle <name>-backup:<name>-backup
```

## Untracked File Shadowing a Tracked Path: Use a Worktree, Never rm

If a repo has an UNTRACKED file at a path that IS tracked on `origin/main`, `git checkout -b <new> origin/main` aborts with "untracked working tree files would be overwritten by checkout".

Do NOT `rm` or `mv` the blocker. You didn't create it, and it may be someone else's only copy of uncommitted notes. Commit through a worktree, which never touches the dirty tree:

```bash
git worktree add /tmp/wt -b <branch> origin/main
cp <file> /tmp/wt/<path> && cd /tmp/wt && git add <path>
git diff --staged | grep -inE '(api[_-]?key|secret|token|password|bearer|-----BEGIN)'
git commit && git push -u origin <branch> && gh pr create
cd <repo> && git worktree remove /tmp/wt --force && git worktree prune
```

**If you moved the blocker aside anyway, the `mv` is only half the procedure.** The file is tracked on the branch you moved TO and untracked on the branch you came FROM, so `git checkout <original-branch>` DELETES it. Required closing steps:
1. Record `git status --short` BEFORE you start.
2. After returning to the original branch, check the file still exists.
3. If it's gone: restore the backup if it differed, otherwise `git show origin/main:<file> > <file>`.
4. Re-run `git status --short` and confirm it matches step 1 exactly.

## The Shared Checkout May Host Another Live Agent Session

A single working tree can be edited by several agent sessions at once. Two failures to avoid:

**1. `git checkout --` can delete another session's uncommitted WIP.** `git status` shows `M <file>` as one flag for the whole file. That file can hold your one-line change AND another session's 50-line uncommitted redesign. Restoring it wipes theirs.

> **Before `git checkout --` on any file in a shared tree, run `git diff <file>` and confirm every hunk is yours.** If any hunk isn't, leave the file alone and work in a worktree.

**2. Another session can commit YOUR uncommitted files under its own message.** Anything untracked or uncommitted in a shared tree is fair game for another process running `git add`. Your later push is then rejected as non-fast-forward, and the "conflicting" commit turns out to be your own work.

> **When another session may share the checkout, do the whole edit in `git worktree add /tmp/wt-<repo> <trunk>` from the start.** Never leave new files untracked in the shared tree.

**Detect a concurrent session BEFORE the first edit, not at commit time:**
```bash
git branch --show-current     # an unexpected branch
git reflog -5                 # checkouts or commits you did not make
git worktree list             # worktrees you did not create
git status --short            # record this; your final state must differ only by your files
```
If any of these show another session, branch a worktree off trunk immediately and don't touch the shared tree. Reconciling afterwards: if the remote already has your content (`git diff HEAD origin/<branch> -- <paths>` is empty), don't force a duplicate commit. Reset to origin and commit only what's genuinely missing.

### Unpushed-work gates and other sessions' work

If you run a Stop-hook gate that blocks on dirty files or unpushed commits, it can't always tell "I forgot to push" from "another session's edits are on the same path".

- **Dirty files:** if the gate supports a per-path acknowledgement with a required reason, use it only after you've *proven* the dirt isn't yours (`git diff <file>` shows zero hunks of yours, plus evidence your own content is already on the remote). One acknowledgement should cover exactly one path, with no wildcard. Acknowledging work you simply forgot to push is the failure the gate exists to catch.
- **Unpushed commits:** a well-built gate blocks only on commits containing files *this* session wrote. If it fires, push your own commit.
- **A peer's commit, while the peer is live:** wait. They're mid-turn and may still amend.
- **A genuinely stranded peer commit** (authoring session gone, work exists nowhere else):
  1. Identify the author and branch: `git log --format='%h %an %ad %s' @{u}..HEAD` and `git branch --show-current`. Confirm it isn't yours.
  2. Secret-scan the diff. You're publishing content you didn't write or review; a private repo doesn't exempt it.
  3. Push to the branch it was committed on: `git push origin HEAD:<that-branch>`. Never redirect a peer's commit to `main`/`master`.
  4. Say so in your final message.

  Never `git reset` a peer's commit to clear a gate; that destroys work that exists nowhere else.

## A PR Stuck CONFLICTING Is Invisible to Automation

**`gh pr view N --json mergeable` returns `UNKNOWN` on the first poll.** GitHub computes mergeability lazily, and only a follow-up read (~6s later) returns the real `MERGEABLE`/`CONFLICTING`. A checker that reads the first response sees nothing actionable and moves on, which is how PRs sit blocked for days with no alerts. **Anything that gates on mergeability must re-poll.**

Diagnosis order when a repo "seems behind on commits":
1. `git status`: a clean tree means this is almost never uncommitted work.
2. `gh pr list --state open`, then check each PR's mergeability **twice**.
3. `git merge-tree --write-tree --name-only <default> <branch>` for a non-destructive trial merge. **Don't use the legacy 3-arg form** (`git merge-tree <base> <a> <b>`): it can exit 0 with no conflict markers while a real merge conflicts. If in doubt, do an actual trial merge in an isolated worktree: `git worktree add /tmp/x <branch> --detach && cd /tmp/x && git merge origin/main --no-commit --no-ff`.

**Merge the default branch INTO the stale branch, never the reverse.** Pushing a branch that is N commits behind onto the default branch deletes everything added there since it forked. Before committing a resolution, check per file that nothing was lost. For append-only files this must print 0 against both parents:

```bash
comm -23 <(git show MERGE_HEAD:<file> | sort -u) <(sort -u <file>) | grep -c .
```

Duplicate commit subjects with different SHAs on the two sides mean sessions have been cherry-picking around the block, and those duplicates usually caused the conflict.

**Merging same-file PRs one at a time doesn't drain a backlog.** Each merge moves the default branch under its siblings, so PRs that were mergeable become conflicting. When N PRs edit the same hotspot file, merge them into one integration branch, resolve the combined set once, and land that.

**Auto-resolve only what is provably safe.** A union resolver should refuse any hunk where the two sides share a line rather than dedupe by guess, and must never union a YAML frontmatter hunk (it produces duplicate keys).

**Rebasing an append-only log conflict needs chronological reinsertion.** The two conflicting blocks are usually independent entries from different times. A stale branch's entry is often OLDER than entries main gained since it diverged, so appending it at the conflict site breaks the order. Read each block's date or run header, move it to where it belongs chronologically (which may be well outside the conflict markers), then grep the file's own date headers and confirm they're monotonic.

**A failing CI check is not automatically a merge blocker.** When `mergeStateStatus` is `UNSTABLE`, read the failure (`gh run view --log-failed`) and compare the files it touches against the PR's diff. If the same failure reproduces on a fresh checkout of the base branch, it predates the PR and shouldn't veto an otherwise eligible merge.

**A PR whose head branch was deleted while OPEN stays at `mergeStateStatus: UNKNOWN` forever.** Green checks plus OPEN is not evidence it's just waiting. If `gh pr merge` says "Head branch is out of date" and `update-branch` says "head ref does not exist", check `git ls-remote origin refs/heads/<branch>`. If that's empty, recreate the branch from the preserved PR ref:
```bash
git ls-remote origin refs/pull/<n>/head                       # get <head-sha>
git push origin <head-sha>:refs/heads/<branch-name>
gh api repos/<owner>/<repo>/pulls/<n>/update-branch -X PUT
gh pr merge <n> --squash --delete-branch
```

## Discrimination Checks: `git stash push` a Dir, Never `git checkout` It

To prove a regression test actually discriminates, you revert the fix, re-run the suite and expect failures. Reverting with `git checkout -- <dir>` DESTROYS an uncommitted fix with no reflog to recover from. Use `git stash push -- <dir>`, which gives the same clean revert, and `git stash pop` restores it exactly.

For a partially committed branch:
```bash
git stash push -- src/            # save uncommitted part
git checkout <base-sha> -- src/   # revert the committed part
<run suite, record failures>
git checkout HEAD -- src/         # restore committed part
git stash pop                     # restore uncommitted part
```

## Scanner Hooks Can Diff the Wrong Range After a Merge or Rebase

- **Pre-commit during a merge:** a `git-pre-commit` scanner using bare `git diff --cached` diffs a merge commit against the **pre-merge HEAD**, not the merge-base. On a stale branch it re-flags all of main's already-approved content as new. The hook fix is to use `$(git merge-base HEAD MERGE_HEAD)` as the diff base when `MERGE_HEAD` exists.
- **Pre-push after a rebase:** a `git-pre-push` scanner using `$REMOTE_SHA..$LOCAL_SHA` takes `$REMOTE_SHA` from the stale pre-rebase tip. That tip is no longer an ancestor, so the range spans everything main gained.
- **Either way:** re-scan the correct range yourself (`git diff origin/main..HEAD | grep '^+' | grep -v '^+++' | <your scanner>`) before you conclude the block is real. Do NOT use `--no-verify`. If the hits are false positives, commit the new content onto a fresh branch from current main instead of merging in place, or resolve on the GitHub UI.
- **Hooks installed into `.git/hooks` are copies.** Editing the source changes nothing until you reinstall into every clone (and the `init.templateDir` template). Check by grepping the INSTALLED copies for a marker from the new code.

## Branch Naming Collisions and Stale Local Refs

**Before creating a run-numbered branch, check both axes:**
1. `git branch -a | grep <branch>`: catches a local ref.
2. `gh pr list --repo <owner>/<repo> --head <branch> --state all`: catches a squash-merged branch whose ref was deleted.

`git merge-base --is-ancestor` can't tell "squash-merged" from "diverged", so it isn't a reliable guard. If you find a collision, add a suffix (`<branch>-2`) instead of deleting or investigating refs under time pressure.

**Resolving the default branch name:** it isn't always `main` (some repos use `master`), and `origin/HEAD` is often unset. Resolve it with `git symbolic-ref -q --short refs/remotes/origin/HEAD || gh repo view --json defaultBranchRef -q .defaultBranchRef.name`, and assert the result is non-empty. A pipeline can return empty while the pipe hides the failure even under `set -e`; an empty name once reached `git push` and created a branch literally named `HEAD`. Guard each step with `|| exit 1`, and never push a computed refspec you haven't echoed first.

**Rescuing an existing PR branch with `git worktree add <path> <branch>` (bare name) can check out a stale local ref.** If earlier runs worked only in worktrees and pushed straight to origin, the main checkout's local ref for that branch may be weeks behind. Merging into it then shows phantom conflicts that were already resolved upstream, and a push of the result is rejected as non-fast-forward. First check `git rev-parse <branch> origin/<branch>`. If they differ, run `git branch -f <branch> origin/<branch>` (safe because that ref is never checked out in the main checkout), then create the worktree.

## Summary

Merge-bot, worktree-teardown, identity and stale-ref behaviour is what usually breaks here, so check those first when something goes wrong.
