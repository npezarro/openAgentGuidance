<!-- Load when: self-review checklist before committing -->
# Code Review Guidance

Run this self-review checklist before every commit and PR.

## Pre-Commit Checklist

### 1. Correctness
- [ ] Does the change solve the stated problem?
- [ ] Are edge cases handled (empty input, null, zero, negative numbers)?
- [ ] Are error states handled at system boundaries?
- [ ] Does async code properly `await` and handle rejections?

### 2. No Regressions
- [ ] Build passes: `npm run build`
- [ ] Tests pass: `npm test`
- [ ] Existing functionality still works (do a manual spot-check if there are no tests)

### 3. Security
- [ ] No secrets, API keys, tokens, or passwords in the diff
- [ ] No hardcoded credentials or URLs with auth info
- [ ] User input is validated or sanitized at entry points
- [ ] SQL/NoSQL queries use parameterized inputs (no string interpolation)
- [ ] No `eval()`, `innerHTML`, or `dangerouslySetInnerHTML` with user data

### 4. Code Quality
- [ ] Variable and function names are descriptive and follow existing conventions
- [ ] No dead code, commented-out blocks, or debug `console.log` statements
- [ ] No duplicated logic that should be extracted
- [ ] Functions do one thing and are reasonably short
- [ ] Complex logic has a brief comment explaining *why*

### 5. File Hygiene
- [ ] No unintended files staged (`.DS_Store`, `node_modules/`, build output, `.env`)
- [ ] Lockfiles (`package-lock.json`) are updated if dependencies changed
- [ ] No unrelated changes mixed into the commit

### 6. Git Hygiene
- [ ] Commit message explains *why*, not just *what*
- [ ] Commit is on the correct branch (not `main`)
- [ ] `git diff --staged` reviewed line by line

## PR Review Checklist

When opening a PR, also verify:

### 7. PR Scope
- [ ] PR addresses a single concern (one feature, one bug, one refactor)
- [ ] PR title is clear and under 70 characters
- [ ] PR description explains what changed and why
- [ ] A reviewer can understand the change without prior context

### 8. Testing Evidence
- [ ] Describe how the change was tested
- [ ] Include test output or screenshots if applicable
- [ ] Note any areas that need manual testing

### 9. Deployment Impact
- [ ] Any environment variable changes documented
- [ ] Any migration or data changes noted
- [ ] Rollback plan identified for risky changes

## Protected Configuration (Do Not Remove)

Some configuration properties look like dead code but are essential in production. Never remove them during fix or cleanup runs without first checking the deployment context:

- **NextAuth/Auth.js**: `basePath: "/api/auth"`, the session cookie `name` and `path`, and any proxy-target cookie set in `proxy.ts`/`middleware.ts`. If your apps sign in through a shared auth proxy, older per-app redirect options (`redirectProxyUrl`, `authorization.params.redirect_uri`, a custom `fetch`, a redirect-proxy env var) may have been removed on purpose. Before changing any auth option, work out which pattern the app uses. Don't block a deliberate migration away from the legacy options, and don't remove the options a subpath deployment still needs.
- **PM2 `ecosystem.config.js`**: `env`, `max_memory_restart`, `cwd`. Production process management depends on them.
- **Apache/proxy config references in code**: URL construction that includes basePaths or proxy prefixes.

**Why:** an automated crash-fix run removed `basePath` and the redirect proxy option from an app's auth config because they looked unused. That broke OAuth on the subpath deployment, and the config had to be restored by hand.

## Default Review Workflow

If your setup already runs an independent review of every turn that ran tools (for example a second-model check of the final answer), then for most changes that review plus the self-review checklist above is enough. Don't also spawn reviewer subagents by default.

Use the iterative **review-ship-review** loop below when the change is large (roughly 200+ changed lines or 5+ files), when it's risky (auth, payments, data deletion, security boundaries, migrations, or anything public-facing that handles untrusted input), or when the user asks for it.

**Who does the reviewing.** Use 1-2 reviewer subagents, or a second model or tool given the diff and the reviewer instructions below. When you are close to your usage limit, send reviews to the cheaper or separately-metered reviewer only. Three or more parallel reviewers count as a team, so check your usage budget before launching them.

### How it works

