<!-- Load when: branching, PRs, merge procedures, commit messages -->
# Git Workflow

## Branch Rules
- Never commit directly to `main` (or whatever the default branch is).
- Use the branch assigned to you. If none exists, create one: `agent/<task-name>` or `claude/<task-name>`.
- **Avoid `test-` as a branch prefix.** Some repos have rulesets or branch protection that silently reject pushes to `test-*` branches: there is no error, and the branch just never appears on the remote. Use descriptive names like `add-tests-<module>` or `<module>-tests-<run>`.
- Commit messages explain **why**, not just what. Large commits are fine; don't split work artificially.
- Before committing:
  1. `git status` to verify no unintended files are staged.
  2. `git diff` to review the actual changes.
  3. Confirm no `.env`, secrets, or key files are included.
  4. **Update `context.md`**: mandatory on the final commit of a branch (before creating a PR) or at session wrap-up. Not required on every intermediate commit.
  5. **Update `progress.md`**: add an entry for the work being committed.
- Push: `git push -u origin HEAD`. Retry network failures up to 4x with backoff (2s, 4s, 8s, 16s). Do not retry auth failures.
- Resolve the default branch rather than assuming `main`; some repos use `master`:
  ```bash
  gh repo view --json defaultBranchRef -q .defaultBranchRef.name
  ```

## All Deliverables Go in Repos
When creating scripts, tools, project assets, analysis docs, reference files, or any other output, **always put them in a git repo** and push to GitHub. Never leave files as loose filesystem artifacts; the user should not have to dig around the filesystem for deliverables. GitHub is the source of truth. If a new project or tool set has no repo yet, create one with `gh repo create`.

**This is the most common mistake.** Sessions routinely create useful files and then forget to commit, forget to push, or save them outside a repo. Local-only files are invisible between sessions. Treat every file write as incomplete until it is committed and pushed.

## Every Repo Gets a README and Description
Every repo must have a `README.md` and a GitHub repo description. When creating a new repo, or working in one that is missing either, add them.

- **README.md**: what it does (1-2 sentences), how to set it up, and how to run/use it. A developer should understand the project in 60 seconds.
- **GitHub description**: set via `gh repo edit <owner>/<repo> --description "one-line summary"`.

Both are required on `gh repo create`: use the `--description` flag and add the README in the initial commit.

## Always Commit and Push Written Files
When creating or modifying files in any repo, **commit and push in the same step**. Don't move on with untracked or uncommitted files sitting in a repo. Writing a file does not commit it.

Never leave commits unpushed. Unpushed commits are invisible to other sessions, collaborators, and deploy pipelines. Treat file creation + `git commit` + `git push` as one atomic operation; if any step fails, diagnose and fix it before moving on.

**Common gap:** when working across several repos in one session, it's easy to push some and forget others. After a multi-repo task, run `git status` in each one.

**Verify the operation that publishes, not the local step before it.** A commit that succeeded locally can still be rejected at push time (see the email-privacy section below).

## Staging Hygiene (ANY repo)

Any checkout can hold uncommitted work from a previous or concurrent session, and a blanket add silently ships it under your commit message. This is not a "shared repo" rule; it applies everywhere. A blanket add in a repo nobody considered "shared" can sweep a half-finished feature, a scratch script, and a settings change into an unrelated commit.

The check is cheap and unconditional: **run `git status` BEFORE staging.** If the tree holds anything you didn't touch, name your paths explicitly.

- **Stage explicit paths, never `git add -A` / `git add .`.** Name the files you touched: `git add guidance/foo.md scripts/bar.sh`.
- **Never `--no-verify` on a public repo.** A pre-commit sensitive-identifier scanner is the last line of defense before a username, internal path, or token reaches a public repo. If the scanner blocks you, sanitize the content; don't override.
- **Before committing, confirm ONLY your files are staged.** Unstage anything you didn't touch (`git restore --staged <path>`); it belongs to someone else.
- Review `git show --stat HEAD` before pushing. If the commit swept in foreign files, reset it and re-make it with explicit paths.

## Creating PRs (with retry)

