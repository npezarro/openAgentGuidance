<!-- Load when: spawned processes, temp files, port conflicts -->
# Process Hygiene

Track what you start. Clean up what you leave behind.

## Track What You Start

If you start a long-running process (`npm run dev`, a background build, a watch command, a test runner in watch mode), you own it for the rest of your session.

- **Record the PID or process name** when you start it. You need it to stop the process later.
- **Stop it before the session ends**, or record it in `context.md` so the next session knows it is running.
- **Don't assume your process manager will manage it.** A process manager such as PM2 manages only the processes in its config (`ecosystem.config.cjs` or equivalent). Anything you start with `node`, `npm run dev`, or `&` is orphaned when your session ends.
- **Put long work, or work that must outlive the turn, under a supervisor, not a raw background task.** A background child of the session usually shares the session's process group or cgroup and dies with it, even under `setsid nohup`, and then nothing reports on it. The supervisor should:
  - run the job outside the session;
  - mark it done only when a completion check passes;
  - restart it after a crash only if a rerun is safe;
  - report every outcome.
- **Never wait on work with a `pgrep -f` loop.** The pattern matches the waiting shell's own command line, so the loop never ends.

```bash
# Start a dev server and record its PID
npm run dev &
DEV_PID=$!
echo "Dev server running on PID $DEV_PID"

# Later, stop it
kill $DEV_PID
```

## Atomic State Writes

When you update `context.md` or `progress.md`, make the update a separate step. Don't leave it as the last step in a chain that might not finish.

- **Update context files early and often**, not only at the end of the session.
- **Commit the context update in the same commit as the work it describes.**
- **Update `context.md` before a risky step** (a build, a deploy, a large refactor). If that step crashes, the state is already recorded.

## Temp File Cleanup

- Don't leave temp files in `/tmp`, in project directories, or anywhere else.
- Delete scratch files from debugging (`test.js`, `debug.log`, `temp.json`) before you commit.
- If a process creates temp files (output from a detached job, build artifacts), delete them or record where they are.

## Port and Process Conflicts

Before you start any server or service:

```bash
# Is the port already in use?
ss -tlnp | grep <port>

# Is a previous instance still running?
ps aux | grep <process-name>
pm2 list
```

Don't start a service on a port that is already in use. Stop the existing process if it is yours, or use a different port. If the process belongs to another session, coordinate with that session. Don't kill it.

### PM2 Restart EADDRINUSE Crash Loop

When PM2 restarts a process, the old Node instance may not release its port before the new one starts. The new one fails with `EADDRINUSE`, crashes, PM2 restarts it, and the cycle repeats.

**Diagnosis:** `pm2 show <process>` shows a fast-rising restart count, and the logs contain `EADDRINUSE`.

**Three-layer fix:**

1. **Set `kill_timeout` and `listen_timeout` in the ecosystem config:**
   ```js
   { kill_timeout: 3000, listen_timeout: 3000 }
   ```
2. **Add a graceful shutdown handler to the server code.** Handle both SIGINT and SIGTERM, close DB connections inside the `server.close()` callback, add a forced exit as a fallback, and register global error handlers:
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
   - SIGINT handles Ctrl-C in development; SIGTERM handles a PM2 restart. You need both.
   - Close the DB (and any other resource) inside the `server.close()` callback, not after it. This flushes the SQLite WAL and releases connections before the process exits, which prevents `SQLITE_BUSY` or "database is locked" on the next start.
   - The forced exit stops PM2 from hanging on keep-alive connections that never close.
   - The `unhandledRejection` and `uncaughtException` handlers log the error before exiting. Without them, PM2 sees a crash with no diagnostic output.
3. **Use a `start.sh` wrapper for a Next.js standalone build.** With `next start` as the PM2 script, PM2 loses track of the real process. A wrapper that `exec`s node lets PM2 signal the actual node process:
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
   - The build script must run `mkdir -p .next/standalone/.next` before `rm -rf .next/standalone/.next/static`. On a fresh clone the directory doesn't exist, and `cp` fails silently. Use this form: `next build && mkdir -p .next/standalone/.next && rm -rf .next/standalone/.next/static && cp -r .next/static .next/standalone/.next/static`

**Extra safeguard: clear the port in `start.sh` before launch.** `kill_timeout` alone is not always enough, for example when a previous process crashed without releasing its socket. Add a `kill_port()` function to the top of `start.sh` that clears the port before the server starts:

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

Send SIGTERM first so the process can shut down cleanly. Escalate to SIGKILL only after several retries. Use `fuser` when it is available (it comes with psmisc on Linux) and fall back to `lsof` (macOS, minimal Linux). This adds to `kill_timeout` in the ecosystem config; it does not replace it.

