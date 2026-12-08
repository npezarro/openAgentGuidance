<!-- Load when: self-deploy loops, restart storms, hook loops -->
# Operational Safety

Prevent feedback loops, restart storms, and cascading failures in automated systems.

## Hook Loop Prevention

Auto-posting hooks (blog publishers, chat notifiers) run on every Claude turn. If a hook failure triggers a retry or a new Claude session, you get an infinite loop.

**Rules:**
- Hooks must be fire-and-forget. Never retry on failure.
- Hooks must not spawn new Claude sessions without recursion guards.
- Hooks must have timeouts (10s max). A hung webhook should not block the session.
- If a hook fails, log the failure and continue. Do not abort the parent session.

### Stop Hook Safety Framework

Classify every Stop hook by what it does:

- **Tier 1, observation:** logs or posts to your notification channel. Fire-and-forget, timeout, no retries.
- **Tier 2, verification:** inspects state (unpushed commits, failing builds) and may block the stop once. Must never block twice in a row for the same reason.
- **Tier 3, Claude-invoking:** runs `claude -p` or otherwise starts a model session. These are the dangerous ones.

Every Tier 3 hook must use a shared guard library rather than its own inline checks, and the guard must provide all three:
1. **Env var circuit breaker:** set a variable (e.g. `IN_STOP_HOOK=1`) before invoking Claude; exit immediately at the top of the hook if it is already set.
2. **PID lockfile:** only one instance runs at a time; a stale lock (dead PID) is reclaimed.
3. **Per-hour rate limiter:** hard cap on invocations per hour, after which the hook exits without running.

**Lesson:** a Stop hook that runs a scorer via `claude -p` on every session exit will re-trigger itself when the scorer's own session exits. Without a guard this produced thousands of recursive sessions in a day and consumed most of a week's usage budget. Guard by env var and by matching the content of the session that is exiting, not by one or the other.

## Concurrent Sessions in One Checkout

Multiple sessions working in the same checkout will overwrite, revert, or commit each other's work, and none of them can see the others.

- **One worktree per session.** Never let two sessions edit the same working tree. Use `git worktree add` for each session's task.
- **Real locks for singletons.** Anything that must run once at a time (a deploy, a migration, a cron job) takes an actual lock (`flock`, lockfile with PID check), not a convention.
- **A claim guard as a backstop.** A PreToolUse hook that records which session claimed a file and denies edits from another session catches what the first two miss.
- **When something keeps reverting:** check for another live session in the same checkout first, then for a cron or sync job regenerating the file, before debugging your own edit.

## Job Recovery Safety

When a service recovers persisted jobs on startup:
- **PID alive:** Re-attach and monitor for completion. Do not re-execute.
- **PID dead:** Extract partial output, mark as failed, notify the user. Do not re-run automatically.
- **Multi-step job partially complete:** Re-queue from the last completed step, not from scratch.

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
2. **Restrict to safe content types:** Only auto-generated or temporary content is eligible for bulk deletion (e.g., unlisted short clips, draft posts). Never bulk-delete public, private, or manually curated content.
3. **Filter by metadata:** Apply duration, privacy status, date range, and ownership filters to exclude anything that shouldn't be touched (e.g., skip full-length videos when deleting shorts by filtering to <=90s).

**Why:** Platform deletions are irreversible. A wrong date range or missing filter can wipe out manually curated content. The confirmation step and content-type restriction ensure only disposable items are at risk.

## Verify Before Asserting

Don't claim the user did something (submitted an application, sent an email, published a post) unless you can verify it through an authoritative source. The existence of prep materials, drafts, or related files does NOT confirm the action was completed.

**Why:** An agent asserted the user had applied to a role because prep materials existed in their drive. The application was never submitted, and the wrong claim was passed on to a third party.

**How to verify:**
- **Applications/emails:** Check the sent folder for the sent message or a confirmation
- **Blog posts:** Check the live URL
- **Deploys:** Check the process manager status and server logs on the server itself
- **Git pushes:** Check `git log origin/main` or `gh pr list`
- **Any user action:** Look for the completion artifact, not the preparation artifact

## Rule Digest