After `git push`, GitHub may take a few seconds to register the branch. Verify the branch exists remotely before creating the PR, and retry on failure:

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

**Never fall back to a "create manually" URL.** If `gh pr create` fails after 3 retries, diagnose the error (auth, branch not found, network) and fix it.

- Do **not** enable auto-merge unless explicitly asked.

## GitHub API PR Creation: Qualify the Head Parameter

When creating PRs via the REST API (Octokit) rather than `gh pr create`, the `head` parameter must be fully qualified as `owner:branch`.

```js
// WRONG: causes "invalid head" errors, especially on newly-pushed branches
await octokit.rest.pulls.create({ head: branch, ... });

// CORRECT: qualify with the repo owner
await octokit.rest.pulls.create({ head: `${owner}:${branch}`, ... });
```

**Why:** GitHub needs a few seconds to index a newly-pushed branch, and unqualified names fail more often in that window.

**Also:** add a 3s delay before `pulls.create` after a push event, set `maxAttempts` to 5, and retry on "invalid head" errors. `gh pr create` handles qualification itself; this applies only to direct API use (e.g. in bots).

## Working With an Auto-Merge Bot

If your setup runs a bot that opens and squash-merges PRs for pushed branches, these rules apply.

**Assume it merges every non-draft pushed branch unless the repo is excluded.** Opt-out bots will merge one-off design or WIP branches within seconds, with no review step.
- Prefer a repo-level denylist for any repo with real human or design branches, or with parallel agents pushing WIP checkpoints. Add the repo **before its first push**, not after the first incident.
- A per-commit marker in the head commit subject (e.g. `[no-automerge]`) is a fast per-push mitigation if your bot supports one.
- `gh pr create --draft` right after `git push` is **not** reliable: the bot can open and merge a non-draft PR before your call runs. Converting to draft only works on a PR that exists before the bot sees the push.
- For a CI-only check of unfinished work, don't push the branch at all: run tests locally or trigger CI via `workflow_dispatch`.
- If it merges anyway and the squash tree matches your work, `git rebase --onto origin/main <first-pushed-sha>` and continue rather than fighting it. Or land the intended content on `main` yourself (`git checkout origin/<branch> -- <owned paths>`).

**After pushing, "No commits between main and `<branch>`" / "Head sha can't be blank" from `gh pr create` is SUCCESS, not failure.** The bot already landed it.
- Find its PR with `gh pr list --state all --head <branch>` and reuse that number. Confirm with `gh pr view <n> --json state,mergedAt`.
- **Do not retry the push.** A retry can produce a second merged PR for one logical change: misleading history even when the diff is identical.

**Verify by content, not ancestry.** A squash commit is not an ancestor of your local commit, so `git merge-base --is-ancestor` and `git branch --merged` both report "unmerged" even though the content landed. Check content instead:

```bash
git fetch origin && git log --oneline -3 origin/main
git cat-file -e origin/main:<path> && echo "landed on main"
git diff HEAD origin/main -- <paths> --stat   # empty == merged content is identical
```

When verifying individual added lines with grep, use `grep -Fqx -- "$line"`. Without the `--`, any line starting with `-` (a markdown bullet) is parsed as an option and silently reports false negatives.

**Follow-up fixes after an auto-merge go on a FRESH branch off main.** The bot deletes the branch after squash-merging. Pushing a second commit to that same branch conflicts every time (main has one squashed commit; your branch has the originals), and `gh pr create` fails because the branch no longer exists server-side. Instead:

```bash
git checkout -b <new> origin/main
git checkout <old-branch> -- <only the changed files>
# commit, push the new branch, close the stale PR
git ls-remote --heads origin <new>   # verify the push landed; local origin/<branch> refs go stale
```

**Shared checkouts can switch branches mid-operation** when concurrent jobs use the same working tree. For a clean single-file commit, don't trust the ambient staging area: build the commit via a temp index (`GIT_INDEX_FILE=<tmp> git read-tree` + `git commit-tree`) and push via an explicit refspec (`git push origin <sha>:refs/heads/<branch>`).

