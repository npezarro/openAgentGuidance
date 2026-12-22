<!-- Load when: secret rotation, history rewrite, detection patterns -->
# Secrets Hygiene

These are rules for handling secrets, credentials and infrastructure details in code, especially in public repositories.

## The Core Rule

**Never commit secrets, infrastructure specifics or internal paths to a repository that is public or could become public.** This includes:
- API keys, tokens and webhook URLs
- IP addresses, hostnames and SSH aliases
- Internal directory paths (home directories, deploy paths)
- SSH commands that reveal how a server is laid out
- Architecture docs that give specific IPs, ports or usernames

## Never Echo Secrets to Conversation Output

When you read credential files (your private context repo, `.env` and so on), confirm that you found them by name. **Never include the actual values in your response text.** Refer to credentials by variable name only (for example, "Got the API credentials from the env file"). The user already knows the values, and echoing them to chat exposes them in conversation logs and exports.

**Why:** Credentials belong in files and env vars. Chat output gets logged, exported and sometimes shared. This is a habit problem, and it has caused real leaks.

### The leak usually arrives sideways, not from a deliberate `echo`

Nobody sets out to print a credential. The rule above is easy to follow for *intentional* output and does nothing against the indirect paths. **Never run any of these against a script that sources an env file** (`. ~/.env`, `source .env`, `set -a; . <file>`):

| Never | Why it leaks | Instead |
|---|---|---|
| `bash -x script.sh` / `set -x` | xtrace prints **every expansion**, so `. ~/.env` dumps the whole file, variable by variable, with values | Use `bash -n` for syntax; add explicit `echo` checkpoints; trace only the section after unsetting secrets |
| `set -v` | Prints each line as it is read, including the sourced file | Same as above |
| `env` / `printenv` / `declare -p` / `set` with no args | Dumps the entire environment after sourcing | `printenv VAR_NAME >/dev/null; echo "VAR_NAME set: $?"` |
| `caller \|& tee log` on a sourcing script | The trace lands in a file that later gets read back into context | Redirect the trace to a file you never `cat` |
| Any command that renders config: `docker compose config`, `kubectl get -o yaml`, `pm2 env <id>`, `systemctl show`, `terraform plan` | Resolves and prints every variable it was given, including the ones interpolated from `.env` | Assert presence, never render (see the rule below) |
| `sed -n A,Bp` / `cat` / `grep -A N` on a config file that holds secrets INLINE (web-server vhosts with OIDC/OAuth client secrets and crypto passphrases, nginx, `.env`, compose files) | The secret lines sit between the lines you wanted, so a range or context window prints them too. Transcript scrubbers key on `KEY=value`, so space-separated directives (`SomeSecret value`) can also slip past them | `grep -n` for the exact directive you need, or pipe through `grep -viE 'secret\|passphrase\|password\|token\|key'` before printing; read a range only after confirming it holds no credential directive |

**Lesson from a real leak:** running `bash -x` on a script whose second line was `set -a; . ~/.env; set +a` printed about 20 credentials (webhook URLs, an application password) straight into a session transcript. The script was not even broken; the bug being debugged was somewhere else. The cost was a full rotation cycle, plus secrets sitting in a transcript file that an indexer would otherwise have ingested.

### A secret in a command's argv is world-readable, so never put one there

A process's argument vector is not private. On Linux any user can read `/proc/<pid>/cmdline`, and `ps -ef`, `pgrep -af`, `top -c` and `htop` all show the full command line. Once a secret appears as a command *argument*, every process on the box can see it for as long as that process runs. A later `ps` or `pgrep -af` then **prints it straight into the transcript**, which is a second leak on top of the first. This happens through paths that look nothing like `echo`:

| Never | Why it leaks | Instead |
|---|---|---|
| `curl -H "X-Secret: $TOKEN" …` | The header value is in curl's argv | `curl -H @headerfile`, `curl --config <file>` or `--netrc`, so the credential lives in a file or fd, not argv |
| `some-cli --token=$SECRET` / `--password $PW` | The flag value is in argv | Use the tool's env var (`TOKEN=$SECRET some-cli`) or its stdin/`--password-stdin` |
| `bash -c "... SEC=$SECRET; curl -H \"X: $SEC\" ..."` | The whole expanded string is one process's argv | Have a child **read the secret itself** from env or a file (a 5-line node or python script that reads `process.env`/`os.environ`), so the value never passes through argv |
| `ps -f` / `pgrep -af` / `pgrep -a` while a secret-bearing process is alive | Prints that process's full argv, secret included, into your output | Match by PID or a **non-secret** substring, and use plain `pgrep` (no `-a`/`-f`, which echo the line) |

