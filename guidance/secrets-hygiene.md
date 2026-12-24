<!-- Load when: secret rotation, history rewrite, detection patterns -->
# Secrets Hygiene

Rules for handling secrets, credentials, and infrastructure details in code, especially in public repositories.

## The Core Rule

**Never commit secrets, infrastructure specifics, or internal paths to a repository that is (or could become) public.** This includes:
- API keys, tokens, webhook URLs
- IP addresses, hostnames, SSH aliases
- Internal directory paths (home directories, deploy paths)
- SSH commands that reveal server structure
- Architecture docs with specific IPs, ports, or usernames

## Never Echo Secrets to Conversation Output

When reading credential files (your private context repo, `.env`, etc.), confirm you found them by name but **never include actual values in your response text**. Reference credentials by variable name only (e.g., "Got `PAYMENTS_API_KEY` from the env file"). The user already knows the values, and echoing them creates unnecessary exposure in conversation logs and exports.

**Why:** Credentials should stay in files and env vars. Chat output gets logged, exported, and sometimes shared.

### The leak usually arrives sideways, not from a deliberate `echo`

Nobody sets out to print a credential. The rule above is easy to follow for *intentional* output and useless against the indirect paths. **Never run any of these against a script that sources an env file** (`. ~/.env`, `source .env`, `set -a; . <file>`):

| Never | Why it leaks | Instead |
|---|---|---|
| `bash -x script.sh` / `set -x` | xtrace prints **every expansion**, so `. ~/.env` dumps the whole file, variable by variable, with values | `bash -n` for syntax; add explicit `echo` checkpoints; trace only the section after unsetting secrets |
| `set -v` | Prints each line as read, including the sourced file | Same |
| `env` / `printenv` / `declare -p` / `set` with no args | Dumps the entire environment after sourcing | `printenv VAR_NAME >/dev/null; echo "VAR_NAME exit code: $?"` (0 means set) |
| `caller \|& tee log` on a sourcing script | Trace lands in a file that later gets read back into context | Redirect trace to a file you never `cat` |
| Any command that renders config: `docker compose config`, `kubectl get -o yaml`, `pm2 env <id>`, `systemctl show`, `terraform plan` | Can resolve and print the variables it was given, including ones interpolated from `.env` | Assert presence, never render: see "Never redact on the way out" below |
| `sed -n A,Bp` / `cat` / `grep -A N` on a config file that holds secrets INLINE (web-server vhosts with OIDC/OAuth client secrets, `.env`, compose files) | The secret lines sit between the lines you wanted, and a range or context window prints them too. Transcript scrubbers often key on `KEY=value`, so space-separated directives (`SomeSecret value`) can slip past them | `grep -n` for the exact directive you need, or pipe through `grep -viE 'secret\|passphrase\|password\|token\|key'` before printing; read a range only after confirming it holds no credential directive |

The script does not have to be broken for this to happen. One `bash -x` on a script that sources an env file near the top prints every credential in it, and the cost is a full rotation cycle plus secrets sitting in a session transcript that an indexer may later ingest.

### A secret in a command's argv is observable: never put one there

A process's argument vector is not private. On a default Linux setup any user can read `/proc/<pid>/cmdline`, and `ps -ef`, `pgrep -af`, `top -c`, and `htop` all render the full command line. A secret passed as a command *argument* is exposed to other processes on the box for the life of that process, and a later `ps` or `pgrep -af` **prints it straight into the transcript**, which is a second leak on top of the first.

| Never | Why it leaks | Instead |
|---|---|---|
| `curl -H "X-Secret: $TOKEN" ...` | The header value is in curl's argv | `curl -H @headerfile`, `curl --config <file>`, or `--netrc`: the credential lives in a file, not argv |
| `some-cli --token=$SECRET` / `--password $PW` | The flag value is in argv | Use the tool's env var (`TOKEN=$SECRET some-cli`) or its stdin option (`--password-stdin`) |
| `bash -c "... SEC=$SECRET; curl -H \"X: $SEC\" ..."` | The whole expanded string is one process's argv | Have a child **read the secret itself** from env or a file (a 5-line node/python script that reads `process.env`/`os.environ`) |
| `ps -f` / `pgrep -af` / `pgrep -a` while a secret-bearing process is alive | Prints that process's full argv, secret included, into your output | Match by PID or a **non-secret** substring, and use `pgrep` without `-a` so it prints only PIDs |