**Branch-prefix lanes that have their own verification gate must not be blind-merged on push.** If a downstream checker verifies `fix/*`-style branches before merging, make sure the bot skips those prefixes, or the verification never gets to run.

## Branch Hygiene

Open PRs that sit unmerged cause cascading merge conflicts across all other branches. **This is the #1 cause of stuck work.**

- **Merge PRs promptly.** When a PR is ready and has no review requirement, merge it in the same session: `gh pr merge <number> --merge --delete-branch`. If the merge fails, retry once after 5s; if it still fails, report the specific error.
- **Rebase before opening a PR.** `git fetch origin && git rebase origin/main` and resolve conflicts before pushing. A PR should be mergeable when created.
- **One branch per task.** Don't create multiple branches for one feature or leave abandoned branches behind.
- **Clean up stale branches.** At session start, check `gh pr list --state open` and `git branch -a`. A branch open for more than a few days without activity: rebase and merge it, or close it.
- **Prune remote-tracking refs before scanning.** Run `git remote prune origin` before enumerating with `git branch -a`/`-r`. Unpruned refs for deleted branches inflate "open branch" counts; in practice half the "open branches" a scanner reports can be phantoms.
- **Automation cap/dedup gates MUST use `git ls-remote`, not `git branch -r`.** Remote-tracking refs are only refreshed on fetch, and pruning in the same script is still racy. For cap checks, backlog gates, and anything that needs the branches that *currently* exist: `git ls-remote --heads origin 'claude/auto-*'`. Stale tracking refs can otherwise trigger "backlog cleanup" mode on zero real open branches.
- **In a forked checkout, always pass `--repo <owner>/<name>` to `gh`.** With both `origin` (your fork) and `upstream`, bare `gh pr view <n>` can resolve against `upstream`. A PR number that happens to exist there will look valid, and you may act on a repo you don't control. If a vulnerable `gh` call runs inside a generator or loop (e.g. building a PR inventory), fix the generator to pass `--repo` (derived from `git remote get-url origin`) so bad entries never enter the inventory, rather than relying on every consumer to catch them.
- **Don't leave PRs for someone else to merge** unless the task explicitly requires review.
- **Never modify `context.md` or `progress.md` on a branch that other branches also modify.** If you must, do it as the very last commit, after rebasing on main.
- **If a merge fails with code conflicts:** close the PR, delete the branch, and redo the work on a fresh branch from main rather than fighting complex conflicts on a stale branch.
- **MERGEABLE does not mean non-redundant.** A feature PR can show MERGEABLE while its entire patch is already on `main` (e.g. another PR branched off it and carried the code in). Before merging, rebase it in a throwaway checkout: if the commit is dropped ("patch contents already upstream") or `git diff origin/main <tip>` is empty, close it as superseded: `gh pr close <N> --delete-branch --comment "Superseded by ..."`.
- **Automation that creates PRs must verify they merged.** As the last step of a session, re-check `gh pr view <n> --json state,mergeable` for PRs you created and merge them then if MERGEABLE with green CI. Don't rely on a later sweeper as a merge backstop; verified fixes otherwise sit for days.
- **A merged PR's "out of scope / follow-up" note is sanctioned work, not a dedup blocker.** Before rejecting candidate work as a duplicate of a merged PR, read that PR's body. Reuse any helpers it shipped, and cite the scope note in the new PR body.

## Staging Changes in Hook-Executing Repos: Use Worktrees, Not Branch Checkouts

**Never run `git checkout <branch>` in the main checkout of a repo whose working copy is read by live hooks, SessionStart scripts, or a process manager config.** The harness executes from those working-copy paths. Switching branches silently reverts guidance, hooks, and config to whatever the target branch holds, for every concurrent session, with no error or warning.

Use a worktree instead:

```bash
git -C <repo> worktree add /tmp/wt-<repo> -b claude/<task>
# ... edit, commit, push, open PR from inside /tmp/wt-<repo> ...
git -C <repo> worktree remove /tmp/wt-<repo>
# The main checkout stays on main throughout; hooks keep running from live state
```

**A worktree pushing directly to the default branch (e.g. an append-only log) must stay detached.** Never `checkout -B <default-branch>` inside it; that collides with the primary checkout's own branch.