1. **Implement**: make the requested changes, run tests, commit.
2. **Review (round 1)**: one or two independent reviewers audit the diff and sort findings into Critical / Important / Minor / Deferred.
3. **Fix and commit**: address every Critical and Important finding, then commit the fixes.
4. **Review (round 2)**: a fresh reviewer audits the updated code without seeing round 1's output. This catches regressions the fixes introduced and issues the first round missed.
5. **Repeat**: if round 2 produces Critical or Important findings, fix them and run another round. Stop when a round comes back clean (no Critical or Important findings). Minor and Deferred items can be noted but don't block.

### Why a second round

A single review pass misses bugs that only appear after the fixes land. In practice, fix commits introduce new issues 30-40% of the time (reusing the wrong variable, stale state, fixes that interact badly). The second round catches these before they ship.

### Reviewer instructions

Each reviewer should:
- Read every changed file in full, not just the diff, to understand the context
- Check for interactions between changes (for example, a fix to a risk check that bypasses a guard further down)
- Verify test coverage for new logic paths
- Flag shell injection, state mutation bugs, and off-by-one errors
- Categorize each finding: **Critical** (breaks correctness or security), **Important** (likely bug or missing coverage), **Minor** (style, naming), **Deferred** (nice-to-have, not blocking)

### When to skip

- Trivial changes (typo fixes, comment updates, config value changes)
- The user explicitly says "just commit" or "skip review"
- Single-line fixes that are obviously correct

## Common Issues to Watch For

| Pattern | Problem | Fix |
|---------|---------|-----|
| `catch (e) {}` | Swallowed error | Log or rethrow |
| `array.length > 0 ? array[0] : undefined` | Verbose | `array[0]` (already undefined if empty) |
| `if (x == null)` | Loose equality | `if (x === null \|\| x === undefined)`, or keep `== null` if intentional |
| `async` function with no `await` | Unnecessary async wrapper | Remove the `async` keyword |
| `new Date()` in business logic | Untestable | Inject time as a parameter |
| String concatenation for paths | Breaks across operating systems | Use `path.join()` |
| Prisma `globalForPrisma` cache applied only in development | Connection leak in production | Cache on `globalThis` unconditionally |
| `new Date("2026-04-15")` for display | Parsed as UTC, so local timezone shows the wrong day | Use `new Date(year, month, day)` for local dates |
| Shell-interpolating JSON into script strings | Special characters break the syntax | Write the data to a temp file and read it in the target language |
| Hardcoded timezone offset `timedelta(hours=-4)` | Breaks at DST transitions | Use `ZoneInfo('America/New_York')` or an equivalent TZ library |
| `head -c N` before parsing structured output | Silent data loss: truncation drops blocks that downstream code depends on | Size the limit to the maximum expected output, or extract the specific fields first |
| `res.json({ error: err.message })` | Information disclosure: leaks paths, DB strings, stack traces | Return a generic message and log details server-side |
| Catch-all Express error handler (`app.use((err,req,res,next)=>res.status(500)...)`) with no `err.status`/`err.expose` check | Turns body-parser's own 4xx responses (malformed JSON, oversized body, non-object body in strict mode) into a 500, so a client mistake reads as a server crash | Pass the parser's 4xx through first: `if (err.expose && err.status >= 400 && err.status < 500) return res.status(err.status).json(...)` |
| `child_process.exec(cmd + userInput)` | Command injection via string interpolation | Use `execFile(binary, [args])` with a separate args array |
| `parseInt(queryParam)` without `\|\| default`, fed to Prisma `skip`/`take` | `parseInt('abc')` is `NaN`; `Math.max(1, NaN)` stays `NaN`; Prisma `skip: NaN` returns a 500 | `Math.max(1, parseInt(String(raw ?? '1')) \|\| 1)`, where the `\|\| 1` catches `NaN`. Define it once in a shared helper: if the API lib and the SSR pages each hand-roll the logic, they will drift apart |
| `findMany({ take: N })` (or `SELECT ... LIMIT N`) for a "top N", trending, or windowed view, with no `orderBy` | No error and nothing visibly wrong, but once there are more than N rows the DB returns heap/insertion order. The ranking becomes an arbitrary sample, and because the order isn't stable between calls, pagination duplicates or drops rows | Always pair `take`/`LIMIT` with an explicit `orderBy` that ends in a unique tiebreaker column (e.g. `[{ updatedAt: 'desc' }, { id: 'desc' }]`), and share it across every copy of the query |
| `[...new Set(list)].slice(-n)` for "last n distinct values" over a chronological list | A `Set` keeps FIRST-occurrence order, not last. An item seen early and revisited at the end is ranked by its first visit and can be cut from the tail, so "most recent" silently drops the item currently in focus | Walk the list from the end, collect unseen values until you have n, then reverse |
| Wrapping arbitrary generated text (a shell command, a file path) in a single-backtick code span | CommonMark closes a code span at the first backtick run matching the opening length, so a backtick inside the text ends the span early and leaves stray backticks. A newline inside it ends the surrounding list item | Use a fence one backtick longer than the longest backtick run in the text, add a space on each side when the text touches the fence or starts/ends with a space, and replace line breaks with spaces. Verify with a real parser (e.g. markdown-it), not by eye |
| A prefix or dispatch lookup (`startsWith(key)`) where one table key is also the namespace prefix of newer, more specific keys (model names, feature flags, config or route lookups) | The base key also matches every newer dash-suffixed variant, so an unrecognized NEWER value silently resolves to the OLDER base's data instead of reaching the intended "default to latest" path. The output looks plausible, nothing errors, and the bug only shows up once a new value actually appears | Require a segment boundary after the match (e.g. skip when the remainder matches `/^-\d/`) before accepting a prefix hit; anything that fails the check falls through to the explicit latest/default branch |
| A sentence split across adjacent JSX text/expression lines (`{a} more, but worth\n~{b} more here`) | JSX collapses the whitespace at the boundary between a text node and the next line, so two pieces meant to be separated by a space render run together | Build the whole sentence as one JS string or template literal and render it as a single `{...}` expression. Never count on JSX turning a line break into a space at a text/expression boundary |