**Rule of thumb:** a secret may pass through **environment variables, stdin, or a file/fd** to the process that consumes it. Never through argv, and never through a query string. The safe shape is almost always "let the program that needs the secret load it directly from `.env`", not "have the shell interpolate it into a command."

For an authenticated endpoint you call repeatedly, write a small script that loads the secret from the env file, builds the auth header in-process, and logs only the secret's length.

No library prevents a secret from reaching argv, so this is a convention, not a dependency. Secret **injectors** support the convention by handing credentials to a child as environment variables (`op run -- <cmd>`, `chamber exec`, `direnv`, `sops exec-env`, `envconsul`). They do not stop an ad-hoc inline interpolation, and for a small single-operator setup based on `.env` files the migration and extra auth dependency may not be worth it. Commit-time leakage is a different vector, covered by the hooks below.

### Never redact on the way out; assert presence instead

A redaction filter is a **guess about output you have not seen yet**, and when the guess is wrong it fails silently and open. The value prints, the pipeline exits 0, and nothing marks the failure.

```bash
# WRONG: the sed is a guess about the output format
docker compose config | sed -E 's/(API_SECRET=).*/\1<redacted>/'
```

`docker compose config` emits YAML (`API_SECRET: value`), not dotenv (`KEY=value`). The pattern matches nothing, the substitution is a no-op, and the secret prints in full.

The bug is not the specific regex. It is the shape: **the only way to know the format is to run the command, and by then it has already printed.** Any "print it but hide the value" approach has this property.

**The rule: never ask "what does this value look like". Ask "is it there".** A presence check does not depend on the format, so it cannot fail this way:

```bash
# GOOD: proves it is set, and cannot print it even if the format changes
docker exec <container> sh -c '[ -n "$API_SECRET" ] && echo "set (len ${#API_SECRET})"'

# GOOD: checks that a compose file resolves without rendering values
docker compose config --quiet && echo "compose resolves"

# GOOD: confirm a specific key exists in a rendered config without showing it
docker compose config | grep -c '^\s*API_SECRET:' # expect 1 per service using it

# GOOD: length and fingerprint are usually what you actually wanted
printenv API_KEY | wc -c
printenv API_KEY | sha256sum | cut -c1-8   # compare across hosts without revealing
```

A length, a boolean, a count, or a short hash answers essentially every real question ("is it set", "is it the same on both hosts", "did the rebuild keep it"). If you genuinely need the value, it is already in the file; you do not need it in a transcript.

### If a value leaks into output anyway

1. Stop the process.
2. Do NOT repeat the values in any response.
3. Tell the user immediately, with the *names* of what leaked.
4. Do not rotate unilaterally. Rotation breaks live services and is the user's call.
5. **Hold off on any indexer or exporter that would ingest the transcript** (session search, chat-log exports, published session notes) until they decide.

### Never interpolate a credential into a log line, even to report presence

`${VAR:+yes}${VAR:-no}` looks like a boolean and is not:

- `${VAR:+yes}` gives `yes` when set
- `${VAR:-no}` gives **the value of VAR** when set, and `no` only when unset or empty

So when the variable IS set, the pair prints `yes<THE ACTUAL VALUE>`. In a cron wrapper, that also writes the secret into a persistent log file.

```bash
# WRONG: prints the value when set
log "key: ${API_KEY:+yes}${API_KEY:-no}"

# RIGHT: compute the boolean first
have() { [ -n "${1:-}" ] && echo yes || echo no; }
log "key: $(have "${API_KEY:-}")"
```

**Verify with a sentinel, not by eye.** The bug is invisible on a line that reads correctly:

```bash
API_KEY="SENTINEL123"; <the log line> | grep -q SENTINEL123 && echo "LEAKS"
```

Presence is a boolean, so compute the boolean and log that. A credential variable should never appear inside a format string at all.

## Where Secrets Go

Secrets live in **external .env files** outside the repository:

```
~/.config/<project-name>/.env    # per-project secrets
~/.cache/<tool>-token            # cached credentials
```

Never in:
- `config.yaml`, `config.json`, or any committed config file
- Shell scripts (no hardcoded `ssh user@<ip>` commands)
- Documentation or READMEs
- Inline defaults in code (e.g., `HOST="${VAR:-<real-ip>}"`)

## How to Reference Secrets in Code