### Merge a worktree branch from the primary checkout
- `git checkout main` inside a worktree fails with "already used by worktree" because the primary checkout holds it. Commit in the worktree, capture the SHA, `cd` to the primary checkout, then `git merge --ff-only <sha>`.
- Don't run `git worktree remove` while your cwd is inside that worktree; the shell is left with no working directory.
- **Never pass an explicit email** (`-c user.email=...`). Use the repo's configured identity, or the push may be rejected (see below).

Sequence: commit in worktree, `COMMIT=$(git rev-parse HEAD)`, `cd` primary, `git merge --ff-only $COMMIT`, push, then `git worktree remove` from the primary checkout.

### Gate teardown on the result actually existing
A hook can block `git commit` and leave the work staged but uncommitted. If merge/push/`git worktree remove --force` runs on a later line or after `;`, it still runs: `git merge --ff-only` of a branch with no new commit exits 0, and `--force` deletes the worktree holding the only copy.

- Make teardown conditional on the new commit:
  ```bash
  [ "$(git rev-parse <branch>)" != "$(git rev-parse <base>)" ] && git merge --ff-only <branch> && git push && git worktree remove ...
  ```
- **Never pipe `git push` through `grep` (or anything) in a chain that ends in teardown.** The pipe's exit status is grep's, so a rejected push "succeeds". Gate on the remote actually holding the commit:
  ```bash
  git push origin HEAD:main \
    && [ "$(git ls-remote origin main | cut -f1)" = "$(git rev-parse HEAD)" ] \
    && git worktree remove --force <wt> && git branch -D <branch>
  ```
- Join every step with `&&` (or `set -e`). A conflict resolver whose internal assertion fails does not stop a `;`-chained `git add; git rebase --continue; git push`, which will publish raw conflict markers. Gate `git add` on a positive check: `git diff --check` or `! grep -nE '^(<<<<<<<|=======|>>>>>>>)' <file>`.
- Recovery if teardown already ran: staged files survive as dangling blobs (`git fsck --unreachable | grep blob`, then `git cat-file -p <sha>`). A committed-but-unpushed commit survives in the shared object store: `git cherry-pick <sha>` onto a fresh worktree from `origin/main` and push again.

## Remote Checkouts May Hold Commits That Exist Nowhere Else

Before `git pull`/`git reset` in a checkout you don't own (a server, a container, another machine), check whether it is **ahead** of origin:

```bash
git fetch origin <branch>
git rev-list --count origin/<branch>..HEAD   # non-zero => LOCAL-ONLY commits live here
```

Non-zero means `git reset --hard origin/<branch>` may destroy work permanently. A conflicting `git pull` is a signal to investigate, not a nuisance to force past.

1. **Back it up before touching anything.** `git branch -f <name>-backup HEAD`, then `git bundle create /tmp/x.bundle <name>-backup` and copy the bundle off the machine. A branch on a single host is not a backup.
2. **Establish whether the commits contain unique content. Do NOT trust commit subjects.**
   ```bash
   git diff --stat origin/main..<backup-branch>     # net direction of the delta
   comm -13 <(git ls-tree -r --name-only origin/main | sort) \
            <(git ls-tree -r --name-only <backup-branch> | sort)   # files ONLY on that side
   git diff origin/main..<backup-branch> -- src/ | grep -E "^\+[^+]"  # its unique source lines
   ```
   Then verify each feature the subjects claim **in the upstream tree**: `git grep -n "<feature>" origin/main -- src/`. A checkout can be "N commits ahead" and still be strictly poorer: early work that upstream later reimplemented via squashed or re-authored PRs, so the SHAs never match. A large net-negative diff with zero unique files is the tell.
