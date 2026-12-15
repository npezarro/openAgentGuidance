<!-- Load when: secret rotation, history rewrite, detection patterns -->
# Secrets Hygiene

Rules for handling secrets, credentials and infrastructure details in code, especially in public repositories.

## The Core Rule

**Never commit secrets, infrastructure specifics or internal paths to a repository that is public or could become public.** This includes:
- API keys, tokens and webhook URLs
- IP addresses, hostnames and SSH aliases
- Internal directory paths (home directories, deploy paths)
- SSH commands that reveal server structure
- Architecture docs with specific IPs, ports or usernames

## Never Echo Secrets to Conversation Output

When you read credential files (your private context repo, `.env` and so on), confirm that you found them by name. **Never put the actual values in your response text.** Refer to credentials by variable name only (for example, "Got the API credentials from the private context repo"). The user already knows the values. Chat output gets logged, exported and sometimes shared, so echoing a value exposes it for no benefit.

### The leak usually arrives sideways, not from a deliberate `echo`

Nobody sets out to print a credential. The rule above is easy to follow for *intentional* output and does nothing against the indirect paths. **Never run any of these against a script that sources an env file** (`. ~/.env`, `source .env`, `set -a; . <file>`):

| Never | Why it leaks | Instead |
|---|---|---|
| `bash -x script.sh` / `set -x` | xtrace prints **every expansion**, so `. ~/.env` dumps the whole file variable by variable, with values | `bash -n` for syntax; add explicit `echo` checkpoints; trace only the section after unsetting secrets |
| `set -v` | Prints each line as it is read, including the sourced file | Same as above |
| `env` / `printenv` / `declare -p` / `set` with no args | Dumps the entire environment after sourcing | `printenv VAR_NAME >/dev/null; echo "VAR_NAME set: $?"` |
| `caller \|& tee log` on a sourcing script | The trace lands in a file that later gets read back into context | Redirect the trace to a file you never `cat` |
| Any command that renders config: `docker compose config`, `kubectl get -o yaml`, `pm2 env <id>`, `systemctl show`, `terraform plan` | Resolves and prints every variable it was given, including the ones interpolated from `.env` | Assert presence, never render (see the rule below) |
| `sed -n A,Bp` / `cat` / `grep -A N` on a config file that holds secrets INLINE (web-server vhosts with OIDC/OAuth client secrets and crypto passphrases, nginx configs, `.env`, compose files) | The secret lines sit between the lines you wanted, and a range or context window prints them too. Transcript scrubbers key on `KEY=value`, so space-separated directives (`SomeSecret value`) can slip past them | `grep -n` for the exact directive you need, or pipe through `grep -viE 'secret\|passphrase\|password\|token\|key'` before printing; read a range only after confirming it holds no credential directive |

**The lesson behind this table:** a debug run of `bash -x` on a script that sourced `~/.env` on its second line printed about 20 credentials (webhook URLs, an application password) straight into a session transcript. The script was not even the thing that was broken. The cost was a full rotation cycle, plus secrets sitting in a transcript that an indexer would otherwise have ingested.

### A secret in a command's argv is world-readable: never put one there

A process's argument vector is not private. On Linux any user can read `/proc/<pid>/cmdline`, and `ps -ef`, `pgrep -af`, `top -c` and `htop` all render the full command line. Once a secret appears as a command *argument*, every process on the box can see it for the life of that process. A later `ps` or `pgrep -af` then **prints it straight into the transcript**, which is a second leak on top of the first. This happens through paths that look nothing like `echo`:

| Never | Why it leaks | Instead |
|---|---|---|
| `curl -H "X-Secret: $TOKEN" …` | The header value is in curl's argv | `curl -H @headerfile`, `curl --config <file>` or `--netrc`, so the credential lives in a file or fd, not argv |
| `some-cli --token=$SECRET` / `--password $PW` | The flag value is in argv | Use the tool's env var (`TOKEN=$SECRET some-cli`) or its stdin / `--password-stdin` |
| `bash -c "... SEC=$SECRET; curl -H \"X: $SEC\" ..."` | The whole expanded string is one process's argv | Have a child process **read the secret itself** from env or a file (a 5-line node or python script that reads `process.env` / `os.environ`), so the value never passes through argv |
| `ps -f` / `pgrep -af` / `pgrep -a` while a secret-bearing process is alive | Prints that process's full argv, secret included, into your output | Match by PID or by a **non-secret** substring, and use plain `pgrep` (no `-a` or `-f`, which echo the line) |