**Retry loop around `server.listen()`.** Sometimes the OS still hasn't released the socket even with `kill_timeout`, graceful shutdown, and the port cleanup in place. For that case, wrap `app.listen()` in a retry loop instead of exiting on the first failure:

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

- Retry only on `EADDRINUSE`. Exit immediately on any other error.
- The 2s delay gives the OS time to release the port between attempts.

**Clients should also retry `ECONNREFUSED`.** A worker or client that starts before its server has bound the port gets `ECONNREFUSED`. Treat `ECONNREFUSED` as retryable, along with network errors (`EAI_AGAIN`, `ECONNRESET`, `ETIMEDOUT`). This covers the startup race when the server and client launch together, for example when PM2 starts both in quick succession.

### PM2 `cron_restart` Does Not Reliably Fire for Batch Jobs

`cron_restart` with `autorestart: false` does not reliably restart a batch script that exits normally after its work is done. The script exits, PM2 marks it "stopped", and on some deployments the cron never fires again. Nothing logs an error or raises an alert; the job just stops running, possibly for weeks.

**Fix:** For any run-once, batch, or cron-style PM2 process (digest posters, scrapers, daily scripts), make the system crontab the main scheduler and have it call `pm2 restart <name> --update-env`. Keep `cron_restart` in the ecosystem config only as documentation of the intended schedule.

## Cleanup Checklist (Before Session End)

1. **Processes:** Stop any dev servers, watch commands, or background tasks you started.
2. **Temp files:** Delete any scratch files you created.
3. **Ports:** Confirm you haven't left a server bound to a port.
4. **Git state:** Leave no uncommitted changes related to your task.
5. **Context:** Make `context.md` show what is running and what isn't.

## Rule Digest

One line per lesson. Check the relevant lines when you work on the system they describe.

### Containers and process managers

- **Docker bind mount refresh:** If a container must pick up changed host files, use `docker compose down && docker compose up -d`, not `docker compose restart`.
- **Pass `--user` to every `docker exec` call:** If the container has a non-root application user, always pass `--user <username>` on every exec call.
- **PM2 lifecycle traps:** Several PM2 behaviors cause failures that report nothing, so check for them whenever a PM2 service misbehaves around restarts or monitoring. One example: a flag that takes several values (`--stop-exit-codes 0 2`) treats the next bare number as a process id and restarts an unrelated app.
- **`pm2 restart <name>` does not pick up ecosystem config changes:** It restarts with the config already in memory. Delete the process and start it again from the config file instead.
- **PM2 crash loops from a DB dependency at startup:** A service that connects to Postgres (or any external DB) when its modules load can enter a tight restart loop if the DB isn't ready after a reboot. Retry the connection with backoff instead of exiting.
- **PM2 scripts that exit periodically must use `autorestart: false` with `cron_restart`:** Required for data push scripts, sync jobs, and batch processors.
- **`pm2 stop` does not survive a deploy:** `pm2 stop <app>` + `pm2 save` does not keep an app stopped if a deploy path restarts everything. Remove the app from the config or the deploy path as well.
- **Suspending an autonomous agent needs a full checklist:** Stopping it in PM2 is not enough. Also remove its cron entries, its deploy hooks, and anything else that can restart it.

### Bash and cron

- **Stale git lock files:** Any script that runs git commands should check for stale lock files and remove them before it starts.
- **Stale branch dedup lists:** An agent that skips work already listed in `git log` or `git branch -r` can act on stale data. Fetch before you build the list.
- **Bash `set -u` with optional parameters:** Use `${N:-}` or `${N:-default}` for any positional parameter that might not be passed.
- **`${VAR:-default}` vs `${VAR-default}`:** `:-` uses the default when the variable is unset OR empty; `-` uses it only when unset.
- **`date +%H` breaks arithmetic:** `08` and `09` are invalid octal. Use `10#$(date +%H)` or `date +%-H`.
- **`set -e` exits before error handlers run:** Capture exit codes inline with `cmd || VAR=$?`.
- **Guard `git stash pop`:** Never call it unconditionally in a script; pop only if the stash step actually created a stash.
- **`$HOSTNAME` is always set:** Never use `${HOSTNAME:-default}` as a bind-address guard.
- **Cron scripts on remote machines should update themselves:** Scripts on hosts without a deploy pipeline should run `git pull --ff-only` at the start of each run.
- **Cron PATH has two traps:** Cron's minimal PATH (`/usr/bin:/bin`) usually lacks both the global CLI bin directory and the node bin directory. Add both to PATH at the top of any script cron runs, or call binaries by absolute path.
- **Set timeouts on every network call in unattended scripts:** That means `curl`, `ssh`, `openssl s_client`, `dig`, `nc`, and anything else that can block. A hang while the script holds a shared lock or flock blocks every later scheduled run for as long as the hang lasts.
- **Alert on cron failures with an EXIT trap:** An unattended script that fails without alerting can leave expired auth unnoticed for days. Send alerts from an EXIT trap through a shared helper.
- **Alert once, then stay quiet:** A monitoring script's marker must record whether an alert was already sent. If the condition stays broken and never produces a clean success, store a hash of the failure content, so a *different* problem still triggers an alert.
- **CLI `-p` positional argument trap:** In a script that pipes stdin to `claude` and passes other flags after it, use `--print` instead of `-p` so the next argument isn't taken as the prompt.
- **CLI `--model` takes short aliases:** CLI model flags often take aliases, not full API model IDs. Check which form the CLI expects.
- **Overnight runs on a laptop or desktop:** A wake timer only works if the machine sleeps. A shut-down machine won't wake for the job.