**Rule of thumb:** a secret may reach the process that uses it through **environment variables, stdin, or a file/fd**. Never through argv, and never through a query string. The safe shape is almost always "let the program that needs the secret load it directly from `.env` or the environment", not "have the shell interpolate it into a command".

The lesson from a real exposure: a shared bridge secret was interpolated into a `nohup bash -c '…'` string. The 64-character secret sat in the process table for several minutes, and a follow-up `pgrep -af` printed a prefix of it into the session. The fix was the safe shape above: a small dependency-free script that reads the secret from the app's `.env` via `process.env`, builds the auth header in-process, makes the request, and logs only the secret's length. If several services share the same header-auth pattern, give each one this kind of helper.

**No library can stop a secret reaching argv.** argv is always observable, so this is a convention you have to follow, not a dependency you can add. The tools that *enforce* it are secret **injectors** that pass credentials to a child as environment variables (`op run -- <cmd>`, `chamber exec`, `direnv`, `sops exec-env`, `envconsul`). For HTTP, `curl --config`, `-H @file` and `--netrc` keep them out of argv. For a small single-operator setup based on `.env` files, a full injector is usually not worth it: it adds a migration and a new auth dependency, and it would not stop an ad-hoc inline command anyway. Follow the convention instead. (Leaks at commit time are a separate problem, covered by the push gates below.)

### Never redact on the way out; assert presence instead

A redaction filter is a **guess about output you have not seen yet**. When the guess is wrong it fails silently and open: the value prints, the pipeline exits 0, and nothing marks the failure.

Example of the failure:

```bash
# WRONG: the sed is a guess about the output format
docker compose config | sed -E 's/(BRIDGE_SECRET=).*/\1<redacted>/'
```

`docker compose config` emits YAML (`BRIDGE_SECRET: value`), not dotenv (`KEY=value`). The pattern matched nothing, the substitution did nothing, and a 64-character production secret printed in full into a transcript.

The specific regex is not the bug. The shape is: **you can only learn the format by running the command, and by then it has already printed.** Every "print it but hide the value" approach has this problem.

**The rule: never ask "what does this value look like?" Ask "is it there?"** A presence check does not depend on the format, so it cannot fail this way:

```bash
# GOOD: proves it is set, and cannot print it even if the format changes
docker exec <container> sh -c '[ -n "$BRIDGE_SECRET" ] && echo "set (len ${#BRIDGE_SECRET})"'

# GOOD: checks that a compose file resolves without rendering values
docker compose config --quiet && echo "compose resolves, no unset vars"

# GOOD: confirm a specific key exists in a rendered config without showing it
docker compose config | grep -c '^\s*BRIDGE_SECRET:' # expect 1

# GOOD: length and fingerprint are safe to show and are usually what you actually wanted
printenv API_KEY | wc -c
printenv API_KEY | sha256sum | cut -c1-8   # compare across hosts without revealing
```

A length, a boolean, a count or a short hash answers nearly every real question ("is it set?", "is it the same on both hosts?", "did the rebuild keep it?") without showing the value. If you really need the value, it is already in the file. You do not need it in a transcript.

**If it happens anyway:**
1. Stop the process.
2. Do NOT repeat the values in any response.
3. Tell the user immediately, giving only the *names* of what leaked.
4. Do not rotate on your own. Rotation breaks live services and is the user's decision.
5. **Hold off on any indexer or exporter that would ingest the transcript** (session indexers, chat-log exports, blog auto-posts) until the user decides.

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

1. **`.gitignore`** covering `.env`, `.env.local`, `*.pem`, `credentials.json` and `.claude/`
2. **`.env.example`** listing the required variables with placeholder values
3. **No inline defaults that leak specifics.** Use `YOUR_VALUE`, or `:?` to require the variable

**Why `.claude/`?** `.claude/settings.json` holds agent hook configuration (curl-pipe-bash patterns, remote-exec URLs). In a public repo it reveals internal architecture and is a supply-chain risk. This problem tends to spread across many repos at once, so fix it everywhere when you find it. Other config files with infrastructure details (repo lists, port maps, process names) should also be gitignored, with `.example` templates committed in their place.

