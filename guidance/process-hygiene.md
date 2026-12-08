<!-- Load when: spawned processes, temp files, port conflicts -->
# Process Hygiene

Keep track of every process you start, and clean up whatever you leave behind.

## Track What You Start

Any long-running process you spawn is yours to manage until your session ends. That includes `npm run dev`, a background build, a watch command and a test runner in watch mode.

- **Record the PID or process name** when you start it. You will need it to stop the process later.
- **Stop it before the session ends**, or record it in `context.md` so the next session knows it is running.
- **Don't assume your process manager is running it.** PM2 (or similar) only manages processes listed in `ecosystem.config.cjs` or an equivalent file. Anything you start with `node`, `npm run dev` or `&` is orphaned when your session ends.
- **Put long work, and work that must outlive the turn, under a supervisor instead of a raw background task.** A background child of the session (even one started with `setsid nohup`) usually shares the session's process group or cgroup. It dies when the session does, and nothing reports that it died. The supervisor should:
  - run the job outside the session
  - mark it done only after a completion check passes
  - restart it after a crash only if a re-run is safe
  - report every outcome
- **Never wait on work with a `pgrep -f` loop.** The pattern also matches the waiting loop's own command line, so the loop never ends.

```bash
# Start a dev server and note the PID
npm run dev &
DEV_PID=$!
echo "Dev server running on PID $DEV_PID"

# Later, clean up
kill $DEV_PID
```

## Atomic State Writes

Treat an update to `context.md` or `progress.md` as a separate step. Don't make it the last step in a chain that might not finish.

- **Update context files early and often**, not only at the end of the session.
- **Commit the context update in the same commit as the work it describes.**
- **Before a risky step** (a build, a deploy, a large refactor), update `context.md` first. If the step crashes, the state is already saved.

## Temp File Cleanup

- Don't leave temp files in `/tmp`, in project directories or anywhere else.
- Delete scratch files from debugging (`test.js`, `debug.log`, `temp.json`) before you commit.
- If a process creates temp files (output from a detached job, build artifacts), clean them up or record where they are.

## Port and Process Conflicts

Before you start any server or service, check for conflicts:

```bash
# Is the port already in use?
ss -tlnp | grep <port>

# Is a previous instance still running?
ps aux | grep <process-name>
pm2 list
```

Don't start a service on a port that is already taken. If the existing process is yours, stop it; otherwise use a different port. If it belongs to another session, coordinate with that session. Don't kill it.

### PM2 Restart EADDRINUSE Crash Loop

When PM2 restarts a process, the old Node instance may still hold its port when the new one starts. The result is a loop: `EADDRINUSE`, crash, PM2 restart, repeat.

**Three-layer fix:**

1. **Set `kill_timeout` and `listen_timeout` in the ecosystem config:**
   ```js
   { kill_timeout: 3000, listen_timeout: 3000 }
   ```
2. **Add a graceful shutdown handler to the server code.** Handle both SIGINT and SIGTERM, close DB connections inside the `server.close()` callback, add a force-exit fallback, and register global error handlers:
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
   - SIGINT covers Ctrl-C in development; SIGTERM covers a PM2 restart. You need both.
   - Close the DB (and any other resource) inside the `server.close()` callback, not after it. That flushes the SQLite WAL and releases connections before the process exits, which prevents `SQLITE_BUSY` or "database is locked" on the next start.
   - The force-exit stops PM2 from hanging on keep-alive connections that never drain.
   - The `unhandledRejection` and `uncaughtException` handlers log the error before exiting. Without them, PM2 sees a silent crash with no diagnostic output.
3. **Run a Next.js standalone app through a `start.sh` wrapper.** If PM2 runs `next start` directly, it loses track of the real process. A wrapper lets PM2 send signals to the actual node process:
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
   - The build script must run `mkdir -p .next/standalone/.next` before `rm -rf .next/standalone/.next/static`. On a fresh clone that directory doesn't exist, and `cp` fails silently. Use this form: `next build && mkdir -p .next/standalone/.next && rm -rf .next/standalone/.next/static && cp -r .next/static .next/standalone/.next/static`

**Diagnosis:** if `pm2 show <process>` shows the restart count climbing fast and the logs show `EADDRINUSE`, it's this pattern.

**Extra safety: clear the port in start.sh.** Sometimes `kill_timeout` alone is not enough, for example when a previous process crashed without releasing the socket. Add a `kill_port()` function at the top of `start.sh` that frees the port before launch:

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

