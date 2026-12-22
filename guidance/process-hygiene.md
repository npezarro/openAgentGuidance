<!-- Load when: spawned processes, temp files, port conflicts -->
# Process Hygiene

Track what you start. Clean up what you leave behind.

## Track What You Start

If you spawn a long-running process (`npm run dev`, a background build, a watch command, a test runner in watch mode), you own it for the duration of your session.

- **Record the PID or process name** when you start something. You'll need it to stop it later.
- **Stop it before session end** or document it in `context.md` so the next session knows it's running.
- **Don't assume your process manager will manage it.** Only processes declared in `ecosystem.config.cjs` (or equivalent) are managed. Anything you start with `node`, `npm run dev`, or `&` is orphaned when your session ends.
- **Work that is long or must outlive the turn goes under a supervisor, not a raw background task.** A background child of the session (even `setsid nohup`) usually shares the session's process group or cgroup and dies with it, and then nothing reports on it. The supervisor should run the job outside the session, mark it done only when a completion check passes, resume it after a crash only if a re-run is safe, and report every outcome. Never wait on work with a `pgrep -f` loop: the pattern matches the waiter's own command line, so the loop never ends.

```bash
# Start a dev server, note the PID
npm run dev &
DEV_PID=$!
echo "Dev server running on PID $DEV_PID"

# Later, clean up
kill $DEV_PID
```

## Atomic State Writes

When updating `context.md` or `progress.md`, treat the update as its own operation. Don't leave it as the last step in a chain that might not complete.

- **Update context files early and often**, not just at session end
- **Commit the context update with the work it describes**, in the same commit
- If you're about to do something risky (a build, a deploy, a large refactor), update `context.md` *before* the risky step so the state is captured if it crashes

## Temp File Cleanup

- Don't leave temp files in `/tmp`, project directories, or anywhere else
- If you create scratch files during debugging (`test.js`, `debug.log`, `temp.json`), delete them before committing
- If a process creates temp files (detached job output, build artifacts), clean them up or document their location

## Port and Process Conflicts

Before starting any server or service:

```bash
# Is the port already in use?
ss -tlnp | grep <port>

# Is a previous instance still running?
ps aux | grep <process-name>
pm2 list
```

