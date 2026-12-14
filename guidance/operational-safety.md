<!-- Load when: self-deploy loops, restart storms, hook loops -->
# Operational Safety

Prevent feedback loops, restart storms, and cascading failures in automated systems.

## Hook Loop Prevention

Auto-posting hooks (blog, chat notifications) run on every Claude turn. If a hook failure triggers a retry or a new Claude session, you get an infinite loop.

**Rules:**
- Hooks must be fire-and-forget. Never retry on failure.
- Hooks must not spawn new Claude sessions without recursion guards.
- Hooks must have timeouts (10s max). A hung webhook should not block the session.
- If a hook fails, log the failure and continue. Do not abort the parent session.

### Stop Hook Safety Framework

Classify every Stop hook by what it does:
- **Tier 1, observation:** logs or posts; never blocks, never invokes Claude.
- **Tier 2, verification:** checks state and may block the stop once; never invokes Claude.
- **Tier 3, Claude-invoking:** runs `claude -p` or otherwise starts a session. Highest risk.

Every Tier 3 hook must source one shared guard library rather than carrying its own copy. The library must provide:
1. **Env var circuit breaker:** the hook sets a marker variable before invoking Claude and exits immediately if it already sees that variable.
2. **PID lockfile:** only one instance runs at a time.
3. **Per-hour rate limiter:** a hard cap on invocations per hour, regardless of cause.

**Lesson:** a Stop hook that ran a headless session scorer on every session exit was re-triggered by the scorer's own session exit. It recursed thousands of times in a day and burned most of a week's token budget before anyone noticed. An env var guard plus a content pattern match stopped it; the guard library makes that the default.

## Concurrent Sessions in One Checkout

Two sessions sharing one working tree will overwrite, revert, or commit each other's changes.
- **Shared tree:** give each session its own `git worktree`. Never run two editing sessions in the same checkout.
- **Singletons:** anything that must run once (a deploy, a migration, a cron job) needs a real lock (`flock` or a lockfile with a PID check), not a convention.
- **When something keeps reverting:** suspect another session first. Check for other live sessions and worktrees before debugging the code.
- Keep this guidance in one place. Rules about concurrency that grow multiple homes, written by sessions that cannot see each other, are the problem itself in miniature.

## Job Recovery Safety

When a service recovers persisted jobs on startup:
- **PID alive:** Re-attach and monitor for completion. Do not re-execute.
- **PID dead:** Extract partial output, mark as failed, notify the user. Do not re-run automatically.
- **Multi-turn job partially complete:** Re-queue from the last completed turn, not from scratch.

**Never** automatically re-execute a failed job. The failure may have been caused by the job itself (e.g., it deployed the service that runs it). Automatic re-execution would repeat the failure.

## Postmortem Template

When a feedback loop or restart storm occurs, document it:

```
### Incident: [Short description]
**Date:** YYYY-MM-DD
**Duration:** How long the loop ran before intervention
**Trigger:** What action started the cascade
**Mechanism:** How the loop sustained itself
**Resolution:** How the loop was broken
**Prevention:** What guard was added to prevent recurrence
```

Add the entry to the project's `context.md` under a "Known Issues" or "Incident Log" section so future sessions are aware.

## Irreversible Content Deletion

When bulk-deleting content on external platforms (video hosts, social media, cloud storage), apply strict safeguards:

1. **Gather and confirm first:** Build the full list of items to be removed and present it to the user for confirmation before deleting anything. This catches mistakes in date ranges, filters, or account selection.
2. **Restrict to safe content types:** Only auto-generated or temporary content is eligible for bulk deletion (e.g., unlisted auto-generated clips, draft posts). Never bulk-delete public, private, or manually curated content.
3. **Filter by metadata:** Apply duration, privacy status, date range, and ownership filters to exclude anything that shouldn't be touched (e.g., skip full-length videos when deleting shorts by filtering <=90s).

**Why:** Platform deletions are irreversible. A wrong date range or missing filter can wipe out manually curated content. The confirmation step and content-type restriction ensure only disposable items are at risk.

## Verify Before Asserting

Don't claim the user did something (submitted an application, sent an email, published a post) unless you can verify it through an authoritative source. The existence of prep materials, drafts, or related files does NOT confirm the action was completed.