3. **Choose on evidence:**
   - *Superseded fork* (no unique content): `git reset --hard origin/<branch>`. Safe when runtime state is gitignored; check what the code writes (`output/`, `*.log`, caches) and confirm any tracked data file is read-only config, not state.
   - *Genuinely unique content*: port it onto a branch off `origin/main`, commit under a valid identity, push, and only then reset the remote checkout.
   - *Need one fix now, reconcile later*: `git fetch origin main && git cherry-pick <sha>` onto that checkout's HEAD. Conflicts are usually files absent from the older HEAD: `git add` the incoming version and `--continue`. This is interim, not an outcome.

   Afterwards run that repo's tests **on that host**. A big jump in test count is a good sign you recovered real work.
4. **Record the outcome in that checkout's own `context.md`** and commit it there. Docs committed upstream are invisible to a checkout that is far behind.
5. **Surface the divergence as an open item.** Reconciling it is the owner's call.

Restore from a bundle:
```bash
git fetch /path/to/x.bundle <name>-backup:<name>-backup
```

### Untracked file shadowing a tracked path: use a worktree, never rm
An untracked file at a path that is tracked on `origin/main` makes `git checkout -b <new> origin/main` abort ("untracked working tree files would be overwritten"). **Do not rm or mv the blocker**; it may be someone else's uncommitted notes. Commit through a worktree, which never touches the dirty tree:

```bash
git worktree add /tmp/wt -b <branch> origin/main
cp <file> /tmp/wt/<path> && cd /tmp/wt && git add <path>
git diff --staged | grep -inE '(api[_-]?key|secret|token|password|bearer|-----BEGIN)'
git commit && git push -u origin <branch> && gh pr create
cd <repo> && git worktree remove /tmp/wt --force && git worktree prune
```

If you moved the blocker aside anyway, the mv is only half the procedure: the file is tracked on the branch you moved to and untracked on the branch you came from, so checking back out **deletes** it. Required closing steps:
1. Record `git status --short` BEFORE you start.
2. After returning to the original branch, re-check the file exists.
3. If gone: restore the backup if it differed, else `git show origin/main:<file> > <file>`.
4. Re-run `git status --short` and confirm it matches step 1 exactly.

## The Shared Checkout May Host Another Live Agent Session

A single working tree can be edited by several sessions at once. Two failures to prevent:

1. **`git checkout -- <file>` can delete another session's uncommitted work.** An `M` in `git status` is one flag for the whole file, not a claim of single authorship. **Before `git checkout --` on any file in a shared tree, run `git diff <file>` and confirm every hunk is yours.** If not, leave the file alone and work in a worktree.
2. **Another session can commit your uncommitted files under its own message.** Anything untracked or modified in a shared tree is fair game for another process's `git add`. Your later push is then rejected as non-fast-forward against a byte-identical commit.

**When another session may share the checkout, do the whole edit in `git worktree add /tmp/wt-<repo> <trunk>` from the start.** Never leave new files untracked in the shared tree.

Detect a concurrent session BEFORE the first edit:
```bash
git branch --show-current     # an unexpected branch
git reflog -5                 # checkouts or commits you did not make
git worktree list             # worktrees you did not create
git status --short            # record this; your final state must differ only by your files
```

If the remote already has your content (`git diff HEAD origin/<branch> -- <paths>` is empty), don't force your duplicate commit: reset to origin and commit only what is genuinely missing.

### Stop-gates that flag dirt or commits that aren't yours
If you run a Stop hook that blocks on unpushed work, it should key on files **this session wrote** and on commits containing those files, not on every dirty path or every unpushed commit in the repo. If such a gate fires:
- **On your own file or commit:** push it. That is the failure the gate exists to catch.
- **On a file you've proven isn't yours** (`git diff <file>` shows zero hunks of yours, and your content is already on the remote): acknowledge exactly that one path with a reason, if your gate supports it. Never wildcard, never acknowledge work you simply forgot to push.
- **On a peer's commit while the peer is live:** wait. They may still amend.
- **On a genuinely stranded peer commit** (the authoring session is gone and the work exists nowhere else):
  1. Identify author and branch: `git log --format='%h %an %ad %s' @{u}..HEAD` and `git branch --show-current`.
  2. Secret-scan the diff. You are publishing content you didn't write; a private repo doesn't exempt it.
  3. Push to the branch it was committed on: `git push origin HEAD:<that-branch>`. Never redirect a peer's commit to a mainline.
  4. Say so in your final message.

  Never `git reset` a peer's commit to clear the gate; that destroys work that exists nowhere else.

