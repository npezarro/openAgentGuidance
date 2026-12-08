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

When you read credential files (your private context repo, `.env`, etc.), confirm by name that you found them, but **never put the actual values in your response text**. Refer to credentials by variable name only (e.g., "Got the API credentials from the env file"). The user already knows the values. Echoing them to chat creates needless exposure in conversation logs and exports.

**Why:** Credentials belong in files and env vars. Chat output gets logged, exported, and sometimes shared. Treat a violation as a broken habit, not a theoretical risk.

### Leaks usually happen indirectly, not through a deliberate `echo`

Nobody sets out to print a credential. The rule above handles *intentional* output and does nothing about the indirect paths. **Never run any of these against a script that sources an env file** (`. ~/.env`, `source .env`, `set -a; . <file>`):

| Never | Why it leaks | Instead |
|---|---|---|
| `bash -x script.sh` / `set -x` | xtrace prints **every expansion**, so `. ~/.env` dumps the whole file, variable by variable, with values | `bash -n` for syntax; add explicit `echo` checkpoints; trace only the section after unsetting secrets |
| `set -v` | Prints each line as it is read, including the sourced file | same |
| `env` / `printenv` / `declare -p` / `set` with no args | Dumps the entire environment after sourcing | `printenv VAR_NAME >/dev/null; echo "VAR_NAME set: $?"` |
| `caller \|& tee log` on a sourcing script | The trace lands in a file that later gets read back into context | Redirect the trace to a file you never `cat` |
| Any command that renders config: `docker compose config`, `kubectl get -o yaml`, `pm2 env <id>`, `systemctl show`, `terraform plan` | Resolves and prints every variable it was given, including those interpolated from `.env` | Assert presence, never render (see the rule below) |
| `sed -n A,Bp` / `cat` / `grep -A N` on a config file that holds secrets INLINE (web-server vhosts with OIDC/OAuth client secrets and crypto passphrases, nginx, `.env`, compose files) | The secret lines sit between the lines you wanted, and a range or context window prints them too. Transcript scrubbers usually key on `KEY=value`, so space-separated directives (`SomeSecret value`) can get past them | `grep -n` for the exact directive you need, or pipe through `grep -viE 'secret\|passphrase\|password\|token\|key'` before printing; read a range only after confirming it holds no credential directive |

**Lesson from a real leak:** someone ran `bash -x` to debug a script whose second line was `set -a; . ~/.env; set +a`. It printed about 20 credentials (webhook URLs, an application password) straight into a session transcript. The script wasn't even the broken part. The result was a full rotation cycle, plus secrets sitting in a transcript that an indexer would have picked up on its next run.

### A secret in a command's argv is world-readable: never put one there

A process's argument vector is not private. On Linux any user can read `/proc/<pid>/cmdline`, and `ps -ef` / `pgrep -af` / `top -c` / `htop` all show the full command line. Once a secret appears as a command *argument*, every process on the box can see it for as long as that process lives. A later `ps` or `pgrep -af` then **prints it straight into the transcript**, which is a second leak on top of the first. This happens through paths that look nothing like `echo`:

| Never | Why it leaks | Instead |
|---|---|---|
| `curl -H "X-Secret: $TOKEN" …` | The header value is in curl's argv | `curl -H @headerfile`, `curl --config <file>`, or `--netrc`; the credential lives in a file or fd, not argv |
| `some-cli --token=$SECRET` / `--password $PW` | The flag value is in argv | Use the tool's env var (`TOKEN=$SECRET some-cli`) or its stdin / `--password-stdin` |
| `bash -c "... SEC=$SECRET; curl -H \"X: $SEC\" ..."` | The whole expanded string is one process's argv | Have a child **read the secret itself** from env or a file (a 5-line node/python script that reads `process.env` / `os.environ`), so the value never passes through argv |
| `ps -f` / `pgrep -af` / `pgrep -a` while a secret-bearing process is alive | Prints that process's full argv, secret included, into your output | Match by PID or a **non-secret** substring, and use plain `pgrep` (no `-a`/`-f`, which echo the line) |

**Rule of thumb:** a secret may reach the process that uses it through **environment variables, stdin, or a file/fd**. It must never go through argv or a query string. The safe approach is almost always to let the program that needs the secret load it directly from `.env` or the environment, instead of having the shell interpolate it into a command.

