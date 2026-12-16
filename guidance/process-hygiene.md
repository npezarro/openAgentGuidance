<!-- Load when: spawned processes, temp files, port conflicts -->
# Process Hygiene

Track what you start. Clean up what you leave behind.

## Track What You Start

If you start a long-running process, you own it until your session ends. That includes `npm run dev`, a background build, a watch command, or a test runner in watch mode.

- **Record the PID or process name** when you start something. You will need it to stop the process later.
- **Stop it before the session ends**, or record it in `context.md` so the next session knows it is running.
- **Don't assume your process manager is handling it.** It only manages processes in its config file (for PM2, `ecosystem.config.cjs` or equivalent). Anything you start with `node`, `npm run dev`, or `&` is orphaned when your session ends.
- **Put long work, or work that must outlive the turn, under a supervisor, not a raw background task.** A background child of the session usually shares the session's process group or cgroup, even with `setsid nohup`. It dies with the session and nothing reports on it. Use a supervisor that:
  - runs the job outside the session;
  - marks it done only when a completion check passes;
  - resumes it after a crash only if a re-run is safe;
  - reports every outcome.
- **Never wait on work with a `pgrep -f` loop.** The pattern matches the waiting shell's own command line, so the loop never ends.

```bash
# Start a dev server and note the PID
npm run dev &
DEV_PID=$!
echo "Dev server running on PID $DEV_PID"

# Later, clean up
kill $DEV_PID
```

## Atomic State Writes

Treat an update to `context.md` or `progress.md` as its own operation. Don't leave it as the last step of a chain that might not finish.

- **Update context files early and often**, not just at session end.
- **Commit the context update in the same commit as the work it describes.**
- **Update `context.md` before a risky step** (a build, a deploy, a large refactor). If the step crashes, the state is already saved.

## Temp File Cleanup

- Don't leave temp files in `/tmp`, in project directories, or anywhere else.
- Delete scratch files you created while debugging (`test.js`, `debug.log`, `temp.json`) before you commit.
- If a process creates temp files (detached job output, build artifacts), clean them up or record where they are.

## Port and Process Conflicts

Before you start any server or service, check the port and look for an earlier instance:

```bash
# Is the port already in use?
ss -tlnp | grep <port>

# Is a previous instance still running?
ps aux | grep <process-name>
pm2 list
```

Don't start a service on a port that is already taken. Stop the existing process if it is yours, or use a different port. If another session owns it, coordinate with that session; don't kill it.

### PM2 Restart EADDRINUSE Crash Loop

When PM2 restarts a process, the old Node instance may still hold its port when the new one starts. The cycle is `EADDRINUSE`, then a crash, then another PM2 restart, over and over.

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
   - SIGINT covers Ctrl-C in dev. SIGTERM covers a PM2 restart. You need both.
   - Close the DB (and any other resource) inside the `server.close()` callback, not after it. This flushes the SQLite WAL and releases connections before the process exits, which prevents SQLITE_BUSY or "database is locked" errors on the next start.
   - The force-exit stops PM2 from hanging on keep-alive connections that never drain.
   - The `unhandledRejection` and `uncaughtException` handlers log the error before exiting. Without them, PM2 sees a silent crash with nothing to diagnose.
3. **Use a `start.sh` wrapper for Next.js standalone.** If `next start` is the PM2 script, PM2 loses track of the real process. A wrapper lets PM2 signal the actual node process:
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
   - The build script must run `mkdir -p .next/standalone/.next` before `rm -rf .next/standalone/.next/static`. On a fresh clone that directory doesn't exist, so `cp` fails silently. Correct form: `next build && mkdir -p .next/standalone/.next && rm -rf .next/standalone/.next/static && cp -r .next/static .next/standalone/.next/static`

**Diagnosis:** this is the pattern when `pm2 show <process>` shows a restart count climbing fast and the logs show `EADDRINUSE`.

**Extra safeguard: clear the port in start.sh.** Sometimes `kill_timeout` isn't enough, for example when an earlier process crashed without releasing its socket. In that case, add a `kill_port()` function at the top of `start.sh` that clears the port before launch:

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

Start with SIGTERM (graceful). Move to SIGKILL only after several retries. Use `fuser` when it is available (util-linux) and fall back to `lsof` (macOS, minimal Linux). This adds to `kill_timeout` in the ecosystem config; it does not replace it.

**Retry loop around `server.listen()`.** Sometimes the OS still hasn't released the socket even with kill_timeout, graceful shutdown, and the port kill all in place. For that case, wrap `app.listen()` in a retry loop instead of exiting right away:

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
- The 2s delay gives the OS time to release the port between attempts.