Send SIGTERM first (graceful) and escalate to SIGKILL only after several retries. Use `fuser` when it's installed (util-linux); otherwise fall back to `lsof` (macOS, minimal Linux). This works alongside `kill_timeout` in the ecosystem config; it does not replace it.

**Retry loop in `server.listen()`.** The OS may still not release the socket even with `kill_timeout`, graceful shutdown and the port cleanup in place. In that case, wrap `app.listen()` in a retry loop instead of exiting right away:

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

- Retry only on `EADDRINUSE`. Exit on every other error.
- The 2-second delay gives the OS time to release the port between attempts.
- This loop has stopped intermittent crash loops that kept happening even with a long `kill_timeout`, graceful shutdown and port cleanup all in place.

**On the client side, also retry `ECONNREFUSED`.** A worker or client that starts before its server has finished binding gets `ECONNREFUSED`, not `EADDRINUSE`. Add `ECONNREFUSED` to the retryable errors next to the network errors (`EAI_AGAIN`, `ECONNRESET`, `ETIMEDOUT`). This handles the startup race when server and client launch at almost the same time, for example when PM2 starts both in quick succession.

### PM2 `cron_restart` Does Not Reliably Fire for Batch Jobs

PM2's `cron_restart` with `autorestart: false` only restarts a process that PM2's own tracking still shows as "stopped". It does not reliably restart a batch script that does its work and exits normally. The script exits, PM2 marks it "stopped", and on some deployments the cron never fires again. There is no error and no alert, so the job can be dead for weeks before anyone notices.

**Fix:** for any run-once, batch or cron-style PM2 process (digest posters, scrapers, daily scripts), make the system crontab the main scheduler and have it call `pm2 restart <name> --update-env`. Keep `cron_restart` in the ecosystem file only as documentation, never as the only trigger.

```cron
0 7 * * * /usr/bin/env PATH=/usr/local/bin:/usr/bin:/bin pm2 restart my-batch-job --update-env >> $HOME/logs/my-batch-job.cron.log 2>&1
```

## Cleanup Checklist (Before Session End)

1. **Processes:** stop every dev server, watch command and background task you started.
2. **Temp files:** delete every scratch file you created.
3. **Ports:** make sure you haven't left a server bound to a port.
4. **Git state:** no uncommitted changes from your task remain.
5. **Context:** `context.md` says what is still running and what isn't.

## Rule Digest

One line per lesson. Each was learned from a real silent failure.

