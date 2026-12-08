<!-- Load when: diagnosing issues, log analysis -->
# Debugging Guidance

A systematic approach to diagnosing and fixing issues.

## The Debugging Workflow

```
0. Gather Context → 1. Reproduce → 2. Read the Error → 3. Isolate → 4. Hypothesize → 5. Verify → 6. Fix → 7. Confirm
```

### 0. Gather Existing Knowledge First

Before you touch code or form a hypothesis, check whether someone has already solved this problem or a closely related one:

- **Memory**: Read the relevant feedback and project memory files. Corrections from past sessions are your best source.
- **CLAUDE.md**: The repo's CLAUDE.md records architecture decisions and known gotchas.
- **Guidance**: Check this repo's guidance files for rules about the domain (auth, deployment, etc.).
- **Knowledge base**: Scan your knowledge base index for patterns that apply across repos.
- **Private context repo**: Check for credentials, registered URIs or infrastructure details that limit what the fix can be.
- **Git history**: `git log --oneline --grep="<keyword>"` finds earlier fixes.

This step is not optional background reading. It is the fastest debugging step there is. **Memory often already records the previous session's fix.** Skipping it to "save time" leads to debugging loops that last hours.

### Approach Switching (15-minute rule)

If you have spent 15+ minutes on variations of one approach without progress:
1. Stop working on the current approach.
2. Re-read memory and guidance for the domain (Step 0 again).
3. Start a debugger agent to get a fresh view.
4. Try an approach that is **fundamentally different**.

Trying the same kind of fix with different values is brute force, not debugging.

### 1. Reproduce the Issue

Before you touch code, confirm you can trigger the problem:
- Run the exact command or action that causes the error.
- Write down the exact error message, stack trace and context.
- If you can't reproduce it, you can't be confident you fixed it.

### 2. Read the Error Fully

- Read the **entire** stack trace, not only the first line.
- Find the **first** error in a chain. Cascading failures often hide the root cause.
- Check whether the error message states the problem outright. It often does.

### 3. Isolate the Problem

- **Binary search:** Comment out half of the suspect code. Does the error still happen?
- **Minimal reproduction:** Can a 5-line script trigger it?
- **Check boundaries:** Is the problem in your code, a dependency or the environment?

### 4. Check the Obvious First

Before you dig deep, rule these out:

```bash
# Am I on the right branch?
git branch --show-current

# Is the latest code deployed/running?
git log --oneline -3

# Are env vars loaded?
echo $NODE_ENV
cat .env | head -5  # (don't log secrets)

# Are deps up to date?
npm ls <suspect-package>
npm install

# Is the right version running?
node -v
npm -v

# Any port conflicts?
ss -tlnp | grep <port>

# Disk space?
df -h

# Permissions?
ls -la <file>
```

### 5. Targeted Debugging

Add **focused** logging, not scattered `console.log("here")` calls:

```javascript
// Bad
console.log("here");
console.log("here2");

// Good
console.log('[DEBUG] processOrder input:', { orderId, items: items.length });
console.log('[DEBUG] processOrder result:', { status, total });
```

### 6. Use Git to Find What Changed

```bash
# What changed recently?
git log --oneline -20

# What's different from the working version?
git diff HEAD~3

# Find the exact commit that broke it
git bisect start
git bisect bad          # current commit is broken
git bisect good <hash>  # this commit was working
# Git will binary-search through commits
```

### 7. Common Patterns

| Symptom | Likely Cause |
|---------|-------------|
| `MODULE_NOT_FOUND` | Missing dependency, wrong path or missing build step |
| `EACCES` / permission denied | File ownership problem (`sudo chown`) |
| `EADDRINUSE` | Port already in use: kill the other process or use a different port |
| `TypeError: x is not a function` | Wrong import, wrong version, or `x` is undefined |
| `undefined` where you expect data | Async problem, wrong property name or missing await |
| Works locally, fails in CI | Different Node version, missing env vars or different OS |
| Works on first load, breaks on refresh | Client-side state out of sync with the server, or a stale cache |
| Script silently produces empty results | A path from JSON/jq contains `~`, which the shell does not expand. Use `${VAR/#\~/$HOME}` |

### 8. After Fixing

- Remove all debug logging before you commit.
- Write a regression test if you can.
- Record the root cause in the commit message.
- Update `context.md` if the fix reveals something about the environment.
- **Prefer a structural bound over a test of one instance.** Once the cause is fixed, ask what would make this whole class of failure impossible rather than just absent: a size or time cap, an invariant check, a type or a schema. Prove the bound works by putting the original cause back and showing the bound contains it. A passing regression test only proves the known case is gone. It does not prove the class is closed.

### 9. SQLite & Prisma Specifics

- **Database is locked**: In SQLite, concurrent writes cause locking.
  - **Fix**: Move `updateMany` or `createMany` calls OUT of loops. Combine them into one operation per user or batch.
  - **Pragma**: Use `PRAGMA busy_timeout=5000;` so SQLite waits instead of failing immediately.