## Sensitive Identifiers (Non-Secret Leaks)

Not every leak is a credential. Usernames, private repo names, internal hostnames and home directory paths also reveal how your infrastructure is laid out. Keep them out of public repos, including test fixtures, JSDoc examples and documentation.

Before you make a repo public or write example code in a public repo:
1. Check your **private reference list** of identifiers that must be sanitized
2. Replace real usernames, paths and private project names with generic alternatives
3. Confirm that every repo name mentioned in tests or docs is actually public

Keep the reference list (every known private identifier and its safe replacement) in your private context repo. If you don't have one, use generic placeholders: `/home/user/`, `myProject`, `example.com`.

### A passing scan is not a publication decision

An identifier scan matches a **fixed list of known strings**. You need it, but it is nowhere near enough. It cannot see:

- **A file that is entirely about one specific system.** A deployment runbook for one particular host may not match a single pattern and still be unpublishable: it documents your infrastructure and is useless to anyone else.
- **A name the list does not include.** A scan can pass every file while hooks still hardcode the operator's name in their matching regexes, or a header comment names a private community and two employers.
- **A private name that is new.** The list lags behind: it holds what has leaked before, not what is about to.

So run the scan, and then **read what you are about to publish**. Budget time for reading, not just scanning. A small set of files that a human has read is better than a large set that only a regex has cleared. A clean scan means "no known-bad strings found", nothing more. It never means "safe to publish".

Build two things into your tooling:

- **Make the operator's name a variable, never a literal**, in any tool that ships to a public repo. A gate that hardcodes the person it protects leaks that person just by existing.
- **Give every gate an exemption path.** Repos legitimately contain strings that look like secrets: placeholder credentials in docs, a vendor's published example key, a scanner's own test fixture. Without a narrow allowlist these fire on every run, and a warning nobody can act on teaches people to ignore the gate. Exempt the specific line, never the pattern, and make the self-test **ignore the allowlist** so that exempting a fixture cannot quietly turn the gate into a no-op.

### Personal source material is its own leak class

A public tool's *input data* is published as widely as its code. The usual failure is committing that data because the repo's data directory is tracked by default. For example, a public eval harness can end up shipping, as committed task definitions, the personal material its tasks read: voice-matching samples taken from real correspondence, application material, personal profile context. None of it is a credential, so no secret scan or identifier list catches it. It is content, not a key.

Rules that follow:

- **Voice samples, resume or application text, fixtures from your own projects, and personal profile or purchasing context live in the private repo, full stop**, even when a public tool needs to read them. Symlink them into the public checkout; the tool cannot tell the difference.
- **If a public repo has a directory of authored data (tasks, fixtures, corpora), default-deny it in `.gitignore` and allowlist the public entries by name** (`tasks/*` then `!tasks/<public-example>`). A new entry then stays invisible to git until someone deliberately publishes it. Tracked-by-default is how this kind of data leaks: nobody chose to publish it, it just landed where everything else landed.
- **Deleting the files does not unpublish them.** They stay in git history on the remote. Removing them needs a history rewrite (see "History Rewriting" below), and that is a separate decision that needs explicit approval.

## Public repo commits are anonymous; the private repo carries the attribution

**A commit message is published as widely as the diff.** It shows up on the commits page, in the Atom feed, in the search index and in every `git log` a cloner runs. Writing one is an act of publishing, so your audit habit ("read every line of `git diff --staged`") has to cover the message too.

The same split applies to guidance files and commit messages:

| Public repo | Private context repo |
|---|---|
| The rule, stated impersonally | Who asked for it, and their exact words |
| The failure mode and how it was detected | The people, employers and rooms involved |
| The mechanism (API call, exit code, flag) | The account, sheet, channel, req id, message link |
| "A tracking sheet's source column" | Which sheet, which column |

Public text names **roles and shapes**, not **identities**: `a poster`, `one employer`, `a private community`, `<community> #<channel> (<poster>)`. That is enough for anyone to follow the rule, and the private file supplies the lookup when your own environment needs to act on it. Link the two so neither is orphaned: the public section points to the private file, and the private file names its public counterpart.