### Shell processes and parallel work

- **Parallel Bash calls race on the shell's working directory:** Always `cd` to an absolute path inside each command.
- **Follow-mode log commands piped into `head` leak a shell process:** `tail -f ... | head` or `pm2 logs ... | head` never exits. Use a non-follow form with a line limit.
- **`pkill -f` and `pgrep -f` match their own shell:** The pattern also matches the shell whose command line contains it. Make the pattern unique, or use the `[x]yz` bracket trick.
- **Parallel shell jobs can corrupt a merged report in two ways:** Heavy builds can drop output under resource pressure and still exit 0, so limit fan-out to 2 or 3 jobs at a time. Separately, jobs that echo multi-line results to the same stdout can interleave and put one item's lines under another's header. Give each job its own output file, read the files after all jobs finish, and check that each file exists and is not empty before you take a missing error as success.

### Data stores and parsing

- **ID-based cursor pagination for large tables:** Use `WHERE id > ? ORDER BY id LIMIT N`, not `LIMIT N OFFSET M`.
- **Wrap every `JSON.parse()` of a DB row in try/catch:** This applies to metadata columns, config blobs, and event payloads. Never call a bare `JSON.parse` inside `.map()` over rows.
- **Defensive JSON parsing in loops that advance a cursor:** If a batch loop moves a cursor or timestamp forward after the loop, one row that fails to parse stops the pipeline permanently. Catch the error, log it, and skip the row.
- **Isolate failures per item in batch loops:** If one iteration throws without a guard, the whole batch stops. Catch errors per item and keep going.
- **SQLite `.iterate()` cleanup:** Wrap it in try/finally so the cursor closes even when an error is thrown.
- **SQLite `busy_timeout` alongside WAL:** WAL mode alone doesn't prevent `SQLITE_BUSY` under concurrent requests. Set `busy_timeout` as well.
- **SQLite bind parameter limit:** Each statement has a limit (about 999 on older builds, up to 32766 on newer ones), so split `createMany` into chunks.
- **SQLite UPSERT with optional columns:** Branch on whether the optional field was provided and use a separate statement for each case, so a missing value doesn't overwrite stored data with null.
- **SQLite corruption check at startup:** Run `PRAGMA quick_check` at startup and restore from backup automatically if it fails. Power loss, OOM kills, and disk I/O errors can all corrupt the file.
- **Prisma with the LibSQL adapter:** Don't pass `datasourceUrl` in the constructor; the adapter already manages the connection.
- **JSON-file index updated by read-modify-write:** It needs an in-process lock AND atomic writes (write a temp file, then rename). An unlocked read-modify-write loses updates under concurrency and can corrupt the file. A bare "if the file is missing, write `[]`" init is a separate race.
- **Using a data column as a state machine hides failures from recovery:** Track processing state explicitly, so a recovery pass can find items stuck partway.
- **A "done" flag set after a handler call must depend on the handler's result:** If the flag is set just because the call returned, a handler that silently did nothing (an unrecognized payload, nothing written) is marked complete exactly like a success. Base the done write, and any "last success" timestamp, on what the handler actually wrote or returned. Leave calls that had no effect pending for retry. Check every similar handler and timestamp file, not just the one that broke.

### Servers, APIs, and webhooks