## Rule Digest

One line per lesson, in the order the lessons were learned.

- **Error detail leak prevention**: never expose raw error messages, stack traces, internal paths, hostnames, or database connection strings in HTTP responses.
- **Command injection, `exec` vs `execFile`**: never use `child_process.exec()` with string interpolation for values the user can influence.
- **Command injection where there's no args-array escape hatch**: targets like `tmux send-keys`, `ssh host '<cmd>'`, a cron line, or `osascript -e 'do shell script ...'` have no `execFile`-style separate-args form. The only defense is to validate the value against an explicit allowlist or regex *before* interpolating it (e.g. a `case "$val" in opt1|opt2|...) ;; *) exit 1 ;; esac` gate on a CLI flag that gets typed into a live shell).
- **Prisma `globalThis` singleton, cache in production too**: the standard Next.js Prisma pattern caches the client only in development.
- **Shell to script data passing, use temp files**: never embed JSON or other structured data into script strings through shell variable expansion.
- **Timezone offsets, never hardcode**: don't use fixed UTC offsets like `timedelta(hours=-4)` or `new Date().getTimezoneOffset()` in business logic that has to respect DST transitions.
- **Output truncation causes silent parse failures**: either size the limit to the maximum expected output (e.g. `head -c 10000` for LLM output), or extract the specific field first and truncate only that value.
- **Structured output format compliance**:
  - Parse the constraint first
  - Validate before submitting
  - Fix the output instead of annotating it