## A PR Stuck CONFLICTING Is Invisible to Automation

**`gh pr view N --json mergeable` returns `UNKNOWN` on the first poll.** GitHub computes mergeability lazily; only a follow-up read (~6s later) returns `MERGEABLE`/`CONFLICTING`. A checker that reads once sees `UNKNOWN`, finds nothing actionable, and moves on, which is how PRs sit blocked for days with zero alerts. **Anything gating on mergeability must re-poll.**

Diagnosis order when a repo "seems behind on commits":
1. `git status`: a clean tree means this is almost never uncommitted work.
2. `gh pr list --state open`, then check each PR's mergeability **twice**.
3. Trial merge, non-destructively: `git merge-tree --write-tree --name-only <default> <branch>`.

**Do not use the legacy 3-arg `git merge-tree <base> <a> <b>`.** It can exit 0 with no conflict markers when a real merge conflicts. If in doubt, do an actual trial merge in an isolated worktree: `git worktree add /tmp/x <branch> --detach && cd /tmp/x && git merge origin/main --no-commit --no-ff`.

**Merge the default branch INTO the stale branch, never the reverse.** A branch N commits behind, pushed onto the default branch, deletes everything added since it forked. Verify losslessness per file before committing a resolution; for append-only files this must print 0 against both parents:

```bash
comm -23 <(git show MERGE_HEAD:<file> | sort -u) <(sort -u <file>) | grep -c .
```

Duplicate commit subjects with different SHAs on the two sides mean sessions have been cherry-picking around the block; those duplicates usually created the conflict.

**Merging same-file PRs one at a time does not drain a backlog.** Each merge moves the default branch under the siblings, turning mergeable PRs into conflicting ones. When N PRs edit the same hotspot file, merge them into a single integration branch, resolve once, and land that.

**Auto-resolve only what is provably safe.** A union resolver should refuse any hunk where both sides share a line rather than deduplicating by guess, and must never union a YAML frontmatter hunk (duplicate keys).

**Rebasing an append-only log conflict needs chronological reinsertion.** The two blocks are usually independent dated entries, not competing edits. Appending the incoming block at the conflict site puts it out of order when the branch is older than main's newer entries. Read each block's date/run header, move it to where it belongs chronologically (possibly well outside the conflict markers, e.g. right before an entry that references it), then verify the file's date headers are monotonic.

**A failing CI check is not automatically a merge blocker.** When `mergeStateStatus` is `UNSTABLE`, check which files the failing job touches against the PR's file list. If the failure reproduces identically on the base branch with no PR changes (`gh run view --log-failed`, then run the same command on a fresh checkout of main), it predates the PR and should not veto an otherwise-eligible merge.

**For a PR on an automation branch with real code, resolve and recover the work** rather than closing it: resolve the conflict, re-run typecheck/tests/build, push, let CI go green, merge. Closing and letting the bot recreate is right only for generated changes like dependency lockfile bumps.

### A PR whose head branch was deleted while OPEN stays `UNKNOWN` forever
Symptoms: PR open with green checks, `mergeStateStatus: UNKNOWN`; `gh pr merge` fails "Head branch is out of date"; `update-branch` fails "head ref does not exist"; `git ls-remote origin refs/heads/<branch>` is empty. Waiting won't fix it. The head commit survives at `refs/pull/<n>/head`; recreate the branch and merge:

```bash
git ls-remote origin refs/pull/<n>/head            # get <head-sha>
git push origin <head-sha>:refs/heads/<branch-name>
gh api repos/<owner>/<repo>/pulls/<n>/update-branch -X PUT
gh pr merge <n> --squash --delete-branch
```

## Hook Diff Ranges After Merges and Rebases

Pre-commit and pre-push scanners can compute the wrong range, producing floods of false positives on content already on main. Don't respond with `--no-verify`.