**What must never reach a public commit (message or diff):**
- A quoted, attributed directive: `<name>, <date>: "<what they said>"`. State the rule the directive produced instead. Attribution is what turns an ordinary preference into a published statement about a person.
- Names of individuals other than the repo owner: posters, recruiters, hiring managers, referrers, interviewers. Third parties never agreed to appear in the commit log.
- Private community and channel names, and message permalinks. A workspace name plus a channel name points to a list of members.
- Employers the owner has applied to or interviewed with, and ATS req ids. A job search is private, and a commit log that names targets lays it out in date order.

### Every publish path, not just the commit

A repo publishes through more surfaces than `git push`. Each one is a separate write path and needs the same rule:

| Path | Gate |
|---|---|
| Staged file content | pre-commit hook |
| Commit message | commit-msg hook |
| Pushed diff | pre-push hook |
| PR/issue/release title and body, comments | An agent PreToolUse hook on shell commands that inspects `gh` writes |
| Already-published history | A retroactive exposure sweep script |
| Repo description, topics, homepage | Nothing automatic; see below |

`gh pr create --body "…"` posts straight to the GitHub API. No commit happens, so no commit gate ever sees it, and an automated agent that opens PRs on a public repo does this on every run. Put the shared checks in one library that all of these gates source, so they enforce one definition instead of several copies that drift apart.

**A gate that cannot find its own library must say so.** These gates should fail open when the shared library or scanner is missing, because breaking every commit on the machine is worse than missing one check. But they must print a warning when they do. A silent fail-open looks exactly like a pass. A hook that finds its library by absolute path only, for example, silently fails open when run from a git worktree, and its test suite still reports green.

**Repo metadata never passes through git.** A repo's GitHub description, topics and homepage are published text that no commit gate sees, because they are set through the API or web UI. When a repo's shape changes (rebuild, scope change, rename, public/private flip), update the description as a separate step, because no gate will remind you. Check with `gh repo view --json description,homepageUrl,repositoryTopics`, and confirm the change landed by fetching the anonymous page's meta description, not just the API.

A repo going private also silently breaks every public link to it. To find these, sweep visibility (`gh repo view --json isPrivate` over everything you link to), not liveness. A private repo returns a real 404, which a liveness checker correctly calls dead without telling you it used to work.

### Employer and person names: why there is no pattern for them

Third-party names, employers under application and req ids are forbidden in public repos, but they are deliberately **not** in the blocked-identifier list. Many company names are also product or project names (a game engine, a public open-source repo). Global patterns for them produce a gate that fires constantly on nothing, and people learn to bypass a gate like that, so it protects nothing.

Block what you can enumerate: private community names, message permalinks, private repo names. For what you cannot enumerate, use three weaker defences that add up:

- **Generalise at write time.** This is the rule above, and it is the one that actually works.
- **Use a shape check with no name list.** Match the *grammar* of an attributed directive, not the person it names, so new people are caught automatically.
- **Check for corporate email domains.** These are never ambiguous: `someone@<employer>.com` in a public repo is always a finding. A retroactive sweep for this pattern can find things, such as a follow-up email carrying employees' work addresses in a public portfolio repo, months after they were committed.

**Scope each check to the right repos.** Identifier patterns in commit messages are worth checking on every repo, whatever its visibility, because a message is a write path you can enumerate cheaply. The attribution-shape check belongs on public repos only, since recording attribution is exactly what private repos are *for*. Neither check can enumerate people and employers, which change weekly; a pattern list will always lag behind. The gate is a backstop for cases someone already thought of. It is not a substitute for deciding what the sentence is allowed to say.

## AI Chat Export Files

AI chat exports (Gemini, ChatGPT, Claude) are a high-risk source of PII. Export files routinely contain:
- **Sidebar chat titles** on sensitive topics (medical records, financial details, legal matters)
- **Email addresses** embedded in conversation metadata
- **Personal names and identifiers** from earlier conversations

Never commit raw AI chat exports to any repository. If you need reference material from an AI conversation:
1. Extract only the relevant content into a new file
2. Scrub any sidebar or metadata content before committing
3. Add the export directory to `.gitignore` (for example `Reference Files/`)
4. If agents need the full export, store it in your private context repo

Exports with medical chat titles committed to a public repo have had to be removed in an emergency. Treat every export as sensitive by default.

## Automated Security Hooks (Pre-Commit + Pre-Push)