```bash
# GOOD: Source from external file, fail loudly if missing
ENV_FILE="${MY_ENV_FILE:-$HOME/.config/myproject/.env}"
[ -f "$ENV_FILE" ] && source "$ENV_FILE"
HOST="${MY_HOST:?MY_HOST not set, see .env.example}"

# GOOD: Read from cache, no SSH fallback that reveals paths
get_token() {
  [ -n "${MY_TOKEN:-}" ] && echo "$MY_TOKEN" && return
  [ -f "$HOME/.cache/my-token" ] && cat "$HOME/.cache/my-token" && return
  return 1
}

# BAD: Hardcoded IP
HOST="203.0.113.10"

# BAD: SSH command revealing internal structure
token=$(ssh myhost 'grep TOKEN /path/to/.env')
```

`get_token` prints the value by design. Only call it where another process consumes the output, never bare in a session.

## Every Repo Must Have

1. **`.gitignore`** that includes `.env`, `.env.local`, `*.pem`, `credentials.json`, `.claude/`
2. **`.env.example`** that documents required variables with placeholder values
3. **No inline defaults that leak specifics**: use `YOUR_VALUE` or `:?` to require the var

**Why `.claude/`?** `.claude/settings.json` can contain agent hook configurations (curl-pipe-bash patterns, remote-exec URLs) that reveal internal architecture and represent a supply-chain risk in public repos. Any config files containing infrastructure details (repo lists, port maps, process names) should also be gitignored, with `.example` templates committed instead.

## Sensitive Identifiers (Non-Secret Leaks)

Not all leaks are credentials. Usernames, private repo names, internal hostnames, and home directory paths also reveal infrastructure layout and should not appear in public repos, including in test fixtures, doc comments, and documentation.

Keep a **private reference list** of every known private identifier and its safe replacement, in your private context repo. Before making a repo public or writing example code in a public repo:
1. Check the reference list for identifiers that must be sanitized
2. Replace real usernames, paths, and private project names with generic alternatives
3. Verify that repo names referenced in tests and docs are actually public

If you have no reference list, use generic placeholders: `/home/user/`, `myProject`, `example.com`.

### A passing scan is not a publication decision

An identifier scan matches a **fixed list of known strings**. That makes it necessary and nowhere near sufficient. It cannot see:

- **A file that is entirely about one specific system.** A deployment runbook for one particular host may not match a single pattern, and it is still unpublishable: it documents your infrastructure and is useless to anyone else.
- **A name the list does not carry.** Files can scan clean while a matching regex hardcodes the operator's name, or a header comment names a private community.
- **A private noun that is new.** The list is a lagging indicator: it contains what has leaked before, not what is about to.

So run the scan, and then **read what you are about to publish**. A curated set of files that a human has read beats a large set that only a regex has cleared. Treat a scan result as "no known-bad strings found", never as "safe to publish".

Two mechanical consequences worth building in:

- **Make the operator's name a variable, never a literal**, in any tool that ships to a public repo. A gate that hardcodes who it is protecting leaks that person by existing.
- **A gate needs an exemption path.** Repos legitimately contain secret-shaped strings: placeholder credentials in docs, a vendor's published example key, a scanner's own test fixture. Without a narrow allowlist those fire every run, and a warning nobody can act on trains people to ignore the gate. Exempt the specific line, never the pattern, and make the self-test **ignore the allowlist** so that exempting a fixture cannot silently turn the gate into a no-op.

### Personal source material is its own leak class

A public tool's *input data* is published exactly as widely as its code, and the failure mode is committing that data because the repo's data directory defaults to tracked. Typical examples are writing samples drawn from real correspondence, application material, and personal profile context used as eval tasks or fixtures. None of it is a credential, so no secret scan or identifier list fires on it.

- **Voice samples, resume and application text, own-project fixtures, and personal profile or purchasing context live in a private repo, full stop**, even when a public tool needs to read them. Symlink them into the public checkout, and make sure the symlinks are gitignored too.
- **When a public repo has a directory whose entries are authored data (tasks, fixtures, corpora), default-deny it in `.gitignore` and allowlist the public entries by name** (`tasks/*` then `!tasks/<public-example>`). A new entry is then invisible to git until publishing it is a deliberate act.
- **The rule covers configuration that carries personal content, not only data directories.** An eval environment or recipe whose instruction file is a copy of your own standing agent guidance is personal source material too. Every directory a public tool reads authored content from gets the default-deny treatment, not just the one that leaked last time.
- **On a repo with an auto-merger, pushing a branch is publishing to the default branch.** A branch is not a review buffer when automation opens and merges a PR for it within a minute. Check `gh repo view --json visibility` and `git diff --staged` for personal content before the first push of any branch, not before the merge.
- **Deleting the files does not unpublish them.** They remain in git history on the remote. Removal needs a history rewrite (see "History Rewriting" below), and that is a separate, explicitly approved decision.