**Retry `ECONNREFUSED` on the client side too.** A worker or client that starts before its server has bound the port gets `ECONNREFUSED`, not `EADDRINUSE`. Treat `ECONNREFUSED` as retryable, along with the network errors `EAI_AGAIN`, `ECONNRESET`, and `ETIMEDOUT`. This covers the startup race when the server and client launch together (for example, when PM2 starts both back to back).

### PM2 `cron_restart` Does Not Reliably Fire for Batch Jobs

`cron_restart` with `autorestart: false` only restarts a process that PM2's own tracking still shows as "stopped." On some deployments it does not reliably restart a batch script that exits normally after its work: the script exits, PM2 marks it stopped, and the cron never fires again. A service can go offline for days this way with no error and no alert.

**Fix:** for any run-once, batch, or cron-style PM2 process (digest posters, scrapers, daily scripts), make the system crontab the main scheduler. Have it call `pm2 restart <name> --update-env`. Keep `cron_restart` in the ecosystem config only as documentation, never as the only trigger.

## Cleanup Checklist (Before Session End)

1. **Processes:** stop any dev servers, watch commands, or background tasks you started.
2. **Temp files:** delete any scratch files you created.
3. **Ports:** check that you haven't left a stray server bound to a port.
4. **Git state:** no uncommitted changes related to your task.
5. **Context:** `context.md` says what is running and what is not.

## Rule Digest

One line per lesson.

### Containers and process managers

- **Docker bind mount refresh:** when a container must pick up changed host files, use `docker compose down && docker compose up -d`, not `docker compose restart`.
- **Docker `exec` needs `--user`:** if the container has a non-root application user, pass `--user <username>` on every `docker exec` call.
- **PM2 lifecycle traps:** when a PM2 service misbehaves around restarts or monitoring, check each known trap. Example: a variadic flag (`--stop-exit-codes 0 2`) can swallow the next bare number as a process id and restart an unrelated app.
- **`pm2 restart <name>` ignores ecosystem config changes:** it reuses the config held in memory. Run `pm2 delete <name> && pm2 start ecosystem.config.js --only <name>` (or `pm2 startOrReload`) to apply edits.
- **PM2 crash loops from DB dependency at startup:** a service that connects to Postgres (or any external DB) when its module loads can crash-loop if the DB isn't ready on first boot or after a reboot. Retry the connection with backoff instead of crashing.
- **PM2 periodic-exit scripts:** for any process that exits when it finishes (data push scripts, sync jobs, batch processors), pair `cron_restart` with `autorestart: false`, and still use the system crontab as the main trigger (see above).
- **PM2 stop does not survive deploys:** after `pm2 stop <app>` and `pm2 save`, a deploy path that restarts the app brings it back. To retire an app permanently, remove it from the ecosystem config and the deploy scripts too.
- **Suspending an autonomous agent needs a full checklist:** stopping it in the process manager is not enough. Also remove its cron entries, deploy hooks, and any watcher that restarts it.

### Shell scripting

- **Hand users files or links, not long text to paste:** never give a user long commands, URLs, or multi-line text to copy-paste by hand. Write it to a file or a hosted snippet instead.
- **Stale git lock files:** an automated script that runs git commands should check for and remove stale lock files before it starts.
- **Stale branch dedup lists:** an agent that skips new work based on a dedup list built from `git log` or `git branch -r` can block, or act, on stale data. Fetch first and treat the list as advisory.
- **Bash `set -u` with optional parameters:** use `${N:-}` (empty default) or `${N:-default}` for any positional parameter that might not be passed.
- **`${VAR:-default}` vs `${VAR-default}`:** `:-` uses the default when `VAR` is unset OR empty. `-` uses it only when `VAR` is unset.
- **Bash `date +%H` is not safe in arithmetic:** zero-padded hours (`08`, `09`) are read as invalid octal. Use `10#$(date +%H)` or `date +%-H`.
- **`set -e` kills error handlers before they run:** in any `set -e` or `set -euo pipefail` script, capture exit codes inline with `cmd || VAR=$?`.
- **Guard `git stash pop`:** never call `git stash pop` unconditionally in a script. Pop only if your own stash was actually created.
- **`$HOSTNAME` is always set:** `${HOSTNAME:-default}` never falls back to the default, so don't use it as a bind-address guard.
- **Put timeouts on every network call in shell scripts:** unattended scripts that call `curl`, `ssh`, `openssl s_client`, `dig`, `nc`, or any other blocking network command need timeouts. Without them, a slow or unreachable host hangs the script forever. If the hang happens while it holds a shared lock or flock, every later scheduled run queues behind it for as long as the hang lasts.
- **Follow-mode log commands piped into `head` leak a shell:** a streaming command (`tail -f`, `pm2 logs`) piped into something that exits early leaves a shell process running forever. Use non-follow modes (`--nostream`, `--lines N`) or a `timeout`.
- **`pkill`/`pgrep -f` match their own caller:** the pattern also matches any shell whose command line contains it. Anchor the pattern or match a unique argv path.
- **Parallel shell calls race on a shared working directory:** when tool calls run in parallel and share a persisted shell, always `cd` to an absolute path explicitly.
- **Parallel shell jobs (`cmd &` plus `wait`, or `xargs -P`) corrupt a merged report in two ways:**
  - Heavy builds under resource pressure can silently drop output while the batch still exits 0. Cap fan-out at 2 or 3 concurrent jobs.
  - Jobs that `echo` multi-line results straight to a shared stdout can interleave, so one item's lines land under another item's header. Write each job's output to its own file and read the files back once all jobs finish.
  - Before you trust that a log file shows no errors, check that it exists and is non-empty.