Every public repo MUST have both a pre-commit and a pre-push hook installed. They scan for sensitive identifiers before code reaches the remote.

### How They Work

- **Pre-commit:** pipes `git diff --cached` through your identifier scanner and blocks the commit if any sensitive identifier is found.
- **Pre-push:** works out the commit range being pushed and scans the full diff. This catches amended commits, rebases and cherry-picks that bypassed pre-commit. It can look up visibility with `gh repo view` so that it enforces only on public repos.

### Installation

Install the hooks into each existing public repo's `.git/hooks/`, and set up a global template so every new clone gets them automatically:

```bash
mkdir -p ~/.git-templates/hooks
cp <your-hooks>/pre-commit <your-hooks>/pre-push ~/.git-templates/hooks/
chmod +x ~/.git-templates/hooks/*
git config --global init.templateDir ~/.git-templates
```

When you create a new public repo, or clone one that doesn't have the hooks yet, install them before the first commit.

**Why:** hardcoded server credentials can survive in a public repo for months when only one repo has a pre-commit hook. Pre-push hooks on every public repo catch the leak at push time, whichever repo it happens in.

**Distribution is part of every hook fix.** Hooks are *copies* in each `.git/hooks`, and `init.templateDir` puts a copy in every clone. Editing the source file changes nothing that is already installed. After any hook edit, reinstall to every local repo (including private ones, if the bug affects them) and the template, then verify by grepping the INSTALLED copies for a marker from the new code. Reading the source proves nothing about what is installed.

**Never cache, without expiry, the value that decides whether a gate runs.** If a gate blocks only on PUBLIC repos and visibility is cached forever, a repo that flips from private to public keeps its stale PRIVATE entry and the gate silently switches off. Give the cache an expiry. If a lookup fails, fall back to the last known value rather than UNKNOWN, and do NOT refresh the entry's timestamp, or one transient failure marks a stale entry fresh for another full TTL.

### A private-repo local-hook exemption does not extend to CI

If your local hooks exempt private repos but CI runs an identifier scan on every push whatever the visibility, a direct push to `main` leaves the violation sitting ON `main` with a red build. It is not just a failing PR. The local hook passes silently, CI fails seconds later, and the default branch stays broken until someone notices.

**How to apply:** even on a private repo where the local hook won't block you, send edits through a branch and PR rather than pushing straight to `main`, so CI fails *before* the merge. When you write any recipe involving infrastructure identifiers (SSH users, hostnames, `chown` targets), use the generic replacement terms from your reference list (for example `deploy` for the server user), even in a file that is currently private. These are exactly what trips the scan, and private files tend to end up published over time.

### Redaction commits and `--no-verify`

The hooks scan the full `git diff`, including removed lines. When you are *removing* a sensitive identifier, the removed line still contains it and triggers the hook. So the hook blocks the very commit that fixes the problem.

**`--no-verify` is acceptable** only when all of these are true:
1. The commit is purely a security redaction (removing or replacing sensitive identifiers)
2. The removed lines are the only hook violations (no new identifiers are being added)
3. The commit message states the bypass reason explicitly (for example, "Security remediation: --no-verify used because pre-commit hook flags the removal lines")

### A blocking gate needs a write-time counterpart

A gate that only BLOCKS, with nothing that REDACTS at write time, does not prevent leaks. It turns them into a growing pile of files that can never be committed. Three failure modes have to be fixed together:

1. **No redactor.** The gate decides what is blocked, but nothing decides what to replace it WITH. Fix: write a redactor that reads the same identifier list as the gate, so the two cannot drift into "redacted but still blocked". Test this invariant: every blocked pattern has a replacement entry.
2. **Swallowed failure.** A generator that runs `git commit ... 2>/dev/null || true` throws away every gate rejection, so the backlog grows unseen. A gated write must log its rejection somewhere a human or agent will see it.
3. **Shared index.** `git add` followed by a bare `git commit` lets one dirty file block every other session committing in the same checkout. Fix: `git add -- <path>` then `git commit -- <path>`. A path-limited commit builds a temporary index, so the pre-commit hook sees only that path; other sessions' work is neither swept in nor blocking.

The allowlist file is itself scanned. If you explain an exemption by naming the other blocked identifiers, the allowlist becomes uncommittable. Describe them ("its hostname, IP and deploy paths") instead of naming them.