## Public Commits Are Anonymous; the Private Repo Carries the Attribution

**A commit message is published exactly as widely as the diff.** It is on the commits page, in feeds, in search indexes, and in every `git log` a cloner runs. Writing one is a publishing act, and the audit habit ("read every line of `git diff --staged`") has to cover the message too.

The split, which applies to guidance files and commit messages alike:

| Public repo | Your private context repo |
|---|---|
| The rule, stated impersonally | Who asked for it, and their exact words |
| The failure mode and how it was detected | The people, employers, and rooms involved |
| The mechanism (API call, exit code, flag) | The account, sheet, channel, request id, message link |
| "A tracking sheet's source column" | Which sheet, which column |

Public text names **roles and shapes**, not **identities**: `a poster`, `one employer`, `a private community`. That is enough for anyone to follow the rule; the private file supplies the lookup when *your* environment needs to act on it. Have the private file name its public counterpart so neither is orphaned.

**What must never reach a public commit (message or diff):**
- A directive quoted and attributed: `<name>, <date>: "<what they said>"`. State the rule the directive produced. Attribution is what turns an ordinary preference into a published statement about a person.
- Names of individuals who are not the repo owner: posters, recruiters, hiring managers, referrers, interviewers. Third parties did not opt into the commit log.
- Private community and channel names, and message permalinks. A workspace name plus a channel identifies a membership list.
- Employers someone has applied to or interviewed with, and job requisition ids. A commit log that names targets reconstructs a private job search in date order.

### Gate every publish path, not just the commit

A repo publishes through more surfaces than `git push`, and each one is a separate write path that needs the same rule:

| Path | Gate |
|---|---|
| Staged file content | `pre-commit` git hook |
| Commit message | `commit-msg` git hook |
| Pushed diff | `pre-push` git hook |
| PR, issue, and release titles and bodies, comments | Claude Code `PreToolUse` hook on Bash that inspects `gh` write commands |
| Repo description, topics, homepage | Manual check (see below) |
| Already-published history | Periodic retroactive audit script |

`gh pr create --body "..."` posts straight to the GitHub API. No commit happens, so no commit gate ever sees it. Put the shared checks in one library that every gate calls, so they enforce one definition rather than several drifting copies.

**A gate that cannot find its own library must say so.** Failing open is defensible when the scanner is missing, because breaking every commit on the machine is worse than missing one check. But it must print a warning when it does: a silent fail-open is indistinguishable from a pass. Watch for libraries resolved by a path that does not exist when the hook runs from a git worktree; the gates pass everything and the test suite still reports green.

### Repo description, topics, and homepage never pass through git

These fields are published text set through the API or web UI, so every commit gate is blind to them. The description is the first line a visitor reads and what search engines index.

When a repo's SHAPE changes (rebuild, scope change, rename, visibility flip), treat the description as a separate artifact to update:

```bash
gh repo view --json description,homepageUrl,repositoryTopics
```

Verify that a change landed by fetching the public page anonymously and reading its meta description, not just by querying the API.

A repo going private also silently breaks every public link to it. Check with a visibility sweep (`gh repo view <owner>/<repo> --json isPrivate` over everything linked), not a liveness sweep: a private repo returns a real 404, which a link checker reports as dead without telling you why.

### Employer and person names: why there is no pattern for them

Third-party names, employers under application, and requisition ids are forbidden in public repos but should **not** go in the blocked-identifier list. Many company names are also ordinary words, products, or tools you legitimately mention. Adding them as global patterns produces a gate that fires constantly on nothing, and a gate people learn to bypass protects nothing.

Block what is enumerable: private community names, message permalinks, private repo names. What is not enumerable gets three weaker defences that add up:

- **Write-time generalisation.** The rule above. This is the one that actually works.
- **A shape check with no name list.** Match the *grammar* of an attributed directive (name, date, quoted text), not who is named in it, so it catches new people automatically.
- **Corporate email domains.** Treat a third party's `someone@<employer>.com` in a public repo as a finding, and check for it in the retroactive audit as well as at commit time.