**Why:** An agent asserted the user had applied to a role because prep materials existed in cloud storage. The application was never submitted, and the wrong context was passed on to a third party.

**How to verify:**
- **Applications/emails:** Check the sent folder or a confirmation email
- **Blog posts:** Check the CMS or the live URL
- **Deploys:** Check the process manager status and server logs on the server itself before asking the user
- **Git pushes:** Check `git log origin/main` or `gh pr list`
- **Any user action:** Look for the completion artifact, not the preparation artifact

## Rule Digest

One line per lesson, in the order they were learned. When a new lesson arrives, edit, merge, and dedupe into this list rather than appending dated sections.

- **Self-Deploy Loop Prevention**: Never deploy or restart a service from within a job that service spawned.
- **Restart-Recovery Loop**: A deploy triggered externally while a recoverable job runs can loop forever (deploy, kill, restart, recover, deploy); cap recovery attempts per job and defer deploys while jobs are active.
- **Restart Storm Detection**: More than 5 restarts in under 5 minutes is a storm: stop the process first (e.g. `pm2 stop <name>`), read the logs, fix the root cause, then start it again.
- **Key storm detection on a counter that resets**: Use a crash-loop counter that resets on stable uptime (PM2's `unstable_restarts`), never a cumulative lifetime counter (`restart_time`), or every long-lived process eventually reads as a storm.
- **Bash `pipefail` + `grep -c` Silent Failure**: Use `grep -c 'pattern' || true`. `grep -c` already outputs `0` on no match; it just needs the exit code suppressed, not a fallback echo.
- **A Pipeline Reports the LAST Command's Exit Code, So Never Chain a Success Message Off One**: never end a pipeline with `&& echo "<success>"`.
- **Blanket Rename Across Executable Files Is a Destructive Edit**: A repo-wide `sed` looks like a rename and behaves like a rewrite. Scope it, diff it, and run the tests before committing.
- **Programmatic Edits to a Shared Config Must Preserve Formatting**: Rewriting a JSON config with `json.dump(...)` reformats the **whole file**. Make targeted edits, or confirm the diff touches only the intended keys.
- **Regenerating From a Source of Truth Deletes Whatever Only Exists Live**: When a live artifact (a crontab, a DNS zone, a firewall ruleset, a service config) is generated from a checked-in source file, the source drifts behind the moment anyone edits the live copy. Diff live against source and fold live-only entries back in before regenerating.
- **Headless Claude CLI: Permission Flag Requirement**: Every `claude -p` invocation that runs without a TTY (cron, subprocess, server route, background job) MUST include `--dangerously-skip-permissions`, or it hangs waiting on a prompt nobody can answer.
- **Claude CLI Rate Limit Detection in Service Wrappers**: After collecting stdout from any `claude -p` subprocess, check for rate limit patterns before treating the output as valid.
- **`set -e` Makes Post-Hoc Exit-Code Capture Dead Code**: capture the exit code in the same statement (`cmd || rc=$?`) so `set -e` never sees the failure.
- **`set -e` Kills Functions Ending in a Guarded `&&`**: write `if [ -n "$VERBOSE" ]; then log "$*"; fi` (an `if` whose condition is false returns 0), or end the function with `|| true` / an explicit `return 0`.
- **Cron Output Redirects Into Root-Owned Dirs Die Silently**: a non-root crontab line that redirects into `/var/log/` fails before the command runs. Log to a user-writable path.
- **Unattended Jobs That Take Irreversible External Actions**: A job that spends, sends, cancels or files needs five guards: gate on identity, cap the magnitude, an idempotency state file, a `--dry-run` that stops just before the irreversible call, and a report on every outcome.
- **Health Monitor Self-Exclusion**: Any monitoring daemon that lists processes (e.g. `pm2 jlist`) and iterates over them must exclude its own process name from health checks.
- **Wrap headless third-party agent CLIs**: Some agent CLIs default to an auto mode that edits files in headless runs, and a sandbox flag alone may not stop their write tool. Call them through a wrapper that denies writes, local reads, shell and browser actions per run.
- **Shared Poller Resource Gates Must Be Scoped to the Executing Machine**: When one polling function runs on several hosts, a resource gate (memory, disk) must measure the host that executes the work; add a flag to skip it where it does not apply.
- **A Repo's Main Checkout Must Never Be Left on a Merged Feature Branch**: Verify the current branch is a strict subset of `origin/<default>` first (`git diff origin/main HEAD --stat` should be empty or default-only), then `git checkout main && git merge --ff-only origin/main`.
- **Never inline single-quoted code in `ssh 'block'`**: `ssh host 'big block ...'` wraps the whole remote command in single quotes, so any single quote inside breaks it. Pipe a script over stdin (`ssh host bash -s < script.sh`) instead.
- **Use the SSH config alias, not a bare IP**: `ssh x.x.x.x "<cmd>"` can fail with "Permission denied (publickey)" when only named `Host` aliases carry the correct user and key.
- **Audit Claude Code version on every host and pin fan-out/search defaults before upgrading.**
- **Unpinned Docker installs make rebuilds a silent no-op**: a cached layer keeps the old version. Pin versions. Also, `docker exec` runs as root by default, so a probe of the CLI's auth there checks root's config and false-alarms; exec as the service user.
- **`sandbox.network.strictAllowlist` is not usable inside Docker bridge networks or on a WSL host**: test it on the target before relying on it.
- **A recovery action that cannot fix the condition must be gated on classifying the condition first.**
- **A retry cap must not be spent on an infrastructure outage**: A bounded-retry recovery loop (MAX_ATTEMPTS, cron every N minutes) permanently kills every in-flight job when the dependency is down longer than cap x interval.
- **A 429 or 503 from a dependency is a verdict on its quota, not on the row**: refund the retry attempt.
- **A watchdog that kills out of band must set a kill reason, or the death reads as success.**
- **A two-signal liveness check is only as strong as its weaker signal**: a silently-empty extraction degrades it without warning. Treat an empty signal as a failure, not as "no news".
- **A recurring job that reports only on success makes an outage indistinguishable from a quiet day**: report every run, or alert on a missing run.
- **A boot-only reaper misses jobs stranded inside a still-running process**: reap on a schedule too.
- **A skill or script that reports a skipped step as informational text will have that step skipped indefinitely**: make skips fail loudly or require an explicit override.
- **A destructive remedy must be gated on a positive match, never on "not one of the known-benign cases".**
- **A single Claude Code session on WSL2 can OOM the whole VM**, killing every session and service at once. Cap WSL memory in `.wslconfig` below host RAM (applies after `wsl --shutdown`).
- **A WSL start-at-boot scheduled task must run as the distro-owning user (S4U logon), not SYSTEM**, or it starts a distro the user does not own.
- **Hosts without a user D-Bus (common on WSL) cannot use `systemctl --user`**: make healing and automation bus-free (cron, the process manager) there.
- **A long-lived PM2 daemon can desync so `pm2 restart` fails "Process <id> not found" for every process**: only `pm2 update` / `pm2 resurrect` fixes it, and that touches all services, so it is a human decision.
- **A benign-skip guard on a nightly job needs a consecutive-skip backstop**: alert after N skips in a row.
- **A Claude Code CLI can accept a `--model` id that doesn't serve what it claims, two distinct ways.** A stale CLI accepts a newer id and silently serves an older model; a current CLI accepts an id that doesn't exist at all, prints only a stderr warning, exits 0, and answers on its own fallback model. Neither is caught by checking the exit code or the reply: verify the served model (`--output-format json`, read `modelUsage`) on the exact host and PATH in use, and confirm the id exists first (`GET /v1/models/<id>`; `not_found_error` means no such model).
- **A headless `claude -p` batch caller needs a timeout sized to real concurrency, explicit `--model`/`--effort`, and a non-zero exit on any item's failure**: `claude -p` is the full agentic CLI, not a thin completion call, so it can run long and use tools.
- **A logical delete spanning an index/metadata update and an irreversible resource removal must write the index first and remove the resource last**: a crash between the two steps then leaves an orphaned-but-recoverable resource instead of a permanently stuck, undeletable index row.
- **Stripping inherited `CLAUDE_CODE_*` vars before a headless `claude` call also strips `CLAUDE_CODE_OAUTH_TOKEN`**: restore the job's own long-lived token from its `.env` file after stripping, never from `process.env`, or a parent session's token silently stands in instead.
- **A retry/backoff cooldown must be cleared by a confirmed-success check right after the corrective action, not only on the next scheduled poll**: otherwise a success that gets consumed instantly still pays out the OLD cooldown before the system can respond to the next need.