- **Docker bind mount refresh**: to make a container pick up updated host files, use `docker compose down && docker compose up -d`, not `docker compose restart`.
- **Docker `exec` always needs `--user`**: if a container has a non-root application user, pass `--user <username>` on every `docker exec` call.
- **PM2 lifecycle traps**: check restart and monitoring behavior carefully. A variadic flag can swallow the next bare number as a process id: `--stop-exit-codes 0 2` followed by an id can restart an unrelated app.
- **Long text transfer**: never hand the user long commands, URLs or multi-line text to copy and paste by hand.
- **Stale git lock files**: any automated script that runs git should check for stale lock files and remove them before it starts.
- **Stale branch dedup lists**: if an automated agent gates new work on a dedup list built from `git log` or `git branch -r`, that list can be stale, and the agent may block or act on outdated data.
- **Bash `set -u` with optional parameters**: use `${N:-}` (empty default) or `${N:-default}` for any positional parameter that may not be passed.
- **Bash `${VAR:-default}` vs `${VAR-default}`**: `:-` uses the default when `VAR` is unset OR empty; `-` uses it only when `VAR` is unset.
- **Python `smtplib`**: check that an address looks valid before every send call.
- **`pm2 restart <name>` ignores ecosystem config changes**: it restarts with the in-memory config. To apply edits, use `pm2 restart ecosystem.config.js --only <name>` or delete the process and start it again.
- **PM2 crash loops from a DB dependency at startup**: a service that connects to Postgres (or any external DB) when its module loads can enter a tight restart loop if the DB isn't ready after a reboot. Retry the connection with backoff instead of exiting.
- **Bash `date +%H` in arithmetic**: `08` and `09` are invalid octal. Use `$((10#$(date +%H)))`.
- **Web-fetch tools may route through a remote edge**: they cannot reach private or local URLs. Use `curl` from the shell for those.
- **Generated crontabs**: if the crontab is generated from a registry file, edit the registry and regenerate. Edits made directly to the crontab are lost at the next install.
- **Bash `set -e` kills error handlers before they run**: in a `set -e` or `set -euo pipefail` script, capture exit codes inline with `cmd || VAR=$?`.
- **Guard `git stash pop`**: never call it unconditionally in a script. Check first that a stash was actually created.
- **Periodic-exit PM2 scripts**: always pair `cron_restart` with `autorestart: false`, and use the system crontab as the main trigger (see above).
- **Cron wrappers on remote machines should sync themselves**: a script on a host with no deploy pipeline should run `git pull --ff-only` at the start of each run.
- **`claude -p` vs `claude --print`**: in scripts that pipe stdin to `claude`, use `--print` whenever other flags follow, so `-p` doesn't swallow a positional argument.
- **Paginate large tables with an ID cursor**: use `WHERE id > ? ORDER BY id LIMIT N`, not `LIMIT N OFFSET M`.
- **Wrap every `JSON.parse()` of DB-stored JSON in try/catch**: this applies to metadata columns, config blobs and event payloads.
- **Confirm async follow-through, not just dispatch**: a runner that creates a PR, ticket or artifact for later pickup should check its own earlier outputs at the start of its next run.
- **Gemini CLI `-p` treats `@filepath` as text only**: headless mode does not accept multimodal (video or image) input.
- **Chokidar `ignored` gets the full path**: match whole path segments, not substrings, or you will exclude far more than you intended.
- **Bash `$HOSTNAME` is always set**: `${HOSTNAME:-default}` never works as a bind-address guard.
- **SQLite `.iterate()`**: wrap it in try/finally so the cursor closes on error. Also set a depth limit on file watchers.
- **Saturation guards on background queues in webhook handlers**: count pending fire-and-forget tasks and return HTTP 503 once a cap is exceeded.
- **SQLite bind-parameter limit**: older builds allow about 999 parameters per statement and recent ones up to 32766. Split `createMany` calls into chunks, and validate webhook timestamps.
- **Express routes**: a DB read right after an insert can return null, so check for it. Put a try/catch in every route handler. For nullable columns use `!== undefined`, not `||`.
- **Claude CLI `--model` takes short aliases**, not API model IDs.
- **Health endpoints should check data freshness**: `/health` should check DB connectivity and also whether background sync jobs have written recently.
- **Batch functions and V8 memory**: set large objects to null once you are done with them. V8 may not collect them until the function returns.
- **File-watcher feedback loops**: a service that watches a directory and writes into it must exclude its own output files.
- **`Promise.race` timeouts leave timers running**: clear the `setTimeout` once the main promise settles.
- **Batch and summarization loops**: if the cursor moves forward only after the loop, one bare `JSON.parse` failure stalls the pipeline permanently. Isolate parse failures per row.
- **SQLite `busy_timeout` with WAL mode**: WAL alone does not prevent `SQLITE_BUSY` under concurrent requests. Set a busy timeout as well.
- **JSON-file indexes updated by read-modify-write**: they need both an in-process lock and atomic writes (write to a tmp file, then rename). A bare "if missing, write `[]`" init step is a third, separate race.
- **Cross-host job handoff**: if pushing shared state fails, mark it pending and push it again before the next pull. Otherwise the other host's pull silently overwrites a run that succeeded. Use a real cross-host mutual-exclusion lock, not a heartbeat heuristic, and acquire multi-file locks in sorted order to avoid deadlock.
- **Prisma with the LibSQL adapter**: don't pass `datasourceUrl` to the constructor. The adapter owns the connection.
- **Monitoring scripts should alert once, then suppress**: the marker must record whether an alert was already sent. For a failure that stays broken indefinitely, store a hash of the failure content so a different problem still triggers an alert.
- **External API 429s**: use exponential backoff plus a fixed throttle between requests in sequential loops.
- **Express `URLSearchParams(req.query)` drops repeated params**: loop over the values and call `.append()` for each one.
- **Copying an OAuth token**: the copy shares the source's refresh token and is revoked when the source rotates it. Give each consumer its own login.
- **SQLite UPSERT with optional columns**: branch on whether each field was provided, and use a separate prepared statement per case, so missing fields don't overwrite stored values with null.
- **SQLite corruption**: run `PRAGMA quick_check` at startup and restore from backup automatically if it fails.
- **Multi-pass AI content generation**: tell refinement passes to put any editor notes at the bottom. Strip notes from both the start and the end of the output.
- **Webhook queues**: process bursty events in order through an array-based queue, not an ever-growing promise chain.
- **Multi-phase AI research pipelines**: structure them as sequential phases with disqualification gates that narrow the candidate list before deeper research.
- **`for...of` with `const`**: assigning to the loop variable throws. Use `let`. Setting loop variables to null "for GC" does nothing.
- **Empty slugs**: return `[]` when a derived slug is empty. Never emit `''` or `['']` as a path segment.
- **Network calls in shell scripts need timeouts**: this covers every blocking network subcommand (`curl`, `ssh`, `openssl s_client`, `dig`, `nc`). A hang that holds a shared lock blocks every scheduled run behind it.
- **Client-side storage**: check the schema of whatever you load from `localStorage` or `sessionStorage` before you use it.
- **User-written config parsers**: validate required keys and give a clear error. Don't index raw dicts and let a `KeyError` surface.
- **Autonomous agent repos**: gitignore every runtime state file the loop writes.
- **No bare `JSON.parse` inside `.map()` over DB rows**: one bad row crashes the whole request.
- **String-normalization output guard**: `slugify()` and similar functions can return `''` or `['']` for empty input. Guard the output.
- **Verify a free tier still exists before depending on it**: free CLI tiers get deprecated without much notice.
- **Codex CLI**: keep it up to date, because stale versions silently break every model. The vision `-i` flag is variadic, so pass the prompt via stdin. `codex exec` echoes the prompt in its output, so tests must not match on it.
- **Overnight scheduling on WSL**: wake timers need the machine asleep, not shut down.
- **Custom skills**: edit the repo copy first, then sync it to the live copy. Never edit only the live copy.
- **Cron PATH**: at the top of any cron-invoked script, prepend the directories for both `claude` and `node`.
- **Isolate failures per item in batch loops**: one bad record should skip that iteration, not abort the whole batch.
- **`pm2 stop` + `pm2 save` doesn't survive deploys**: a deploy path that restarts everything brings the app back. Remove the app from the ecosystem file or the deploy list.
- **Cron failure alerts**: set an EXIT trap and call a shared alert helper, so expired auth and other failures don't go unnoticed for days.
- **Suspending an autonomous agent**: stopping the process is not enough. Also remove its cron entries, deploy hooks and restart triggers.
- **Cron jobs that call `claude` need an absolute path**: the minimal PATH cron runs with does not include `/usr/local/bin`.
- **Parallel shell calls race on a shared cwd**: always `cd` to an absolute path explicitly.
- **Follow-mode logs piped into `head` leak a shell forever**: use a non-follow form with a line limit instead, for example `--lines N --nostream`.
- **A data column used as a state machine hides failures from recovery**: give the failed state an explicit value.
- **A generator that claims to be the source of truth for a live config** is dangerous once the two drift apart. Diff them before regenerating.
- **Next.js standalone builds in a git worktree** put the server under `.next/standalone/<path-from-repo-root>`, so adjust the start path.
- **A collapsed `<details>` still mounts and parses all its children**: lazy-mount heavy content.
- **ES modules read `process.env` before `dotenv.config()` runs**: read env vars inside functions, or make `import 'dotenv/config'` the first import.
- **Node `fetch` (undici) has a default `headersTimeout` of about 300 seconds**: it cuts off slow backends that send headers only after building the whole body. Raise the timeout or stream the response.
- **`pkill -f` and `pgrep -f` match their caller's shell too**, because the pattern appears in that shell's own command line.
- **"Safe to close, nothing unique lost" covers the whole diff**: before trusting that claim on a PR, check each change against main separately.
- **Parallel shell jobs corrupt merged reports in two ways**:
  - Under resource pressure, heavy jobs drop output while the batch still exits 0. Cap concurrency at 2 or 3.
  - Output written straight to a shared stdout interleaves. Give each job its own output file and read the files after the batch finishes.
  - Always check that a log file exists and is non-empty before you treat "no errors in it" as success.
- **Overdue-job watchers**: if the grace period comes from the job's first run, a job that has never run is never flagged. Store the watcher's own baseline for each job.
- **Mark items done based on what was stored, not on whether the call happened**: if a processor returns without writing anything, leave the item pending for a retry. Check every sibling handler in the same dispatch table.
- **A script that replaces a manual procedure starts with the procedure's original bugs**: diff the script against the latest fixes to the procedure. Verify syncs by comparing content (`rsync -ain`), not counts.
- **Measure format overhead before trimming an always-loaded file**: link punctuation, repeated filenames and stale comments can take up half the bytes. Make the format minimal first, then prune content.