**Scope the checks deliberately.** Run identifier patterns on commit messages in every repo regardless of visibility. Run the attributed-directive check on public repos only, since attribution is exactly what private repos are *for*.

**Generalise at write time.** People and employers change weekly and a pattern list will always trail them. The gate is a backstop for the cases someone already thought of, not a substitute for deciding what the sentence is allowed to say.

### Publish and mirror pipelines: allowlist, not denylist

Any script that mirrors a subset of a private repo to a public one must decide inclusion by an explicit allowlist of file paths, checked before any content screening runs. A denylist ("publish everything except these") makes every new private file public by default. An allowlist makes every new file private until someone deliberately opts it in.

The failure direction matters: a denylist fails as a leak, an allowlist fails as a file that should have published and did not. The second is recoverable on the next run; the first is not.

Make the final pre-push screen walk every file actually on disk in the publish target rather than trusting a git-tracked-files listing, so a new file still gets screened even if an earlier step forgot to stage it.

## AI Chat Export Files

AI chat exports (Gemini, ChatGPT, Claude) are a high-risk PII vector. Export files routinely contain:
- **Sidebar chat titles** with sensitive topics (medical, financial, legal)
- **Email addresses** embedded in conversation metadata
- **Personal names and identifiers** from prior conversations

Never commit raw AI chat exports to any project repository. If reference material from an AI conversation is needed:
1. Extract only the relevant content into a new file
2. Scrub any sidebar or metadata content before committing
3. Add the export directory to `.gitignore` (e.g., `Reference Files/`)
4. If the full export is needed for agent access, store it in your private context repo

## Automated Security Hooks (Pre-Commit + Pre-Push)

All public repos MUST have both pre-commit and pre-push hooks installed. These scan for secrets and sensitive identifiers before code reaches the remote.

### How They Work

- **Pre-commit:** pipes `git diff --cached` through your scanner. Blocks if any secret or sensitive identifier is found.
- **Pre-push:** determines the commit range being pushed, checks whether the repo is public (via `gh repo view --json visibility`), and scans the full diff. Catches amended commits, rebases, and cherry-picks that bypassed pre-commit.

Use an established scanner such as gitleaks or git-secrets for credentials, plus your own pattern list for private identifiers. Keep that pattern list in your private context repo: committing it publicly leaks everything on it.

### Installation

Install into every existing public repo, and set a global template so new clones get the hooks automatically:

```bash
# Global template for future clones and inits
mkdir -p ~/.git-templates/hooks
cp pre-commit commit-msg pre-push ~/.git-templates/hooks/
chmod +x ~/.git-templates/hooks/*
git config --global init.templateDir ~/.git-templates

# A single existing repo
cp ~/.git-templates/hooks/{pre-commit,commit-msg,pre-push} "$HOME/<repo>/.git/hooks/"
```

These are **copies**. Editing the source changes nothing in repos that already have the old version. After any hook edit, reinstall everywhere and verify by grepping the installed copies for a marker from the new code.

**For agents:** when creating a public repo, or working in one that lacks the hooks, install them before the first commit.

**Why both hooks:** a pre-commit hook on one repo does nothing for the others, and hardcoded credentials can survive in an unhooked public repo for months. Pre-push on every public repo catches them at push time regardless of which repo it happens in.

### A local exemption for private repos does not extend to CI

If your local hooks exempt private repos but a CI scan runs on every push regardless of visibility, a direct push to `main` passes locally, fails in CI, and leaves the violation sitting ON `main`.

**How to apply:** even on a private repo, route changes through branch + PR so CI fails *before* merge. Use the generic replacement terms for SSH users, hostnames, and `chown` targets (e.g. `deploy`) even in a currently private file, because files and repos become public over time.

### The redaction catch-22 and `--no-verify`

If your hooks scan the full `git diff`, including removed lines, then *removing* a sensitive identifier triggers the hook on the removed line. The hook blocks the very commit that fixes the problem.

**`--no-verify` is acceptable** only when all of these are true:
1. The commit is purely a security redaction (removing or replacing sensitive identifiers)
2. The removed lines are the only hook violations (no new identifiers being added)
3. The commit message explicitly states the bypass reason (e.g., "Security remediation: --no-verify used because pre-commit hook flags the removal lines")

The removed value is still in history. If it was a real secret, follow "When a Secret is Accidentally Committed" below.

### A blocking gate with no write-time redactor creates a backlog