**Rule of thumb:** a secret may pass through **environment variables, stdin, or a file or fd** to the process that consumes it. Never through argv, and never through a query string. The safe shape is almost always "let the program that needs the secret load it directly from `.env` or env", not "have the shell interpolate it into a command".

**The lesson behind this table:** while testing an authenticated internal endpoint, a shared secret was interpolated into a `nohup bash -c '…'` string. The 64-character value sat in the process table for several minutes, and a follow-up `pgrep -af` printed part of it into the session. The fix was the safe shape above: a small dependency-free script that reads the secret from the app's `.env` via `process.env`, builds the auth header in-process, issues the request, and logs only the secret's length. If several of your services share the same header-auth pattern, give each one a script like this rather than calling them with curl.

No library can stop a secret from reaching argv, because argv is inherently observable; this is a convention, not a dependency. The tools that *enforce* the convention are secret **injectors** that pass credentials to a child as environment variables (`op run -- <cmd>`, `chamber exec`, `direnv`, `sops exec-env`, `envconsul`). For HTTP specifically, `curl --config`, `-H @file` and `--netrc` keep secrets out of argv. An injector will not stop an ad-hoc inline interpolation, though, and it adds a migration plus a new auth dependency. For a small single-operator setup built on `.env` files, the discipline above is usually enough. (Commit-time leakage is a separate vector, covered by the push gates below.)

### Never redact on the way out; assert presence instead

A redaction filter is a **guess about output you have not seen yet**. When the guess is wrong, it fails silently and open: the value prints, the pipeline exits 0, and nothing marks the failure.

Example of the failure shape:

```bash
# WRONG: the sed is a guess about the output format
docker compose config | sed -E 's/(APP_SECRET=).*/\1<redacted>/'
```

`docker compose config` emits YAML (`APP_SECRET: value`), not dotenv (`KEY=value`). The pattern matches nothing, the substitution does nothing, and the full secret prints.

The problem is not the specific regex. It is the shape: **you only learn the format by running the command, and by then it has already printed.** Every "print it but hide the value" approach has this property.

**The rule: never ask "what does this value look like". Ask "is it there".** A presence check does not depend on the output format, so it cannot fail this way:

```bash
# GOOD: proves it is set, and cannot print it even if the format changes
docker exec <container> sh -c '[ -n "$APP_SECRET" ] && echo "set (len ${#APP_SECRET})"'

# GOOD: checks that the compose file resolves without rendering values
docker compose config --quiet && echo "compose resolves, no unset vars"

# GOOD: confirm a specific key exists in a rendered config without showing it
docker compose config | grep -c '^\s*APP_SECRET:' # expect 1

# GOOD: length and fingerprint are safe to show and are usually what you actually wanted
printenv API_KEY | wc -c
printenv API_KEY | sha256sum | cut -c1-8   # compare across hosts without revealing
```

A length, a boolean, a count or a short hash answers almost every real question ("is it set?", "is it the same on both hosts?", "did the rebuild keep it?") without showing the value. If you really need the value, it is already in the file. It does not need to be in a transcript.

**If it happens anyway:**
- Stop the process.
- Do NOT repeat the values in any response.
- Tell the user immediately, giving the *names* of what leaked.
- Do not rotate on your own. Rotation breaks live services and is the user's call.
- **Hold off on any indexer or exporter that would ingest the transcript** (session search indexes, chat-log exports, auto-published posts) until the user decides.

## Never interpolate a credential into a log line, even to report presence

`${VAR:+yes}${VAR:-no}` looks like a boolean, but it is not:

- `${VAR:+yes}` gives `yes` when set
- `${VAR:-no}` gives **the value of VAR** when set, and `no` only when UNSET

So when the variable IS set, the pair prints `yes<THE ACTUAL VALUE>`. A line written to report "is this configured?" prints the secret instead. In a cron wrapper this pattern echoed two keys into a transcript, and on any partial-config run it would have written them to a persistent log file. Both keys needed rotation.