- **executeRawUnsafe vs queryRawUnsafe for PRAGMAs**: Use `$queryRawUnsafe` for **both** `PRAGMA journal_mode=WAL` and `PRAGMA busy_timeout=5000`. Catch and ignore `"Execute returned results"`, which means the PRAGMA worked. Log every other error.
  ```ts
  prisma.$queryRawUnsafe(`PRAGMA journal_mode=WAL;`).catch((err) => {
    if (!err.message?.includes("Execute returned results")) console.error("WAL enable failed:", err);
  });
  prisma.$queryRawUnsafe(`PRAGMA busy_timeout=5000;`).catch((err) => {
    if (!err.message?.includes("Execute returned results")) console.error("busy_timeout failed:", err);
  });
  ```
- **SQLite in Next.js needs `connection_limit=1`.** Next.js runs several worker threads. Without this setting they compete for the SQLite file and cause "Database is locked". Add it to DATABASE_URL:
  ```
  DATABASE_URL="file:./production.db?connection_limit=1&timeout=30&pool_timeout=30"
  ```
- **Prisma singleton: always assign it to the global, even in production.** The usual guard `if (process.env.NODE_ENV !== 'production')` before `globalForPrisma.prisma = prisma` is wrong. Next.js worker threads reload modules without resetting globals, so the guard leads to many clients and can cause OOM crash loops. Remove the guard:
  ```ts
  export const prisma = globalForPrisma.prisma || createPrisma();
  globalForPrisma.prisma = prisma;  // always, not just in dev
  ```
- **Next.js apps running out of memory under load:** Raise the heap in the process manager config (for example a PM2 ecosystem file):
  ```js
  env: { NODE_OPTIONS: '--max-old-space-size=1024' }
  ```
  Raise any memory-restart threshold to match (for example `max_memory_restart: '1G'`).
- **`new Date()` parses `datetime('now')` strings as LOCAL time, not UTC.** SQLite stores UTC as `"YYYY-MM-DD HH:MM:SS"`, separated by a space with no `T` or `Z`. The ECMAScript Date parser reads that non-ISO form as local time. As a result, `new Date(created_at)` quietly shifts a stored timestamp by the viewer's UTC offset, and near UTC midnight it can change the displayed date. This affects Prisma-on-SQLite and raw `better-sqlite3` apps equally. It is a JS Date parsing problem, not a Prisma one.
  - **Fix**: Normalize before parsing. Strictly match `/^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2}$/` and rewrite it to `` `${date}T${time}Z` ``. Pass strings that are already ISO through unchanged. SQL-side comparisons such as `date(created_at) = utcToday` are not affected, because both sides stay UTC.
  - Check: `new Date('2026-07-06 12:00:00').toISOString()` returns `19:00Z` on a host in a UTC-7 timezone. Timestamp-rendering components are often copied between sibling apps, so grep every sibling for the same bug.
- **Prisma's `NOT:` wrapper drops NULL rows on nullable columns.** `NOT: { field: value }` compiles to SQL `NOT(col = 'value')`. For any row where the column IS NULL, that expression is NULL, so the row is excluded. Rows with null values vanish from the results with no error, and the loss can be most of the table. Fix: to negate a NULLABLE column and still keep NULL rows, use the explicit OR form: `OR: [{ field: null }, { field: { not: value } }]`. Self-review trigger: any Prisma `NOT:` filter on a nullable column, especially in a query whose row count is lower than expected.

### 10. Prisma + PostgreSQL: Use pg.Pool, Not a Raw Connection String

When you use `@prisma/adapter-pg` (PrismaPg), pass it a `pg.Pool` instance so you control the connection pool:

```ts
import { PrismaPg } from "@prisma/adapter-pg";
import { Pool } from "pg";

const pool = new Pool({
  connectionString: process.env.DATABASE_URL!,
  max: 10,
  idleTimeoutMillis: 30000,
  connectionTimeoutMillis: 5000,
});
const adapter = new PrismaPg(pool);
const prisma = new PrismaClient({ adapter });
```

`new PrismaPg({ connectionString })` creates an unmanaged pool with no limits.

### 11. Tools Run by a `claude -p` Agent Must Be Non-Interactive

An automation flow that hands work to a `claude -p` agent runs without a TTY. Any CLI the agent calls that waits for interactive input (for example a `readline` "approve/edit?" prompt) hangs silently. The agent then quietly falls back to a worse path or times out. Symptom: "the tool exists and is wired up, but the good pipeline never seems to run."

Fixes:
- Give the tool an `--auto`/`--yes` flag, AND turn it on automatically when `!process.stdin.isTTY`, so it never hangs no matter how it is launched.
- Don't make sub-steps depend on an `ANTHROPIC_API_KEY`. Route model calls through the `claude -p` CLI (subscription auth) so the tool runs in the same keyless environment as the agent.
- Make the tested tool the canonical path. Prompts that re-describe a "manual fallback" flow drift over time and silently lose features.