A gate that only BLOCKS, with nothing that REDACTS at write time, does not remove the problem from automated writers. It converts it into a growing pile of files that can never be committed. Fix all three failure modes together:

1. **No redactor.** Something must decide what blocked content is replaced WITH. Have the redactor read the same pattern file as the gate, so the two cannot drift into "redacted but still blocked". Test the invariant: every blocked pattern has a replacement entry.
2. **Swallowed failure.** `git commit ... 2>/dev/null || true` discards every gate rejection, so the backlog grows invisibly. A gated write must log its rejection somewhere a human or agent will see it.
3. **Shared index.** `git add` followed by a bare `git commit` lets one dirty file block every other session committing in the same checkout. Use `git add -- <path>` then `git commit -- <path>`. A path-limited commit builds a temporary index, so the pre-commit hook sees only that path, and other sessions' staged work is neither swept in nor blocking.

Two corollaries:
- An allowlist file is itself scanned. Explaining an exemption by naming the blocked identifiers makes the allowlist uncommittable. Describe them ("its hostname, IP and deploy paths"), do not name them.
- Replacement values are read by humans in published prose. Use something natural like `/var/www/app`, not a note such as "(see private repo)".

## Pre-Commit Checklist (Manual Fallback)

When the automated hook isn't installed, verify before committing to any public repo:

1. `git grep --cached -lE 'ssh.*@|BEGIN.*KEY|api.key|webhook'` to list files that need a look for secrets (`-l` prints file names only, so a match does not echo the value)
2. No IP addresses in code: `git grep --cached -lE '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}'`
3. No absolute paths to home directories
4. No private repo names or usernames in test fixtures, docs, or comments (check against your private reference list)
5. `.gitignore` covers `.env*` files (with an exception for `.env.example`)
6. Config files use environment variables, not hardcoded values
7. No credentials embedded in remote URLs (see the next section)

## Credentials in Git Remote URLs

Using an HTTPS remote with an embedded token (`https://<token>@github.com/user/repo.git`) stores the token in `.git/config` in plaintext: visible in `git remote -v`, often in shell history, and to any process that reads the config.

**Check without printing the token:**
```bash
git remote -v | grep -qE 'https?://[^/[:space:]]+@' && echo "remote URL has embedded userinfo"
```

**Correct approaches:**
- Use SSH remotes: `git remote set-url origin git@github.com:user/repo.git`
- Or use a git credential helper, with no token in the URL

**If already set:** treat the token as exposed and get it rotated promptly, then re-set the remote with the command above.

**How it happens:** `git clone https://<token>@github.com/...` bakes the token into `.git/config`, and CI automation that sets remotes directly does the same. Check all remotes, on every machine, before considering a repo "clean."

## Architecture Documentation

When documenting internal systems in a public repo:
- Describe the **pattern** (e.g., "reverse SSH tunnel to local machine"), not the **specifics** (e.g., "ssh -p <port> user@<ip>")
- Use generic terms ("cloud VM", "local machine", "the bot"), not hostnames or IPs
- Keep incident details focused on the **lesson**, not the infrastructure layout
- If specifics are needed, put them in a private repo or local notes

## Infrastructure Overshare in Context Files

`context.md`, `CLAUDE.md`, and deploy scripts in public repos must NOT include:
- **Server filesystem paths** (`/var/www/...`, `/opt/...`, `/home/<user>/...`)
- **Process names and port assignments** (these map the full service architecture)
- **Internal API endpoint URLs** (e.g., `https://<domain>/api/internal-service/`)
- **SSH aliases or connection patterns** (e.g., `ssh myvm 'grep TOKEN ...'`)
- **Production health check URLs** with full domain and path
- **References to private companion repos** by name
- **Process-to-repo mappings** (these reveal which repos power which services)

**Instead:** keep infrastructure details in your private context repo and point to it generically ("deploy details: see private infrastructure notes"). For scripts that need these values at runtime, use environment variables with `:?` guards (fail loudly if unset) or source them from a private file.

**Common violation patterns in deploy scripts:**
```bash
# BAD: Hardcoded paths and health check URLs
cd /opt/myservice
curl -sf https://mydomain.example/myservice/ > /dev/null

# GOOD: Externalized via env vars
DEPLOY_DIR="${DEPLOY_DIR:-$(cd "$(dirname "$0")" && pwd)}"
cd "$DEPLOY_DIR"
HEALTH_URL="${HEALTH_URL:-${APP_URL:-http://localhost:8080}/}"
curl -sf "$HEALTH_URL" > /dev/null
```

