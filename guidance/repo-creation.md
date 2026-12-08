<!-- Load when: checklist for new repos: cross-cutting guidance incorporation, CLAUDE.md structure -->
# Repo Creation Checklist

Use this checklist when you create a new repo or write a new CLAUDE.md, so cross-cutting guidance is built in from the start.

## Step 0: Create the Remote Before the First Commit

Create the GitHub remote before the first commit: `gh repo create <name> --private` (without `--source` or `--push`), then `git remote add origin <url>`, then commit. If you use a pre-commit hook that scans for sensitive identifiers, it probably treats a repo with no remote as unknown visibility and scans it as public, which is the fail-safe default. That means the first commit of a repo meant to be private gets blocked over infra paths or hostnames that a known-private repo would pass.

Commit-message scans usually still run on private repos. If a tool auto-generates commit messages that contain a hostname (a screenshot or deploy script, for example), use `--no-verify` for that call and add a one-line comment saying why. Don't rewrite the message.

## Pre-Write: Pull in Cross-Cutting Rules

Before you write the CLAUDE.md, list where the repo sends its output and which patterns it uses. Then write the matching rules directly into the file:

| If the repo... | Put this in the CLAUDE.md |
|---|---|
| Outputs to Google Docs | Formatting rules for that target, including no raw markdown syntax in output |
| Posts to a chat or notification channel | Message format and length limits, and where the webhook or token comes from (env, never committed) |
| Auto-posts to a blog or CMS | Draft vs publish behaviour and formatting rules for that platform |
| Writes in the owner's voice | The voice and style rules, stated concretely |
| Has a deploy target | Deploy command, target branch, and post-deploy verification step |
| Uses auth or OAuth | Callback URLs and base-path handling |
| Is a userscript (e.g. Tampermonkey) | Metadata block, match patterns, and version-bump rules |
| Drives a browser agent | How pages are read and what the agent may not do |
| Has tests | Test command and what has to pass before a commit |

Put the rules themselves into the CLAUDE.md. Don't count on the agent finding a separate guidance file while it works. CLAUDE.md loads automatically and other guidance files don't.

## CLAUDE.md Structure

Every CLAUDE.md should include:

1. **What this repo does** (one paragraph)
2. **Commands** (build, test, dev)
3. **Output format rules** (if the repo produces formatted output)
4. **Key files and architecture** (if non-obvious)
5. **Constraints** (what NOT to do, security considerations)

## .gitignore Requirements

Every new repo must have a `.gitignore`. At minimum it should exclude:

```
.env*
*.pem
*.key
*.p12
*.pfx
node_modules/
```

Add patterns for this repo on top of those (e.g. `*.db`, `*.sqlite`, build outputs, log dirs). Security audits of public repos regularly find some repos with no `.gitignore` at all and others with incomplete patterns. Both problems are easy to prevent when you create the repo.

## Post-Write: Verify

- [ ] `.gitignore` exists and includes `.env*` + private key patterns (`*.pem`, `*.key`, `*.p12`, `*.pfx`)
- [ ] No raw markdown syntax in output format rules if output targets Google Docs
- [ ] No secrets, credentials, or private infrastructure details
- [ ] Commands section matches `package.json` scripts
- [ ] If `package.json` has a `lint` script, run it and confirm it exits 0. ESLint 9+ fails outright when `eslint.config.js` is missing; it does not skip. So a repo can have a `lint` script and lint devDeps and still fail `npm run lint` every time until someone runs it.
- [ ] Output format rules are testable: you can check compliance by reading the output
- [ ] Cross-cutting rules are written into the file, not just referenced

## Registering with Automation

After you create the repo:
1. If automated agents scan your repos (learning or auto-dev pipelines), add this repo to the `repos` list in their config.
2. Make sure `context.md` and `progress.md` exist (create them from your templates).

## Public-Readiness Is Two Questions: Safe to Be Public, and Usable by a Stranger