**Lesson from a real leak:** while testing an authenticated endpoint, someone interpolated a shared secret into a `nohup bash -c '…'` string. The secret sat in the process table for minutes, and a follow-up `pgrep -af` printed part of it into the session. The fix was a small dependency-free script that reads the secret from the app's `.env` and builds the auth header in-process. It logs only the secret's length, so the value is never an argument to anything.

**No library can stop a secret from reaching argv.** argv is inherently observable, so this is a convention, not a dependency. Tools that *enforce* the convention are secret **injectors** that hand credentials to a child as environment variables (1Password `op run -- <cmd>`, `chamber exec`, `direnv`, `sops exec-env`, Vault `envconsul`). For HTTP specifically, `curl --config`, `-H @file`, and `--netrc` keep secrets out of argv. For a small single-operator setup built on `.env` files, a full injector is usually not worth adding: it would not have caught an ad-hoc inline command, and it brings a migration plus a new auth dependency. The convention is what matters. (Leakage at commit time is a separate vector, covered by the push gates below.)

### Never redact on the way out; assert presence instead

A redaction filter is a **guess about output you haven't seen yet**. When the guess is wrong, it fails silently and open: the value prints, the pipeline exits 0, and nothing flags the failure.

**Lesson from a real leak:** to check that a container would get its shared secret after a rebuild, someone wrote:

```bash
# WRONG: the sed is a guess about the output format
docker compose config | sed -E 's/(BRIDGE_SECRET=).*/\1<redacted>/'
```

`docker compose config` emits YAML (`BRIDGE_SECRET: value`), not dotenv (`KEY=value`). The pattern matched nothing, the substitution did nothing, and a 64-character production secret printed in full into a transcript that was being forwarded to a chat channel.

The specific regex isn't the problem. The approach is: **the only way to learn the format is to run the command, and by then it has already printed.** Every "print it but hide the value" approach has this flaw.

**The rule: never ask "what does this value look like". Ask "is it there".** A presence check works whatever the format is, so it can't fail this way:

```bash
# GOOD: proves it is set, and cannot print it even if the format changes
docker exec <container> sh -c '[ -n "$BRIDGE_SECRET" ] && echo "set (len ${#BRIDGE_SECRET})"'

# GOOD: same idea for a compose file, checks resolution without rendering values
docker compose config --quiet && echo "compose resolves, no unset vars"

# GOOD: confirm a specific key exists in a rendered config without showing it
docker compose config | grep -c '^\s*BRIDGE_SECRET:' # expect 1

# GOOD: length and fingerprint are safe to show and are usually what you actually wanted
printenv API_KEY | wc -c
printenv API_KEY | sha256sum | cut -c1-8   # compare across hosts without revealing
```

A length, a boolean, a count, or a short hash answers nearly every real question ("is it set", "is it the same on both hosts", "did the rebuild keep it") without showing the value. If you really need the value, it's already in the file. It doesn't need to be in a transcript.

**If it happens anyway:**
1. Stop the process.
2. Do NOT repeat the values in any response.
3. Tell the user immediately, giving the *names* of what leaked.
4. Do not rotate on your own: rotation breaks live services, so it's the user's call.
5. **Hold off on any indexer or exporter that would ingest the transcript** (session search indexes, chat-log exports, blog or notification posts) until the user decides.

## Never interpolate a credential into a log line, even to report presence

`${VAR:+yes}${VAR:-no}` looks like a boolean but isn't:

- `${VAR:+yes}` gives `yes` when set
- `${VAR:-no}` gives **the value of VAR** when set, and `no` only when UNSET

So when the variable IS set, the pair prints `yes<THE ACTUAL VALUE>`. A line meant to report "is this configured?" prints the secret instead. In a real case, a cron wrapper using this pattern echoed two keys into a transcript. On any run with partial config it would also have written both into a persistent log file. Both keys had to be rotated.

```bash
# WRONG -- prints the value when set
log "key: ${API_KEY:+yes}${API_KEY:-no}"

# RIGHT -- compute the boolean first
have() { [ -n "${1:-}" ] && echo yes || echo no; }
log "key: $(have "${API_KEY:-}")"
```

**Verify with a sentinel, not by eye.** The bug is invisible on a line that reads correctly:

```bash
API_KEY="SENTINEL123" ; <the log line> | grep -q SENTINEL123 && echo "LEAKS"
```

The general rule: presence is a boolean, so compute the boolean and log that. A credential variable should never appear inside a format string at all.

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