**Common violation patterns in context.md:**
```markdown
# BAD:
- Deploy: example.com/myapp via reverse proxy to localhost:8080
- Process: myapp (id 4)
- Port: 8080 (production), 5000 (dev)

# GOOD:
- Deploy details: see private infrastructure notes (myapp row)
```

## History Rewriting: Techniques and Collateral Damage

### Installation: git-filter-repo path gotcha

`git filter-repo` only works as a git subcommand if the `git-filter-repo` binary is on `$PATH`. A user-level pip install often puts it in `~/.local/bin`, which may not be on `$PATH`, and the command then fails with "not a git command".

```bash
# Locate it
which git-filter-repo || ls ~/.local/bin/git-filter-repo

# Invoke directly if it is not on PATH
~/.local/bin/git-filter-repo --invert-paths --path <file> --force
```

### Email-only rewrites with mailmap

To change commit author and committer emails without touching file content, use `--mailmap`:

```bash
# 1. Unshallow first: do not rewrite a shallow clone
git fetch --unshallow 2>/dev/null || true

# 2. Create a mailmap file
echo "Name <new@example.com> <old@example.com>" > /tmp/mailmap

# 3. Rewrite history (changes metadata only, not file content)
git filter-repo --mailmap /tmp/mailmap --force
```

This is the right tool when a security scan flags personal emails in commit metadata. Collateral damage risk is minimal compared to `--replace-text`.

### Collateral damage from content rewrites

`git filter-repo --replace-text` replaces strings across **all commits, including the current tree**. A replacement that is too broad causes damage:

- A replacement for `/var/www/html` will also hit `.env.example` defaults, inline comments, and config fallbacks, even though that path is a standard default and not a secret.
- A replacement for a username in paths (e.g., `/home/someuser/`) will break any command that references that path, even in scripts that are otherwise fine.

**After any history rewrite:**
1. Compare the working tree against what you expect. `git diff HEAD` should be empty, but also check for `REDACTED_` artifacts in non-secret locations.
2. Run every script that changed. Syntax checks (`bash -n`) catch parse errors but not broken runtime behavior.
3. Check that local-only files (`.env`, caches, state files) survived the rewrite and any hard reset, and re-deploy them if not. Back them up first.
4. Verify on every machine the repo is cloned to, not just the one you rewrote on.

**Scope replacements narrowly.** Replace the full string (e.g., the complete webhook URL) rather than substrings that appear in innocent contexts (e.g., a username that is also part of standard paths).

### Force-push only the default branch when automation merges pushes

A rewrite touches every branch in the repo. If you run an auto-merger, it may treat a force-push to any non-default branch as new work, then open and merge a PR from it. Force-pushing every rewritten branch can therefore re-merge stale side branches.

- Pause the auto-merger, or force-push only the default branch, scoped with a lease:
  ```bash
  git push --force-with-lease=<branch>:<pre-rewrite-sha> origin <branch>
  ```
- For stale side branches, do not push the rewritten copy. Archive them privately with `git bundle`, then delete the branch on the remote.
- Re-point every other clone to the rewritten twin of its *current* commit, using filter-repo's commit map (`.git/filter-repo/commit-map`) and `git reset --keep <new-sha>`. Do not pull the new tip, so the rewrite never doubles as a deploy.
- Verify from a fresh `git clone`, which is what a stranger gets.

### A force-push does not purge GitHub

This is not a caching artifact that clears on its own. GitHub keeps every PR's commits reachable through its own `refs/pull/<N>/head` refs, for open and closed PRs alike. A rewrite plus force-push updates `refs/heads/*`, but every `refs/pull/*` ref still points at the pre-rewrite commits, and anyone with read access can fetch them.

**Owners cannot delete PR refs themselves.** There is no git command or repo setting for it. The two remedies are:
- A GitHub Support sensitive-data-removal request
- Deleting and recreating the repository, which loses PR and issue history, numbering, stars, forks, watchers, and webhooks. Restore the description, topics, and homepage afterward, since those live in repo metadata.

**How to apply:** after verifying the rewrite, check whether any PR ever carried the sensitive commit:

```bash
git ls-remote origin 'refs/pull/*/head'

# In a throwaway clone, so the old commits do not return to your working repo.
# <patternfile> is mode 600 and holds the secret.
git fetch origin '+refs/pull/*/head:refs/remotes/pr/*'
git log --all -p | grep -cF -f <patternfile>   # expect 0
```

If no PR carried it, there is no PR-ref residue to clear. If one did, force-push is not a complete remedy: decide up front between a support request and delete-and-recreate, rather than discovering the residue later.

## Push-Forbidden Archive Repos

Some repos on disk are deliberately local-only archives: pre-sanitization backups, forensic copies, or experimental trees whose history must never reach a remote. They often carry a `CLAUDE.md` note like "NEVER PUSH", while the `origin` remote is still configured and points at a live repo.

**The trap:** a session applying the same fix to "all copies" of a file includes the archive and pushes it. A note in a markdown file does not stop that push, and it can carry the entire unsanitized history to a public remote.

**Required when designating a repo as push-forbidden:**
```bash
# Immediately after writing "NEVER PUSH" in CLAUDE.md:
git remote remove origin
# Verify: should produce no output
git remote -v
```

**Before touching any unfamiliar repo:**
```bash
grep -iE "never push|push.forbidden|archive|local.only" CLAUDE.md
# If a match marks the repo as push-forbidden: do NOT push from it under any circumstances
```

Remove the remote entirely, so any accidental push fails immediately instead of silently landing on a live repo.

## When a Secret is Accidentally Committed

1. **Rotate immediately.** The secret is compromised the moment it is pushed. Agents: raise it with the user right away and get their go-ahead, since rotation can break live services.
2. **Rewrite history**: `git filter-repo` to remove it from all commits
3. **Force-push** the default branch to update the remote
4. **Verify the rewrite**: `git log --all -p | grep -cF -f <patternfile>` should return 0. Keep the secret in a mode-600 pattern file, never on the command line.
5. **Check PR refs**, which a force-push does not touch (see "A force-push does not purge GitHub")
6. **Check for collateral**: grep for `REDACTED_` in the working tree and fix any unintended replacements
7. **Restore local-only files**: re-deploy any `.env` files, caches, or state files lost in the rewrite or a hard reset, on all machines
8. **Re-verify functionality**: run every affected script on every machine; don't trust syntax checks alone
9. **Check other published surfaces**: PR and issue text, release notes, and forks may still show the secret

### Rotation is finished only when every consumer holds the new value

Find consumers by matching the exposed **value**, not the variable name, because one value often lives under several names. Put the value in a mode-600 pattern file, never argv:

```bash
grep -rlF -f <patternfile> "$HOME" /opt /var/www
```

Run it on every host, and also check process manager environments, `docker inspect` output, and `crontab -l`. Pipe those through `grep -cF -f <patternfile>` so they report a count instead of printing values.

**Run a positive control first.** A sweep that finds nothing proves nothing until it finds a file you know holds the value.

Then cover what a file sweep cannot see:

- **Long-lived processes keep the value they started with.** A value exported from a shell rc file lives on in every daemon and agent session started before the change. Restart the processes that read it, and make scripts prefer the on-disk file over an inherited environment variable, or they keep using the dead credential.
- **Don't swap the new value into the file that held the old one** if that file is tracked: that re-commits the credential. Have the script read from a gitignored env file (mode 600), then rotate.
- **CI secrets usually cannot be read back.** Trace how each one was set, and overwrite the ones that came from the exposed value.
- **Some webhook URLs cannot be regenerated.** Create a new one, move every consumer to it, check recent posts for any source the sweep did not explain, then delete the old one and confirm it now returns an error.
- **A host is clean only if every OS user was searched and no search hit its time limit.** A sweep run as one user can clear a host whose jobs run as another, and a sweep that times out may not say so. Print a line for each path not finished.
- **Test from every host, and look again a day later.** Jobs that discard errors keep exiting 0 while failing, so send a real test from each host and check for failures after the scheduled jobs have run.
- **Extract the full value for the pattern file, not whatever a simple regex grabs.** A pattern that stops at whitespace truncates a credential containing spaces, so the sweep searches for the wrong string. Compare the length or hash of the value with and without surrounding quotes and spaces before trusting that it is complete.
- **Use a cheap read-only probe to tell a live copy from a stale one**, where one exists: an identity ("who am I") endpoint for a token, or a `GET` on a webhook URL if the provider supports it. A copy that already returns 401 is stale, and the probe tells you that without guessing. Keep the credential out of argv when you run it.