- **Update CLAUDE.md when adding features**: after you add a feature, route, export, or command, update the repo's CLAUDE.md before committing.
- **Centralize query-param parsing; don't hand-roll guards in SSR pages**: when an API route validates a query param through a shared helper, SSR pages must call the same helper instead of reimplementing the guard.
- **`backdrop-filter` ancestors confine `position:fixed` overlays; portal to body**: use `ReactDOM.createPortal(overlay, document.body)` to render fixed overlays outside the containing ancestor.
- **JS truthiness guards don't reject negatives**: use `<= 0` for any external quantity that must be strictly positive.
- **Isolate per-item failures in batch loops**: guard any operation that can throw on stored or external data, so one bad item doesn't kill the batch.
- **A per-field guard doesn't make the whole record safe**: a collector that validates ONE field of each upstream record (e.g. a dedup key) reads downstream as "records are now clean", but it only guarantees THAT field.
- **A many-to-one resolver must dedupe before an additive accumulator consumes it**.
- **Mixed `||` / `?:` precedence silently drops data**: `a || b ? c : d` parses as `(a || b) ? c : d`; parenthesize every expression that mixes `||` with a ternary.
- **Check for sibling deliverables before revising a doc another session may have expanded**.
- **Substring-matching short blocklist tokens silently drops legitimate content**.
- **Enumerate every caller before claiming a configured limit is unreachable or dead config**.
- **A control-character escape in an edit can land as a literal byte and turn the file binary, so grep goes silent**.
- **Adding a config passthrough turns every previously harmless typo in that key into a live value**.
- **Re-verify an absence claim in a backlog item before implementing it**: one grep of the canonical file is not proof.
- **A fix documented as a property of one file never reaches its siblings**: if a behavioural fix (a browser UA, an "unverifiable status" bucket, a per-request AbortController) is made to one HTTP probe with its constants declared local to that file, the sibling probes never get it. Put it in a shared module.
- **A display tag is not a handle**: persist the user id whenever a record may later need to address that user.
- **Turning a 500 into a successful empty response makes a previously unreachable client state reachable**: check what the consumer renders for zero rows before merging the guard.
- **A narration strip must cover both ends of the artifact, not just the start**.
- **A hardening sweep keyed on a construct's presence misses the site that lacks it entirely**.
- **A clipboard write after an awaited call trips uBlock Origin's ClickFix blocker**.
- **A range-to-single-label formatter must compare the enclosing unit, not just the sub-unit**.
- **A unit-decomposition formatter must round the total before splitting**: don't round each sub-unit remainder on its own.
- **Validate a nullable field at the source before interpolating it into a string**: a stringified `null` gets past a downstream emptiness guard.
- **An upper-bound clamp on a query param is not validation**: check every other way the value can be wrong.
- **After deleting a function, grep for its callers**: zero definitions with N call sites still passes `node --check` but throws `ReferenceError` at runtime.
- **A threshold that moves with the input cannot be equality-compared against a counter that outlives it**.
- **A stemmer or lookup that strips to a bare key must try the index's actual citation form first**, or it silently hits an unrelated entry.
- **A relative-step control (+/- keys, arrow buttons) must read the same value the UI displays**, not a separately persisted value.
- **Scope a page-level loading gate to the initial load, not every refetch**: if the same `loading` flag gates the initial render and is also set by an inline mutation's refetch, every inline action (a "mark used" button, a row toggle) blanks the whole page to the placeholder and jumps the scroll back to the top.
- **An ordered suffix/prefix-stripping list where one entry ends with another must NOT default to longest-match-first**: check which side of the boundary the shared character belongs on before choosing an order, and measure both orderings over the whole dataset.
- **A marker-strip regex needs `\s+`/`\b` before the marker, never `\s*`; and a guard `pattern.test(x) && x.includes(c)` degenerates to plain `includes(c)` whenever `pattern` makes `c` optional**: both silently widen the match beyond what the author intended.
- **A bounded `take`/`LIMIT` window needs an explicit `orderBy` with a unique tiebreaker**, or the ranking becomes an arbitrary sample and pagination becomes non-deterministic.
- **`[...new Set(list)].slice(-n)` is not "last n distinct"**: a `Set` keeps FIRST-occurrence order, so a value revisited at the end is ranked by its first visit and can be cut from the tail.
- **A single-backtick code span must be longer than any backtick run inside the wrapped text**, or it closes early and leaves stray backticks.
- **A catch-all Express error handler must pass body-parser's own 4xx (`err.status`/`err.expose`) through before defaulting to 500**: a flat `res.status(500)` on every `next(err)` makes malformed JSON, an oversized body, or a non-object body in strict mode look like a server crash.
- **A base key that is also a `startsWith()` prefix of newer, more specific keys silently resolves every unrecognized newer value to the older base's data**: require a segment boundary after the match instead of accepting a bare prefix hit.
- **A sentence split across adjacent JSX text/expression lines loses the space at the boundary**: build it as one string first and render it as a single expression.