Humans read replacement values in published prose, so make them readable: use `/var/www/app`, not "(see private notes)".

### A publish/mirror pipeline must gate files through an allowlist, not a denylist

Any script that mirrors a subset of a private repo's files to a public one (a public-docs sync, a sanitised export) must decide inclusion with an explicit allowlist of file paths, checked before any content screening runs. With a denylist ("publish everything except these"), every new private file is public by default, and you rely on someone remembering to add the exclusion. With an allowlist, every new file stays private until someone deliberately opts it in. The failure direction matters: a denylist fails by leaking, an allowlist fails by leaving out a file that should have been published. The second is fixed on the next run; the first cannot be undone.

The final pre-push screen should walk every file actually on disk in the publish target, rather than trusting a list of git-tracked files. That way a new file still gets content-screened even if an earlier step forgot to stage it.

## Pre-Commit Checklist (Manual Fallback)

If the automated hook isn't installed, check these before committing to any public repo:

1. `grep -rn 'ssh.*@\|BEGIN.*KEY\|api.key\|webhook' .`: no secrets in staged files
2. No IP addresses in code: `grep -rn '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' .`
3. No absolute paths to home directories
4. No private repo names or usernames in test fixtures, docs or comments (check against your private reference list)
5. `.gitignore` covers `.env*` files
6. Config files use environment variables, not hardcoded values
7. `git remote -v` shows no credentials embedded in remote URLs (see below)

## Credentials in Git Remote URLs

An HTTPS remote with an embedded PAT (`https://<token>@github.com/user/repo.git`) stores the token in plaintext in `.git/config`. It shows up in `git remote -v`, in shell history and to any process that reads the config.

**Correct approaches:**
- Use SSH remotes: `git remote set-url origin git@github.com:user/repo.git`
- Or use a git credential helper, so no token appears in the URL

**If one is already set:** rotate the PAT immediately (it is already exposed), then reset the remote: `git remote set-url origin git@github.com:user/repo.git`

**How it happens:** `git clone https://<token>@github.com/...` writes the token into `.git/config`, and automation that sets remotes directly does the same. Check every remote with `git remote -v`, on every host, before you call a repo clean.

## Architecture Documentation

When you document internal systems in a public repo:
- Describe the **pattern** (for example "reverse SSH tunnel to local machine"), not the **specifics** (for example "ssh -p 2222 user@1.2.3.4")
- Use generic terms: "cloud VM", "local machine", "the bot", not hostnames or IPs
- Keep incident write-ups focused on the **lesson**, not the infrastructure layout
- If the specifics are needed, put them in your private context repo or local notes

## Infrastructure Overshare in Context Files

`context.md`, `CLAUDE.md` and deploy scripts in public repos must NOT include:
- **Server filesystem paths** (`/var/www/...`, `/opt/...`, `/home/deploy/...`)
- **Process manager names and port assignments** (together these map the full service architecture)
- **Internal API endpoint URLs** (for example `https://domain/api/internal-service/`)
- **SSH aliases or server connection patterns** (for example `ssh myvm 'grep TOKEN ...'`)
- **Production health check URLs** with the full domain and path
- **References to private companion repos** by name
- **Process-to-repo mappings** (these reveal which repos power which services)

**Instead:** point to the private notes (for example "deploy details: see your private context repo"). Infrastructure details belong in your private context repo, which is never public. Scripts that need these values at runtime should read environment variables with `:?` guards (fail loudly if unset) or source them from private files.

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
- PM2 process: myapp (id 4)
- Port: 8080 (production), 5000 (dev)

# GOOD:
- Deploy details: see private infrastructure notes (myapp row)
```

## Never interpolate a credential into a log line, even to report presence

`${VAR:+yes}${VAR:-no}` looks like a boolean, but it isn't:

- `${VAR:+yes}` gives `yes` when VAR is set
- `${VAR:-no}` gives **the value of VAR** when VAR is set, and `no` only when it is UNSET

So when the variable IS set, the pair prints `yes<THE ACTUAL VALUE>`. Written to report "is this configured?", it prints the secret, both to the transcript and to any persistent log file.

```bash
# WRONG: prints the value when set
log "key: ${API_KEY:+yes}${API_KEY:-no}"

