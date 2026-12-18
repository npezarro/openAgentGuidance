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

### Stop Hook Safety

Classify every Stop hook by what it does:
- **Tier 1, observation:** logs or posts, never invokes Claude.
- **Tier 2, verification:** checks state and may block the stop once.
- **Tier 3, Claude-invoking:** runs `claude -p` or otherwise starts a session.

Every Tier 3 hook must source a shared guard library rather than carry its own inline checks. The library should provide:
- an **env var circuit breaker** (set a variable before invoking Claude; the hook exits immediately if it sees it set),
- a **PID lockfile** so only one instance runs at a time,
- a **per-hour rate limiter** that refuses to invoke Claude past a fixed cap.

**Lesson:** a Stop hook that ran a session scorer via `claude -p` on every session exit re-triggered itself when the scorer's own session exited. It produced thousands of recursive sessions in one day and burned most of a week's token budget. Any hook that invokes Claude will eventually fire on its own child session unless an env var guard stops it.

## Concurrent Sessions in One Checkout

Two sessions sharing one working tree will silently revert each other's edits and fight over the branch. Give each session its own git worktree, and use real locks (lockfile or `flock`) for anything that must run as a singleton. When something keeps reverting, check for another live session in the same checkout before debugging the code.

## Job Recovery Safety

When a job runner recovers persisted jobs on startup:
- **PID alive:** Re-attach and monitor for completion. Do not re-execute.
- **PID dead:** Extract partial output, mark as failed, notify the user. Do not re-run automatically.
- **Multi-step job partially complete:** Re-queue from the last completed step, not from scratch.

**Never** automatically re-execute a failed job. The failure may have been caused by the job itself (e.g., it deployed the runner). Automatic re-execution would repeat the failure.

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
2. **Restrict to safe content types:** Only auto-generated or temporary content is eligible for bulk deletion (e.g., unlisted short clips, draft posts). Never bulk-delete public, private, or manually curated content.
3. **Filter by metadata:** Apply duration, privacy status, date range, and ownership filters to exclude anything that shouldn't be touched (e.g., skip full-length videos when deleting shorts by filtering <=90s).

**Why:** Platform deletions are irreversible. A wrong date range or missing filter can wipe out manually curated content. The confirmation step and content-type restriction ensure only disposable items are at risk.

## Verify Before Asserting

Don't claim the user did something (submitted an application, sent an email, published a post) unless you can verify it through an authoritative source. The existence of prep materials, drafts, or related files does NOT confirm the action was completed.

**Why:** An agent asserted the user had applied to a role because prep materials existed in their cloud drive. The application was never submitted, and the wrong context was passed on to a third party.

**How to verify:**
- **Applications/emails:** Check the sent mailbox for the message or confirmation
- **Blog posts:** Check the live URL
- **Deploys:** Check the process manager status and server logs on the host itself
- **Git pushes:** Check `git log origin/main` or `gh pr list`
- **Any user action:** Look for the completion artifact, not the preparation artifact

## Rule Digest

One line per lesson.

