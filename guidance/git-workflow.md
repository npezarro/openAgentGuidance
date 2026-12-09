<!-- Load when: branching, PRs, merge procedures, commit messages -->
# Git Workflow

## Branch Rules
- Never commit directly to `main` (or the repo's default branch).
- Use the branch assigned to you. If none exists, create one: `agent/<task-name>` or `claude/<task-name>`.
- **Avoid `test-` as a branch prefix.** Some repos have GitHub rulesets or branch protection that silently reject pushes to `test-*` branches. You get no error; the branch just never appears on the remote. Use descriptive names like `add-tests-<module>` or `<module>-tests-<run>` instead.
- Commit messages explain **why**, not just what. Large commits are fine; don't split work artificially.
- Before committing:
  1. `git status` to verify no unintended files are staged.
  2. `git diff` to review the actual changes.
  3. Confirm no `.env`, secrets, or key files are included.
  4. **Update `context.md`** (current state of the project for the next agent). This is mandatory on the final commit of a branch, before creating a PR, or at session wrap-up. You don't need it on every intermediate commit.
  5. **Update `progress.md`**: add a short entry for the work being committed.
- Push: `git push -u origin HEAD`. Retry network failures up to 4 times with backoff (2s, 4s, 8s, 16s). Do not retry auth failures.
- Resolve the default branch before assuming it: `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`. Some repos use `master`, and some deploy from a `production` branch.

## All Deliverables Go in Repos
Put every script, tool, project asset, analysis doc, reference file or other output **in a git repo** and push it to GitHub. Don't leave files loose on the filesystem. GitHub is the source of truth. If a new project or tool set has no repo yet, create one with `gh repo create`.

**This is the most common mistake.** Sessions often create useful files (summaries, configs, scripts, reference docs) and then forget to commit them, forget to push them, or save them outside a repo. Local-only files can't be reached between sessions. Every `Write` or `Edit` call is incomplete until the file is committed and pushed.

## Every Repo Gets a README and Description
Every repo must have a `README.md` and a GitHub repo description. When you create a repo, or work in one that's missing either, add them.

- **README.md**: what it does (1-2 sentences), how to set it up, and how to run or use it. Keep it short: a developer should understand the project in 60 seconds.
- **GitHub description**: set it with `gh repo edit <owner>/<repo> --description "one-line summary"`. Use a single sentence.

On `gh repo create`, pass `--description` and include the README in the initial commit.

## Always Commit and Push Written Files
When you create or change files in any repo, **commit and push in the same step**. Don't move on to other work while untracked or uncommitted files sit in a repo. The Write tool does not commit for you.

**Always push after committing.** Unpushed commits are invisible to other sessions, collaborators and the deploy pipeline. Treat file creation, `git commit` and `git push` as one atomic operation. If any step fails, diagnose and fix it before moving on.

**Common gap:** in a multi-repo session it's easy to push some repos and forget others. When the task is done, run `git status` in each repo you touched and confirm it's clean.

**Verify the step that actually publishes.** A successful local commit is not a successful push. Several failures (identity rejections, hook blocks) only appear at push time.

## Staging Hygiene (Any Repo)

Any checkout can hold uncommitted work from an earlier or concurrent session. A blanket add ships that work silently under your commit message. This applies to **every** repo, not just ones you think of as "shared". Unrelated half-finished adapters, scripts and settings changes have been swept into commits this way, and secrets have been staged by accident.

- **Run `git status` BEFORE staging.** If the tree holds anything you didn't touch, name your paths explicitly.
- **Stage explicit paths. Never use `git add -A` or `git add .`** Name the files you touched: `git add docs/foo.md scripts/bar.sh`.
- **Never use `--no-verify` on a public repo.** A pre-commit sensitive-identifier scanner is the last defense before internal usernames, paths or tokens reach a public repo. If it blocks you, sanitize the content; don't bypass the scanner.
- **Before committing, confirm ONLY your files are staged.** Unstage anything you didn't touch with `git restore --staged <path>`; it belongs to someone else.
- Review with `git show --stat` before pushing. If something foreign got in, reset and commit again with explicit paths.

## Commit Identity

- **Never hardcode an email with `-c user.email=...`.** If the address is a real one and GitHub email privacy is on, the push is rejected with `GH007: Your push would publish a private email address`. The rejection happens at push time, so a session that only checked the commit will report work that never landed.
- GitHub checks the **committer** email of every pushed commit, not only the author. The rejection follows the commits, so pushing from a different machine won't help.
- In an unfamiliar repo, run `git log -3 --format=%ae` to see which identity its history uses. Don't guess.
- If the ambient (global) identity itself is wrong, override it for the commit with `GIT_AUTHOR_EMAIL` / `GIT_COMMITTER_EMAIL`, or fix an existing commit with:
  ```bash
  git -c user.email=<username>@users.noreply.github.com commit --amend --no-edit --reset-author
  ```

## Creating PRs (with retry)

GitHub can take a few seconds to register a pushed branch. Confirm the branch exists on the remote before creating the PR, and retry on failure:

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

- **Never fall back to a "create it manually" URL.** If `gh pr create` still fails after 3 retries, diagnose the error (auth, branch not found, network) and fix it.
- Do **not** enable auto-merge unless you're explicitly asked to.

### REST API PR creation: qualify the head parameter
If you create PRs through the GitHub REST API (for example Octokit in a bot) instead of `gh pr create`, `head` must be fully qualified as `owner:branch`:

```js
// WRONG: causes "invalid head" errors, especially on newly pushed branches
await octokit.rest.pulls.create({ head: branch, ... });

// CORRECT
await octokit.rest.pulls.create({ head: `${owner}:${branch}`, ... });
```

Wait about 3s after a push before calling `pulls.create`, use up to 5 attempts, and retry on "invalid head". `gh pr create` qualifies the head for you.

## If You Run an Auto-Merge Bot

Some setups run a bot that opens and squash-merges a PR for every pushed branch within seconds. If yours does:

- **"No commits between main and `<branch>`" or "Head sha can't be blank" after a push is SUCCESS.** The bot already merged the branch and deleted it. Find its PR with `gh pr list --state all --head <branch>` and reuse that number. Don't push again or open a duplicate; a retry can produce a second merged PR for one logical change.
- **Verify by content, not ancestry.** A squash commit is never an ancestor of your local commit, so `git merge-base --is-ancestor` and `git branch --merged` both report "unmerged". Compare content instead: `git diff origin/main <mine> -- <file>` should be empty. To check that added lines landed, use `grep -Fqx -- "$line"`. Without the `--`, a line that starts with `-` (a markdown bullet) is read as a grep option and the check silently gives false negatives.
- **Protected paths may be held for human review.** If the bot exempts sensitive paths (core rules, hooks, CI workflows, settings), a push touching them won't vanish. A PR that stays `OPEN` there is expected.
- **Opt-out must exist before the first push.** If the bot merges every non-draft PR by default, pushing a design or work-in-progress branch is not safe. Converting to draft right after pushing does **not** work reliably, because the bot can open and merge a non-draft PR before your `--draft` call runs. Use a repo-level denylist, or a per-commit opt-out marker, before the first push. Add any repo where parallel agents or humans push unfinished branches to the denylist before its first push, not after the first incident.
- **For a CI-only check of unfinished work, don't push the branch.** Run the tests locally or trigger CI with `workflow_dispatch`.
- **Opt-out markers matched by naive regex fire anywhere in the message.** If the marker is something like a bracketed `no-automerge` tag, a commit body that merely *mentions* it opts the commit out. Don't write the literal bracketed form in prose. If a push silently produced no PR for this reason, `gh pr create` plus `gh pr merge` still works.
- **If it merged anyway and the squash tree matches your work,** run `git rebase --onto origin/main <first-pushed-sha>` and continue rather than fighting it.
- **Follow-up fixes after an auto-merge go on a FRESH branch off main.** A second commit pushed to the already-merged (and deleted) branch conflicts every time. Instead:
  ```bash
  git checkout -b <new> origin/main
  git checkout <old-branch> -- <only the changed files>
  # commit, push the new branch, close any stale PR
  git ls-remote --heads origin <new>   # confirm the push landed; local origin/<branch> refs go stale
  ```
- **Automated agents must confirm their own PR merged.** Before ending, run `gh pr view <n> --json state,mergeable`. If it's MERGEABLE with CI green and still open, merge it then. Don't rely on a later sweeper as a merge backstop; ready PRs have sat for days that way.

## Branch Hygiene

Open PRs that sit unmerged cause cascading merge conflicts across every other branch. **This is the #1 cause of stuck work.**

- **Merge PRs promptly.** When a PR is ready and needs no review, merge it in the session that created it: `gh pr merge <number> --merge --delete-branch`. If the merge fails (conflict, pending checks), retry once after 5s, then report the specific error.
- **Rebase before opening a PR.** Run `git fetch origin && git rebase origin/main` and resolve conflicts before pushing. A PR should be mergeable when it's created.
- **One branch per task.** Don't create several branches for one feature or leave abandoned branches behind.
- **Clean up stale branches.** At session start, check `gh pr list --state open` and `git branch -a`. If a branch has been idle for more than a few days, rebase and merge it or close it.
- **Prune before scanning.** Run `git remote prune origin` before you enumerate with `git branch -a` / `-r`. Refs for branches already deleted on GitHub otherwise linger and inflate "open branch" counts.
- **Automation cap or dedup gates MUST use `git ls-remote`, not `git branch -r`.** Remote-tracking refs are only as fresh as your last fetch, and pruning in the same script is still racy. Ask the remote directly: `git ls-remote --heads origin 'claude/auto-*'`.
- **In a forked checkout, always pass `--repo <owner>/<name>` to `gh`.** If the checkout has both `origin` (your fork) and `upstream`, bare `gh pr view <n>` can resolve against `upstream`, so you'd act on a PR in a repo you don't control. If a `gh` call like this runs inside a loop or inventory generator, fix the generator to pass `--repo` (derived from `git remote get-url origin`). Otherwise every run re-feeds phantom upstream PRs downstream.
- **Don't leave PRs for someone else to merge** unless the task explicitly needs review.
- **Edit `context.md` / `progress.md` last.** These files conflict constantly. Update them in the final commit before merging, after rebasing on main.
- **If a merge fails with complex code conflicts on a stale branch,** close the PR, delete the branch, and redo the work on a fresh branch from main.
- **MERGEABLE does not mean non-redundant.** A PR can show MERGEABLE when its whole patch already reached main through another PR that branched off it. Before merging, rebase in a throwaway checkout. If the commit is dropped ("patch contents already upstream") or `git diff origin/main <tip>` is empty, close the PR as superseded: `gh pr close <N> --delete-branch --comment "Superseded by ..."`.
- **A merged PR's "out of scope / follow-up" note is sanctioned work, not a duplicate.** Read the merged PR body before rejecting a candidate as a duplicate. Reuse whatever helpers it shipped, and cite the scope note in the new PR.

### Avoid branch-name collisions
Before creating a run-numbered branch, check both the local ref and the PR history:
```bash
git branch -a | grep <branch>
gh pr list --repo <owner>/<repo> --head <branch> --state all
```
`git merge-base --is-ancestor` can't tell "squash-merged" from "diverged", so rely on `gh pr list --state all`. If you find a collision, add a suffix (`<branch>-2`) instead of deleting or investigating old refs.

### Reusing an existing branch in a worktree: sync the local ref first
`git worktree add <path> <existing-branch>` checks out the **local** ref, which may be well behind `origin/<branch>` if earlier work was pushed from other worktrees. That surfaces phantom conflicts that were already resolved upstream, and it leads to rejected pushes. Check first:
```bash
git rev-parse <branch> origin/<branch>
git branch -f <branch> origin/<branch>   # only if they differ and the ref isn't checked out anywhere
```

## Stuck and Conflicting PRs

**`gh pr view N --json mergeable` returns `UNKNOWN` on the first poll.** GitHub computes mergeability lazily, and a second read about 6s later gives the real `MERGEABLE` / `CONFLICTING`. A checker that reads only once will miss conflicting PRs for days. **Anything that gates on mergeability must poll again.**

Diagnosis order when a repo seems behind:
1. `git status`. A clean tree means it's almost never uncommitted work.
2. `gh pr list --state open`, then check each PR's mergeability **twice**.
3. Do a trial merge: `git merge-tree --write-tree --name-only <default> <branch>`. Don't use the legacy 3-argument `git merge-tree <base> <a> <b>`, which can report a false all-clear. When in doubt, do a real trial merge in a throwaway worktree: `git worktree add /tmp/x <branch> --detach && cd /tmp/x && git merge origin/main --no-commit --no-ff`.

**Merge the default branch INTO the stale branch, never the reverse.** Pushing a branch that's N commits behind onto the default branch deletes everything added since it forked. For append-only files, check that nothing was lost against each parent; this should print 0:
```bash
comm -23 <(git show MERGE_HEAD:<file> | sort -u) <(sort -u <file>) | grep -c .
```

**Merging same-file PRs one at a time doesn't drain a backlog.** Each merge moves the default branch under its siblings and makes them conflict. When N PRs edit the same hotspot file, merge them into one integration branch, resolve the combined set once, and land that.

**Auto-resolve only what is provably safe.** A union resolver should refuse any hunk where the two sides share a line, and it must never union YAML frontmatter (that produces duplicate keys).

**Append-only logs need chronological reinsertion.** When a rebase conflicts inside a dated log, the two blocks are usually independent entries. Don't just stack the incoming block at the conflict site. Read each block's date header, move it to where it belongs chronologically (possibly outside the conflict region), then confirm the headers are in monotonic order.

**A failing CI check isn't automatically the PR's fault.** When state is `UNSTABLE`, check which files the failing job covers (`gh run view --log-failed`) against the PR's diff. If the failure reproduces on a fresh checkout of the base branch, it existed before the PR and shouldn't block an otherwise eligible merge.

**A PR whose head branch was deleted while OPEN sticks at `UNKNOWN` forever.** If `update-branch` fails with "head ref does not exist" and `git ls-remote origin refs/heads/<branch>` is empty, recreate the branch from the PR ref:
```bash
git ls-remote origin refs/pull/<n>/head                # get <head-sha>
git push origin <head-sha>:refs/heads/<branch-name>
gh api repos/<owner>/<repo>/pulls/<n>/update-branch -X PUT
gh pr merge <n> --squash --delete-branch
```

## Repos Whose Working Copy Runs Live Hooks: Use Worktrees

**Never run `git checkout <branch>` in the main checkout of a repo whose working copy is read by live hooks, session-start scripts or process-manager configs.** Switching branches silently reverts every rule, hook and config to the target branch's version, for every concurrent session. Nothing errors. Stage changes in a worktree instead:

```bash
git -C $HOME/<repo> worktree add /tmp/wt-<repo> -b claude/<task>
# ... edit, commit, push, open PR from /tmp/wt-<repo> ...
git -C $HOME/<repo> worktree remove /tmp/wt-<repo>
```

A worktree that pushes straight to the default branch must stay detached. Never run `checkout -B <default-branch>` inside it, because that collides with the primary checkout's branch.

### Landing a worktree branch
- `git checkout main` inside a worktree fails ("already used by worktree"). Merge from the **primary** checkout: commit in the worktree, capture `COMMIT=$(git rev-parse HEAD)`, `cd` to the primary checkout, `git merge --ff-only $COMMIT`, push, then `git worktree remove` from the primary checkout. Don't remove a worktree while your shell's cwd is inside it.
- **Make teardown depend on the commit existing and the remote holding it.** A hook can block `git commit` and leave the work only staged. A later `git merge --ff-only` is then a no-op that exits 0, and `git worktree remove --force` deletes the only copy. Never pipe `git push` through `grep` in such a chain; the pipe's exit status is grep's, so a rejected push "succeeds". Use:
  ```bash
  git push origin HEAD:main \
    && [ "$(git ls-remote origin main | cut -f1)" = "$(git rev-parse HEAD)" ] \
    && git worktree remove --force <wt> && git branch -D <branch>
  ```
- **Join every step with `&&` (or use `set -e`), never `;`.** A conflict resolver whose internal check fails won't stop a `;`-chained `git add; git rebase --continue; git push`, and raw conflict markers get published. Before `git add`, check positively: `git diff --check` or `! grep -nE '^(<<<<<<<|=======|>>>>>>>)' <file>`.
- Recovery: staged-but-uncommitted files survive as dangling blobs (`git fsck --unreachable | grep blob`, then `git cat-file -p <sha>`). Committed objects survive in the shared object store; `git cherry-pick <sha>` them onto a fresh worktree from `origin/main`.

## Shared Checkouts and Concurrent Sessions

A single checkout can host several live agent sessions at once.

**Detect a concurrent session BEFORE your first edit:**
```bash
git branch --show-current     # unexpected branch?
git reflog -5                 # checkouts or commits you didn't make?
git worktree list             # worktrees you didn't create?
git status --short            # record this; your final state must differ only by your files
```
If any of these show another session, branch a worktree off trunk right away and don't touch the shared tree.

- **Before `git checkout -- <file>` in a shared tree, run `git diff <file>` and confirm every hunk is yours.** An `M` in `git status` is one flag for the whole file, not proof of single authorship. Restoring a file can delete another session's uncommitted work.
- **Never leave new files untracked in a shared tree.** Another session's `git add` can commit them under its own message. Do the whole edit in a worktree from the start.
- If the remote already has your content (`git diff HEAD origin/<branch> -- <paths>` is empty), don't force a duplicate commit. Reset to origin and commit only what's genuinely missing.
- For a clean single-file commit in a checkout that may switch branches under you, build the commit through a temp index (`GIT_INDEX_FILE=<tmp> git read-tree` + `git commit-tree`) and push with an explicit refspec (`git push origin <sha>:refs/heads/<branch>`).

### A peer's commits and dirty files
- If a push gate blocks on dirty files you've **proven** aren't yours (`git diff` shows zero hunks of yours, and your content is already on the remote), acknowledge that exact path with a reason, if your gate supports it. Never use acknowledgement to silence work you simply forgot to push.
- If the peer session is still live, wait; they may still amend. Push a peer's commit only when it's genuinely stranded (the authoring session is gone and the work exists nowhere else):
  1. Identify author and branch: `git log --format='%h %an %ad %s' @{u}..HEAD` and `git branch --show-current`.
  2. Secret-scan the diff you're about to publish.
  3. Push to the branch it was committed on (`git push origin HEAD:<that-branch>`), never to main.
  4. Say so in your final report.
- Never `git reset` a peer's commit to clear a gate; that destroys work that exists nowhere else.

### Untracked file shadowing a tracked path
If `git checkout -b <new> origin/main` aborts with "untracked working tree files would be overwritten", **don't rm or mv the blocker**; it may be someone else's uncommitted notes. Commit through a worktree instead:
```bash
git worktree add /tmp/wt -b <branch> origin/main
cp <file> /tmp/wt/<path> && cd /tmp/wt && git add <path>
git diff --staged | grep -inE '(api[_-]?key|secret|token|password|bearer|-----BEGIN)'
git commit && git push -u origin <branch> && gh pr create
cd <repo> && git worktree remove /tmp/wt --force && git worktree prune
```
If you already moved the file aside, switching back to the original branch can delete it. Record `git status --short` before you start, confirm the file exists afterward (restore it with `git show origin/main:<file> > <file>` if needed), and check that the final status matches the original exactly.

## Remote Checkouts May Hold Commits That Exist Nowhere Else

Before `git pull` or `git reset` in a checkout you don't own (a server, a container, another machine), check whether it's **ahead** of origin:

```bash
git fetch origin <branch>
git rev-list --count origin/<branch>..HEAD   # non-zero => LOCAL-ONLY commits live here
```

`git reset --hard origin/<branch>` destroys those commits permanently. A conflicting pull is a signal to investigate, not something to force past.

1. **Back up first.** Run `git branch -f <name>-backup HEAD`, then `git bundle create /tmp/x.bundle <name>-backup`, and copy the bundle off the machine.
2. **Check for unique content. Don't trust commit subjects.**
   ```bash
   git diff --stat origin/main..<backup-branch>
   comm -13 <(git ls-tree -r --name-only origin/main | sort) \
            <(git ls-tree -r --name-only <backup-branch> | sort)   # files ONLY on that side
   git diff origin/main..<backup-branch> -- src/ | grep -E "^\+[^+]"
   git grep -n "<claimed feature>" origin/main -- src/
   ```
   A branch can be several commits ahead and still be strictly poorer: early work that upstream later reimplemented under different SHAs.
3. **Then choose based on what you found:**
   - *Superseded fork* (no unique content): `git reset --hard origin/<branch>`. This is safe when runtime state is gitignored; confirm any tracked data file is read-only config, not state.
   - *Genuinely unique content*: port it onto a branch off `origin/main`, commit with a valid identity, push, and only then reset the remote checkout.
   - *Need one fix now, reconcile later*: `git fetch origin main && git cherry-pick <sha>`. This is a stopgap, not an outcome.

   Afterward, run the repo's tests **on that host**. A jump in test count is a good sign you recovered real work.
4. **Record the outcome in that checkout's own `context.md`** and commit it there. Docs committed upstream are invisible to a checkout that's far behind.
5. **Report the divergence as an open item.** Reconciling it is the owner's decision.

Restore from a bundle: `git fetch /path/to/x.bundle <name>-backup:<name>-backup`.

## Proving a Fix Discriminates: Stash, Never Checkout

To show a regression test catches the bug, revert the fix and rerun the suite. Don't revert with `git checkout -- <dir>`: that destroys uncommitted work, with no reflog to recover it. Use stash:
```bash
git stash push -- src/            # save uncommitted part
git checkout <base-sha> -- src/   # revert the committed part
<run suite, record failures>
git checkout HEAD -- src/         # restore committed part
git stash pop                     # restore uncommitted part
```

## Scanner Hooks on Merges and Rebases

- A pre-commit hook that runs bare `git diff --cached` compares a **merge commit** with the pre-merge HEAD, not the merge-base. On a stale branch it re-flags all of main's already-approved content. The fix in the hook: when `MERGE_HEAD` exists, diff against `$(git merge-base HEAD MERGE_HEAD)`.
- A pre-push hook that scans `$REMOTE_SHA..$LOCAL_SHA` after a rebase compares against the old, pre-rebase tip, so it scans everything that differs between the two tips. Before concluding that new content is blocked, rescan the correct range yourself: `git diff origin/main..HEAD | grep '^+' | grep -v '^+++'`.
- In both cases, **do not use `--no-verify`.** Find the real hits, sanitize them, or leave the work unpushed and report it.
- Hooks installed in `.git/hooks` (or through `init.templateDir`) are **copies**. Editing the source changes nothing until you reinstall them in every clone. Verify by grepping the installed copies for a marker from the new code.
