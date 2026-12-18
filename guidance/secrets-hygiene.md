<!-- Load when: secret rotation, history rewrite, detection patterns -->
# Secrets Hygiene

Rules for handling secrets, credentials, and infrastructure details in code, especially in public repositories.

## The Core Rule

**Never commit secrets, infrastructure specifics, or internal paths to a repository that is public or could become public.** This includes:
- API keys, tokens, webhook URLs
- IP addresses, hostnames, SSH aliases
- Internal directory paths (home directories, deploy paths)
- SSH commands that reveal server structure
- Architecture docs with specific IPs, ports, or usernames

## Never Echo Secrets to Conversation Output

When you read credential files (your private context repo, `.env`, etc.), confirm you found them by name but **never include actual values in your response text**. Refer to credentials by variable name only (for example, "Got the API credentials from the project's .env"). The user already knows the values, and echoing them to chat creates needless exposure in conversation logs and exports.

**Why:** Credentials belong in files and env vars. Chat output gets logged, exported, and sometimes shared. Echoing a value is a habit violation, not a theoretical risk.

### The leak usually arrives sideways, not from a deliberate `echo`

Nobody sets out to print a credential. The rule above is easy to follow for *intentional* output and useless against the indirect paths. **Never run any of these against a script that sources an env file** (`. ~/.env`, `source .env`, `set -a; . <file>`):

| Never | Why it leaks | Instead |
|---|---|---|
| `bash -x script.sh` / `set -x` | xtrace prints **every expansion**, so `. ~/.env` dumps the whole file, variable by variable, with values | `bash -n` for syntax; add explicit `echo` checkpoints; trace only the section after unsetting secrets |
| `set -v` | Prints each line as read, including the sourced file | same |
| `env` / `printenv` / `declare -p` / `set` with no args | Dumps the entire environment after sourcing | `printenv VAR_NAME >/dev/null; echo "VAR_NAME set: $?"` |
| `caller \|& tee log` on a sourcing script | Trace lands in a file that later gets read back into context | Redirect trace to a file you never `cat` |
| Any command that renders config: `docker compose config`, `kubectl get -o yaml`, `pm2 env <id>`, `systemctl show`, `terraform plan` | Resolves and prints every variable it was given, including those interpolated from `.env` | Assert presence, never render: see the rule below |
| `sed -n A,Bp` / `cat` / `grep -A N` on a config file that holds secrets INLINE (web-server vhosts with OIDC/OAuth client secrets and crypto passphrases, nginx, `.env`, compose files) | The secret lines sit between the lines you wanted, and a range or context window prints them too. Transcript scrubbers usually key on `KEY=value`, so space-separated directives (`SomeSecret value`) can slip past them | `grep -n` for the exact directive you need, or pipe through `grep -viE 'secret\|passphrase\|password\|token\|key'` before printing; read a range only after confirming it holds no credential directive |

The typical failure: a debug run of `bash -x` on a script that starts with `set -a; . ~/.env; set +a` prints every credential in the file straight into the transcript, even when the bug being chased is somewhere else entirely. The cost is a full rotation cycle, plus secrets sitting in a session log that any indexer would ingest next.

### A secret in a command's argv is world-readable: never put one there

A process's argument vector is not private. On Linux any user can read `/proc/<pid>/cmdline`, and `ps -ef` / `pgrep -af` / `top -c` / `htop` all render the full command line. So the moment a secret appears as a command *argument* it is exposed to every process on the box for the life of that process, and a later `ps`/`pgrep -af` **prints it straight into the transcript**, a second leak on top of the first. This bites through paths that look nothing like `echo`:

| Never | Why it leaks | Instead |
|---|---|---|
| `curl -H "X-Secret: $TOKEN" …` | The header value is in curl's argv | `curl -H @headerfile`, `curl --config <file>`, or `--netrc`: the credential lives in a file/fd, not argv |
| `some-cli --token=$SECRET` / `--password $PW` | Flag value is in argv | Use the tool's env var (`TOKEN=$SECRET some-cli`) or its stdin/`--password-stdin` |
| `bash -c "... SEC=$SECRET; curl -H \"X: $SEC\" ..."` | The whole expanded string is one process's argv | Have a child **read the secret itself** from env or a file (a 5-line node/python script that reads `process.env`/`os.environ`), so the value never transits argv |
| `ps -f` / `pgrep -af` / `pgrep -a` while a secret-bearing process is alive | Prints that process's full argv, secret included, into your output | Match by PID or a **non-secret** substring, and use plain `pgrep` (no `-a`/`-f` that echoes the line) |