### Cron and scheduling

- **Cron PATH trap:** cron runs with a minimal PATH (`/usr/bin:/bin`) that doesn't include where `claude`, `node`, and similar user-installed binaries live. Prepend those bin directories at the top of any cron script, or call the binaries by absolute path.
- **Cron wrappers on remote machines should self-sync:** a cron script on a machine with no automatic deploy pipeline should run `git pull --ff-only` at the start of each run.
- **Generated crontabs:** if your crontab is generated from a registry file, edit the registry and regenerate. Hand edits to the live crontab get overwritten.
- **Failure alerts for cron scripts:** add an EXIT trap that calls a shared alert helper. Unattended scripts that fail silently are the main reason expired auth goes unnoticed for days.
- **Alert once, then stay quiet:** a monitoring script's marker must record that an alert was already sent, not just that a failure happened. If a failure never recovers (so no success event clears the marker), hash the failure's content instead of storing a boolean. Then a different problem that shows up during suppression still triggers an alert.
- **An overdue-job check must not take its grace period from the job's own history:** a job that has never run has no history row, so it looks "too new to judge" forever. Store the watcher's own start-watching baseline for each job, separate from the job's run history.
- **Overnight runs on a laptop or WSL host:** wake timers need the machine asleep, not shut down.

### CLI tools

- **`claude -p` vs `claude --print`:** in a script that pipes stdin to `claude`, use `--print` whenever other flags follow. `-p` can treat the next argument as the prompt.
- **Claude CLI `--model` takes aliases:** the CLI's `--model` flag expects short aliases, not full API model IDs.
- **Codex CLI:**
  - Keep the CLI up to date; old versions can silently break every model.
  - The vision `-i` flag is variadic, so pass the prompt on stdin.
  - `codex exec` echoes the prompt back in its output, so tests that grep the output for expected text can pass falsely.
- **Headless LLM CLIs may not accept image or video input:** check whether `@file` references are read as media or as plain text before you build on a headless mode.
- **Check the provider's terms before relying on a free tier:** confirm the tier still exists and still supports your use, and have a fallback ready.
- **WebFetch-style tools run on the vendor's network, not yours:** for private or local URLs, use `curl` from the shell.
- **Edit custom skills in their source repo:** change the source repo, then sync it to the live copy. Edits made only to the live copy get overwritten.
- **A script that replaces a hand-run procedure starts with the procedure's original bugs:** diff the script against the procedure's latest fixes, not against what you remember of it. Count checks and `rsync -an` dry runs can both pass while the script is wrong. Check the actual contents with `rsync -ain` or a diff.

### Databases and data processing

- **Use ID-based cursor pagination for large tables:** page with `WHERE id > ? ORDER BY id LIMIT N`, not `LIMIT N OFFSET M`.
- **Wrap every `JSON.parse()` of DB data in try/catch:** this covers metadata columns, config blobs, event payloads, and especially `.map()` over rows. In a batch loop that advances a cursor after the loop, one bad row stalls the pipeline for good.
- **Isolate failures per item in batch loops:** if any iteration can throw on bad data, wrap each one. One bad record should not abort the whole batch.
- **Iterate SQLite with try/finally:** put `.iterate()` in try/finally so the cursor is always closed.
- **Set SQLite `busy_timeout` alongside WAL mode:** WAL alone does not prevent `SQLITE_BUSY` errors under concurrent requests.
- **SQLite `createMany` bind limit:** SQLite caps bind parameters per statement (around 999 on older builds, 32766 on newer ones). Split large inserts into chunks.
- **Validate webhook timestamps** before you persist them.
- **SQLite UPSERT with optional columns:** branch on whether the optional field was provided and use a separate prepared statement for each case. Otherwise an absent field overwrites a stored value with null.
- **Detect SQLite corruption at startup:** run `PRAGMA quick_check` at startup and restore from backup automatically if it fails. Power loss, OOM kills mid-write, and disk errors all cause corruption.
- **Prisma with the LibSQL adapter:** don't also pass `datasourceUrl` to the constructor. The adapter already owns the connection.
- **A JSON-file index updated by read-modify-write needs an in-process lock AND atomic writes (tmp file, then rename):** without a lock, concurrent writes are lost and the file can be corrupted outright. A bare "if missing, write `[]`" init is a separate race of its own.
- **A data column used as a state machine hides failures from recovery code:** record failure states explicitly so retry paths can find them.
- **Mark work done only when it actually did something:** if a pipeline sets `processed = true` right after calling a handler, the handler's silent no-ops get marked done too (unrecognized payloads, missing ids, empty samples). Have the handler return what it actually wrote, branch on that, and leave zero-effect calls pending for a retry. The same goes for "last success" timestamp files written after a script's steps. Check every sibling handler and timestamp file, not just the one that broke.
- **Help GC in batch functions:** V8 may keep large objects alive until a function returns, even after you stop using them. Null out large intermediates, or split the work into smaller functions.