- **Pre-commit on a merge commit:** `git diff --cached` diffs against the pre-merge HEAD, so all of main's historical content gets re-flagged. The hook fix: when `MERGE_HEAD` exists, diff against `$(git merge-base HEAD MERGE_HEAD)`. Until it's fixed everywhere, avoid merging main into a very stale branch locally; commit new content onto a current branch instead.
- **Pre-push after a rebase:** the hook scans `$REMOTE_SHA..$LOCAL_SHA`, where `$REMOTE_SHA` is the stale pre-rebase tip, no longer an ancestor. Re-scan the correct range yourself first (`git diff origin/main..HEAD | grep '^+' | grep -v '^+++'` piped to your scanner) to isolate genuinely new hits before concluding the push is blocked. If hits remain only in pre-existing content, leave it unpushed and fix the hook rather than bypassing it.
- **Hooks installed per-repo are copies.** Editing the source changes nothing in existing clones (or in clones made from a `init.templateDir`). After any hook edit, reinstall across all local repos (private ones included) and verify by grepping the INSTALLED copies for a marker from the new code.

## Discrimination Checks: `git stash push` a Dir, Never `git checkout` It

To prove a regression test discriminates, you revert the fix and expect failures. Reverting with `git checkout -- <dir>` destroys an uncommitted fix with no reflog to recover from. Use the stash, which is safe whether or not the fix is committed:

```bash
git stash push -- src/            # save uncommitted part
git checkout <base-sha> -- src/   # revert the committed part
<run suite, record failures>
git checkout HEAD -- src/         # restore committed part
git stash pop                     # restore uncommitted part
```

## GitHub's Email-Privacy Push Block

With email privacy on, a commit authored (or committed) with a real address is rejected at **push** time: `GH007: Your push would publish a private email address` or `push declined due to email privacy restrictions`. A session that only checks the commit succeeded will report work that never landed.

- Commit as `<username>@users.noreply.github.com`. Check `git log -3 --format=%ae` in an unfamiliar repo to see which identity its history uses.
- Fix an existing commit: `git -c user.email=<username>@users.noreply.github.com commit --amend --no-edit --reset-author`.
- GitHub checks the **committer** email of every pushed commit, not just the author. Replayed or cherry-picked commits carry the bad committer with them, so pushing from elsewhere doesn't help; rewrite them.
- If the global `~/.gitconfig` itself has drifted off the noreply address, "use the configured identity" is the bug. Set `GIT_AUTHOR_EMAIL`/`GIT_COMMITTER_EMAIL` for the commit, or amend with `--author='<name> <noreply-email>'`. Fixing the global config is the owner's call.

## Long-Lived and Run-Numbered Branches

**Check for name collisions before creating a run-numbered branch.** A long-lived consolidation branch is named after the run that created it; a squash-merged branch's name can be silently reused. Check both:
1. `git branch -a | grep <stem>-<N>` for a local ref.
2. `gh pr list --repo <owner>/<repo> --head <stem>-<N> --state all` for a squash-merged branch whose ref was deleted.

`git merge-base --is-ancestor` returns false for squash-merged branches, so it can't distinguish "merged" from "diverged". On a collision, append a suffix (`<stem>-<N>-2`) rather than deleting refs or investigating history under time pressure.

**Before `git worktree add <path> <existing-branch>` by bare name, sync the local ref with origin.** The bare name resolves to the local ref, which may be weeks behind if all work since happened in worktrees pushing straight to origin. Working from it shows phantom conflicts already resolved upstream and ends in a rejected push.

```bash
git rev-parse <branch> origin/<branch>        # differ?
git branch -f <branch> origin/<branch>        # safe: this ref is never checked out in the main checkout
git worktree add /tmp/wt <branch>
```

## Takeaways

- Stage explicit paths, check `git status` before staging, never `--no-verify` on a public repo.
- Every file you write gets committed and pushed; verify the push, not the commit.
- Use worktrees, not branch switches, in any checkout that hooks or other sessions depend on.
- Gate teardown on the remote actually holding the commit, and chain with `&&`.
- Back up and inspect diverged remote checkouts before resetting; judge by content, not subjects.
- Re-poll mergeability, use `merge-tree --write-tree`, and pass `--repo` to `gh` in forks.