```bash
# WRONG: prints the value when set
log "key: ${API_KEY:+yes}${API_KEY:-no}"

# RIGHT: compute the boolean first
have() { [ -n "${1:-}" ] && echo yes || echo no; }
log "key: $(have "${API_KEY:-}")"
```

**Verify with a sentinel, not by eye.** The line reads correctly, so you cannot see the bug:

```bash
API_KEY="SENTINEL123" ; <the log line> | grep -q SENTINEL123 && echo "LEAKS"
```

The general rule: presence is a boolean, so compute the boolean and log that. A credential variable should never appear inside a format string.

## Where Secrets Go

Secrets live in **external .env files** outside the repository:

```
~/.config/<project-name>/.env    # per-project secrets
~/.cache/<tool>-token            # cached credentials
```

Never in:
- `config.yaml`, `config.json` or any other committed config file
- Shell scripts (no hardcoded `ssh user@1.2.3.4` commands)
- Documentation or READMEs
- Inline defaults in code (for example `HOST="${VAR:-1.2.3.4}"`)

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
HOST="35.x.x.x"

# BAD: SSH command revealing internal structure
token=$(ssh myhost 'grep TOKEN /path/to/.env')
```

## Every Repo Must Have

1. **`.gitignore`** that covers `.env`, `.env.local`, `*.pem`, `credentials.json` and `.claude/`
2. **`.env.example`** that lists the required variables with placeholder values
3. **No inline defaults that leak specifics.** Use `YOUR_VALUE`, or `:?` to require the variable

**Why `.claude/`?** `.claude/settings.json` holds agent hook configuration (curl-pipe-bash patterns, remote-exec URLs). That reveals internal architecture and is a supply-chain risk in a public repo. Any other config file with infrastructure details (repo lists, port maps, process names) should also be a gitignored file with an `.example` template.

## Sensitive Identifiers (Non-Secret Leaks)

Not every leak is a credential. Usernames, private repo names, internal hostnames and home directory paths also reveal your infrastructure layout. Keep them out of public repos, including test fixtures, JSDoc examples and documentation.

Before you make a repo public or write example code in a public repo:
1. Check your **private list of sensitive identifiers** (keep one in your private context repo, with a safe replacement for each entry)
2. Replace real usernames, paths and private project names with generic alternatives
3. Verify that every repo named in tests or docs is actually public

If you don't have such a list, use generic placeholders: `/home/user/`, `myProject`, `example.com`.

### A passing scan is not a publication decision

The identifier scan matches a **fixed list of known strings**. That makes it necessary, but nowhere near sufficient. It cannot see:

- **A file that is entirely about one specific system.** A deployment runbook for one particular host may not match a single pattern and still be unpublishable: it documents your infrastructure and is useless to anyone else.
- **A name the list does not carry.** A scan can pass every file while hooks still hardcode the operator's name in their matching regexes, or a header comment describes a past leak by naming a private community and employers.
- **A private noun that is new.** The list lags behind: it contains what has leaked before, not what is about to leak.

So run the scan, then **read what you are about to publish**. Budget time for reading, not just scanning; a curated set of files a human has read beats a large set that only a regex has cleared. A clean result means "no known-bad strings found" and nothing more. It never means "safe to publish".

Two mechanical consequences to build in:

- **Make the operator's name a variable, never a literal**, in any tool that ships to a public repo. A gate that hardcodes the person it protects leaks that person just by existing.
- **Give every gate an exemption path.** Repos legitimately contain secret-shaped strings: placeholder credentials in docs, a vendor's published example key, a scanner's own test fixture. Without a narrow allowlist these fire on every run, and a warning nobody can act on teaches people to ignore the gate. Exempt the specific line, never the pattern. Make the self-test **ignore the allowlist**, so that exempting a fixture cannot quietly turn the gate into a no-op.

### Personal source material is its own leak class

A public tool's *input data* is published exactly as widely as its code. The usual failure is committing that data because the repo's data directory is tracked by default. One audit found a public eval harness whose committed task definitions contained the personal material the tasks used: voice-matching samples taken from real correspondence, application material, and personal profile context. None of it is a credential, so no secret scan or identifier list fires on it. It is content, not a key.

Rules:

- **Voice samples, resume or application text, fixtures from your own projects, and personal profile or purchasing context belong in the private repo, always.** That holds even when a public tool needs to read them: symlink them into the public checkout, and the tool cannot tell the difference.
- **When a public repo has a directory of authored data (tasks, fixtures, corpora), default-deny it in `.gitignore` and allowlist the public entries by name** (`tasks/*` then `!tasks/<public-example>`). New entries then stay invisible to git until someone deliberately publishes them. Tracked-by-default is how the data leaked: nobody decided to publish it, it just landed where everything else landed.
- **Deleting the files does not unpublish them.** They stay in git history on the remote. Removing them needs a history rewrite (see "History Rewriting" below), which is a separate decision that needs explicit approval.

## Public repo commits are anonymous; the private repo carries the attribution

**A commit message is published exactly as widely as the diff.** It shows on the commits page, in the Atom feed, in the search index, and in every `git log` a cloner runs. Writing one is an act of publishing, so the habit of reading every line of `git diff --staged` must cover the message too.

The split applies to both docs and commit messages:

| Public repo | Private repo |
|---|---|
| The rule, stated impersonally | Who asked for it, in their exact words |
| The failure mode and how it was detected | The people, employers and rooms involved |
| The mechanism (API call, exit code, flag) | The account, sheet, channel, req id, message link |
| "A tracking sheet's source column" | Which sheet, which column |

Public text names **roles and shapes**, not **identities**: `a poster`, `one employer`, `a private community`, `<community> #<channel> (<poster>)`. That is enough for anyone to follow the rule, and the private file supplies the details when *your* environment needs to act on it. Link the two so neither is orphaned: the private file names its public counterpart, and the public text can say a private note exists without naming it.

**Never put these in a public commit (message or diff):**
- A directive quoted and attributed to a person (`<name>, <date>: "<what they said>"`). State the rule the directive produced instead. Attribution turns an ordinary preference into a published statement about a person.
- Names of anyone who is not the repo owner: posters, recruiters, hiring managers, referrers, interviewers. Third parties did not opt in to the commit log.
- Private community and channel names, and message permalinks. A workspace name plus a channel identifies a membership list.
- Employers you have applied to or interviewed with, and ATS req ids. A job search is private, and a commit log that names targets lays it out in date order.

### Every publish path, not just the commit

A repo publishes through more than `git push`. Each surface is a separate write path and needs the same rule:

| Path | Gate |
|---|---|
| Staged file content | pre-commit hook |
| Commit message | commit-msg hook |
| Pushed diff | pre-push hook |
| PR, issue and release titles and bodies, comments | a PreToolUse hook on shell commands that inspects `gh pr/issue/release` writes |
| Already-published history | a periodic retroactive exposure sweep |

`gh pr create --body "…"` posts straight to the GitHub API. No commit happens, so no commit gate ever sees it, and any automated agent that opens PRs on a public repo uses this path on every run. Keep the shared checks in one library that every gate sources, so all gates enforce one definition instead of drifting copies.

**A gate that cannot find its own library must say so.** Gates should fail open when a dependency is missing, because breaking every commit on the machine is worse than missing one check. But they must print a warning when they do. A silent fail-open looks exactly like a pass. A hook that resolves its library by an absolute path will take the fail-open branch when run from a worktree, and the gate then passes everything while its test suite reports green.

### Employer and person names: why there is no pattern for them

Third-party names, employers you are applying to, and req ids are forbidden in public repos, but they deliberately **do not** go in the blocked-identifier list. Many company names are also product names or common words (a game engine, a public repo, years of hobby posts). Global patterns for them produce a gate that fires constantly on nothing, and people learn to bypass a gate like that, so it protects nothing.

Block what can be enumerated: private community names, message permalinks, private repo names. For what cannot be enumerated, use three weaker defences that add up:

- **Generalise at write time.** The rule above. This is the one that actually works.
- **A shape check with no name list:** match the *grammar* of an attributed directive, not who it names, so it catches new people automatically.
- **Corporate email domains**, which are never ambiguous: `someone@<employer>.com` in a public repo is always a finding. A retroactive sweep for these has found employees' work addresses in a public repo months after they were committed.

**Scoping the commit-message gate.** Run the identifier-pattern check on commit messages in every repo, private or public: a message is cheap to scan and repos change visibility. Run the attribution-shape check only on public repos, since attribution is what private repos are *for*. Neither check can enumerate people and employers, because those change weekly and a pattern list will always trail them. **Generalise at write time.** The gate is a backstop for cases someone already thought of. It does not replace deciding what a sentence may say.

### Gate files through an allowlist when mirroring private to public

Any script that mirrors part of a private repo to a public one (a public-docs sync, a sanitised export) must decide what to include from an explicit **allowlist** of file paths, checked before any content screening runs. A denylist ("publish everything except these") makes every new private file public by default and relies on someone remembering to add the exclusion. An allowlist keeps every new file private until someone deliberately opts it in. The failure direction is what matters: a denylist fails by leaking, an allowlist fails by leaving out a file that should have been published. The second is recoverable on the next run; the first is not.

Make the final pre-push screen walk every file that is actually on disk in the publish target, not a git-tracked file listing. Then a new file still gets content-screened even if an earlier step forgot to stage it.

### Repo description, topics and homepage never pass through git

A repo's GitHub description, topics and homepage are published text that never goes through git, so none of the commit gates can see them. When a repo's SHAPE changes (rebuild, scope change, rename, public/private flip), treat the description as a separate artifact to update, because no gate will remind you. A stale description is the first line a visitor reads and the meta description search engines index.

```bash
gh repo view --json description,homepageUrl,repositoryTopics
```

To verify that a change landed, fetch the anonymous page's meta description as well as the API.

A related trap: making a repo private silently breaks every public link to it. Check with a visibility sweep (`gh repo view --json isPrivate` over every repo that is linked), not a liveness sweep. A private repo returns a real 404, and a liveness checker correctly calls it dead without telling you it used to work.

## AI Chat Export Files

AI chat exports (from any assistant) are a high-risk source of PII. Export files routinely contain:
- **Sidebar chat titles** on sensitive topics (medical records, financial details, legal matters)
- **Email addresses** embedded in conversation metadata
- **Personal names and identifiers** from other conversations

Never commit a raw AI chat export to any repository. If you need reference material from an AI conversation:
1. Extract only the relevant content into a new file
2. Scrub any sidebar or metadata content before committing
3. Add the export directory to `.gitignore` (for example `Reference Files/`)
4. If an agent needs the full export, store it in your private context repo

Exports whose sidebar showed medical chat titles have been committed to a public repo and had to be removed in an emergency.

## Automated Security Hooks (Pre-Commit + Pre-Push)

Every public repo MUST have both a pre-commit and a pre-push hook that scan for sensitive identifiers before code reaches the remote.

- **Pre-commit:** pipes `git diff --cached` through your identifier scanner and blocks if anything matches.
- **Pre-push:** works out the commit range being pushed, checks whether the repo is public (`gh repo view --json visibility`), and scans the full diff. This catches amended commits, rebases and cherry-picks that skipped pre-commit.

Install them with a script that can target one repo or all local repos, and set a global git template directory (`git config --global init.templateDir ~/.git-templates`) so every new clone gets the hooks automatically. When you create or clone a public repo that lacks the hooks, install them before your first commit.

**Why both:** hardcoded server credentials have survived in a public repo for months because only one repo had a pre-commit hook. Pre-push hooks on every public repo would have caught it at push time, whichever repo it happened in.

**Hooks are copies, so distribution is part of every fix.** Installed hooks live in each repo's `.git/hooks`, and the template only affects new clones. Editing the source changes nothing in existing clones. After any hook edit, reinstall to every local repo (private ones included, if the hook's behaviour depends on visibility) and verify by grepping the INSTALLED copies for a marker from the new code, not by reading the source.

**Never cache the value that decides whether a gate runs without an expiry.** If a gate blocks only on PUBLIC repos and visibility is cached forever, a repo that goes from private to public keeps a stale PRIVATE entry and the gate switches off silently. If a lookup fails, fall back to the last known value rather than UNKNOWN, and do not refresh the cache timestamp, or one transient failure marks a stale entry as fresh for another full TTL.

### A private-repo exemption in local hooks does not extend to CI

If your local hooks exempt private repos but CI runs an identifier scan on every push regardless of visibility, a direct push to `main` can pass locally and fail CI seconds later. The violating content then sits on `main`, not just on a failing PR.

**How to apply:** even in a private repo where the local hook won't block you, route changes through a branch and PR rather than pushing straight to `main`, so CI fails *before* the merge. When writing anything that touches infrastructure identifiers (SSH users, hostnames, `chown` targets), use the safe replacement terms (for example `deploy` for a server user) even in a file that is currently private. Files move onto public allowlists over time.

### The redaction catch-22

The hooks scan the full `git diff`, including removed lines. When you are *removing* a sensitive identifier, the removed line still contains it and triggers the hook, so the hook blocks the very commit that fixes the problem.

**`--no-verify` is acceptable only when all of these are true:**
1. The commit is purely a security redaction (removing or replacing sensitive identifiers)
2. The removed lines are the only hook violations (no new identifiers are being added)
3. The commit message states why the hook was bypassed (for example "Security remediation: --no-verify used because pre-commit hook flags the removal lines")

### A blocking gate needs a write-time counterpart

A gate that only BLOCKS, with nothing that REDACTS at write time, does not prevent leaks. It turns them into a growing pile of files that can never be committed: generated content keeps adding new blocked files every session. Three failure modes have to be fixed together:

1. **No redactor.** The scanner decides what is blocked, but nothing decides what to replace it WITH. Build a redactor that reads the same identifier list as the scanner, so the two cannot drift into "redacted but still blocked". An invariant worth testing: every blocked pattern has a replacement entry.
2. **Swallowed failure.** `git commit ... 2>/dev/null || true` throws away every gate rejection, so the backlog grows where nobody can see it. A gated write must log its rejection somewhere a human or agent will see it.
3. **Shared index.** `git add` followed by a bare `git commit` lets one dirty file block every other session committing in the same checkout. Use `git add -- <path>` then `git commit -- <path>`. A path-limited commit builds a temporary index, so the pre-commit hook sees only that path, and a peer's work is neither swept in nor blocking.

Two corollaries:
- An allowlist file (for example `.security-scan-allow`) is itself scanned. If you explain an exemption by naming the other blocked identifiers, the allowlist becomes uncommittable. Describe them ("its hostname, IP and deploy paths"); do not name them.
- Humans read replacement values in published prose. Use a realistic generic value such as `/var/www/app`, not a "(see private notes)" placeholder.

## Pre-Commit Checklist (Manual Fallback)

When the automated hook isn't installed, check these before committing to any public repo:

1. `grep -rn 'ssh.*@\|BEGIN.*KEY\|api.key\|webhook' .` finds no secrets in staged files
2. No IP addresses in code: `grep -rn '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' .`
3. No absolute paths to home directories
4. No private repo names or usernames in test fixtures, docs or comments (check against your private identifier list)
5. `.gitignore` covers `.env*` files
6. Config files use environment variables, not hardcoded values
7. `git remote -v` shows no credentials embedded in remote URLs (see below)

## Credentials in Git Remote URLs

An HTTPS remote with an embedded PAT (`https://<token>@github.com/user/repo.git`) stores the token in plaintext in `.git/config`. It is visible in `git remote -v`, in shell history, and to any process that reads the config.

**Correct approaches:**
- Use SSH remotes: `git remote set-url origin git@github.com:user/repo.git`
- Or use a git credential helper, with no token in the URL

**If one is already set:** rotate the PAT immediately (it has already been exposed), then reset the remote with `git remote set-url origin git@github.com:user/repo.git`.

**How it happens:** `git clone https://<token>@github.com/...` writes the token into `.git/config`, and automation that sets remotes directly does the same. Run `git remote -v` on every clone, including servers, before you call a repo clean.

## Architecture Documentation

When you document internal systems in a public repo:
- Describe the **pattern** (for example "reverse SSH tunnel to local machine"), not the **specifics** (for example "ssh -p 2222 user@1.2.3.4")
- Use generic terms such as "cloud VM", "local machine" and "the bot", not hostnames or IPs
- Keep incident write-ups focused on the **lesson**, not the infrastructure layout
- If you need the specifics, put them in a private repo or local notes

## Infrastructure Overshare in Context Files

`context.md`, `CLAUDE.md` and deploy scripts in public repos must NOT include:
- **Server filesystem paths** (`/var/www/...`, `/opt/...`, `/home/deploy/...`)
- **Process-manager process names and port assignments** (together they map your whole service architecture)
- **Internal API endpoint URLs** (for example `https://domain/api/internal-service/`)
- **SSH aliases or server connection patterns** (for example `ssh myvm 'grep TOKEN ...'`)
- **Production health-check URLs** with the full domain and path
- **References to private companion repos** by name
- **Process-to-repo mappings** (they reveal which repos power which services)

**Instead:** write a pointer such as "deploy details: see the infrastructure notes in your private context repo". Scripts that need these values at runtime should read them from environment variables guarded with `:?` (fail loudly if unset) or from files in the private repo.

**Common violations in deploy scripts:**
```bash
# BAD: Hardcoded paths and health check URLs
cd /opt/myservice
curl -sf https://mydomain.com/myservice/ > /dev/null

# GOOD: Externalized via env vars
DEPLOY_DIR="${DEPLOY_DIR:-$(cd "$(dirname "$0")" && pwd)}"
cd "$DEPLOY_DIR"
HEALTH_URL="${HEALTH_URL:-${APP_URL:-http://localhost:8080}/}"
curl -sf "$HEALTH_URL" > /dev/null
```

**Common violations in context.md:**
```markdown
# BAD:
- Deploy: example.com/myapp via Apache ProxyPass to localhost:8080
- Process: myapp (id 4)
- Port: 8080 (production), 5000 (dev)

# GOOD:
- Deploy details: see the infrastructure notes in your private context repo (myapp row)
```

## History Rewriting: Techniques and Collateral Damage

### git-filter-repo path gotcha

When installed with pip, `git-filter-repo` may land in a directory that is not on `$PATH` (commonly `~/.local/bin`). In that case `git filter-repo` fails with "not a git command". Either add the directory to `PATH` or call the binary directly:

```bash
which git-filter-repo || ls ~/.local/bin/git-filter-repo
~/.local/bin/git-filter-repo --invert-paths --path <file> --force
```

### Email-only rewrites with mailmap

To change commit author and committer emails without touching file content (for example, removing personal emails from a public repo's history), use `--mailmap`:

```bash
# 1. Unshallow first: filter-repo refuses to run on shallow clones
git fetch --unshallow 2>/dev/null || true

# 2. Create a mailmap file
echo "Name <new@email.com> <old@email.com>" > /tmp/mailmap

# 3. Rewrite history (changes metadata only, not file content)
git filter-repo --mailmap /tmp/mailmap --force
```

Because this does not touch file content, the risk of collateral damage is minimal compared to `--replace-text`.

### Collateral damage from content rewrites

`git filter-repo` replaces strings across **all commits, including the current working tree**. A replacement that is too broad does collateral damage:

- A replacement for `/var/www/html` also hits `.env.example` defaults, inline comments and config fallbacks, even though that path is a standard web-server default and not a secret.
- A replacement for a username inside paths (for example `/home/someuser/`) breaks every script that references that path, even scripts that were otherwise fine.

**After any history rewrite:**
1. Diff the working tree against what you expect. `git diff HEAD` should be empty, but also look for `REDACTED_` artifacts in places that held no secret.
2. Run every script that changed. Syntax checks (`bash -n`) catch parse errors but not broken runtime behaviour.
3. Check that gitignored files (`.env`, caches, state files) survived. `git reset --hard` and `git filter-repo` both wipe untracked and ignored files, so restore them.
4. Verify on every machine that has a clone. A hard reset on a server to match the rewritten remote wipes its gitignored `.env` files too.

**Scope replacements narrowly.** Replace the full string (for example the complete webhook URL), not a substring that also appears in innocent places (such as a username that is part of standard paths).

## Push-Forbidden Archive Repos

Some local repos are deliberately local-only archives: backups taken before sanitization, forensic copies, or experimental trees whose history must never reach a remote. They often carry a `CLAUDE.md` note like "NEVER PUSH" or "local-only archive", yet their `origin` remote may still point at a live GitHub repo.

**The trap:** a session applies one fix to "all copies" of a file across several repos, archive included, and pushes. The only thing that can stop the archive's unsanitized history from reaching a public remote is luck, such as a push rejection that happens for unrelated reasons. A note in a file is not a safety mechanism.

**Required when you designate a repo as push-forbidden:**
```bash
# Immediately after writing "NEVER PUSH" in CLAUDE.md:
git remote remove origin
# Verify: should produce no output
git remote -v
```

**Before touching any unfamiliar repo:**
```bash
grep -i "never push\|push.forbidden\|archive\|local.only" CLAUDE.md
# If anything matches: do NOT push from this repo under any circumstances
```

Disconnecting the remote but keeping its name is not enough, because a remote still listed in `git remote -v` creates false confidence. Remove it entirely, so an accidental push fails at once with "no remote configured" instead of silently landing on a live repo.

## When a Secret Is Accidentally Committed

1. **Rotate immediately.** The secret is compromised the moment it is pushed.
2. **Rewrite history** with `git filter-repo` to remove it from all commits.
3. **Force-push** the rewritten history (see the scoping rules below).
4. **Verify the rewrite:** `git log --all -p | grep <secret>` should return 0 matches.
5. **Check PR refs:** run `git ls-remote origin 'refs/pull/*/head'` and see the next section.
6. **Check for collateral:** grep the working tree for `REDACTED_` and fix any unintended replacements.
7. **Restore gitignored files.** History rewrites and hard resets wipe `.env` files, caches and state files, so put them back on every machine.
8. **Re-verify functionality.** Run every affected script on every machine; syntax checks alone are not enough.
9. **Check other GitHub surfaces:** PRs, issues and cached pages may still show the secret.