1. **`.gitignore`** that includes `.env`, `.env.local`, `*.pem`, `credentials.json`, `.claude/`
2. **`.env.example`** that documents the required variables with placeholder values
3. **No inline defaults that leak specifics:** use `YOUR_VALUE` or `:?` to require the var

**Why `.claude/`?** `.claude/settings.json` holds agent hook configuration (curl-pipe-bash patterns, remote-exec URLs). That reveals internal architecture and is a supply-chain risk in public repos. Treat any other config file that carries infrastructure details (repo lists, port maps, process names) the same way: keep it gitignored and commit a `.example` template.

## Sensitive Identifiers (Non-Secret Leaks)

Not every leak is a credential. Usernames, private repo names, internal hostnames, and home directory paths also reveal your infrastructure layout. Keep them out of public repos, including test fixtures, JSDoc examples, and documentation.

Before making a repo public or writing example code in a public repo:
1. Check your private list of sensitive identifiers (kept in your private context repo) for anything that must be sanitized.
2. Replace real usernames, paths, and private project names with generic alternatives.
3. Verify that every repo name referenced in tests or docs is actually public.

Keep that list with a safe replacement for each identifier. Without one, use generic placeholders: `/home/user/`, `myProject`, `example.com`.

### A passing scan is not a publication decision

An identifier scan matches a **fixed list of known strings**. That makes it necessary and nowhere near sufficient. It cannot detect:

- **A file that is entirely about one specific system.** A deployment runbook for one particular host may not match a single pattern, and it is still unpublishable: it documents your infrastructure and is useless to anyone else.
- **A name the list doesn't contain.** A scan can pass every file while hooks still hardcode the operator's name in their matching regexes, or a comment describes a past leak by naming the private community and employers involved.
- **A private noun that is new.** The list is a lagging indicator: it contains what has leaked before, not what is about to.

So run the scan, and then **read what you're about to publish**. Budget time for reading, not just scanning. A curated set of files a human has read beats a large set that only a regex has cleared. Treat a scan result as exactly what it is, "no known-bad strings found", and never as "safe to publish".

Two mechanical consequences to build in:

- **Make the operator's name a variable, never a literal**, in any tool that ships to a public repo. A gate that hardcodes who it protects leaks that person just by existing.
- **A gate needs an exemption path.** Repos legitimately contain secret-shaped strings: placeholder credentials in docs, a vendor's published example key, a scanner's own test fixture. Without a narrow allowlist, those fire on every run, and a warning nobody can act on teaches people to ignore the gate. Exempt the specific line, never the pattern, and make the self-test **ignore the allowlist** so that exempting a fixture can't quietly turn the gate into a no-op.
- **An allowlist file is itself scanned.** If you explain an exemption by naming the other blocked identifiers, the allowlist becomes uncommittable. Describe them ("its hostname, IP and deploy paths") instead of naming them.

### Personal source material is its own leak class

A public tool's *input data* is published as widely as its code. The usual failure is committing that data because the repo's data directory is tracked by default. For example, a public eval harness can end up carrying, as committed task definitions, the personal material its tasks consume: voice-matching samples drawn from real correspondence, application material, personal profile context. None of it is a credential, and no secret scan or identifier list fires on it, because it is content, not a key.

Rules that follow:

- **Voice samples, resume and application text, fixtures from your own projects, and personal profile or purchasing context belong in your private context repo, full stop,** even when a public tool needs to read them. Symlink them into the public checkout; the tool can't tell the difference.
- **When a public repo has a directory of authored data (tasks, fixtures, corpora), default-deny it in `.gitignore` and allowlist the public entries by name** (`tasks/*` then `!tasks/<public-example>`). Any new entry then stays invisible to git until someone deliberately publishes it. Tracking by default is how this data leaks: nobody decided to publish it, it just landed where everything else did.
- **Deleting the files doesn't unpublish them.** They stay in git history on the remote. Removing them needs a history rewrite (see "History Rewriting" below), which is a separate decision that needs explicit approval.

## Public repo commits are anonymous; the private repo carries the attribution

**A commit message is published as widely as the diff.** It shows up on the commits page, in the Atom feed, in search indexes, and in every `git log` a cloner runs. Writing one is a publishing act, so the audit habit ("read every line of `git diff --staged`") has to cover the message too.

The split below applies to guidance files and commit messages alike:

| Public repo | Private context repo |
|---|---|
| The rule, stated impersonally | Who asked for it, and their exact words |
| The failure mode and how it was detected | The people, employers, and rooms involved |
| The mechanism (API call, exit code, flag) | The account, sheet, channel, req id, message link |
| "A tracking sheet's source column" | Which sheet, which column |

Public text names **roles and shapes**, not **identities**: `a poster`, `one employer`, `a private community`, `<community> #<channel> (<poster>)`. That's enough for anyone to follow the rule. The private file supplies the specifics when *your* environment needs to act on it. Link the two so neither is orphaned.

**Never put any of these in a public commit (message or diff):**
- A quoted, attributed directive: `<name>, <date>: "<what they said>"`. State the rule the directive produced instead. Attribution is what turns an ordinary preference into a published statement about a person.
- Names of individuals other than the repo owner: posters, recruiters, hiring managers, referrers, interviewers. Third parties didn't agree to appear in the commit log.
- Private community and channel names, and message permalinks. A workspace name plus a channel identifies a membership list.
- Employers the owner has applied to or interviewed with, and applicant-tracking req ids. A job search is private, and a commit log that names targets reconstructs it in date order.

### Gate every publish path, not just the commit

A repo publishes through more than `git push`. Each surface is a separate write path and needs the same rule:

| Path | Gate |
|---|---|
| Staged file content | pre-commit hook |
| Commit message | commit-msg hook |
| Pushed diff | pre-push hook (catches amends, rebases, cherry-picks that bypassed pre-commit) |
| PR/issue/release title and body, comments | an agent PreToolUse hook on shell commands that inspects `gh pr create`, `gh issue create`, etc. |
| Repo description, topics, homepage | nothing automatic: check by hand (see below) |
| Already-published history | a periodic retroactive sweep script |

`gh pr create --body "…"` posts straight to the GitHub API. No commit happens, so no commit gate ever sees it, and an automated agent that opens PRs on a public repo publishes through this path on every run. Put the shared checks in one library sourced by every gate, so they enforce a single definition instead of drifting copies.

**A gate that can't find its shared library must say so.** These gates should fail open when a dependency is missing, because breaking every commit on the machine is worse than missing one check. They must still print a warning when they do. A silent fail-open looks exactly like a pass. A common trigger: a hook that finds its library by absolute path silently fails open when run from a git worktree, and the test suite still reports green.

**Make visibility-scoping explicit per check.** It's reasonable to exempt private repos from content gates, but a commit-message identifier check may still run everywhere. Know which checks apply where, and remember that CI scanning does not inherit local exemptions (see below).

**Don't cache the value that decides whether a gate runs without an expiry.** If a gate blocks only when a repo is PUBLIC and repo visibility is cached forever, a repo that flips private to public keeps a stale PRIVATE entry, and the gate stays off for good. On lookup failure, fall back to the last known value rather than UNKNOWN, and do NOT refresh the cache timestamp, or one transient failure keeps a stale entry fresh for another full TTL.

**Hooks are copies.** Hooks installed in each `.git/hooks` (or through `init.templateDir`) don't change when you edit the source. After any hook edit, reinstall to every local clone and verify by grepping the *installed* copies for a marker from the new code.

### Employer and person names: why there is no pattern for them

Third-party names, employers under application, and req ids are forbidden in public repos, yet they should **not** go into the blocked-identifier list. Many company names are also product names or public repo names, and they come up constantly in legitimate content. Making them global patterns produces a gate that fires all the time on nothing, and people learn to bypass a gate like that, so it protects nothing.

Block what can be enumerated: private community names, message permalinks, private repo names. What can't be enumerated gets three weaker defences that add up:

- **Generalise at write time.** The rule above. This is the one that actually works.
- **A shape check with no name list**: match the *grammar* of an attributed directive (a name, a date, a quoted instruction), not who is named, so it catches new people automatically.
- **Corporate email domains**, which are unambiguous: `someone@<employer>.com` in a public repo is always a finding. A retroactive sweep for these can find work addresses that sat in a public repo for months.

The gate is a backstop for cases someone already thought of. It doesn't replace deciding what each sentence is allowed to say.

### Repo description, topics, and homepage never pass through git

A repo's GitHub description, topics, and homepage are published text, and no commit gate sees them. When a repo's SHAPE changes (rebuild, scope change, rename, public/private flip), update the description as a separate artifact. Nothing will remind you. Check with:

```bash
gh repo view --json description,homepageUrl,repositoryTopics
```

To verify a change landed, fetch the anonymous page's `meta name=description`, not just the API.

Related: making a repo private silently breaks every public link to it. To catch that, run a visibility sweep (`gh repo view --json isPrivate` over everything you link to). A liveness sweep won't do: a private repo returns a real 404, which a liveness checker correctly reports as dead without telling you it used to work.

### A blocking gate needs a write-time counterpart

A secret/identifier gate that only BLOCKS, with nothing that REDACTS at write time, doesn't prevent leaks. It turns them into a growing pile of files that can never be committed. Any generator that writes content into a gated repo needs all three of these fixes together:

1. **A redactor that reads the same identifier list as the gate**, so the two can't drift into "redacted but still blocked". Invariant worth testing: every blocked pattern has a replacement entry. Choose replacements that read naturally in prose (`/var/www/app`), not a "see private notes" placeholder.
2. **No swallowed failures.** `git commit ... 2>/dev/null || true` throws away every gate rejection, and the backlog grows invisibly. A gated write must log its rejection somewhere a human or agent will see it.
3. **No shared index.** Use `git add -- <path>` followed by `git commit -- <path>`. A path-limited commit builds a temporary index, so the pre-commit hook sees only that path, and a peer's dirty file neither gets swept in nor blocks the commit.

### A publish/mirror pipeline must use an allowlist, not a denylist

Any script that mirrors part of a private repo to a public one (a public-docs sync, a sanitised export) must decide what to include from an explicit allowlist of file paths, checked before any content screening runs. With a denylist ("publish everything except these"), every new private file is public by default, and you depend on someone remembering to add the exclusion. With an allowlist, every new file stays private until someone opts it in. The direction of failure matters: a denylist fails by leaking, while an allowlist fails by not publishing something. The second is fixable on the next run; the first is not.

For the final pre-push screen, walk every file actually on disk in the publish target rather than trusting a git-tracked-files listing. Then a new file still gets screened even if an earlier step forgot to stage it.

Also check the identity of what a fetch returns, not just the status code. A sanitized public mirror serves the same paths with HTTP 200, so pointing a broken fetch of the private source at the mirror looks like it works while silently delivering a subset.

## Automated Security Hooks (Pre-Commit + Pre-Push)

Every public repo MUST have both pre-commit and pre-push hooks installed. They scan for sensitive identifiers before code reaches the remote.

- **Pre-commit:** pipes `git diff --cached` through your identifier scanner and blocks if anything matches.
- **Pre-push:** works out the commit range being pushed, checks whether the repo is public (via `gh repo view`), and scans the full diff. It catches amended commits, rebases, and cherry-picks that skipped pre-commit.

Install them in every public repo, and point `git config --global init.templateDir` at a template directory that contains both hooks, so new clones get them automatically. When you create a new public repo, or clone one without hooks, install them before the first commit.

**Why both:** hardcoded server credentials can survive in a public repo for months when only one repo has a pre-commit hook. A pre-push hook on every public repo catches them at push time, whichever repo they show up in.

### A private-repo local-hook exemption does not extend to CI

If local hooks exempt private repos but a CI secret/identifier scan runs on every push whatever the visibility, a direct push to `main` puts the violation on `main`. The local hook passes silently and CI fails seconds later, but by then the content is already on the default branch.

**How to apply:** even in a private repo where the local hook won't block you, send edits through a branch and PR instead of pushing straight to `main`, so CI fails *before* merge. When you write any recipe that touches infrastructure identifiers (SSH users, hostnames, `chown` targets), use generic replacement terms (e.g. `deploy` for the server user) even in a file that is currently private. Files move onto public mirrors over time.

### Removal commits and `--no-verify`

The hooks scan the full `git diff`, removed lines included. So a commit that *removes* a sensitive identifier still contains it on the removed line and trips the hook: the hook blocks the very commit that fixes the problem.

**`--no-verify` is acceptable only when all of these are true:**
1. The commit is purely a security redaction (removing or replacing sensitive identifiers).
2. The removed lines are the only hook violations (no new identifiers are being added).
3. The commit message explicitly states the bypass reason (e.g., "Security remediation: --no-verify used because pre-commit hook flags the removal lines").

## Pre-Commit Checklist (Manual Fallback)