### 12. Browser CDP Timeout Recovery: Kill + Restart

When a service calls a browser-agent CLI and gets "Timeout waiting for browser response", the Chrome/CDP session is stuck, not just slow. Without a recovery step, retries pile up and nothing gets fixed. To recover:

1. Detect that specific timeout string in your error handler.
2. Kill all chrome/chromium processes: `pkill -f chrome || true`
3. Restart the browser-agent service through your process manager.
4. Run a connectivity check at startup that triggers recovery *before* the main task:

```js
async function checkBrowserConnectivity() {
  try {
    await runBrowserCLI(['status'], { timeout: 10000 });
  } catch (err) {
    if (err.message.includes('Timeout waiting for browser response')) {
      await restartBrowserSystem();
    }
  }
}

async function restartBrowserSystem() {
  execSync('pkill -f chrome || true');
  execSync('pm2 restart browser-agent'); // or your process manager's equivalent
  await new Promise(resolve => setTimeout(resolve, 3000)); // wait for startup
}
```

Also raise the base CLI timeout from 60s to 120s. This avoids false timeouts on slow page loads, which are a separate problem from CDP hangs.

### 13. Reading a SQLite DB That Another Process Is Writing (WAL Mode)

When you poll a SQLite database that a running app writes to (for example an Electron app's `*.sqlite` in WAL mode), a `mode=ro` / `SQLITE_OPEN_READONLY` connection can return a **stale snapshot**. It reads the committed WAL frames as of some earlier point and stops advancing, even across newly started reader processes. Typical symptom: "it caught the first change but never the next ones", while the process is alive and one-off manual queries look current.

Fix: open a **normal (read-write-capable) connection with `PRAGMA query_only=ON`** instead. That connection takes part in the WAL protocol correctly and sees the latest committed rows, and `query_only` guarantees you never change the app's data. Add `.timeout <ms>` so a brief writer lock causes a retry instead of an empty read.

```sh
# stale under load:
sqlite3 "file:app.sqlite?mode=ro" "SELECT ..."
# reliable:
sqlite3 -cmd ".timeout 2000" -cmd "PRAGMA query_only=ON" app.sqlite "SELECT ..."
```

A second gotcha applies if your reader writes to the macOS clipboard. An app that pastes through the clipboard often saves the clipboard, pastes, then **restores** it, which overwrites what you wrote. Re-assert your value (run `pbcopy` again) for about 1s and check `pbpaste` to win the race.

### 14. Error Log Lines Ending in a Bare Colon Mean the Logger Dropped Arguments (pino)

Pino's signature is `logger.error(mergingObject, msg)`. Extra arguments after a string message are printf interpolation values. If the message has no `%s`/`%d`/`%o`, they are **silently discarded**. A console-style call like `logger.error('failed:', err.message)` logs `"msg":"failed:"`. The message stops at the colon and the actual error never reaches any log. Symptom while debugging: an error repeats, but its message ends with `:` and nothing after it.

Fixing call sites one at a time does not work. Repeated audit passes still leave hundreds of multi-argument sites, and new ones arrive with every feature. **Fix the whole class at the logger:** install a `hooks.logMethod` that appends the extras that would be dropped to the message, and test it. Canonical `(obj, msg)` calls and printf-style calls pass through unchanged. Every repo that adopts pino should get the hook from day one.

### 15. A pino Logger Configured With `transport:` Breaks Any Module That Loads It Outside Its Long-Running Process

`pino-pretty` and multistream transports run in a worker thread. That thread doesn't initialize reliably outside the long-running process your process manager launches, for example under a bare `node -e` or in a standalone CLI script. Before you import a service module into a standalone script, check whether it, or anything it imports, creates a pino instance with `transport:`. If it does, split out the part that doesn't need the logger, or stub `require.cache` first.

### 16. `claude -p` Is the Full Agentic CLI: Treat It Like One

`claude -p --dangerously-skip-permissions` is the FULL agentic Claude Code CLI, not a constrained text-completion endpoint. Any pipeline that shells out to it should follow these rules:

1. **CWD HYGIENE.** If the subprocess's working directory is inside a repo, the sub-agent can explore that repo and add meta-commentary to its output, such as narrating the source path it was called from. For free-text generation calls, set the subprocess cwd to an empty, neutral directory (for example `tempfile.mkdtemp()`). Calls whose output is strictly parsed (such as JSON extraction) carry less risk, but the same hygiene costs little.
2. **RETRY BREADTH.** Retry on ANY non-zero exit code AND on empty stdout, not only when stderr matches "rate"/"limit". Nested `claude -p` calls sometimes exit 1 with an EMPTY stderr as a transient failure. Retry with exponential backoff, up to N attempts.
3. **TIMEOUT SIZING.** A fixed timeout tuned on a single test run will SIGTERM every call once real concurrency raises latency. A SIGTERM'd session's transcript shows a user turn and no assistant turn. Base the timeout on latency measured under the job's REAL concurrency.
4. **MODEL/EFFORT MUST BE EXPLICIT.** Headless claude inherits the host's `settings.json` model and effort level. An inherited high effort level can make a call several times slower. Pass both `--model` and `--effort` explicitly.
5. **EXIT CODE MUST REFLECT FAILURE.** A wrapper can exit 0 on a killed or empty run. Treat exit 0 with empty stdout as an error. A caller that processes many items must exit non-zero if ANY item failed, or its run ledger can never show a failure.
6. **PERMISSIONS MUST BE EXPLICIT TOO.** `bypassPermissions` gives a headless data-pump call full tool access (Bash, Write, every connector write), not just the reads it needs. Restrict it with `--permission-mode dontAsk` and explicit `--allowedTools`/`--disallowedTools`. `--allowedTools` controls approval, not availability, so verify the restriction with a live test rather than trusting the flags.
7. **CONCURRENT CHILDREN SHARING ONE CONFIG DIR RACE THE TOKEN REFRESH.** Several `claude -p` children started against one `CLAUDE_CONFIG_DIR` can lose most of the batch if the token expires mid-run. Every child races for the same single-use refresh token, one wins, and the rest exit 1 with `duration_api_ms 0`. Do one refresh, serialized, when the token is near expiry, and sync credentials in both directions between the host and any isolated config dir. Check each row for errors, not just the summary table.

### 17. `git symbolic-ref origin/HEAD` Exits 128 When Unset; Under `set -euo pipefail` It Silently Kills the Script

`origin/HEAD` is set by `git clone` and nothing else. `git remote add` + fetch does not set it, and nothing refreshes it later. On a checkout without it, `git symbolic-ref refs/remotes/origin/HEAD` exits 128.

Under `set -euo pipefail`, piping that into sed does NOT help. pipefail carries the 128 through the sed, and `set -e` ends the script. A trailing `2>/dev/null` hides the MESSAGE but not the exit code, so the line looks handled when it isn't. A watchdog script can die partway through on every run for weeks this way, and everything after that line never runs, including the alerting.

**How to apply:** Any command substitution that can legitimately fail needs an explicit `|| true` under `set -e`, especially git plumbing commands. When a long script has an unexplained, silent, partial effect, look for a non-zero exit in the middle before you suspect the logic. A state file written on the last line and frozen at a particular date is the cheapest proof.

### 18. cron's PATH Excludes /usr/local/bin; With `set -e` That Silently Kills a Script, and a Silent Job's Log mtime Never Moves

cron runs with `PATH=/usr/bin:/bin`. Anything in `/usr/local/bin` (often node, npm, your process manager and most globally installed tools) is NOT found. With `set -euo pipefail`, the first such call kills the script before it does anything. If the script is a monitor, nothing is being monitored.

The subtle part: `>>` updates a log file's mtime only when something is actually WRITTEN, not when the file is opened. A job that fails before producing output leaves a 0-byte log whose mtime is frozen at the last write. A freshness checker watching that file can't tell "silently dead for weeks" apart from "had nothing to say".

**How to apply:** Put `export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"` at the top of any script cron will run, or set `PATH=` in the crontab. If a script works interactively but fails under cron, reproduce it with `env -i HOME=$HOME PATH=/usr/bin:/bin bash -c ...` before you form theories. Never decide a job is healthy from its log's mtime.

### 19. An Empty `err.message` (AggregateError) Makes a Fallback String Look Like the Real Error

Node >= 20 connects to a `localhost` hostname with happy-eyeballs (::1 and 127.0.0.1 in parallel). When BOTH attempts fail, it throws an AggregateError whose `.message` is the EMPTY STRING. The real per-address errors are in `.errors`. The common idiom `err.message || "some fallback"` therefore picks the fallback and loses the diagnosis. undici makes it worse: it reports every connection failure as the opaque string "fetch failed" and puts the real reason in `.cause`.

This depends on the environment, which is why it often doesn't reproduce locally. A single-stack host resolves localhost to one address and throws a plain Error with a usable message. A dual-stack host throws the AggregateError with the empty message. A test that connects to a dead port therefore asserts different things on the two machines, so build the AggregateError by hand in the test.

How to apply:
1. Never format an error from `.message` alone. Use a `describeError()` that walks `.errors` and `.cause` and appends the code and address:port.
2. Any predicate that matches on error text (`isTransientError`, `isRetryable`) must match the FULL description. Otherwise an AggregateError carrying ECONNREFUSED looks non-transient and is treated as permanent.
3. A self-referential message ("X failed: x failed") is the signature that the fallback fired, not that the error was unhelpful.

### 20. A Tab Row Directly Above a Feed Reads as a Filter for That Feed

When a tab strip that only scopes an input control sits right above a result list, users read it as a filter on the list. They then report the list as broken ("X selected, cannot click on Y") even when the list isn't filtered at all. Two cheap fixes: label the tab row for what it actually scopes, and give the list its own explicit filter that defaults to All.

Before you rewrite behaviour, test the claim that the list is gated. Hit-test each row with `document.elementFromPoint` at its centre and check the tag and href. That tells you whether an overlay eats the tap, the row was never a link, or the user misread the control. The real defect can differ from what the report literally says. For example, rows still pending may render as a `div` with no href and be genuinely unclickable.

### 21. One Split Multi-Byte Character Makes grep Treat a Whole Text File as Binary and Report Nothing, With No Error

A generated file whose lines are truncated to a fixed width can cut a UTF-8 character in half and leave orphan bytes. Two stray bytes in a 13KB file are enough.

The failure is silence, not an error. grep classifies the file as binary and suppresses matches, so `grep -n <term> file` and even `grep -c "" file` print nothing. That reads exactly like "the term isn't in the file". `grep -a` would have worked, and so would Python with `errors='replace'`. The trap is that the natural first tool fails quietly.

Detect: `python3 -c "open(P,encoding='utf-8').read()"` raises an exception that includes the byte offset. Or `file P` reports `data` rather than `UTF-8 Unicode text`. Or `grep -c $ P` and `grep -ac $ P` give different counts.

Repair: read the bytes, splice out the orphan sequence, and `decode()` to prove the whole file is clean BEFORE writing it back.

This applies to any generated file whose lines get truncated: index files, log summaries, digests, commit subjects, anything doing `s[:80]` on text that may contain non-ASCII. Truncate by characters after decoding, never by bytes.

### 22. A Grep-Gated Feature Never Fires When the Gate Pattern Doesn't Match the Content Actually Generated

When a producer and a consumer communicate through a string or grep match on generated content rather than a shared constant or schema, the consumer's gate can silently never match. Example: a reader gated on keywords that seemed intuitive ("crash-priority", "CRASH CONTEXT"), but the writer's template never contained any of them. The write side produced real files, and the read side never injected them. The feature was completely dark, with no error and no log line.

**How to apply:** Check the match condition against a REAL generated sample, not against keywords that seem obvious. Match a structural marker that every real file contains (for example a fixed heading). Then confirm that the old pattern fails and the new one matches on live files, and that files which shouldn't match still don't. This bug class produces zero errors and zero symptoms. The only way to find it is to inspect directly whether the consumer's condition ever fires.

### 23. An Empty Search Result Has Two Causes: the Thing Is Absent, or the Query Couldn't Have Found It

The output looks the same in both cases, and the second cause is much more common than it feels. Reporting "clean" without telling them apart means asserting a negative you didn't establish.

Two common ways the silent failure happens:
1. **Grepping the transport, not the sink.** A grep for the obvious pattern (a webhook URL constant, a function name) misses a call that goes through a local variable assigned one expression away (`const url = process.env.X_WEBHOOK_URL`, then `fetch(url)`). Before you declare "no calls to X", trace all aliases and wrapper functions, not just the literal constant.
2. **Grepping a file that grep treats as binary.** See section 21. `grep -an` returns lines that `grep -n` silently misses. Detect it with `file <path>`.

Rule: before you report "not found", prove the query could have found the thing. The cheapest check is to grep for a string you can *see* in the file and confirm it matches. A search that finds a sentinel you know is present is calibrated. A search that returns nothing for a sentinel you expect to be there is itself the finding.

### 24. A Cached State API Makes You Report a Confidently Wrong Number

Windows WMI `Win32_VideoController` fields (`CurrentHorizontalResolution`, `CurrentVerticalResolution`, `CurrentRefreshRate`) are filled in when the driver initializes and are NOT re-read when the display mode changes. They can report a mode the machine hasn't used for hours. Some fields may happen to be correct while others are wrong, and nothing in the output tells you which. The live value comes from `EnumDisplaySettings(dev, ENUM_CURRENT_SETTINGS)`.

**Two state-reading APIs that disagree about the same moment are not noise to average out, and you shouldn't just pick the likelier value.** At least one of them isn't reading live state, and the question is which one.

Rule: for any state you will REPORT to a user or base a decision on, prefer the API whose contract is "read the live value now" over one that is convenient or already in your output. The same trap exists for anything cached at init: WMI `Win32_*` snapshots, `/proc` values sampled once, ORM-level caches, and any getter that returns a driver-reported struct instead of querying.

To close the issue out, corroborate rather than re-read the same API. Restart the consumer and check what IT reports, and look in its logs for evidence of what it was requesting all along.

### 25. sqlite3 `readfile()` Stores a BLOB, and a BLOB Column Reaches a Node App as a Buffer That 500s the Page

Inserting text with the sqlite3 CLI's `readfile()` produces a row where `typeof(column)` is `'blob'`, not `'text'`. better-sqlite3 returns a BLOB as a Node Buffer. The render path then calls `.replace` on a Buffer, and every SSR request for that page fails with `TypeError: a.replace is not a function` and HTTP 500. The insert reports success, and `select length(column)` looks correct.

Rules:
1. When you load file content into SQLite from the CLI, wrap it: `CAST(readfile('/path') AS TEXT)`. `readfile()` is documented to return a blob, and you only see the type if you ask for `typeof()`.
2. After any hand-written insert into a live app's DB, check `typeof()` on the column AND load the page that renders it, not just the row.
3. After the cast, the byte length and character length differ when the text has multi-byte characters. That difference confirms the text decoded as UTF-8. It is not truncation.
4. Symptom to recognize: a Node/Next.js page that returns 500 with `X.replace is not a function` inside an `Array.map` right after a manual DB write is a storage-class bug, not a data bug.

### 26. A Reply Address Must Name Where the Payload Landed, Not a Location the Job Was Holding

A feature that both DELIVERS a payload to a location and ADDRESSES a reply channel back to it has two separate ideas of "the location", and they can silently diverge. When they do, every component passes its tests and the user still reports the feature as broken. A correct delivery to the wrong place looks the same as no delivery.

Typical case: a long answer is moved into a NEW overflow thread created at post time, while the notification's Reply-To comes from the streaming thread id stored on the job record. Both threads are real. The reply relays correctly, the agent answers correctly, and everything lands in the thread the user isn't reading.

Two signs this bug class is present:
1. The code holds a thread/channel/room id from EARLIER in the job (a record field, a variable captured at start) and uses it as an address, while the actual post happens LATER through a helper that may create its own destination.
2. The posting helper returns void. A function that chooses a destination and doesn't report it forces every caller to guess.

Fix: make the posting helper RETURN the surface it delivered to (null if it didn't create one), and have the caller take the address from that return value. Fall back to the previously known id only when the helper made no new surface. Also make the divergence visible: the abandoned surface should point to the real one ("Answer: <link>").

Two follow-on rules:
1. **LOG THE DESTINATION YOU RESOLVED TO**, not the one you were given. A log line that prints the ADDRESSED id makes a misroute look like a healthy relay and sends the investigation to the transport code.
2. **A SENT ADDRESS CAN'T BE REWRITTEN.** Fixing the code only helps future sends. Everything already in the recipient's inbox still points to the old surface. Store the move as a redirect resolved at delivery time, limit the number of hops, guard against cycles, and keep every trust check on the ORIGINAL signed id, so the redirect changes the address and never the authorization.

Debugging tip: when a user says "I replied and nothing showed up", don't start from the relay. Get the id of the surface the user is looking at and the id the system posted to, and compare them BEFORE you read any transport code.

### 27. SMTP 250 OK Is Not Delivery: a Shared Consumer Mail Relay Can Silently Discard App Mail

Apps that send transactional mail through a shared consumer mail account can have messages vanish. The library resolves `250 2.0.0 OK`/`accepted`, the sender gets no bounce, and the message isn't in the recipient's inbox, spam or trash. Sender-reputation throttling is the likely cause.

Rules:
1. An SMTP success response means the relay accepted the bytes, not that the user got the message.
2. Check the sender's inbox for a DSN and the recipient's mailbox (including trash) before you send more probes. Each extra probe deepens the throttling and destroys the signal, so diagnose from natural traffic.
3. A fire-and-forget send with a catch that swallows errors makes this impossible to diagnose later. Store a delivery record (status, error, attempt count) and drive retries from it.
4. The lasting fix is a transactional email provider on a domain you own, with SPF/DKIM/DMARC, not a shared consumer account.

### 28. Size a Retry Against the Dependency's Recovery Time, and Log the Cause Chain

1. **SIZE THE RETRY AGAINST RECOVERY, NOT A BLINK.** A single retry 30 seconds later can't cover a container recreate, because the port refuses connections for the whole `docker compose up -d` cycle. It also can't cover an SSH reverse-tunnel drop. There the server holds the dead session's forward for up to `ClientAliveInterval x ClientAliveCountMax` (for example 120s x 3 = 6 minutes), and `ExitOnForwardFailure=yes` makes every reconnect inside that window exit. Rule: before choosing a retry delay, name the dependency's slowest NORMAL recovery event and read its actual duration from the config that governs it (systemd `RestartSec`, sshd `ClientAlive*`, a container healthcheck's `start_period`, an autoscaling cooldown). A single retry is only right when the failure is a lost packet. Back off across a window that covers recovery, and stop early when the next sleep would run past the call's own abort deadline. Sleeping into an abort turns a diagnosable network error into a bare "timed out" and throws away the cause.
2. **LOG THE CAUSE CHAIN.** undici and Node's global fetch report EVERY transport failure as `TypeError: fetch failed` and put the real reason in `.cause`. Logging `err.message` alone records the same useless line whether the service is restarting, the tunnel dropped or the far end reset the socket. With a `localhost` host, an all-refused connect arrives as an empty-message AggregateError with its reasons in `.errors` (section 19). Rule: log the flattened cause chain. Walk BOTH `.cause` and `AggregateError.errors`, cap the depth (a cause can reference itself), and include `.code` at each level. Decide transient vs permanent from the FLATTENED string.
3. **A GENERIC FAILURE MESSAGE BLAMES THE WRONG PARTY.** "Task processing failed. Please try again." reads as "your input broke it". If the request never reached the service, say the service was unreachable. The user is deciding whether to spend another rate-limited action, and only the second message helps with that.

Scaffolded sibling apps often carry the same client code. When you fix one, grep the siblings for the same retry constant and the same missing `.cause` reads, but check each one first, because copies drift.

### 29. A Progress Heartbeat That Stores Only a Timestamp Can't Say WHERE a Job Died

A job reaper that reaps on silence since `last_progress_at` is correct. But if the heartbeat function takes a phase argument and stores only the time, then every reaped job gets the same "interrupted" message. The process log that could have said where the job stopped has usually rotated away by the time anyone asks.

Why: a heartbeat is written to answer "is it still alive?", which only needs a timestamp. The question asked later is always "where did it stop?", and the phase is the whole answer to that. One UPDATE can serve both, and the diagnostic half costs nothing.

How to apply:
1. Store the phase next to the timestamp and include it in the terminal message the recovery sweep writes ("Interrupted (stopped during: <phase> 212/419)"). Build that message in ONE function that the DB row, the email and the chat notification all call, so the three can't disagree about one event.
2. Audit for stretches with no heartbeat. Every gap between two stamps is a blind spot as long as the reaper's cutoff. A long phase should heartbeat from INSIDE (pass a per-item callback, throttled to one write a minute), not only at its start and end.
3. A pool is not bounded just because each unit is. A `Promise.all` over workers with per-fetch timeouts still never settles if ONE worker never settles. That strands the job inside a LIVE process, where a reaper that only runs on restart never fires. Wrap the pool in a wall-clock deadline that fails open. The deadline must NOT cancel the underlying work: an orphaned promise costs a little memory, while a stranded job costs the user the whole run.
4. For a job that only runs on a schedule, a lost run stays lost until the next tick, so size retries against the dependency's real recovery time (section 28).

### 30. A Collapsed `<details>` Still Mounts and Renders Every Child

An HTML `<details>` element keeps its children in the DOM when collapsed. CSS only hides them. If you render N heavy children (for example a markdown parser and sanitizer per item) inside collapsed `<details>`, all N are parsed up front and parsed again on every parent re-render, even if nobody opens the section. A polling interval that re-renders the parent re-parses every collapsed item on every tick. A fresh JSON string on each poll also defeats naive `React.memo` or identity checks.

**How to apply:** When each item in a list of collapsible items renders expensive content (markdown, syntax highlighting, embedded media), don't assume the closed state saves you the cost. Either lazy-mount the child (render nothing, or a light placeholder, until the first expand) or memoize the parsed output by content, so a poll that didn't change an item doesn't re-run the parser. This applies to any CSS-only hiding (`display:none`, `hidden`, a closed collapsible component). None of them unmount, so none of them save the render cost of what they hide.

### 31. A Numeric Guard With Different Units on Each Side Never Fires, and Nothing Looks Broken

A memory-pressure watchdog compared a process's RSS from `ps` (in **kilobytes**) directly against a threshold constant configured in **megabytes**: `[ "$rss" -lt "$MIN_TARGET_MB" ]`. Both are bare integers, so the shell raises no type error. The comparison is just always false. The guard passes review and can stay live through real pressure events without ever taking its branch. Nothing distinguishes "correctly evaluated false" from "can never be true". A correctly converted value computed on the next line for a log message can make the surrounding code look unit-aware when the comparison isn't.

**How to apply:**
- For any bash (or other untyped numeric) comparison against a hardcoded threshold, check unit agreement explicitly at the comparison itself, not just where values are displayed.
- Name variables with their actual unit (`rss_kb`, not `rss`) so a mismatch shows up in the diff.
- For any guard whose condition is rare, don't accept "it never logged as firing" as evidence it works. Create the triggering condition once, on purpose, in a contained way (for example a decoy process sized to cross the threshold), and confirm the branch actually runs.

### 32. A Descending Threshold List Scanned First-Match-Then-Break Fires the WIDEST Crossed Tier, Not the Most Urgent

A reminder with tiers listed widest-window-first (`[30, 14, 7, 1]` days) and scanned with "first crossed, unsent tier → act → `break`" fires the **widest** crossed tier, which is the opposite of what "send the most urgent" intends. On the common path you never see it: an item tracked from before the widest window crosses one new tier per evaluation.

It goes wrong for an item that enters **mid-range**, already past several tiers on its first evaluation. A per-tier dedup log on a fixed cron schedule makes it worse. Each run logs only the ONE tier it fired, the skipped wider tiers stay unsent, and the item fires again on each following tick: one notification per day for four days instead of one. Each send looks legitimate, so nothing flags a duplicate. A reviewer who sees the `break` concludes "only one at a time" and doesn't check *which* one it picks.

**How to apply:** For any tier, bucket or threshold list scanned with first-match semantics (rate-limit escalation, discount tiers, alert severity, retry backoff selection), choose by **comparing the crossed candidates with each other**, not by treating the array's order as the selection algorithm. Collect every tier whose condition is met and unhandled, pick the most urgent by explicit comparison (for example `reduce` to the smallest window), and mark **all** collected tiers as handled in that same pass. Test the case where the input starts already past several tiers, not only the case where it crosses them one by one.

### 33. "command not found" / "Missing script" in Several Sibling Repos at Once Usually Means a Missing Local Dev Environment, Not a Code Bug

If `vitest: not found` (exit 127), `Missing script`, or `ModuleNotFoundError` for a *direct* dependency shows up in several unrelated repos in the same pass, with clean trees and ordinary history, the cause is usually the shared host environment: missing or partial `node_modules`, or a Python project without a venv where system `pip install` is blocked by PEP 668 (`externally-managed-environment`). It is not several code regressions happening at the same time.

**How to apply:**
- Before you diagnose a test or build failure as a code bug, check whether the tool or package itself can't be found (as opposed to a logic error inside a test), and whether the failure repeats across multiple repos.
- Confirm with `ls node_modules | wc -l` (JS) or by checking whether the expected venv has the package (Python).
- The fix is a **local reinstall**, not a commit: `npm ci`, or `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`. No PR, no code change.
- Verify by re-running the original failing command and pasting the real pass count. "npm ci exited 0" is not the same claim as "the tests now pass".
- If you never found *why* the environment disappeared, treat a recurrence as worth a fresh investigation rather than applying the same fix blindly.

### 34. Parallel `cd <repo> && npm run build` Bash Calls Can Race on a Shared Shell's cwd

The Bash tool's working directory persists between calls. That can mean several "parallel" calls share one underlying shell. Sending several `cd /repo/X && npm run build` calls in one message can make the `cd`s race. Whichever `cd` lands last decides where ANOTHER call's command actually runs. Two calls for different repos can return byte-identical output (same package name, same route list, same path), both with exit 0 and a complete, passing report. In an unattended run, nobody compares the outputs, and a false "repo X: build OK, N tests passed" gets logged for a build that never ran.

**How to apply:**
- When each call `cd`s into a *different* directory, either run them one at a time, or make each call independent of the shared cwd: `git -C /repo/X ...`, `npm --prefix /repo/X run build`, or a `(cd /repo/X && cmd)` subshell.
- Before trusting a batch of per-repo results, check that outputs which should differ (package name, route list, file paths) actually do. Two identical reports for different repos are a red flag, not a coincidence. Re-run the suspect call alone to confirm.

### 35. A Desktop Client That "Keeps Disconnecting" and "Won't Log Back In" Usually Has Two Separate Causes

- **Disconnect** is usually the machine sleeping. On macOS, compare `pmset -g custom` (the AC sleep timer) and the Sleep/DarkWake lines in `pmset -g log` against the client's own log timestamps, converting between UTC and local time first.
- **Can't log back in** is usually DNS. A machine whose only nameserver is the router fails name resolution right after waking, before the router is ready. The reconnect can't resolve the login host, and the client gets stuck in an internal offline state that its own login button can't clear. Check resolver order with `scutil --dns`, and compare `dig` against the router with `dig` against a public resolver such as `1.1.1.1`.
- Quitting the app doesn't reset it if a background agent or helper process survives and restores the same stuck session. Kill the whole process family, and save any auto-login config file first.
- When you read the client's state, compare the order of events, not just the last error line. A stale "offline" line may already be followed by a successful login.

**How to apply:** Treat "disconnects" and "can't reconnect" as two separate diagnoses, each needing its own evidence.

### 36. A Boolean Port Probe Proves Reachability, Not Usability; Switching Tunnels Leaves the Client Holding a Dead Session

- If an app looks online (web content loads) but login hangs, probe each port and compare against a port you know is open. Find which network layer is broken before you touch the client.
- A port can read as "open" while the TCP handshake itself takes 2-8s, longer than the app's own timeout. Time the handshake instead of only checking that it connects (`time -p nc -z host port`, repeated 5 times). Well under 1s works, and 2s or more is likely to fail.
- Switching tunnels under a running client doesn't log it out. It keeps using the old, now-dead session. You see no "login failed" line, only RPC timeouts on the next action. After any change to the network path, fully reset the client.
- Baseline RTT on a consumer connection can change several-fold within an hour. Compare tunnel options back to back, not at different times, or the comparison is meaningless.

**How to apply:** Treat "port open" and "connection usable" as two separate claims that each need their own measurement. After a network-path change, reset the client fully rather than trusting the status it reports.