- **Self-Deploy Loop Prevention:** Never deploy or restart a service from within a job that service spawned.
- **Restart-Recovery Loop:** A deploy triggered externally while a recoverable job runs can loop forever (deploy, kill, restart, recover, deploy); cap recovery attempts per job and defer deploys while jobs are active.
- **Restart Storm Detection:** More than 5 restarts in under 5 minutes is a storm: stop the process first (`pm2 stop <name>` or equivalent), read the logs, fix the root cause, then start it again.
- **Storm detection must key on a crash-loop counter, not a cumulative one:** with PM2, use `unstable_restarts` (resets) rather than `restart_time` (cumulative, never resets), or every long-lived process eventually reads as a storm.
- **Bash `pipefail` + `grep -c` Silent Failure:** Use `grep -c 'pattern' || true`. `grep -c` already outputs `0` on no match: it just needs the exit code suppressed, not a fallback echo.
- **A pipeline reports the LAST command's exit code:** never end a pipeline with `&& echo "<success>"`.
- **A blanket rename across executable files is a destructive edit:** a repo-wide `sed` looks like a rename and behaves like a rewrite. Scope it, review the diff, and run the tests.
- **Programmatic edits to a shared config must preserve formatting:** rewriting a JSON config with `json.dump(...)` reformats the whole file. Make targeted edits or preserve the original indentation and key order.
- **Regenerating from a source of truth deletes whatever only exists live:** when a live artifact (crontab, DNS zone, firewall ruleset, service config) is generated from a checked-in file, the source drifts behind the moment anyone edits the live copy. Diff live against source and fold live-only entries back in before regenerating.
- **Headless Claude CLI needs an explicit permission mode:** every `claude -p` invocation without a TTY (cron, subprocess, server route, background job) must include `--dangerously-skip-permissions` (or an equivalent non-interactive permission setting), or it hangs waiting for approval.
- **Detect rate limits in Claude CLI wrappers:** after collecting stdout from any `claude -p` subprocess, check for rate limit patterns before treating the output as valid.
- **`set -e` makes post-hoc exit-code capture dead code:** capture the exit code in the same statement (`cmd || rc=$?`) so `set -e` never sees the failure.
- **`set -e` kills functions ending in a guarded `&&`:** write `if [ -n "$VERBOSE" ]; then log "$*"; fi` (a false `if` returns 0), or end the function with `|| true` / an explicit `return 0`.
- **Cron output redirects into root-owned dirs die silently:** a non-root crontab line that redirects into `/var/log/` never runs its command. Log to a user-writable path.
- **Unattended jobs that take irreversible external actions:** a job that spends, sends, cancels or files needs five guards: gate on identity, cap the magnitude, an idempotency state file, a `--dry-run` that stops just before the irreversible call, and a report on every outcome.
- **Health monitor self-exclusion:** any monitoring daemon that iterates over managed processes (e.g., `pm2 jlist`) must exclude its own process name from health checks.
- **Shared poller resource gates must be scoped to the executing machine:** a memory or disk watchdog inside a poller shared across hosts must check only the host it runs on; add a flag (e.g., `skipMemoryWatchdog`) to disable it where it does not apply.
- **Never leave a repo's main checkout on a merged feature branch:** verify the branch is a strict subset of `origin/<default>` (`git diff origin/main HEAD --stat` empty or default-only), then `git checkout main && git merge --ff-only origin/main`.
- **Never inline single-quoted code in `ssh host 'block'`:** the whole remote command is already in single quotes, so any inner single quote breaks it. Pipe a script via stdin (`ssh host bash -s < script.sh`) or use a quoted heredoc.
- **Use the SSH config alias, not a bare IP:** a bare-IP `ssh` skips the `Host` entry that carries the right user and key and fails with "Permission denied (publickey)".
- **Audit the Claude Code version on every host and pin fan-out/search defaults before upgrading:** hosts drift apart, and a new default can change cost or behavior of unattended jobs.
- **Unpinned Docker installs make rebuilds a silent no-op:** cached layers keep the old version; pin versions. Also, `docker exec` runs as root by default, so probing `claude` auth that way false-alarms; exec as the user that owns the credentials.
- **Sandbox network strict allowlists can break in Docker bridge networks and WSL:** test the allowlist on the actual host before enabling it for unattended jobs.
- **A recovery action that cannot fix the condition must be gated on classifying the condition first:** restarting a service will not fix an expired credential or a full disk.
- **A retry cap must not be spent on an infrastructure outage:** a bounded-retry loop (MAX_ATTEMPTS, cron every N minutes) permanently kills every in-flight job when the dependency is down longer than cap x interval.
- **A 429 or 503 from a dependency is a verdict on its quota, not on the row:** refund the retry attempt.
- **A tick-based scheduler must degrade to its last good cached state during an outage:** do not treat the outage as a job failure or dispatch new work into it.
- **A watchdog that kills out of band must set a kill reason:** otherwise the death reads as success.
- **A two-signal liveness check is only as strong as its weaker signal:** a silently empty extraction degrades it without warning. Treat an empty signal as unknown, not healthy.
- **A recurring job that reports only on success makes an outage indistinguishable from a quiet day:** report failures and "nothing to do" explicitly.
- **A boot-only reaper misses jobs stranded inside a still-running process:** also reap on a schedule.
- **A step reported as informational text when skipped will be skipped indefinitely:** make a skipped required step a failure or a visible warning.
- **A destructive remedy must be gated on a positive match:** never on "not one of the known-benign cases".
- **A single Claude Code session on WSL2 can OOM the whole VM:** it kills every session and every service at once. Cap WSL memory in `.wslconfig` and keep parallel heavy builds bounded.
- **A WSL start-at-boot scheduled task must run as the distro-owning user (S4U logon), not SYSTEM:** SYSTEM does not see the user's distro.
- **A benign-skip guard on a nightly job needs a consecutive-skip backstop:** alert after N skips in a row.
- **A desynced PM2 daemon can make `pm2 restart` fail with "Process <id> not found" for every process:** only `pm2 update` / `pm2 resurrect` fixes it, and that restarts every service, so it is a human decision.
- **A Claude Code CLI can accept a `--model` id that doesn't serve what it claims:** a stale CLI may accept a newer id and silently serve an older model; a current CLI may accept a nonexistent id, warn only on stderr, exit 0, and answer on a fallback model. Verify the served model (`--output-format json`, read `modelUsage`) on the exact host and PATH in use, and confirm the id exists (`GET /v1/models/<id>`; `not_found_error` means no such model).
- **A headless `claude -p` batch caller needs a timeout sized to real concurrency, explicit `--model`/`--effort`, and a non-zero exit on any item's failure.**
- **A logical delete spanning an index update and an irreversible resource removal must write the index first and remove the resource last:** a crash between steps then leaves an orphaned but recoverable resource instead of a stuck, undeletable index row.
- **Stripping inherited `CLAUDE_CODE_*` vars before a headless `claude` call also strips `CLAUDE_CODE_OAUTH_TOKEN`:** restore the job's own long-lived token from its `.env` file after stripping, never from `process.env`, or a parent session's token silently stands in.
- **Clear a retry/backoff cooldown with a confirmed-success check right after the corrective action:** not only on the next scheduled poll, or a resolved condition still pays out the old cooldown before the system can respond to the next need.