### A force-push does not purge GitHub: PRs keep the old history fetchable

GitHub keeps every PR's commits reachable through its own `refs/pull/<N>/head` refs, whatever happens to the branch that fed them. `git filter-repo` plus a force-push rewrites `refs/heads/*`, but every `refs/pull/*` ref still points at the old commits. GitHub serves them to anyone who fetches by SHA or ref, indefinitely. On a repo that had already been scrubbed and force-pushed, `git fetch origin 'refs/pull/*/head'` still downloaded the pre-scrub commits weeks later.

**Repo owners cannot delete PR refs themselves**; no git command or repo setting does it. There are only two remedies:
- A GitHub Support sensitive-data-removal request.
- Deleting and recreating the repository, which purges every `refs/pull/*` and leaves only the current branch refs. You lose PR and issue metadata and numbering (plus stars, forks, watchers and webhooks, if any). Restore the description, topics and homepage afterwards, since they live in repo metadata, not git history.

**How to apply:** after any rewrite meant to remove a secret, run `git ls-remote origin 'refs/pull/*/head'` (or `git fetch origin 'refs/pull/*/head' && git log --all -p | grep <secret>`) to see whether any PR ever carried the sensitive commit. If none did, the force-push is enough. If one did, the force-push alone does not fix it. Decide up front whether losing the metadata through delete-and-recreate is acceptable, rather than discovering the leftover exposure later.

### Scope the force-push: automation may treat rewritten branches as new work

A rewrite touches every branch in the repo. If an auto-merge bot opens and merges PRs from pushes to non-default branches, force-pushing every rewritten branch makes it re-merge stale side branches (old dependency-bot branches and the like) as if they were new commits.

**How to apply:**
- Force-push only the default branch after a rewrite, scoped with `--force-with-lease=<ref>:<pre-rewrite-sha>`.
- For stale side branches, do not force-push the rewritten copy. Archive it as a `git bundle` in your private repo, then delete the branch on the remote.
- Move every other clone (workstation, servers, any standby host) to its rewritten twin using filter-repo's commit-map and `git reset --keep <new-sha>`, not by pulling the new tip. That way the rewrite never doubles as a deploy.
- Verify from a fresh `git clone`, which is what a stranger gets. Then list the PR refs that still hold the pre-rewrite content, for a GitHub Support request.