# RIGHT: compute the boolean first
have() { [ -n "${1:-}" ] && echo yes || echo no; }
log "key: $(have "${API_KEY:-}")"
```

**Verify with a sentinel, not by eye.** On a line that reads correctly, the bug is invisible:

```bash
API_KEY="SENTINEL123" ; <the log line> | grep -q SENTINEL123 && echo "LEAKS"
```

The general rule: presence is a boolean, so compute the boolean and log that. A credential variable should never appear inside a format string at all.

## History Rewriting: Techniques and Collateral Damage

### Installation: git-filter-repo path gotcha

`git-filter-repo` installed with pip may not work as a git subcommand. `git filter-repo` fails with "not a git command" unless the binary is on `$PATH`. pip `--user` installs usually put it in `~/.local/bin/`. Either add that to PATH or call it directly:

```bash
~/.local/bin/git-filter-repo --invert-paths --path <file> --force
```

To check: `which git-filter-repo || ls ~/.local/bin/git-filter-repo`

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

Use this when security scans flag personal emails in commit metadata. It doesn't touch file content, so the risk of collateral damage is much lower than with `--replace-text`.

### Collateral damage from content rewrites

`git filter-repo` replaces strings across **every commit, including the current working tree**. A replacement that is too broad does collateral damage:

- A replacement for `/var/www/html` also hits `.env.example` defaults, inline comments and config fallbacks, even though the path is not a secret (it is a standard Apache default).
- A replacement for a username inside paths (for example `/home/someuser/`) breaks any script that references that path, even scripts that are otherwise fine.

**After any history rewrite:**
1. Diff the working tree against what you expect. `git diff HEAD` should be empty, but also check for `REDACTED_` artifacts in places that never held a secret.
2. Run every script that changed. Syntax checks (`bash -n`) catch parse errors but not broken runtime behaviour.
3. Check that gitignored files (`.env`, caches, state files) survived. `git reset --hard` and `git filter-repo` both wipe untracked and ignored files, so put them back.
4. Verify on every machine the repo is cloned to. A hard reset on a server to match the rewritten remote wipes the gitignored `.env` files there too.

**Scope replacements narrowly.** Replace the full string (for example, the complete webhook URL), not a substring that also appears in innocent places (for example, a username that is part of standard paths).

### Force-push only the default branch after a rewrite

A rewrite touches every branch in the repo. If an auto-merge bot treats a force-push to a non-default branch as a new push, force-pushing every rewritten branch re-merges stale side branches as if they were new work.

**How to apply:**
- Force-push only the default branch, scoped with `--force-with-lease=<ref>:<pre-rewrite-sha>`.
- For stale side branches, don't force-push the rewritten copy. Archive it as a `git bundle` in your private context repo and delete the branch on the remote.
- Move every other clone to its rewritten counterpart using the filter-repo commit map and `git reset --keep <new-sha>`, not by pulling the new tip, so the rewrite never doubles as a deploy.
- Verify from a fresh `git clone`, which is what a stranger gets.

## Push-Forbidden Archive Repos

Some repos on disk are deliberately local-only archives: pre-sanitization backups, forensic copies, or experimental trees whose history must never reach a remote. They often carry `CLAUDE.md` notes such as "NEVER PUSH" or "local-only archive", yet the `origin` remote may still point at a live GitHub repo.

**The trap:** a fix meant for "all copies of a file" gets applied to the archive too, and pushed. Only luck (for example a branch-name collision) stops pre-sanitization history with unsanitized secrets from reaching a public repo. A comment in `CLAUDE.md` is not a safety mechanism.

**Required as soon as you mark a repo push-forbidden:**
```bash
# Immediately after writing "NEVER PUSH" in CLAUDE.md:
git remote remove origin
# Verify; this should produce no output:
git remote -v
```

**Before touching any unfamiliar repo:**
```bash
grep -i "never push\|push.forbidden\|archive\|local.only" CLAUDE.md
# If anything matches: do NOT push from this repo under any circumstances
```

Disconnecting the remote but keeping its name is not enough, because a remote still listed in `git remote -v` gives false confidence. Remove it entirely, so an accidental push fails immediately with "no remote configured" instead of landing on a live repo.

## When a Secret is Accidentally Committed

1. **Rotate immediately.** The secret is compromised the moment it is pushed.
2. **Rewrite history** with `git filter-repo` to remove it from every commit.
3. **Force-push** to update the remote (default branch only, see above).
4. **Verify the rewrite:** `git log --all -p | grep <secret>` should return 0 matches (put the pattern in a file and use `grep -F -f <file>` to keep it out of argv).
5. **Check PR refs:** `git ls-remote origin 'refs/pull/*/head'` (see below).
6. **Check for collateral:** grep for `REDACTED_` in the working tree and fix any unintended replacements.
7. **Restore gitignored files.** History rewrites and hard resets wipe `.env` files, caches and state files; put them back on every machine.
8. **Re-verify functionality.** Run every affected script on every machine. Don't trust syntax checks alone.
9. **Check other GitHub surfaces:** PRs, issues and cached pages may still show the secret.

### Rotation is finished only when every consumer holds the new value

Find consumers by matching the exposed **value**, not the variable name, because one value often lives under several names. Use `grep -rlF -f <patternfile>` over home, `/opt` and `/var/www` on every host, plus `pm2 jlist`, `docker inspect` and `crontab -l`. Keep the pattern in a mode-600 file, never in argv. Run a positive control first: a sweep that finds nothing proves nothing until it has found a file you know holds the value. Then cover what a file sweep cannot see:

- **Long-lived processes keep the value they started with.** A value exported from a shell rc file lives on in every process-manager service and agent session started before the change. Restart the processes that read it. Make scripts that read it from the environment prefer the on-disk file, or they keep using the dead credential.
- **Don't write the new value into the file that held the old one** if that file is tracked, because that commits the credential again. Move it to a gitignored env file (mode 600), have the script read it from there, then rotate.
- **CI secrets cannot be read back.** Trace how each one was set (the setup script or procedure names its source) and overwrite the ones that came from the exposed value.
- **Some chat webhooks cannot be regenerated.** Create a new webhook in the same channel, move every consumer to it, check recent channel history for posts the sweep did not explain, then delete the old webhook and confirm the platform reports it as unknown.
- **A host is clean only if every OS user was searched and no search hit its time limit.** A sweep run as one user can clear a host whose jobs run as another, and a timed-out search can report nothing without saying it stopped. Jobs can then fail to post for days while exiting 0, because their callers throw away the error. Print a line for each path not finished, send a test from every host, and look for failed posts a day later.
- **Extract the full value for the pattern file, not whatever a simple regex grabs.** A pattern that stops at whitespace truncates a value that contains spaces (an app password, for example), so a "cleared" sweep matches and wipes the wrong, much shorter string. Compare hashes of the value with and without surrounding quotes and spaces before trusting that the captured value is complete. Re-extracting the full value can turn up several live copies a first pass missed.
- **Where a cheap read-only probe exists, use it to tell a live copy from a stale one** instead of assuming every grep hit still works: an identity endpoint for a bot token, or a `GET` on a webhook URL. A stale copy that returns 401 means rotating it is a no-op, and the probe tells you that without guessing.

### A force-push does not purge GitHub: PRs keep the old history fetchable

This is not a cache that clears on its own. It is server-side storage that the repo owner cannot delete. GitHub keeps every PR's commits reachable through its own `refs/pull/<N>/head` refs, open or closed, whatever happens to the source branch. `git filter-repo` plus a force-push rewrites `refs/heads/*`, but every `refs/pull/*` ref still points at the pre-rewrite commits, and GitHub serves them to anyone who fetches by SHA or ref, indefinitely. `git fetch origin 'refs/pull/*/head'` on a repo that was "successfully" scrubbed can still pull down the pre-scrub commits weeks later.

**Owners cannot delete PR refs themselves.** No git command or repo setting does it. There are only two remedies: a GitHub Support sensitive-data-removal request, or deleting and recreating the repository (which purges every `refs/pull/*` and leaves only the current branch refs). Recreating loses PR and issue metadata and numbering, plus stars, forks, watchers and webhooks. Restore the description, topics and homepage afterwards, since those live in repo metadata, not git history.

**How to apply:** after any history rewrite meant to remove a secret, run `git ls-remote origin 'refs/pull/*/head'` (or `git fetch origin 'refs/pull/*/head' && git log --all -p | grep -F -f <patternfile>`) to check whether any PR ever carried the sensitive commit. If none did, the force-push is enough. If one did, the force-push alone does not fix it. Decide up front whether the metadata loss from delete-and-recreate is acceptable, or file the Support request, and list the affected PR refs either way, so you don't discover the leftover copy later.