**Rule of thumb:** a secret may pass to the process that consumes it through **environment variables, stdin, or a file/fd**, never through argv and never through a query string. The safe shape is almost always "let the program that needs the secret load it directly from `.env`/env," not "have the shell interpolate it into a command."

For repeated authenticated calls (for example, testing an internal endpoint guarded by a shared-secret header), write a small dependency-free script that reads the secret from the app's `.env`, builds the auth header in-process, and logs only the secret's length. There is **no library that prevents a secret from reaching argv**; argv is inherently observable, so this is a convention. Tools that *enforce* it are secret **injectors** that hand credentials to a child as environment variables (1Password `op run -- <cmd>`, `chamber exec`, `direnv`, `sops exec-env`, Vault `envconsul`). For a small single-operator setup with `.env` files, an injector is usually not worth the migration and new auth dependency, and it would not stop an ad-hoc inline interpolation anyway; the convention is what matters. For HTTP specifically, `curl --config`/`-H @file`/`--netrc` keep secrets out of argv. (Commit-time leakage is a separate vector, covered by the hooks below.)

### Never redact on the way out; assert presence instead

A redaction filter is a **guess about output you have not seen yet**, and when the guess is wrong it fails silently and open. The value prints, the pipeline exits 0, and nothing marks the failure.

Example of the failure:

```bash
# WRONG: the sed is a guess about the output format
docker compose config | sed -E 's/(SHARED_SECRET=).*/\1<redacted>/'
```

`docker compose config` emits YAML (`SHARED_SECRET: value`), not dotenv (`KEY=value`). The pattern matches nothing, the substitution is a no-op, and the full secret prints into the transcript.

The bug is not the specific regex. It is the shape: **the only way to know the format is to run the command, and by then it has already printed.** Any "print it but hide the value" approach has this property.

**The rule: never ask "what does this value look like". Ask "is it there".** A presence check is format-independent, so it cannot fail this way:

```bash
# GOOD: proves it is set, and cannot print it even if the format changes
docker exec <container> sh -c '[ -n "$SHARED_SECRET" ] && echo "set (len ${#SHARED_SECRET})"'

# GOOD: same idea for a compose file, checks resolution without rendering values
docker compose config --quiet && echo "compose resolves, no unset vars"

# GOOD: confirm a specific key exists in a rendered config without showing it
docker compose config | grep -c '^\s*SHARED_SECRET:' # expect 1

# GOOD: length and fingerprint are safe to show and are usually what you actually wanted
printenv API_KEY | wc -c
printenv API_KEY | sha256sum | cut -c1-8   # compare across hosts without revealing
```

A length, a boolean, a count, or a short hash answers essentially every real question ("is it set", "is it the same on both hosts", "did the rebuild keep it") without the value. If you genuinely need the value, you already have it in the file; you do not need it in a transcript.