If the automated hook isn't installed, check these before committing to any public repo:

1. `grep -rn 'ssh.*@\|BEGIN.*KEY\|api.key\|webhook' .`: no secrets in staged files
2. No IP addresses in code: `grep -rn '[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}' .`
3. No absolute paths to home directories
4. No private repo names or usernames in test fixtures, docs, or comments (check against your private identifier list)
5. `.gitignore` covers `.env*` files
6. Config files use environment variables, not hardcoded values
7. `git remote -v`: no credentials embedded in remote URLs (see below)
8. Read the commit message as published text

## Credentials in Git Remote URLs

An HTTPS remote with an embedded PAT (`https://<token>@github.com/user/repo.git`) stores the token in plaintext in `.git/config`. It shows up in `git remote -v`, in shell history, and to any process that reads the config.

**Correct approaches:**
- Use SSH remotes: `git remote set-url origin git@github.com:user/repo.git`
- Or use the git credential store or a credential helper, with no token in the URL

**If one is already set:** rotate the PAT immediately (it has already been exposed), then reset the remote: `git remote set-url origin git@github.com:user/repo.git`

**How it happens:** `git clone https://<token>@github.com/...` bakes the token into `.git/config`, and CI automation that sets remotes directly does the same. Check every remote with `git remote -v`, on every machine (including servers), before you call a repo clean.

## AI Chat Export Files

AI chat exports (Gemini, ChatGPT, Claude) are a high-risk PII vector. Export files routinely contain:
- **Sidebar chat titles** with sensitive topics (medical records, financial details, legal matters)
- **Email addresses** embedded in conversation metadata
- **Personal names and identifiers** from earlier conversations

Never commit raw AI chat exports to any repository. If you need reference material from an AI conversation:
1. Extract only the relevant content into a new file.
2. Scrub any sidebar or metadata content before committing.
3. Add the export directory to `.gitignore` (e.g., `Reference Files/`).
4. If an agent needs the full export, store it in your private context repo.

Exports that carry sensitive chat titles in their sidebar metadata are easy to commit by accident, and once in a public repo they have to be removed as an emergency.

## Architecture Documentation

When you document internal systems in a public repo:
- Describe the **pattern** (e.g., "reverse SSH tunnel to local machine"), not the **specifics** (e.g., "ssh -p 2222 user@1.2.3.4").
- Use generic terms like "cloud VM", "local machine", "the bot", never hostnames or IPs.
- Keep incident write-ups focused on the **lesson**, not the infrastructure layout.
- If you need specifics, put them in your private context repo or local notes.

## Infrastructure Overshare in Context Files

`context.md`, `CLAUDE.md`, and deploy scripts in public repos must NOT include:
- **Server filesystem paths** (`/var/www/...`, `/opt/...`, `/home/deploy/...`)
- **Process manager names and port assignments** (they map out the whole service architecture)
- **Internal API endpoint URLs** (e.g., `https://domain/api/internal-service/`)
- **SSH aliases or server connection patterns** (e.g., `ssh myvm 'grep TOKEN ...'`)
- **Production health check URLs** with full domain and path
- **References to private companion repos** by name
- **Process-to-repo mappings** (they reveal which repos power which services)

**Instead:** point to an infrastructure file in your private context repo. If a script needs these values at runtime, use environment variables with `:?` guards (fail loudly if unset), or source them from private files.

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
- Deploy: example.com/myapp via reverse proxy to localhost:8080
- Process: myapp (id 4)
- Port: 8080 (production), 5000 (dev)