One line per lesson, in the order they were learned.

- **Self-Deploy Loop Prevention**: Never deploy or restart a service from within a job that service spawned.
- **Restart-Recovery Loop**: A deploy triggered externally while a recoverable job runs can loop forever (deploy, kill, restart, recover, deploy); cap recovery attempts per job and defer deploys while jobs are active.
- **Restart Storm Detection**: More than 5 restarts in under 5 minutes is a storm: stop the process first (e.g. `pm2 stop <name>`), read the logs, fix the root cause, then start it again. Key detection on the crash-loop counter that resets (e.g. PM2's `unstable_restarts`), not a cumulative restart count that never resets.
- **Bash `pipefail` + `grep -c` Silent Failure**: Use `grep -c 'pattern' || true`. `grep -c` already outputs `0` on no match; it only needs the exit code suppressed, not a fallback echo.
- **A Pipeline Reports the LAST Command's Exit Code**: Never end a pipeline with `&& echo "<success>"`; the message reflects only the final command.
- **Blanket Rename Across Executable Files Is a Destructive Edit**: A repo-wide `sed` looks like a rename and behaves like a rewrite. Scope it, review the diff, and run the tests.
- **Programmatic Edits to a Shared Config Must Preserve Formatting**: Rewriting a JSON config with `json.dump(...)` reformats the whole file. Make targeted edits or preserve the original indentation and key order.
- **Regenerating From a Source of Truth Deletes Whatever Only Exists Live**: When a live artifact (crontab, DNS zone, firewall ruleset, service config) is generated from a checked-in source, the source drifts behind the moment anyone edits the live copy. Diff live against source and fold live-only entries back before regenerating.
- **Headless Claude CLI Needs a Non-Interactive Permission Mode**: Every `claude -p` invocation without a TTY (cron, subprocess, server route, background job) must pass a permission mode that never prompts (`--dangerously-skip-permissions` or an explicit allowed-tools list), or it hangs or fails.
- **Claude CLI Rate Limit Detection in Service Wrappers**: After collecting stdout from any `claude -p` subprocess, check for rate limit patterns before treating the output as valid.
- **`set -e` Makes Post-Hoc Exit-Code Capture Dead Code**: Capture the exit code in the same statement (`cmd || rc=$?`) so `set -e` never sees the failure.
- **`set -e` Kills Functions Ending in a Guarded `&&`**: Use `if [ -n "$VERBOSE" ]; then log "$*"; fi` (an `if` whose condition is false returns 0), or end the function with `|| true` or an explicit `return 0`.
- **Cron Output Redirects Into Root-Owned Dirs Die Silently**: A non-root crontab line that redirects into `/var/log/` fails before the job runs. Log to a user-writable path.
- **Unattended Jobs That Take Irreversible External Actions**: A job that spends, sends, cancels or files needs five guards: gate on identity, cap the magnitude, an idempotency state file, a `--dry-run` that stops just before the irreversible call, and a report on every outcome.
- **Health Monitor Self-Exclusion**: Any monitoring daemon that lists processes (e.g. `pm2 jlist`) and acts on them must exclude its own process name.
- **Verify a Third-Party CLI's Auth Tier Still Works Before Depending on It**: Free and bundled auth tiers for model CLIs get deprecated; a headless call then fails with an eligibility error. Check periodically, and when switching to a replacement agentic CLI, call it through a wrapper that denies file writes, shell and browser actions, since a `--sandbox` flag alone may not stop its write tools.
- **Shared Poller Resource Gates Must Be Scoped to the Executing Machine**: A memory or disk watchdog in a poller shared across hosts must check the host that runs the work; add a flag to skip it where it does not apply.
- **A Repo's Main Checkout Must Never Be Left on a Merged Feature Branch**: Verify the current branch is a strict subset of `origin/<default>` first (`git diff origin/main HEAD --stat` should be empty or default-only), then `git checkout main && git merge --ff-only origin/main`.
- **Never Inline Single-Quoted Code in `ssh host 'block'`**: The whole remote command is wrapped in single quotes, so any single quote inside breaks it. Pipe a script over stdin (`ssh host bash -s < script.sh`) instead.
- **Audit the Claude Code Version on Every Host**: Pin fan-out and search defaults before upgrading; hosts drift apart silently.
- **Unpinned Docker Installs Make Rebuilds a Silent No-Op**: Pin versions so a rebuild actually changes something. Probe the CLI as the user it runs as, not via `docker exec` as root, or auth checks false-alarm.
- **Network Strict Allowlists May Not Work Inside Docker Bridges or WSL**: Test sandbox network allowlisting on the actual host topology before relying on it.
- **A Recovery Action That Cannot Fix the Condition Must Be Gated on Classifying the Condition First**: Restarting a service does not fix an expired credential or a full disk; classify, then act.
- **A Retry Cap Must Not Be Spent on an Infrastructure Outage**: A bounded-retry loop (MAX_ATTEMPTS, cron every N minutes) permanently kills every in-flight job when the dependency is down longer than cap x interval.
- **A 429 or 503 From a Dependency Is a Verdict on Its Quota, Not on the Row**: Refund the retry attempt.
- **A Watchdog That Kills Out of Band Must Set a Kill Reason**: Otherwise the death reads as success.
- **Use SSH Config Aliases, Not Bare IPs**: A bare-IP `ssh` matches no `Host` entry, so it picks up the wrong user and key and fails with "Permission denied (publickey)".
- **A Two-Signal Liveness Check Is Only as Strong as Its Weaker Signal**: A silently empty extraction degrades it without warning; treat empty as a failure.
- **A Recurring Job That Reports Only on Success Makes an Outage Indistinguishable From a Quiet Day**: Report every run, or alert on missing runs.
- **A Boot-Only Reaper Misses Jobs Stranded Inside a Still-Running Process**: Reap periodically, not only at startup.
- **A Script That Reports a Skipped Step as Informational Text Will Have That Step Skipped Indefinitely**: Make skips fail loudly or exit non-zero.
- **A Destructive Remedy Must Be Gated on a Positive Match**: Never on "not one of the known-benign cases".
- **A Single Agent Session on WSL2 Can OOM the Whole VM**: Cap WSL memory in `.wslconfig` below host RAM; an OOM kills every session and every service at once.
- **A WSL Start-at-Boot Scheduled Task Must Run as the Distro-Owning User**: Use S4U ("run whether user is logged on or not"), not SYSTEM, or the distro does not start.
- **Automation Must Not Assume `systemctl --user` Works**: Hosts without a user D-Bus (common on WSL) fail every call; keep heal and automation scripts bus-free.
- **Sunset a Repo From Autonomous Automation by Adding It to a Protected List**: Deleting it from the target list alone lets discovery re-add it.
- **A Desynced Process Manager Daemon Fails Restarts for Every Process**: When `pm2 restart` reports "Process <id> not found" for everything, only `pm2 update` or `pm2 resurrect` fixes it, and that touches all services, so it is a human decision.
- **A Benign-Skip Guard on a Nightly Job Needs a Consecutive-Skip Backstop**: Alert after N skips in a row.
- **A Claude Code CLI Can Accept a `--model` ID That Doesn't Serve What It Claims**: A stale CLI accepts a newer ID and silently serves an older model; a current CLI accepts a nonexistent ID, prints only a stderr warning, exits 0, and answers on a fallback model. Verify the served model (`--output-format json`, read `modelUsage`) on the exact host and PATH in use, and confirm the ID exists (`GET /v1/models/<id>`; `not_found_error` means no such model).
- **A Headless `claude -p` Batch Caller Needs Limits**: Size the timeout to real concurrency, pass explicit `--model` and `--effort`, and exit non-zero if any item fails.
- **A Logical Delete Spanning an Index Update and an Irreversible Removal Must Write the Index First**: Remove the resource last, so a crash between steps leaves an orphaned but recoverable resource instead of a stuck, undeletable index row.
- **A Retry Cooldown Must Be Cleared by a Confirmed-Success Check Right After the Corrective Action**: Not only on the next scheduled poll; otherwise a success that is consumed instantly still pays out the old cooldown before the system can respond to the next need.