Before you call a repo shareable, audit what it depends on at runtime, not just whether it contains secrets. A repo can have no secrets, full tests and green CI and still only work for its author, because part of its runtime lives in a private repo or on a private host. A common failure: a fresh clone installs and then does nothing, because it needs a server that exists only in a private repo and the README never mentions the config setting that points to it. Another: a snippet in the README uses a schema the code rejects, so the documented path has never worked.

Checklist when asked "is this ready to share":
1. **Runtime dependencies:** what does a fresh clone connect to at runtime? Is the code for each of those in this repo? Often a half-built local or offline path already exists "for testing". Making it the default is usually less work than pulling the private component out.
2. **Docs vs code:** follow the README word for word. Does setup cover every config value the code reads? Check snippets against a live example you know works, not against memory.
3. **LICENSE:** a public repo with no license is all rights reserved, so nobody can legally use it whatever else you fix.
4. **Secrets** in the working tree AND in git history.
5. **Fork CI:** publish and deploy steps should skip with a warning when ALL their secrets are missing, and still fail when only SOME are set.
6. **Distribution:** unsigned binaries get quarantined on every machine except the one that built them.
7. **Internal docs:** stop tracking `context.md` and `progress.md`, but add a tracked CLAUDE.md that is safe to publish. Otherwise the repo loses its only orientation doc.

Test the default path with nothing configured, with HOME and env isolated. If you don't, the owner's dotfiles provide the private config and the test passes for the wrong reason.

## Cross-Repo Sweeps: Dedupe by Git Remote, Not Directory Name

Sweeps across repos (CLAUDE.md compliance audits, dependency passes, doc syncs) that loop over local directory names can hit one GitHub repo twice. Two local checkouts under different directory names can point to the same remote. The sweep then opens two PRs against one repo, which breaks one-PR-per-repo.

- Dedupe the work list by `git remote get-url origin` before you fan out, not by directory name.
- Pass `--repo <owner>/<name>` from the remote to `gh pr create`. By default `gh` works out the repo from the current directory, and a checkout whose directory name differs from the repo name can end up pointing at a repo that doesn't exist.
- Fix the source too: remove the duplicate entry from every config `repos` list a pipeline reads. A rule that depends on each future session remembering to dedupe by hand will eventually be missed, and the same duplicate PRs come back.

Local checkouts are often behind their remotes, and an earlier audit's changes may already be merged upstream while the file on disk still looks unpatched. Auditing the file on disk produces false gaps. Always run `git fetch origin` and read the file from the remote default branch (`git show origin/<default>:CLAUDE.md`) before you decide something is missing. Branch audit worktrees from `origin/<default>`, not from local HEAD.

## Cross-Repo Sweeps: Resolve the Default Branch per Repo, and Verify Squash Merges by Content

1. **Not every default branch is `main`, and `origin/HEAD` is often unset in local clones.** `git symbolic-ref --short refs/remotes/origin/HEAD` can return nothing. If you then fall back to `main`, repos that use `master` give `fatal: malformed object name origin/main`, and their branches get reported as unmerged by mistake. Look up each repo's default branch before you branch from it or read files off it:
   ```bash
   gh repo view <owner>/<repo> --json defaultBranchRef -q .defaultBranchRef.name
   ```

2. **Squash-merged branches never show up as merged by ancestry.** `git branch --merged origin/<default>` reports them as NOT merged even after the PR is merged, because the branch tip is never an ancestor of the squash commit. Compare file contents instead to check the change landed:
   ```bash
   git diff --quiet <branch>:CLAUDE.md origin/<default>:CLAUDE.md
   ```
   Then delete the branch with `git branch -D`. `git branch -d` alone refuses, which leaves stale local branches in every repo the sweep touched.

If an auto-merger watches pushed agent branches, it may open and merge a PR seconds after the push. Your own `gh pr create` then fails with "No commits between <default> and <branch>". Treat that as possibly already merged: check the PR list and diff the file contents before you call it an error. Also, no human reviews those PRs before they merge, so don't describe the output as "PRs for review".