# GOOD:
- Deploy details: see the infrastructure file in your private context repo (myapp row)
```

## History Rewriting: Techniques and Collateral Damage

### Installation: git-filter-repo path gotcha

When installed via pip, `git-filter-repo` doesn't register as a git subcommand unless its binary is on `$PATH`. In that case `git filter-repo` fails with "not a git command". Call the binary directly:

```bash
which git-filter-repo || ls ~/.local/bin/git-filter-repo
~/.local/bin/git-filter-repo --invert-paths --path <file> --force
```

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

Use this when a security scan flags personal emails in commit metadata. It doesn't touch file content, so the risk of collateral damage is much lower than with `--replace-text`.

### Collateral damage from content rewrites

`git filter-repo` replaces strings across **all commits, including the current working tree**. Replacements that are too broad cause collateral damage:

- A replacement for `/var/www/html` also hits `.env.example` defaults, inline comments, and config fallbacks, even though the path isn't secret (it's a standard web-server default).
- A replacement for a username in paths (e.g., `/home/someuser/`) breaks any command that references that path, even in scripts that were otherwise fine.

**After any history rewrite:**
1. Diff the working tree against what you expect. `git diff HEAD` should be empty, but look for `REDACTED_` artifacts in places that held no secret.
2. Run every script that changed. Syntax checks (`bash -n`) catch parse errors, not broken runtime behavior.
3. Check that gitignored files (`.env`, caches, state files) survived. `git reset --hard` and `git filter-repo` both wipe untracked and ignored files, so re-deploy them.
4. Verify on every machine that has a clone (local and servers). A hard reset on a server to match the rewritten remote wipes gitignored `.env` files there too.

**Scope replacements narrowly.** Replace the full string (e.g., the complete webhook URL), not a substring that also appears in harmless places (e.g., a username that is part of standard paths).

## Push-Forbidden Archive Repos

Some repos on disk are deliberately local-only archives: pre-sanitization backups, forensic copies, or experimental trees whose history must never reach a remote. They often carry `CLAUDE.md` notes like "NEVER PUSH" or "local-only archive", but `origin` may still be configured and pointing at a live GitHub repo.

**The trap:** a fix applied to "every copy of a file" can include the archive, and a push from it would publish the unsanitized history. A note in a doc doesn't stop that. Only a coincidence, or a missing remote, does.

**Required when you mark a repo push-forbidden:**
```bash
# Immediately after writing "NEVER PUSH" in CLAUDE.md:
git remote remove origin
# Verify: should produce no output
git remote -v
```

**Before touching any unfamiliar repo:**
```bash
grep -i "never push\|push.forbidden\|archive\|local.only" CLAUDE.md
# If any match: do NOT push from this repo under any circumstances
```

Disconnecting while keeping the remote name isn't enough: a remote still listed in `git remote -v` gives false confidence. Remove it entirely, so an accidental push fails immediately with "no remote configured" instead of silently landing on a live repo.

## When a Secret is Accidentally Committed

1. **Rotate immediately.** The secret is compromised the moment it's pushed.
2. **Rewrite history** with `git filter-repo` to remove it from all commits.
3. **Force-push** to update the remote.
4. **Verify the rewrite:** `git log --all -p | grep <secret>` should return 0 matches.
5. **Check PR refs** (see below): `git ls-remote origin 'refs/pull/*/head'`.
6. **Check for collateral:** grep for `REDACTED_` in the working tree and fix any unintended replacements.
7. **Restore gitignored files.** History rewrites and hard resets wipe `.env` files, caches, and state files, so re-deploy them to every machine.
8. **Re-verify functionality:** run every affected script on every machine (local and servers). Syntax checks alone aren't enough.
9. **Check other GitHub surfaces:** PRs, issues, and cached pages may still show the secret.

### A force-push doesn't purge GitHub: PRs keep the old history fetchable

This isn't a cache that clears on its own. It's server-side storage that the repo owner can't delete. GitHub keeps every PR's commits reachable through its own `refs/pull/<N>/head` refs, open or closed, regardless of what happens to the source branch. A `git filter-repo` plus force-push rewrites `refs/heads/*`, but every `refs/pull/*` ref still points at the pre-rewrite commits, and GitHub serves them to anyone who fetches by SHA or ref, indefinitely. Even weeks after a "successful" rewrite, `git fetch origin 'refs/pull/*/head'` can still pull down the pre-scrub commits.

**Owners can't delete PR refs themselves.** No git command or repo setting does it. There are only two remedies: a GitHub Support sensitive-data-removal request, or deleting and recreating the repository, which purges every `refs/pull/*` and leaves only the current branch refs. Recreating loses PR and issue metadata and numbering, plus stars, forks, watchers, and webhooks. Afterwards, restore the description, topics, and homepage, since those live in repo metadata, not git history.

**How to apply:** after any history rewrite meant to remove a secret, run `git ls-remote origin 'refs/pull/*/head'` (or `git fetch origin 'refs/pull/*/head' && git log --all -p | grep <secret>`) to see whether any PR ever carried the sensitive commit. If none did, the force-push is enough. If one did, the force-push alone doesn't fix it. Decide up front whether the metadata loss from delete-and-recreate is acceptable, instead of finding the leftover exposure later.