Don't blindly start a service on a port that's occupied. Either stop the existing process (if it's yours) or use a different port. If the existing process belongs to another session, coordinate instead of killing it.

### PM2 Restart EADDRINUSE Crash Loop

When PM2 restarts a process, the old Node instance may not release its port before the new one starts. The result is `EADDRINUSE`, then a crash, then a PM2 restart, over and over.

**Three-layer fix:**

1. **`kill_timeout` and `listen_timeout` in ecosystem.config:**
   ```js
   { kill_timeout: 3000, listen_timeout: 3000 }
   ```
2. **Graceful shutdown handler in server code.** Handle both SIGINT and SIGTERM, close DB connections inside the `server.close()` callback, add a force-exit fallback, and register global error handlers:
   ```js
   function shutdown() {
     server.close(() => {
       // Close DB BEFORE process.exit(): flushes WAL, releases locks
       if (db && typeof db.close === 'function') db.close();
       process.exit(0);
     });
     // Force exit if graceful shutdown takes too long
     setTimeout(() => process.exit(1), 5000);
   }
   process.on('SIGINT', shutdown);
   process.on('SIGTERM', shutdown);
   process.on('unhandledRejection', (reason) => console.error('Unhandled Rejection:', reason));
   process.on('uncaughtException', (err) => { console.error('Uncaught Exception:', err); setTimeout(() => process.exit(1), 100); });
   ```
   - SIGINT handles Ctrl-C in dev, SIGTERM handles a PM2 restart. You need both.
   - Close the DB (and any other resource) inside the `server.close()` callback, not after it. That way the SQLite WAL is flushed and connections are released before the process exits, which prevents SQLITE_BUSY or "database is locked" on the next start.
   - The force-exit stops PM2 from hanging on keep-alive connections that never drain.
   - `unhandledRejection`/`uncaughtException` log before exiting. Without them, PM2 sees a silent crash with no diagnostic output.
3. **Use a `start.sh` wrapper for Next.js standalone.** With `next start` as the PM2 script, PM2 loses track of the process. A wrapper lets PM2 signal the actual node process:
   ```bash
   #!/bin/bash
   set -e
   set -a
   if [ -f "$(dirname "$0")/.env" ]; then source "$(dirname "$0")/.env"; fi
   set +a
   # Check for both server.js AND static assets: server.js can exist from a partial build
   if [ ! -f "$(dirname "$0")/.next/standalone/server.js" ] || [ ! -d "$(dirname "$0")/.next/standalone/.next/static" ]; then
     npm run build
   fi
   exec node "$(dirname "$0")/.next/standalone/server.js"
   ```
   - The build script must run `mkdir -p .next/standalone/.next` before `rm -rf .next/standalone/.next/static`. On a fresh clone the directory doesn't exist, and `cp` fails silently. Correct form: `next build && mkdir -p .next/standalone/.next && rm -rf .next/standalone/.next/static && cp -r .next/static .next/standalone/.next/static`

**Diagnosis:** this is the pattern when `pm2 show <process>` shows a fast-rising restart count and the logs show `EADDRINUSE`.

**Belt-and-suspenders: clear the port in start.sh.** Sometimes `kill_timeout` alone isn't enough (for example, a previous process crashed without releasing the socket). In that case, add a `kill_port()` function at the top of `start.sh` that clears the port before launching:

```bash
kill_port() {
  local sig=$1
  if command -v fuser >/dev/null 2>&1; then
    fuser -k -$sig "${PORT}/tcp" >/dev/null 2>&1 || true
  elif command -v lsof >/dev/null 2>&1; then
    lsof -ti :"${PORT}" | xargs kill -$sig >/dev/null 2>&1 || true
  fi
}

kill_port TERM
# Wait up to 50s for port to be free; escalate to SIGKILL at attempt 5
for i in {1..5}; do
  ss -tulpn 2>/dev/null | grep -q ":${PORT} " || break
  [ $i -eq 5 ] && kill_port 9
  sleep 10
done
```

Start with SIGTERM (graceful) and escalate to SIGKILL only after several retries. Use `fuser` when it's available (util-linux) and fall back to `lsof` (macOS, minimal Linux). This adds to ecosystem.config `kill_timeout`; it doesn't replace it.

**App-level retry loop in `server.listen()`.** If the OS still hasn't released the socket after kill_timeout, graceful shutdown and the proactive kill, wrap `app.listen()` in a retry loop instead of exiting immediately:

```js
function startServer(retries = 5) {
  const srv = app.listen(PORT, () => {
    console.log(`Listening on port ${PORT}`);
    if (process.send) process.send('ready');
  });
  srv.on('error', (err) => {
    if (err.code === 'EADDRINUSE' && retries > 0) {
      console.warn(`Port ${PORT} in use, retrying in 2s... (${retries} left)`);
      setTimeout(() => { srv.close(); startServer(retries - 1); }, 2000);
    } else {
      console.error('Server error:', err);
      process.exit(1);
    }
  });
  return srv;
}
const server = startServer();
```

- Retry only on `EADDRINUSE`. Exit hard on every other error.
- The 2s delay gives the OS time to release the port between attempts.
- Even with all the other layers in place, this retry is what ends an intermittent EADDRINUSE crash loop.

**Client-side companion: also retry `ECONNREFUSED`.** A worker or client that starts before its server has bound the port gets `ECONNREFUSED`, not `EADDRINUSE`. Add `ECONNREFUSED` to the retryable errors alongside the network errors (`EAI_AGAIN`, `ECONNRESET`, `ETIMEDOUT`). This covers the startup race when the server and client launch at the same time (for example, PM2 starting both in quick succession).

### PM2 `cron_restart` Does Not Reliably Fire for Batch Jobs

PM2's `cron_restart` with `autorestart: false` does not reliably wake up a batch script that exits normally after doing its work. The script exits, PM2 marks it "stopped", and on some deployments the cron never fires again. There is no error and no alert: the job just stops running, and that can go unnoticed for weeks.

**Fix:** for any run-once, batch or cron-style PM2 process (digest posters, scrapers, daily scripts), make the system crontab the primary scheduler, with an entry that calls `pm2 restart <name> --update-env`. Keep `cron_restart` in `ecosystem.config.js` only as documentation, never as the only trigger.

## Cleanup Checklist (Before Session End)

1. **Processes:** stop any dev servers, watch commands or background tasks you started
2. **Temp files:** delete any scratch files you created
3. **Ports:** check that you haven't left a stray server bound to a port
4. **Git state:** no uncommitted changes related to your task
5. **Context:** `context.md` reflects what's running and what's not

## Rule Digest

One line per lesson.

- **Docker bind mount refresh**: when a container must pick up updated host files, use `docker compose down && docker compose up -d`, not `docker compose restart`.
- **Docker `exec` always needs `--user`**: if a container runs a non-root application user, pass `--user <username>` on every `docker exec` call.
- **PM2 lifecycle traps**: when a PM2 service misbehaves around restarts or monitoring, suspect PM2's own behavior. Example: a variadic flag (`--stop-exit-codes 0 2`) swallows the next bare number as a process id and restarts an unrelated app.
- **Long text transfer**: never give the user long commands, URLs or multi-line text to copy and paste by hand.
- **Stale git lock files**: any automated script that runs git commands should check for and remove stale lock files first.
- **Stale branch dedup lists**: an automated agent that gates new work on a dedup list built from `git log` or `git branch -r` can block, or act, on stale data. Fetch and prune before building the list.
- **Bash `set -u` with optional parameters**: use `${N:-}` (empty default) or `${N:-default}` for any positional parameter that may not be passed.
- **Bash `${VAR:-default}` vs `${VAR-default}`**: `:-` substitutes the default when `VAR` is unset OR empty; `-` only when it is unset.
- **Python `smtplib`**: run a basic address sanity check before every send call.
- **`pm2 restart <name>` ignores ecosystem config changes**: it restarts with the in-memory config. Use `pm2 delete <name> && pm2 start ecosystem.config.js --only <name>` (or `pm2 startOrReload`) to apply edits.
- **PM2 crash loops from a DB dependency at startup**: a service that connects to Postgres (or any external DB) at module load can restart-loop if the DB isn't ready at first boot or after a reboot. Retry the connection with backoff instead of crashing.
- **Bash `date +%H` in arithmetic**: zero-padded hours (`08`, `09`) are invalid octal. Use `$((10#$(date +%H)))` or `date +%-H`.
- **Agent web-fetch tools may route through a remote edge, not your local network**: use `curl` from the shell for private or local URLs.
- **A generated crontab must be edited at its source**: if the crontab is generated from a registry file, change the registry and regenerate. Hand edits are overwritten.
- **Bash `set -e` kills error handlers before they fire**: in any `set -e` or `set -euo pipefail` script, capture exit codes inline with `cmd || VAR=$?`.
- **Guard `git stash pop`**: never call it unconditionally in a script. Pop only if the matching stash was actually created.
- **PM2 periodic-exit scripts**: any PM2 process that exits on completion (data pushes, sync jobs, batch processors) must pair `cron_restart` with `autorestart: false`, and should still have a system-cron trigger (see above).
- **Cron wrappers on remote machines self-sync**: cron scripts on hosts with no deploy pipeline should run `git pull --ff-only` at the start of each run.
- **`claude -p` vs `claude --print`**: in a script that pipes stdin to `claude`, use `--print` whenever other flags follow, so a following argument isn't parsed as the prompt.
- **ID-based cursor pagination for large tables**: when batch-processing every row of a large table, page with `WHERE id > ? ORDER BY id LIMIT N`, never `LIMIT N OFFSET M`.
- **Wrap every `JSON.parse()` of DB-stored JSON in try/catch**: metadata columns, config blobs and event payloads can hold malformed data.
- **Confirm async follow-through, not just dispatch**: any runner that creates a PR, ticket or artifact for later pickup should start its next run by reconciling its own earlier outputs, without waiting for a downstream janitor to notice.
- **Check that a CLI's headless mode supports multimodal input before relying on it**: some CLIs treat `@filepath` references as text only in non-interactive mode.
- **File-watcher denylists: match path segments, not substrings**: an `ignored` function receives the full path, so a substring match on `node_modules` or `.git` also hits unrelated paths that contain those letters.
- **`$HOSTNAME` is always set in Bash**: never use `${HOSTNAME:-default}` as a bind-address guard.
- **SQLite `.iterate()` cleanup and watcher depth**: always wrap `.iterate()` in try/finally so the cursor closes on error, and set a depth limit on recursive file watchers.
- **Saturation guard for background work in webhook handlers**: when a route spawns fire-and-forget work, count pending tasks and return HTTP 503 once a cap is exceeded.
- **SQLite bind-parameter limit**: SQLite caps bind parameters per statement (about 999 on older builds, up to 32766 on newer ones). Chunk `createMany` and bulk inserts. Also check webhook timestamps before trusting them.
- **Express route hygiene**: a DB write followed by a read can return null, so null-check it. Put try/catch in every route handler. Test nullable columns with `!== undefined`, not `||`.
- **CLI model aliases vs SDK model IDs**: a CLI `--model` flag may take short aliases rather than full API model IDs. Check which form the tool expects.
- **Health endpoint freshness gate**: `/health` should check that background sync jobs wrote recently, not just that the DB is reachable.
- **Large objects in batch functions**: V8 doesn't always collect large objects that stay in scope until the function returns. Split the batch into smaller functions so the objects go out of scope.
- **File-watcher feedback loop**: a service that watches a directory and also writes into it must exclude its own output files, or it re-triggers itself forever.
- **`Promise.race` timeout leaves a dangling timer**: clear the `setTimeout` when the main promise settles.
- **Defensive JSON parsing in cursor-advancing loops**: if a batch loop advances a cursor or timestamp after the loop, one bare `JSON.parse` throw stalls the pipeline permanently. Catch per row, log it, and keep going.
- **SQLite `busy_timeout` alongside WAL**: WAL mode reduces contention but doesn't prevent `SQLITE_BUSY` under concurrent requests. Set `PRAGMA busy_timeout` as well.
- **A JSON-file index updated by read-modify-write needs an in-process lock AND atomic tmp+rename writes**: without them, concurrent updates lose writes and can corrupt the file. A bare "if missing, write `[]`" init is a third, separate race.
- **Cross-host job handoff: a failed push needs a pending marker**: in a primary/fallback wrapper that pulls shared state, runs, then pushes it back, a failed push must mark the file pending and re-push it before the next pull. Otherwise the other host's stale state silently overwrites the run. Add a real cross-host mutual-exclusion lock (not just a heartbeat heuristic), and acquire multi-file locks in sorted order to avoid deadlock.
- **Prisma with a driver adapter**: when the adapter owns the connection (e.g. a LibSQL adapter), don't also pass `datasourceUrl` to the PrismaClient constructor.
- **Monitoring scripts: alert once, then suppress via marker state**: the marker must record that an alert was already sent. If a condition stays broken with no clean recovery event, store a hash of the failure content rather than a boolean, so a *different* problem still alerts.
- **External API 429s**: use exponential backoff on 429 and add a fixed delay between requests in sequential loops.
- **Express `URLSearchParams(req.query)` drops repeated params**: iterate explicitly and call `.append()` for each value.
- **A copied OAuth token gets revoked when the source rotates**: if you bootstrap one container's auth by copying another's token, the two share a refresh token, and rotation on one side breaks the other. Give each consumer its own login.
- **SQLite UPSERT with optional columns**: branch on whether the optional field was provided and use a separate prepared statement for each case, so an omitted field doesn't overwrite stored data with null.
- **SQLite corruption auto-detect and restore**: run `PRAGMA quick_check` at startup and restore from backup automatically when it fails (power loss, OOM kills mid-write and disk errors all cause corruption).
- **Multi-pass AI content generation**: refinement passes lead with meta-commentary unless told not to. Tell the pass to put any editor notes at the bottom, and strip narration from both the start and the end of the output (the trailing strip only when the editor-notes heading is the last heading).
- **Sequential webhook processing**: use an array-based queue with a single worker, not an ever-growing promise chain.
- **Multi-phase AI research pipelines**: structure research-and-recommend agents as sequential phases with disqualification gates that narrow candidates before deeper research.
- **`for...of` loop variables**: never assign to a `const` loop variable (it throws, and a crash loop follows). Nulling a loop variable "for GC" does nothing useful.
- **Guard against empty slugs**: when deriving a URL segment from a string, return `[]` or reject when the result is empty.
- **Every network call in an unattended shell script needs a timeout**: that covers `curl`, `ssh`, `openssl s_client`, `dig`, `nc` and the rest. A hang that holds a shared lock silently blocks every later scheduled run, potentially for days.
- **Validate the client-side storage schema on load**: `localStorage`/`sessionStorage` data may come from an older version or be corrupt.
- **Required fields in user-authored config parsers**: never read required YAML/JSON keys with raw indexing (`d["type"]` gives a cryptic `KeyError`). Validate and report which field is missing.
- **Autonomous agent repos: gitignore runtime state**: gitignore every state file the loop writes.
- **Bare `JSON.parse` inside `.map()` over DB rows**: one bad row crashes the whole request. Parse inside a guarded helper.
- **String normalization output guard**: `slugify()` and similar functions can return `''` or `['']` for empty or whitespace input. Check the output.
- **Verify a free tier or login method still works before depending on it**: CLI free tiers and auth paths get deprecated. Check before you build automation on one.
- **Coding-agent CLI gotchas**: keep the CLI up to date, because stale versions can silently break every model. Variadic image flags swallow a positional prompt, so pass the prompt on stdin. Some exec modes echo the prompt in the output, which breaks naive output assertions in tests.
- **Overnight scheduled runs on a laptop or VM host**: wake timers need the machine asleep, not shut down.
- **Skill/config source of truth: edit the repo before the live copy**: then sync the live copy from the repo, never the other way.
- **Cron PATH double trap**: cron's minimal PATH is missing both the agent CLI and `node`. Prepend both bin directories at the top of any cron-invoked script.
- **Per-item failure isolation in batch loops**: wrap each iteration so one bad record doesn't abort the whole batch.
- **`pm2 stop` is not durable against deploy-path restarts**: `pm2 stop <app>` plus `pm2 save` doesn't stop a deploy script from bringing the app back. Remove it from the ecosystem file or `pm2 delete` it.
- **Cron failure alerting**: add an EXIT trap that calls a shared alert helper. Unattended scripts that fail silently are the main reason auth expiry goes unnoticed for days.
- **Suspending an autonomous agent takes more than stopping it**: also remove its cron entries, process-manager entries, deploy hooks and any other trigger.
- **Cron jobs that invoke an agent CLI must use an absolute binary path**: cron's PATH (`/usr/bin:/bin`) usually lacks `/usr/local/bin`.
- **Parallel shell calls race on a persisted cwd**: always `cd` to an absolute path explicitly.
- **A follow-mode log command piped into `head` leaks a shell process forever**: use a bounded read (`--lines N --nostream`, `tail -n N`) instead of `-f | head`.
- **A data column used as a state machine hides failures from recovery**: make failure an explicit state that recovery can query.
- **A generator that claims to be the source of truth for a live config is dangerous once it drifts**: diff the generator's output against the live config before you regenerate.
- **A Next.js standalone build in a git worktree nests the server under `.next/standalone/<path-from-repo-root>`**: resolve the real `server.js` path rather than hardcoding it.
- **A collapsed `<details>` still mounts and parses all its children**: lazy-mount heavy content.
- **Module-level `process.env` reads in ES modules bake in the default before `dotenv.config()` runs**: read env vars at call time, or make `import 'dotenv/config'` the first import in the entrypoint.
- **Node `fetch` (undici) has a default `headersTimeout` of about 300s**: it cuts slow non-streaming backends that send headers only after computing the whole body. Raise the timeout with a custom dispatcher.
- **`pkill -f`/`pgrep -f` also match the shell whose command line contains the pattern**: `pkill -f 'node server.js'` can kill the very shell running it, plus any other session's process with that command line. Record the PID at start (`node server.js & echo $! > pidfile`) and kill that PID, or kill by port (`fuser -k <port>/tcp`) after confirming the owner with `ss -ltnp`. After an over-broad kill, check process-manager uptimes and `ps` etimes for collateral damage.
- **Write memory or config files with the agent's file-writing tools, not `python3 -c` or a heredoc**: shell-based writes can trigger permission prompts even under broad permission modes.
- **"Safe to close, nothing unique lost" is a claim about the whole bundled diff**: check each distinct change against main before you trust or make that closure.
- **Parallel shell jobs (`cmd &` plus `wait`, or `xargs -P`) corrupt merged reports in two ways**: under resource pressure, heavy builds drop output even though the batch exits 0 (cap fan-out at 2 or 3), and multi-line results echoed to a shared stdout interleave and get attributed to the wrong item. Write each job's output to its own file and read the files after the fan-out finishes. Check that a log file exists and is non-empty before you trust that it shows no errors.
- **An overdue-job check that takes its grace period from the job's first run row never fires for a job with zero rows**: a job that never ran looks permanently "too new to judge". The watcher must keep its own baseline (when it started watching each job) so a zero-row job ages out of the grace period and alerts. An indeterminate result is not a healthy one.
- **A "mark done" write that only checks "did the call happen" also flags the handler's silent no-ops as done**: a payload the processor doesn't recognize gets marked complete with nothing written. Branch on what the step actually did (rows written, cleanup succeeded), and leave zero-effect calls pending so a retry can find them. The same applies to success-timestamp files that reset a retry cooldown. Check every sibling handler, not just the one that broke.
- **A script that replaces a hand-run procedure starts out with the procedure's original bugs**: diff the script against the procedure's latest fixes (for example, an rsync exclude list that was corrected later). Count-based checks and `rsync -an` can both pass while the regression ships, so verify with content diffs (`rsync -ain`).
- **Measure how much of an always-loaded file is signal and how much is syntax before trimming its content**: in a large index, link punctuation, repeated filenames and extensions can eat over half the bytes. Normalize the format first (plain `name: hook` lines, cold entries moved out), and prune real content only once the format is minimal.