### HTTP servers and clients

- **Express API routes:**
  - A DB write followed by a read can still return null, so null-check the read.
  - Wrap every route handler in try/catch.
  - Guard nullable columns with `!== undefined`, not `||`.
- **Repeated query params:** `URLSearchParams(req.query)` mishandles repeated keys. Loop over the values and call `.append()` for each.
- **Cap background work from webhook handlers:** if a handler spawns fire-and-forget work, count the pending tasks and return HTTP 503 when the count passes a limit.
- **Use an array-based queue for bursty webhook events:** for events that must be handled one at a time with I/O in between, an array queue drained by a single worker beats a promise chain that keeps growing.
- **A health endpoint should check data freshness:** `/health` should check that background sync jobs wrote recently, not only that the DB connects.
- **External API 429s:** use exponential backoff on 429 responses, and add a fixed delay between requests in sequential loops.
- **`Promise.race` timeouts leave a timer running:** clear the `setTimeout` once the main promise settles.
- **Node `fetch` (undici) default `headersTimeout`:** around 300s, it cuts off slow backends that send headers only after building the whole body. Raise it with a custom dispatcher for those backends.
- **ES module `process.env` read at import time:** a module-level read takes its value before `dotenv.config()` runs. Read env vars inside functions, or make `import 'dotenv/config'` the first import in the entrypoint.
- **Copying an OAuth refresh token to bootstrap a second consumer ties them together:** when the source rotates the token, the copy is revoked. Give each consumer its own auth.

### File watchers and frontend

- **Chokidar `ignored` gets full paths:** match on path segments, not substrings, or `build` will also match `rebuild-notes`.
- **Limit file-watcher depth.**
- **Avoid file-watcher feedback loops:** a service that watches a directory and also writes into it must exclude its own output files from the watch.
- **Validate the schema of client-side storage on load:** treat `localStorage` and `sessionStorage` contents as untrusted. Validate the shape and fall back to defaults.
- **A collapsed `<details>` still mounts its children:** lazy-mount heavy content.
- **Next.js standalone builds in a git worktree:** the server is nested under `.next/standalone/<path-from-repo-root>`. Find `server.js` there instead of assuming the top level.
- **Next.js SSR and timezones:** set the timezone explicitly. Server and client may run in different zones.
- **A generator that claims to own a live config is dangerous once the two drift:** reconcile, or diff before you regenerate.

### Inputs, config, and generated content

- **Validate email addresses before `smtplib` sends:** run a basic sanity check on every address.
- **Validate required fields in user-written config:** when parsing user-authored YAML, JSON, or dict config, don't read required keys by raw indexing (`d["type"]` fails with a cryptic `KeyError: 'type'`). Check for them and raise an error that names the file and the missing key.
- **Guard slug and sanitize output:** `slugify()` and similar functions can return `''` or `['']` for empty or whitespace input. Return `[]` (or reject the input) when the derived slug is empty.
- **Don't assign to a `const` loop variable in `for...of`:** it throws at runtime (a crash loop under a process manager). Use `let`. Nulling a loop variable to "help GC" does nothing.
- **Gitignore runtime state in autonomous agent repos:** gitignore every state file the autonomous loop writes.
- **Multi-pass AI generation puts editor commentary in the wrong place:** refinement passes tend to open with meta-commentary. Tell the model to put any editor notes at the end, and strip stray narration from both the start and the end of the output.
- **Multi-phase AI research pipelines:** structure research-and-recommend prompts as sequential phases. Narrow the candidates with explicit disqualification gates, then research the survivors in depth.
- **Confirm async follow-through, not just dispatch:** a runner that creates a PR, ticket, or artifact for later pickup should check its earlier outputs at the start of its next run, not rely on a downstream janitor to notice.
- **Before closing a bundled PR as "nothing unique lost," check each change:** compare every distinct change in the diff against main.
- **Measure an always-loaded file's format overhead before trimming its content:** in files injected every session (indexes, manifests, hook output), link punctuation, repeated filenames, and stale comments can take more than half the bytes. Make the format minimal first; only then cut content.