- **Express routes: null-check after a DB insert, and put try/catch in every handler:** A read right after a write can return null. Use `!== undefined` instead of `||` for nullable columns.
- **Express `URLSearchParams(req.query)` drops repeated params:** Loop over the values and call `.append()` for each one.
- **Limit background work queued by webhook handlers:** Count pending fire-and-forget tasks and return HTTP 503 above a cap.
- **Use an array-based webhook queue, not a growing promise chain:** Process bursty events one at a time from a real queue.
- **Validate webhook timestamps:** Reject stale or future-dated payloads.
- **External API 429s:** Use exponential backoff AND a delay between requests in sequential loops.
- **A health endpoint should check data freshness:** Report unhealthy when background sync jobs haven't written recently, not only when the DB is unreachable.
- **`Promise.race` timeout wrappers leave a timer running:** Clear the `setTimeout` when the main promise settles.
- **Node `fetch` (undici) default `headersTimeout` is about 300s:** It cuts off backends that send headers only after computing the whole body. Raise the timeout or stream the response.
- **A module-level `process.env` read in an ES module runs before `dotenv.config()`:** Read env vars at call time, or make `import 'dotenv/config'` the first import.
- **Null references in batch functions:** V8 may not collect large objects that stay in scope until the function returns. Set them to null when you are done with them in long batch functions. This doesn't apply to `for...of` loop variables, which are released when the block exits.
- **Don't assign to a `const` loop variable in `for...of`:** It throws at runtime and can cause a crash loop. Use `let`.

### File watchers

- **Chokidar's `ignored` function receives the full path:** Match path segments, not substrings, or you will ignore unrelated files.
- **Exclude files the service writes:** If a service watches a directory and also writes into it, exclude its own output files, or each write triggers another.
- **Limit watcher depth** on large trees.

### Validation and input

- **Check that normalization output isn't empty:** `slugify()` and similar functions can return `''` or `['']` for empty or whitespace input. Return `[]` instead of an empty slug.
- **Validate required fields in user-written config parsers:** Never read a required key by raw indexing (`d["type"]`, which fails with `KeyError: 'type'`). Check it and give a clear error.
- **Validate the schema of client-side storage on load:** Data in `localStorage` or `sessionStorage` may have been written by an older version of the app.
- **Validate email addresses before calling `smtplib`:** Do a basic sanity check before you send.

### Agents and automation

- **Long text transfer:** Never give the user long commands, URLs, or multi-line text to copy and paste by hand. Write it to a file or provide a link.
- **`WebFetch`-style tools may run on a remote server, not on your local network:** Use `curl` for private or local URLs.
- **Check that async work was followed through, not just started:** Any runner that creates a PR, ticket, or artifact for later pickup should check its own earlier outputs at the start of its next run.
- **Gitignore runtime state in autonomous agent repos:** Gitignore every state file the loop writes.
- **Copying an OAuth token from another container shares its refresh token:** If the source container rotates the token, the copy is revoked. Give each consumer its own login.
- **Prefer a lock file to a cooldown alone for cron-run Node jobs:** This prevents overlapping runs.
- **Cross-host job handoff: a failed push needs a pending marker:** If a primary/fallback wrapper pulls shared state, runs, and pushes the state back, treat a failed push as a separate case. Mark the file pending and push it again before the next pull. Add a lock that both hosts respect, not just a heartbeat check. Take multi-file locks in sorted order to avoid deadlock.
- **A generator that claims to be the source of truth for live config is dangerous once the two diverge:** Compare the generated output with the live config before you install it.
- **An "overdue job" check must not take its grace period from the job's own history:** A job that has never run has no history row, so it is treated as "too new" forever. Record when the watcher started watching each job, separately from the job's own history.
- **A script that replaces a manual procedure brings back the procedure's original bugs:** Compare the script against the latest fixes to the procedure. Check results with content diffs (`rsync -ain`), not summary counts.
- **Verify every change before you close a bundled PR as redundant:** Check each change in the diff against main separately.
- **Multi-pass AI content generation:** Tell refinement passes to put editor notes at the bottom, and strip notes from both the start and the end of the output.
- **Multi-phase AI research pipelines:** Organize research prompts as phases that narrow the candidates, with a disqualification check between phases.
- **Vision and multimodal input in headless CLIs:** Some headless modes treat `@filepath` as plain text. Verify that the model actually received the image before you rely on it.
- **Keep AI CLIs updated:** An outdated version can quietly break every model.
- **Free AI tiers change:** Confirm a free CLI tier still exists before you build automation on it.

### Build and frontend

- **A Next.js standalone build in a git worktree puts the server under `.next/standalone/<path-from-repo-root>`:** Find `server.js` there, not at the top of the standalone directory.
- **A collapsed `<details>` still mounts and parses all its children:** Mount heavy content only when the element is opened.

### Always-loaded files

- **Measure markup overhead before you cut content:** In files loaded every session (indexes, manifests, hook output), link syntax, repeated filenames, and stale comments can take more bytes than the content itself. Simplify the format first, and remove content only after the format is minimal.