**If it happens anyway:** stop the process, do NOT repeat the values in any response, tell the user immediately with the *names* of what leaked, do not rotate unilaterally (it breaks live services and is the user's call), and **hold off on any indexer or exporter that would ingest the transcript** (session search indexes, chat-log exports, auto-published posts) until they decide.

### Never interpolate a credential into a log line, even to report presence

`${VAR:+yes}${VAR:-no}` looks like a boolean and is not:

- `${VAR:+yes}` → `yes` when set
- `${VAR:-no}` → **the value of VAR** when set; `no` only when UNSET

So when the variable IS set, the pair prints `yes<THE ACTUAL VALUE>`. Written to report "is this configured?", it prints the secret, and in a wrapper script it also writes the secret into any persistent log file.

```bash
# WRONG: prints the value when set
log "key: ${API_KEY:+yes}${API_KEY:-no}"

# RIGHT: compute the boolean first
have() { [ -n "${1:-}" ] && echo yes || echo no; }
log "key: $(have "${API_KEY:-}")"
```

**Verify with a sentinel, not by eye.** The bug is invisible on a line that reads correctly:

```bash
API_KEY="SENTINEL123" ; <the log line> | grep -q SENTINEL123 && echo "LEAKS"
```

This generalises: presence is a boolean, so compute the boolean and log that. A credential variable should never appear inside a format string at all.

## Where Secrets Go

Secrets live in **external .env files** outside the repository:

```
~/.config/<project-name>/.env    # per-project secrets
~/.cache/<tool>-token            # cached credentials
```

Never in:
- `config.yaml`, `config.json`, or any committed config file
- Shell scripts (no hardcoded `ssh user@1.2.3.4` commands)
- Documentation or READMEs
- Inline defaults in code (e.g., `HOST="${VAR:-1.2.3.4}"`)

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

1. **`.gitignore`**: includes `.env`, `.env.local`, `*.pem`, `credentials.json`, `.claude/`
2. **`.env.example`**: documents required variables with placeholder values
3. **No inline defaults that leak specifics**: use `YOUR_VALUE` or `:?` to require the var

**Why `.claude/`?** `.claude/settings.json` contains agent hook configurations (curl-pipe-bash patterns, remote-exec URLs) that reveal internal architecture and are a supply-chain risk in public repos. When this leaks in one repo it is usually systemic, so audit and fix it across every repo at once. Any config file carrying infrastructure details (repo lists, port maps, process names) should likewise be gitignored with an `.example` template committed instead.

## Sensitive Identifiers (Non-Secret Leaks)

Not all leaks are credentials. Usernames, private repo names, internal hostnames, and home directory paths also reveal infrastructure layout and should not appear in public repos, including in test fixtures, JSDoc examples, and documentation.

Before making a repo public or writing example code in a public repo:
1. Check your **private identifier list** (kept in your private context repo) for identifiers that must be sanitized
2. Replace real usernames, paths, and private project names with generic alternatives
3. Verify that repo names referenced in tests/docs are actually public

Keep that list as a table of every known private identifier and its safe replacement. Without one, use generic placeholders: `/home/user/`, `myProject`, `example.com`. Use the replacement terms even in currently-private files: files move onto publish lists over time, and identifier-adjacent recipes (SSH users, hostnames, `chown` targets) are exactly what trips a scan later.

### A passing scan is not a publication decision

An identifier scan matches a **fixed list of known strings**. That makes it necessary and nowhere near sufficient. It cannot see:

- **A file that is entirely about one specific system.** A deployment runbook for one particular host need not match a single pattern, and it is still unpublishable: it documents your infrastructure and is useless to anyone else.
- **A name the list does not carry.** A scan can pass every file while hooks hardcode the operator's name in their matching regexes, or a header comment describes a past leak by naming a private community and two employers.
- **A private noun that is new.** The list is a lagging indicator: it contains what has leaked before, not what is about to.

So run the scan, and then **read what you are about to publish**. Budget for reading, not just scanning; a curated set of files a human has read beats a large set only a regex has cleared. Treat a scan result as "no known-bad strings found", which is exactly what it is, never as "safe to publish".

Two mechanical consequences worth building in:

- **Make the operator's name a variable, never a literal**, in any tool that ships to a public repo. A gate that hardcodes who it is protecting leaks that person by existing.
- **A gate needs an exemption path.** Repos legitimately contain secret-shaped strings: placeholder credentials in docs, a vendor's published example key, a scanner's own test fixture. Without a narrow allowlist those fire every run, and a warning nobody can act on trains people to ignore the gate. Exempt the specific line, never the pattern, and make the self-test **ignore the allowlist** so that exempting a fixture cannot silently turn the gate into a no-op.

### Personal source material is its own leak class

A public tool's *input data* is published exactly as widely as its code, and the failure mode is committing that data because the repo's data directory defaults to tracked. A public eval harness, for example, can end up carrying as committed task definitions the personal material its tasks consume: voice-matching samples drawn from real correspondence, application material, personal profile context. None of it is a credential; no secret scan or identifier list fires on it, because it is content, not a key.

Rules that follow:

- **Voice samples, resume/application text, own-project fixtures, and personal profile or purchasing context live in the private repo, full stop**, even when a public tool needs to read them. Symlink them into the public checkout; the tool cannot tell the difference.
- **When a public repo has a directory whose entries are authored data (tasks, fixtures, corpora), default-deny it in `.gitignore` and allowlist the public entries by name** (`tasks/*` then `!tasks/<public-example>`). A new entry is then invisible to git until publishing it is a deliberate act. Tracked-by-default is how this data leaks: nobody decides to publish it, it just lands where everything else lands.
- **Deleting the files does not unpublish them.** They remain in git history on the remote; removal needs a history rewrite (see "History Rewriting" below), which is a separate, explicitly approved decision.

## Public repo commits are anonymous; the private repo carries the attribution

**A commit message is published exactly as widely as the diff.** It is on the commits page, in the Atom feed, in the search index, and in every `git log` a cloner runs. Writing one is a publishing act, and the audit habit ("read every line of `git diff --staged`") has to cover the message too.

The split, which applies to guidance files and commit messages alike:

| Public repo | Your private context repo |
|---|---|
| The rule, stated impersonally | Who asked for it, and their exact words |
| The failure mode and how it was detected | The people, employers, and rooms involved |
| The mechanism (API call, exit code, flag) | The account, sheet, channel, req id, message link |
| "A tracking sheet's source column" | Which sheet, which column |

Public text names **roles and shapes**, not **identities**: `a poster`, `one employer`, `a private community`, `<community> #<channel> (<poster>)`. That is enough for the rule to be followable by anyone; the private file supplies the lookup when your environment needs to act on it. Link the two so neither is orphaned: the private file names its public counterpart, and the public side may point at "your private context repo" generically.

**What must never reach a public commit (message or diff):**
- A directive quoted and attributed: `<name>, <date>: "<what they said>"`. State the rule the directive produced. Attribution is what turns an ordinary preference into a published statement about a person.
- Names of individuals who are not the repo owner: posters, recruiters, hiring managers, referrers, interviewers. Third parties did not opt into the commit log.
- Private community and channel names, and message permalinks. A workspace name plus a channel identifies a membership list.
- Employers the owner has applied to or interviewed with, and ATS req ids. A job search is private; a commit log that names targets reconstructs it in date order.

### Every publish path, not just the commit

A repo publishes through more surfaces than `git push`, and each one is a separate write path that needs the same rule:

| Path | Gate |
|---|---|
| Staged file content | pre-commit hook |
| Commit message | commit-msg hook |
| Pushed diff | pre-push hook |
| PR/issue/release title and body, comments | an agent PreToolUse hook on Bash that inspects `gh pr/issue/release` commands |
| Repo description, topics, homepage | nothing automatic: manual check (below) |
| Already-published history | a periodic retroactive sweep script |

`gh pr create --body "…"` posts straight to the GitHub API. No commit happens, so no commit gate ever sees it, and any automation that opens PRs on a public repo publishes through this path on every run. Put the shared checks in one library sourced by every gate, so all of them enforce one definition rather than drifting copies.

**A gate that cannot find its own library must say so.** Gates should fail open when their library or scanner is missing, because breaking every commit on the machine is worse than missing one check, but they must print a warning when they do. A silent fail-open is indistinguishable from a pass. Two ways this happens without anyone noticing: a refactor that breaks the library lookup, and a hook that resolves its library by absolute path and so takes the fail-open branch whenever it runs from a git worktree (while the test suite reports green).

### Repo description, topics, and homepage never pass through git

A repo's GitHub description, topics, and homepage are published text that no commit gate can see: pre-commit scans content, commit-msg scans the message, pre-push scans the diff, and none sees a field set through the API or web UI. They also go stale: after a rebuild, the description can keep advertising the design that was thrown out, and that string is the first line a visitor reads and the `meta name=description` search engines index.

When a repo's SHAPE changes (rebuild, scope change, rename, public/private flip), treat the description as a separate artifact to update. Check with `gh repo view --json description,homepageUrl,repositoryTopics`, and verify a change landed by fetching the anonymous page's meta description, not just the API.

Sibling: a repo going private silently breaks every public link to it. Check with a visibility sweep (`gh repo view --json isPrivate` over everything linked), not a liveness sweep: a private repo returns a real 404 that a liveness checker correctly calls dead without telling you it used to work.

### Employer and person names: why there is no pattern for them

Third-party names, employers under application, and req ids are forbidden in public repos but should **not** be on the blocked-identifier list. Many company names are also product names, engine names, or public repo names, and appear legitimately all over unrelated content. Adding them as global patterns produces a gate that fires constantly on nothing, and a gate people learn to bypass protects nothing.

What is enumerable gets blocked: private community names, message permalinks, private repo names. What is not enumerable gets three weaker defences that add up:

- **Write-time generalisation.** The rule above. This is the one that actually works.
- **A shape check with no name list** that matches the *grammar* of an attributed directive, not who is named in it, so it catches new people automatically. Run it on public repos only; attribution is exactly what private repos are for.
- **Corporate email domains**, which have no ambiguity: `someone@<employer>.com` in a public repo is always a finding. A retroactive sweep for these routinely finds things the hooks never could, such as a committed email with employees' work addresses sitting in a public portfolio repo for months.

Identifier-pattern checks on commit messages can reasonably run on every repo regardless of visibility (a message is cheap to keep clean), while the attribution-shape check runs on public repos only. Neither can enumerate people and employers: those change weekly and a pattern list will always trail them. **Generalise at write time.** The gate is a backstop for cases someone already thought of, not a substitute for deciding what the sentence is allowed to say.

### A publish/mirror pipeline must gate files through an allowlist, not a denylist

Any script that mirrors a subset of a private repo's files to a public one (a public-docs sync, a sanitized export) must decide inclusion by an explicit allowlist of file paths, checked before any content screening runs. A denylist ("publish everything except these") makes every new private file public by default and relies on someone remembering to add the exclusion; an allowlist makes every new file private by default until someone deliberately opts it in. The failure directions differ: a denylist fails as a leak, which is not recoverable; an allowlist fails as a file that should have published and didn't, which is fixed next run.

The final pre-push screen should walk every file actually on disk in the publish target rather than trusting a git-tracked-files listing, so a newly allowlisted file still gets content-screened even if an earlier step forgot to stage it.

### A blocking gate with no write-time counterpart guarantees a backlog of unpublishable files

A secret/identifier gate that only BLOCKS, with nothing that REDACTS at write time, does not prevent leaks: it converts them into a growing pile of files that can never be committed, while the generator keeps adding more. Three failure modes, all of which have to be fixed together:

1. **No redactor.** The scanner decides what is blocked but nothing decides what to replace it WITH. Fix: a redaction script that reads the same identifier list as the scanner, so the gate and the redactor cannot drift into "redacted but still blocked". Invariant worth testing: every blocked pattern has a replacement entry.
2. **Swallowed failure.** A generator that runs `git commit ... 2>/dev/null || true` discards every gate rejection, so the backlog grows invisibly. A gated write must log its rejection somewhere a human or agent will see it.
3. **Shared index.** `git add` followed by a bare `git commit` means one dirty file blocks every other session committing in the same checkout. Fix: `git add -- <path>` then `git commit -- <path>`. A path-limited commit builds a temporary index, so the pre-commit hook sees only that path and a peer's work is neither swept in nor blocking.

Corollary for allowlists: an exemption file (e.g. `.security-scan-allow`) is itself scanned. Explaining an exemption by naming the other blocked identifiers makes the allowlist uncommittable. Describe them ("its hostname, IP and deploy paths"), do not name them.

Corollary for redaction targets: replacement values are read by humans in published prose. Use a realistic placeholder like `/var/www/app`, not a meta-note like "(see private notes)".

## AI Chat Export Files

AI chat exports (Gemini, ChatGPT, Claude) are a high-risk PII vector. Export files routinely contain:
- **Sidebar chat titles** with sensitive topics (medical records, financial details, legal matters)
- **Email addresses** embedded in conversation metadata
- **Personal names and identifiers** from prior conversations

Never commit raw AI chat exports to any repository. If reference material from an AI conversation is needed:
1. Extract only the relevant content into a new file
2. Scrub any sidebar/metadata content before committing
3. Add the export directory to `.gitignore` (e.g., `Reference Files/`)
4. If the full export is needed for agent access, store it in your private context repo

Exports committed to a public repo with sensitive sidebar titles require emergency removal plus a history rewrite; prevention is far cheaper.

## Automated Security Hooks (Pre-Commit + Pre-Push)

All public repos MUST have both pre-commit and pre-push hooks installed. These scan for sensitive identifiers before code reaches the remote.

### How They Work

- **Pre-commit:** pipes `git diff --cached` through your identifier scanner. Blocks if any sensitive identifier is found.
- **Pre-push:** determines the commit range being pushed, checks whether the repo is public (via `gh repo view --json isPrivate`), and scans the full diff. Catches amended commits, rebases, and cherry-picks that bypassed pre-commit.

Pre-commit alone is not enough: hardcoded credentials can survive in a public repo for months because the one repo with a hook was not the one where the leak happened. A pre-push hook on every public repo catches it at push time regardless of which repo it is.

### Installation

Install both hooks per repo (copy into `.git/hooks/` and `chmod +x`), and set a global template so every new clone gets them:

```bash
mkdir -p ~/.git-templates/hooks
cp pre-commit pre-push ~/.git-templates/hooks/
git config --global init.templateDir ~/.git-templates
```

Hooks in `.git/hooks` are **copies**. Editing the source changes nothing in existing clones. After any hook edit, reinstall to every local repo (private ones included, if the hook has visibility-dependent behaviour) and verify by grepping the INSTALLED copies for a marker from the new code, not by reading the source.

**For agents:** when creating a new public repo or cloning one that lacks hooks, install them before the first commit.

### Gate design pitfalls

- **Do not cache the value that decides whether a gate runs without an expiry.** If a gate blocks only on PUBLIC repos and visibility is cached forever, a repo flipped private to public keeps a stale PRIVATE entry and the gate silently switches off. On lookup failure, fall back to the last known value rather than UNKNOWN, and do NOT refresh the cache mtime, or one transient failure marks a stale entry fresh for another full TTL.
- **Read the whole message-emitting path before debugging detection.** A gate can detect correctly and still print a hardcoded wrong conclusion a few lines later. The root cause is usually duplicated inline logic that drifted from the shared library; delete the copies rather than fixing them in parallel.
- **Stub external binaries in tests.** Restricting `PATH` to simulate a missing `gh` does nothing if `gh` lives in `/usr/bin`, and real API calls make the suite flaky. Confirm every new assertion FAILS against the pre-fix code; a test that passes on both versions proves nothing.

### A private-repo local-hook exemption does not extend to CI

If local hooks exempt private repos but a CI identifier-scan workflow runs on every push regardless of visibility, a direct push to `main` passes locally and then fails in CI, leaving the violating content live on `main` until someone notices.

**How to apply:** even on a private repo where the local hook will not block you, route changes through a branch + PR rather than pushing straight to `main`, so CI fails *before* merge. Check `gh run list --branch main` after any direct push you could not avoid.

### Redaction commits trip the hook that demands them

Hooks scan the full `git diff`, including removed lines. When you are *removing* a sensitive identifier, the removed line still contains it and triggers the hook: the hook blocks the very commit that fixes the problem.

**`--no-verify` is acceptable** only when all of these are true:
1. The commit is purely a security redaction (removing or replacing sensitive identifiers)
2. The removed lines are the only hook violations (no new identifiers being added)
3. The commit message explicitly states the bypass reason (e.g., "Security remediation: --no-verify used because pre-commit hook flags the removal lines")

## Pre-Commit Checklist (Manual Fallback)

When the automated hook is not installed, verify before committing to any public repo:

1. `grep -rn 'ssh.*@\|BEGIN.*KEY\|api.key\|webhook' .`: no secrets in staged files
2. No IP addresses in code (check: `grep -rn '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' .`)
3. No absolute paths to home directories
4. No private repo names or usernames in test fixtures, docs, or comments (check against your private identifier list)
5. `.gitignore` covers `.env*` files
6. Config files use environment variables, not hardcoded values
7. `git remote -v`: no credentials embedded in remote URLs (see below)

## Credentials in Git Remote URLs

An HTTPS remote with an embedded PAT (`https://<token>@github.com/user/repo.git`) stores the token in `.git/config` in plaintext, visible in `git remote -v`, shell history, and any process that reads the config.

**Correct approaches:**
- Use SSH remotes: `git remote set-url origin git@github.com:user/repo.git`
- Or use a git credential helper, with no token in the URL

**If already set:** rotate the PAT immediately (it was already exposed), then re-set the remote: `git remote set-url origin git@github.com:user/repo.git`

**How it happens:** `git clone https://<token>@github.com/...` bakes the token into `.git/config`; automation that sets remotes directly (common on servers) does the same. Check all remotes with `git remote -v` on every host before considering a repo "clean."

## Architecture Documentation

When documenting internal systems in a public repo:
- Describe the **pattern** (e.g., "reverse SSH tunnel to local machine"), not the **specifics** (e.g., "ssh -p 2222 user@1.2.3.4")
- Use generic terms: "cloud VM", "local machine", "the bot", not hostnames or IPs
- Keep incident details focused on the **lesson**, not the infrastructure layout
- If specifics are needed, put them in a private repo or local notes

## Infrastructure Overshare in Context Files

`context.md`, `CLAUDE.md`, and deploy scripts in public repos must NOT include:
- **Server filesystem paths** (`/var/www/...`, `/opt/...`, `/home/deploy/...`)
- **Process manager names and port assignments** (maps the full service architecture)
- **Internal API endpoint URLs** (e.g., `https://domain/api/internal-service/`)
- **SSH aliases or connection patterns** (e.g., `ssh myvm 'grep TOKEN ...'`)
- **Production health check URLs** with full domain+path
- **References to private companion repos** by name (e.g., `project-private/`)
- **Process-to-repo mappings** (reveals which repos power which services)

**Instead:** point to an infrastructure file in your private context repo. For scripts that need these values at runtime, use environment variables with `:?` guards (fail loudly if unset) or source them from private files.

**Common violation patterns in deploy scripts:**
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

**Common violation patterns in context.md:**
```markdown
# BAD:
- Deploy: example.com/myapp via Apache ProxyPass to localhost:8080
- Process: myapp (id 4)
- Port: 8080 (production), 5000 (dev)

# GOOD:
- Deploy details: see the infrastructure file in the private context repo (myapp row)
```

## History Rewriting: Techniques and Collateral Damage

### Installation: git-filter-repo path gotcha

`git-filter-repo` installed via `pip --user` lands in `~/.local/bin`, which is often not on `$PATH`, so `git filter-repo` fails with "not a git command". Invoke it directly:

```bash
~/.local/bin/git-filter-repo --invert-paths --path <file> --force
```

To check: `which git-filter-repo || ls ~/.local/bin/git-filter-repo`

### Email-only rewrites with mailmap

To change commit author/committer emails without touching file content (e.g., removing personal emails from public repo history), use `--mailmap`:

```bash
# 1. Unshallow first: filter-repo refuses to run on shallow clones
git fetch --unshallow 2>/dev/null || true

# 2. Create a mailmap file
echo "Name <new@email.com> <old@email.com>" > /tmp/mailmap

# 3. Rewrite history (changes metadata only, not file content)
git filter-repo --mailmap /tmp/mailmap --force
```

This is the right tool when security scans flag personal emails in commit metadata. It does not touch file content, so collateral damage risk is minimal compared to `--replace-text`.

### Collateral damage from content rewrites

`git filter-repo` replaces strings across **all commits including the current working tree**. Broad replacements cause collateral damage:

- A replacement for `/var/www/html` also hits `.env.example` defaults, inline comments, and config fallbacks, even though the path is a standard web-server default, not a secret.
- A replacement for a username in paths (e.g., `/home/someuser/`) breaks any script that references that path, even scripts that are otherwise fine.

**After any history rewrite:**
1. Diff the working tree against what you expect: `git diff HEAD` should be empty, but grep for `REDACTED_` artifacts in non-secret locations.
2. Run every script that changed. Syntax checks (`bash -n`) catch parse errors but not broken runtime behavior.
3. Check that gitignored files (`.env`, caches, state files) survived: `git reset --hard` and `git filter-repo` both wipe untracked/ignored files. Re-deploy them.
4. Verify on every machine the repo is cloned to (local and servers). A hard reset on a server to match the rewritten remote wipes gitignored `.env` files there too.

**Scope replacements narrowly.** Replace the full string (e.g., the complete webhook URL) rather than substrings that appear in innocent contexts (e.g., a username that is also part of standard paths).

### A force-push does not purge GitHub: PRs keep the old history fetchable

This is not a cache that clears on its own; it is server-side storage the repo owner cannot delete. GitHub keeps every PR's commits reachable via `refs/pull/<N>/head`, open or closed, regardless of what happens to the source branch. `git filter-repo` plus force-push rewrites `refs/heads/*`, but every `refs/pull/*` ref still points at the pre-rewrite commits, and GitHub serves them to anyone who fetches by SHA or ref, indefinitely. `git fetch origin 'refs/pull/*/head'` on a "successfully" scrubbed repo will still pull down the sensitive commits.

**Owners cannot delete PR refs themselves**; there is no git command or repo setting for it. The only remedies are a GitHub Support sensitive-data-removal request, or deleting and recreating the repository (which purges every `refs/pull/*`). Recreating loses PR/issue metadata and numbering, plus stars, forks, watchers, and webhooks if any existed; restore the description, topics, and homepage afterwards, since those live in repo metadata, not git history.

**How to apply:** after any history rewrite meant to remove a secret, run `git ls-remote origin 'refs/pull/*/head'` (or `git fetch origin 'refs/pull/*/head' && git log --all -p | grep <secret>`) to check whether any PR ever carried the sensitive commit. If none did, force-push is sufficient. If one did, decide up front whether delete+recreate is acceptable or file a Support request, rather than discovering the residual later.

### A rewrite's force-push can be auto-merged as new work on every branch it touches

A rewrite touches every branch. If you run any automation that opens and merges PRs on pushes to non-default branches, it treats each rewritten branch's force-push as brand-new work and re-merges stale side branches (old bot branches, abandoned experiments).

**How to apply:** after a rewrite, force-push only the default branch, scoped with `--force-with-lease=<ref>:<pre-rewrite-sha>`. For stale side branches, do not force-push the rewritten copy: archive it as a `git bundle` in your private context repo and delete the branch on the remote. Re-point every other clone (other machines, servers, standby hosts) to its rewritten twin using filter-repo's commit-map with `git reset --keep <new-sha>`, not by pulling the new tip, so the rewrite never doubles as a deploy. Verify from a fresh `git clone` (what a stranger gets), and list the PR refs still holding pre-rewrite content for the Support request described above.

## Push-Forbidden Archive Repos

Some repos on disk are deliberately local-only archives: pre-sanitization backups, forensic copies, or experimental trees whose history must never reach a remote. They often carry `CLAUDE.md` annotations like "NEVER PUSH" or "local-only archive", yet `origin` may still point at a live GitHub repo.

**The trap:** a task that says "fix this file in all N copies" gets applied to the archive too, and a push from the archive would put its unsanitized history on the public remote. A text annotation is not a safety mechanism; only luck stops it.

**Required when designating a repo as push-forbidden:**
```bash
# Immediately after writing "NEVER PUSH" in CLAUDE.md:
git remote remove origin
# Verify, should produce no output:
git remote -v
```

**Before touching any unfamiliar repo:**
```bash
grep -i "never push\|push.forbidden\|archive\|local.only" CLAUDE.md
# If any match: do NOT push from this repo under any circumstances
```

Disconnecting but keeping the remote name is not sufficient: a remote still listed in `git remote -v` creates false confidence. Remove it entirely so any accidental push fails immediately with "no remote configured" rather than landing on a live repo.

## When a Secret is Accidentally Committed

1. **Rotate immediately**: the secret is compromised the moment it is pushed
2. **Rewrite history**: `git filter-repo` to remove it from all commits
3. **Force-push**: update the remote (default branch only; see above)
4. **Verify the rewrite**: `git log --all -p | grep <secret>` should return 0 matches
5. **Check PR refs**: `git ls-remote origin 'refs/pull/*/head'`; if any PR carried the commit, force-push is not enough (see above)
6. **Check for collateral**: grep for `REDACTED_` in the working tree; fix unintended replacements
7. **Restore gitignored files**: `.env` files, caches, and state files are wiped by history rewrites and hard resets; re-deploy them to all machines
8. **Re-verify functionality**: run every affected script on every machine; do not trust syntax checks alone
9. **Check other GitHub surfaces**: PR bodies, issues, comments, and cached pages may still show the secret

### Rotation is finished only when every consumer holds the new value

Find consumers by matching the exposed **value**, not the variable name (one value often lives under several names): `grep -rlF -f <patternfile>` over home, `/opt`, and `/var/www` on every host, plus your process manager's env dump (e.g. `pm2 jlist`), `docker inspect`, and `crontab -l`, with the pattern in a mode-600 file, never in argv. Run a positive control first: a sweep that finds nothing proves nothing until it finds a file you know holds the value. Then cover what a file sweep cannot see:

- **Long-lived processes keep the value they started with.** A value exported from a shell rc file lives on in every daemon and agent session started before the change. Restart the processes that read it, and make scripts that read it from the environment prefer the on-disk file, or they keep using the dead credential.
- **Do not swap the new value into the file that held the old one** if that file is tracked: that re-commits the credential. Move it to a gitignored env file (mode 600) and have the script read it from there, then rotate.
- **CI secrets cannot be read back.** Trace how each one was set (the setup script or procedure names its source) and overwrite the ones that came from the exposed value.
- **Some credentials cannot be regenerated in place** (many chat webhooks, for example). Create a new one at the same destination, move every consumer to it, check the destination's recent history for posts the sweep does not explain, then delete the old one and confirm it now returns the provider's "unknown/not found" error.
- **Extract the full value for the pattern file, not whatever a simple regex grabs.** A pattern that stops at whitespace truncates a space-separated app password to its first group, so the "cleared" sweep matches and wipes the wrong, much shorter string. Compare hashes of the value with and without surrounding quotes/spaces before trusting a captured value is complete; re-extracting properly can turn one found copy into several.
- **Where a cheap read-only probe exists, use it to tell a live copy from an already-stale one** instead of assuming every grep hit still works: an authenticated "who am I" endpoint for a bot token, or a `GET` on a webhook URL. A copy that returns 401 is already dead, so rotating it is a no-op, and the probe tells you that without guessing.
