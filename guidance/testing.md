<!-- Load when: writing and running tests, cross-layer invariants -->
# Testing Guidance

Detailed testing standards for agents writing, running, and reviewing tests.

## When to Test

| Situation | Action |
|-----------|--------|
| Bug fix | Write a regression test that fails without the fix, passes with it |
| New function with logic | Unit test covering happy path + edge cases |
| API endpoint | Integration test covering request/response cycle |
| Refactor | Ensure existing tests still pass; add tests if coverage was lacking |
| Config/copy-only change | No new tests needed |
| Repo has no test infra | Don't add one unless asked |

## Test File Placement

- Match the repo's existing pattern. Common conventions:
  - `__tests__/ComponentName.test.js` (React/Jest)
  - `tests/test_module.py` (Python/pytest)
  - `*.spec.ts` next to the source file (Vitest, Mocha)
- If no convention exists, co-locate tests next to source files.

## Test Structure

```javascript
describe('functionName', () => {
  it('returns expected result for valid input', () => {
    // Arrange
    const input = 'valid';

    // Act
    const result = functionName(input);

    // Assert
    expect(result).toBe('expected');
  });

  it('throws on invalid input', () => {
    expect(() => functionName(null)).toThrow();
  });
});
```

## What to Test

- **Happy path:** Does the function work with typical input?
- **Edge cases:** Empty strings, zero, null/undefined, large numbers, special characters.
- **Error paths:** Does it fail gracefully with bad input?
- **Boundaries:** Off-by-one errors, array boundaries, date rollovers.

## What NOT to Test

- Implementation details (private methods, internal state).
- Third-party library behavior (trust that `lodash.get` works).
- Trivial getters/setters with no logic.
- UI layout pixel-by-pixel (use snapshot tests sparingly).

## Mocking Guidelines

- **Mock at boundaries:** HTTP clients, databases, file system, timers, `Date.now()`.
- **Don't mock the unit under test.** If you need to, the function is doing too much; refactor it.
- **A dependency hook that owns real stateful or side-effecting logic (observers, timers, retry/backoff state) isn't safe to blanket-mock either**, even when it isn't the unit under test. A mock that only asserts on the inputs it was given (e.g. `enabled === true`) can't see a bug in the hook's own arming/re-arming. Test through the REAL hook with a stub that honors its actual lifecycle API (e.g. a fake `IntersectionObserver` that calls `disconnect()` and reports `isIntersecting: el.isConnected`). See the matching entry in the Rule Digest.
- **Prefer dependency injection** over module-level mocking where possible.
- **Reset mocks between tests:** `beforeEach(() => jest.clearAllMocks())` or equivalent.
- **Use typed mock helpers instead of `as any`:** Create factory functions that return complete typed objects rather than casting partial objects. This catches shape mismatches at compile time and eliminates lint warnings.

```typescript
// WRONG: hides type errors, triggers no-explicit-any lint warnings
const token = { access_token: "test" } as any;

// RIGHT: typed factory returns a complete object
function fakeOAuthToken(overrides?: Partial<OAuthToken>): OAuthToken {
  return { access_token: "test", refresh_token: "r", expires_at: Date.now() + 3600000, ...overrides };
}
const token = fakeOAuthToken();
```

## Running Tests

```bash
# JavaScript/TypeScript
npm test                    # run full suite
npx jest --watch            # watch mode during development
npx jest path/to/test.js    # run a single test file
npx jest --coverage         # check coverage

# Python
pytest                      # run full suite
pytest tests/test_file.py   # single file
pytest -x                   # stop on first failure
pytest --cov=src            # check coverage
```

## Coverage

- Don't chase 100% coverage. Aim for meaningful coverage of business logic.
- Uncovered code is fine if it's glue code, config, or error handling that's hard to trigger in tests.
- If the repo has a coverage threshold configured, respect it.

## Testing Pyramid Strategy

When a project has recurring quality issues (code ships that doesn't actually work), apply this prioritized testing investment. Each layer reduces the number of incidents the next layer needs to catch.

| Priority | Layer | What It Catches | Cost |
|----------|-------|-----------------|------|
| 1 | Failure audit | Tells you where to invest | Hours |
| 2 | Contract tests | Mock drift, API shape mismatches | Low |
| 3 | Integration tests (real deps) | Backend logic, migrations, auth bugs | Medium |
| 4 | Post-deploy smoke tests | Config drift, bad deploys | Low |
| 5 | Authenticated browser tests | Auth flows, full-stack integration | High |

**Start at the top.** Do not skip to browser tests without completing the lower layers first.

### Layer 1: Failure Audit

Before writing any new tests, classify the last 5-10 production incidents. For each, record in a simple table:
- What broke (auth, rendering, data, config, race condition)
- Whether a test existed for that path
- If a test existed and passed, *why* it passed when prod was broken (mock drift, shallow assertion, wrong environment config)
- When it was caught (pre-deploy, post-deploy, user report)

The output tells you exactly which testing layer to invest in.

### Layer 2: Contract Tests

If incidents trace back to "test passed with mocks but prod behaved differently," your mocks encode stale assumptions. Fix this with:
- Schema checks against real API responses recorded from staging
- Snapshot the actual response shape from a real endpoint, then validate mocks match that shape
- Update snapshots as part of the deploy pipeline

**When to use:** Any service boundary where you currently use mocks: external APIs, database queries, auth providers.

### Layer 3: Integration Tests with Real Dependencies

For backend logic failures (bad queries, broken migrations, auth provider interactions):
- Hit real databases, real auth providers, and real caches
- Control state setup explicitly: each test owns its fixtures
- Run in CI, deterministic if you own the fixture lifecycle
- **Do not mock the database**: mock/prod divergence is the #1 source of false-green tests

### Layer 4: Post-Deploy Smoke Tests

Lightweight, fast (under 30 seconds), non-browser checks against the deployed environment:
- Authenticate with a test account
- Hit the 3-5 most critical endpoints
- Assert HTTP 200 and basic response shape (not just status code)
- Run automatically after every staging deploy

This catches environment config drift and bad deploys immediately. It is deployment validation, not e2e testing.

### Layer 5: Authenticated Browser Tests (Use Sparingly)

Only proceed here if the failure audit shows incidents that ONLY a real browser would have caught (broken auth flows, CORS/CSP issues, token refresh failures).

**Constraints:**
- Maximum 5-8 scenarios. Start by reproducing a specific past incident, not writing speculative tests
- Dedicated test account with stable credentials, managed via secrets
- Run against staging only, never production
- Each test owns its state: setup creates what it needs, teardown removes it
- Assert on intercepted API responses, not just DOM elements
- Capture screenshots, network logs, and console errors on failure

**Flakiness policy:** Quarantine on the second consecutive flake. Move to a non-blocking suite until fixed. A flaky test the team ignores is worse than no test.

**Tag every test** by the failure mode it guards against (`@auth-flow`, `@regression-INCIDENT-42`).

## What NOT to Build

- Browser tests against production (test data leaks into real systems)
- More than 8-10 browser test scenarios (you're compensating for missing integration tests; push coverage down the pyramid)
- Tests without a corresponding past incident (speculative tests have low ROI and high maintenance cost)

## Rule Digest

One line per lesson, in the order they were learned.

- **Fallback chains hide dead rungs (test each branch in isolation)**: a fallback/waterfall (try A, else B, else C) is the highest-risk structure for a silent miss. If an early rung dies, a later rung catches everything and the end-to-end result still looks correct. Force each rung to be the one that answers, and assert it did.
- **Testing shell scripts: don't stub a binary on PATH, stand up the real sink**: scripts that alert (webhook, email, HTTP callback) need their alert path tested. Instead of a fake `curl` earlier on `PATH`, run a local listener and assert on what it actually received.
- **Making Node.js servers testable**: add an auto-start guard (only `listen()` when run directly, not when imported), isolate tests via environment variables (DB path, port), and use a factory that takes dependencies so tests can inject them.
- **Test fixture schema drift**: when tests embed their own DDL (`CREATE TABLE`) or data shapes, they silently drift from the real schema as the application evolves. Build test schemas from the real migrations or schema file.
- **CI test workflow**: most repos should have a standard `.github/workflows/test.yml` that runs tests on every push and PR to the default branch.
- **Mock fidelity**: mocks that diverge from production are worse than no mocks; they give false confidence.
- **Cross-layer invariant tests**: identify properties that must hold across layers (e.g. every DB enum value has a UI label, every API route has a client caller, every config key has a reader), write a test that enumerates both sides and asserts they agree, and name it so the invariant is obvious from the test name.
- **Zod validation in API routes**: every API route that parses input with Zod **must** catch `ZodError` and return a 400 response, not a 500.
- **Live browser testing**: for testing web apps in a real browser during development, drive a real browser (Playwright or raw CDP) rather than reasoning from the source.
- **Don't grep test output to detect pass/fail**: parsing runner output with `grep` is fragile. Use the runner's exit code or a machine-readable reporter (JSON, JUnit).
- **CI workflow gotchas**: quote test globs on GitHub Actions so the shell doesn't expand them differently; commit `package-lock.json` or `npm ci` fails; Vitest fails the whole file when any imported module throws at import time.
- **Accessibility: focus management after modal close**: when a modal, dialog, or lightbox closes (Escape, close button, backdrop click), focus must return to the element that opened it. Test all three close paths.
- **Boundary validation: non-negative quantities from external sources**: `!x` and `x === 0` guards do NOT reject negative numbers. Validate `x >= 0` (and `Number.isFinite`) explicitly for values parsed from webhooks, API responses, DB records, or user data.
- **Batch loop resilience: isolate per-item failures**: an unguarded throw inside a batch loop aborts the ENTIRE batch, not just the bad item. Wrap each iteration, record the failure, continue, and test with one poisoned item in the middle of a batch.
- **Test a statistic at both sample parities**, or an even-length median bug survives.
- **A fix proven on one app's corpus is NOT proven for a sibling app**: before sharing a module across sibling apps built from the same template, run it over the sibling's OWN stored production rows and read the diff by hand.
- **A hand-built fixture never tests the loader**: when a config file gains a field, add at least one test that goes through the **real loader**: write a temp config, load it, assert the consumer sees the value.
- **A measurement rig fails the same ways the thing it measures does**: check it is measurable BY CONSTRUCTION before collecting data.
- **A metadata-only log is still replayable: rejoin it to the transcripts**: a telemetry log that deliberately omits sensitive fields looks untestable, but joining it back to the source records by id lets you regression-test against real traffic.
- **Touch drag needs Pointer Events**, and raw CDP touch events in tests do not auto-scroll.
- **A generated page passing `node --check` and a DOM-stub run proves nothing about whether the chart is readable**: screenshot it and look.
- **A bare URL in body text can overflow the document without any element's bounding box reporting it**: compare `scrollWidth` to `clientWidth` per element.
- **Test the whole field set a boundary forwards**, not just the fields it happens to implement.
- **A response that narrates the work is not the work**: guard output SHAPE, not just error strings.
- **Ordering tests must assert the exact sequence, not set completeness**: when fixing a non-total `ORDER BY` (ties, no unique tiebreaker), "page 1 union page 2 covers all N rows exactly once" PASSES on the unfixed code. Assert the exact order.
- **Re-deriving a metric breaks every site that DIFFERENCES it** against a source still computed the old way. Grep for every consumer that subtracts or compares it.
- **A push gate flagging a dirty file during a live verifier run may be flagging the UNFIXED source**: confirm which version of the file the gate read.
- **A server-side-only default is invisible to JS-rendered markup**: a default exposed through a server-side template accessor is correct everywhere the server prints, and missing wherever client JS renders the same element. Test both render paths.
- **Test design variants against per-variant expectations**, not one generic assertion.
- **Run a throwaway WordPress locally with the SQLite drop-in**; no MySQL needed.
- **A hidden filter button must not hide the work**: split the list the UI reads rather than filtering the underlying data.
- **`git show ref:file > file` truncates the target before git runs**, so a bad ref empties the file. Write to a temp file and move it.
- **A filter, count badge, or search box over a capped list silently under-reports**: compute against the full set.
- **A ranking over a capped list is not a ranking**, and clamped weights collapse the ranking you did compute.
- **A headless `claude --print` run inherits the host's CLAUDE.md and SessionStart hooks**: isolate the environment before measuring anything with it.
- **Two mutation-testing traps for data-store write paths**: when mutation-testing a write feature (cancel, update, status change), asserting only on the return value or only on "a row exists" produces green suites over broken code. Assert the persisted field values.
- **A builder generating a deliverable from source lists must assert every entry appears exactly once** before writing.
- **A verdict parsed from a tool's stdout format can report all-failures on all-successes**: confirm against system state.
- **A rotted LIVE control is indistinguishable from a detector regression** unless a second, independent source is asked.
- **Playwright `allInnerTexts()` returns empty strings for SVG `<text>` nodes**: assert on `textContent`.
- **A stale-tolerant cached health probe is correct for a sampler and wrong for an explicit user choice**: re-probe when the user explicitly selects something.
- **Stamp a per-request marker in the shared builder every path already calls**, not at each call site.
- **A worktree created inside the repo makes the test runner double-count every test file**, inflating the baseline exactly 2x. Exclude worktree dirs from test globs.
- **A negative assertion passes vacuously when the harness never produced the positive**: add a positive control.
- **A build that imports every module runs any script's top-level `process.exit`**, silently skipping its own checks. Guard script entry points.
- **A config flag that alters generation behavior must be benchmarked on the hard case**, not the easy one.
- **Extracting JSON from an LLM response: match the first BALANCED run**, not greedy to the LAST bracket and not lazy to the FIRST closing bracket. Applies to objects `{}` as well as arrays.
- **A `tsx` test script's delayed dynamic import cannot pull a type-only member out with `type X`**.
- **Headless-smoke-test a static prototype via raw CDP + Node 22's global `WebSocket`** (no puppeteer needed).
- **Playwright input events leak across a same-page navigation**: a reload after an interaction must reopen in a fresh page/context.
- **Prefer in-process route tests over a real loopback listener**: `server.listen(0, '127.0.0.1')` per test can hit `EPERM` in restricted sandboxes. Drive the app via an in-process request helper, supertest, or `app.handle()` with mock req/res. But per Mock Fidelity, a hand-rolled req/query object that normalizes input can make real-parser edge cases silently untestable.
- **Desktop key-injection E2E must confirm the target window is foregrounded before every keystroke burst**: `GetForegroundWindow()` right after launching an app can return whatever the user already had focused (Windows foreground lock), so keystrokes go to the user's live desktop instead of the test target.
- **A Playwright route handler that fulfills a redirect for a navigation doesn't route the follow-up request, and a `route.fetch` error can leak cookies into logs**: `isNavigationRequest()` handling needs a same-origin client-side redirect, not a fulfilled 3xx; log only the first line of a `route.fetch` error.
- **Isolating state is not isolating sinks**: a test override that points a job at scratch state (an env var, a temp DB) still sends to the real notification channel or inbox unless the sink is redirected too.
- **A packaged app's selftest passing on CI only proves the CI machine, not the shipped bundle**: check what the app reads from the machine at runtime (CA paths, fonts, codecs, PATH tools) and assert it comes from the bundle, not the build host.
- **A per-item filter tested against a SET built from other items' outcomes flips for every item once any one item satisfies it**: a fallback gate that checked membership in already-matched names instead of re-testing the current entry read "nothing left to match" for the whole list once any entry matched. All-match or all-miss inputs can't catch this; use a MIXED list (one hit, one miss) and confirm the fallback still runs on the miss.
- **Moving UI state (filter, sort, tab) into the URL breaks a test that mocks the router's `navigate()`, and makes a previously unreachable value user-reachable**: drive the real router over its in-memory location so clicks really navigate and Back can be simulated, and give a hand-editable invalid value its own distinct UI state rather than letting it fall into the empty-results state.
- **A `useCallback` that reads current URL/query state from a dep it omits needs a two-step test**: a test that renders fresh and makes ONE change still gets the right answer, because the stale closure's copy still equals the initial value. Only a second, sequential change exposes it.
- **An empty string reused as a wildcard/sentinel collides with `.includes('')` being vacuously true**: a condition shared across branches that lets an empty `x` mean "match anything" flips to always-true when unnegated, or always-false once negated and ANDed with a sibling term. Test the empty case in EVERY branch that shares the comparison, not just the one that already broke.
- **A stale-response guard keyed on query identity (user|filter) misses A->B->A**: a hook-level abort/ignore flag only protects state the hook itself sets, so a fetcher that sets component state in its own body must also check the signal after every `await`. A secondary in-flight request (e.g. infinite scroll's next page) needs its own guard; keying it on query identity re-matches when the user returns to a prior query, so bump a per-load counter instead. Test with manually resolved deferreds and include the A->B->A case, which passes on a key-based guard despite being stale.
- **A SQL `LIKE ... ESCAPE` helper must escape the escape character itself, not just the wildcards**: escaping only `%`/`_` leaves the escape char (commonly `\`) live, so a literal one consumes what follows (false negative), degrades a `\n`-style sequence into a bare letter (false positive), or lets a leading `\%` re-enable a wildcard (bypass). Fix with one self-including pass: `input.replace(/[\\%_]/g, (ch) => '\\' + ch)`. This bug recurs across unrelated codebases; grep for `ESCAPE` and check the helper's character class before trusting any hand-rolled one.
- **A dedup/merge cleanup must skip degenerate grouping keys and pick the keeper by surviving content, not recency**: group only on a valid, non-empty key (rows with no key are not a group); dedupe by primary id before grouping (a repeated id can land in both the keeper set and the drop set); choose the keeper as the oldest row whose backing content actually exists, and skip the group if none does. Pin timestamps in tests; same-millisecond saves make "oldest" ambiguous and mask the bug.
- **A guard on ONE field doesn't make the record safe for consumers of any OTHER field**: validating a collector's dedup key reads downstream like "records are clean", but every other field still passes through unguarded. A consumer that dereferences a different field (e.g. `platforms.toLowerCase()`) needs its own guard at its own dereference point; inside a top-level orchestrator with no try/catch, one malformed record crashes the whole run.
- **An unvalidated write endpoint can break a batch consumer for every row, not just the one it wrote**: if a shared consumer (search/list) runs a type-specific call (`.toLowerCase()`, `.some()`) across every row, one bad write 500s that consumer for the WHOLE dataset. Validate types at the write boundary (400, write nothing): one write-time guard protects every future reader, whereas read-time guards must be replicated at each dereference. Test with a wrong-TYPE value (not just a missing one), and assert the batch consumer still works after the rejected write.
- **A green suite after a fix doesn't prove a new regression test discriminates: check the PRE-FIX failure per test**: `git stash push <source-file>` (keep the tests), run the affected tests, and confirm the failure count equals the number of tests you expect to discriminate. A test can pass pre-fix if its fixture is too weak; add a DECOY input the buggy code mishandles in the opposite direction.
- **A regression test can pass on buggy code when an earlier `||`/`&&`/`?.`/early-return branch short-circuits before the faulty one runs**: in `url.includes(q) || title... || notes.toLowerCase().includes(q) || tags.some(...)`, a query term present in the URL matches the first branch and never reaches the crashing `notes` branch. Pick an input that fails every earlier branch, and confirm the pre-fix failure happens at the EXPECTED branch, not just that something failed.
- **A page number moved into the URL makes "page past the end" reachable, and a clamped/OFFSET server returns 200 + empty for it, not 400**: the page then renders its genuine no-items empty state, a false claim. Detect `items.length === 0 && total > 0 && page > totalPages` and render a distinct "no page N" state with a jump to the last page; still mirror the server's 400 for values it does reject. Test with a fixture that returns empty only past `totalPages`, plus a genuinely empty control.
- **A backlog note's impact claim ("500, no partial write") is a hypothesis: probe stored rows and filesystem side effects, not just the status code**: reproduce the payload and check the HTTP status, the persisted state (rows, files on disk), and a downstream read across all rows. A route that only checks `!title` silently stores falsy non-strings (`0`, `false`) with a 200, and `e.title?.toLowerCase()` then throws, because optional chaining only guards `null`/`undefined`. Prefer `x != null && typeof x === 'string'` over `x?.method()` whenever stored data may be any JSON type.
- **A one-shot CLI that reuses a daemon's "since last run" function inherits a window baselined at import, and module-mocked unit tests never execute the real top-level dispatch**: pass the window explicitly, and spawn the real process against scratch state to catch both the stale-window bug and import-order crashes (e.g. TDZ) that mocked tests miss.
- **A regex/prefix guard used as a security boundary needs anchor-drop mutants in its own test suite**: plain traversal strings (`'..'`, `'../x'`, `'/tmp'`) are rejected even by a regex missing `^`/`$`, because they contain no valid-shaped substring. Test valid-shaped input with a hostile suffix and prefix (`'<valid>/../..'`, `'../dir/<valid>'`), aimed at a target that actually exists, so dropping either anchor fails a test.
- **A static detector that reads a user's regex/config to predict runtime behavior must be checked per case against the real engine**: hand-parsing regex syntax misclassifies in both directions (escapes inside a class like `[\x20-\x7E]` counted as digits; a class containing the mask char treated as non-matching; `\u{0030}` read as `0` though without the `u` flag it is a literal `u` plus a `{30}` quantifier). For each case, build the real `RegExp` with the SAME flags production uses, run it on raw vs. transformed input, and assert the detector's verdict equals the real outcome. Generalizes: any detector that statically classifies other logic (a config, a query, a template) must run that logic for real on representative inputs.
- **Serving a built app from inside a dot-directory checkout (e.g. `.claude/worktrees/`) 404s every SPA deep-link route, and looks exactly like a broken catch-all**: Express's `res.sendFile`/`send` (default `dotfiles: 'ignore'`) 404s any absolute path containing a dot-segment directory, while `/` and static assets still work. Copy `dist/` to a plain path outside any dotfile directory before browser-checking it.
- **After refactoring code you only tested ad hoc, rerun the earlier ad-hoc checks, or save them as a test file the first time**: a mock/stub test that only covers the branch the refactor didn't touch proves nothing about the branch it did touch.
- **A self-authored synthetic test can share the bug's own assumption and still pass**: built to a belief about the system rather than measured against it, the test agrees with the code instead of checking it. Ask what it would do if your model were wrong; if the answer is "pass", it's an echo, not a check.
- **A text-range splice keyed on the next section's header silently deletes everything between**: anchor the END of a splice on the target block's own terminator, or assert the span size before writing. A deleted test never fails, so "tests pass" is not a regression check after editing a test file; compare the test COUNT before and after.
- **A concurrency-lock test that relies on event-loop timing catches a missing lock probabilistically, not reliably**: `Promise.all` over two mutators only exercises a lock if writes happen to interleave. Force the interleaving (pause one op mid-write via a controllable hook, run the op under test while it holds) so a lock regression fails every run.
- **A URL query-string writer that rebuilds the search from scratch drops every param it doesn't know about**: a fresh `URLSearchParams` with only the page's own keys discards ambient params (tracking codes, referral ids). Merge a patch onto the CURRENT query via a shared `withParams(path, search, patch)`-style helper, and test that an unrelated param survives a change to one the page owns.
- **A page test that mocks a hook and asserts on its inputs cannot see bugs in the hook's own arming; test through the real hook with a stub that behaves like the real API, and gate a failed fetch into `enabled` itself so re-arming can't loop**: a next-page/infinite-scroll hook that keeps its sentinel in a ref and only re-runs its effect on `[enabled, rootMargin]` can silently stop re-arming after a remount (e.g. a filter switch swapping in a skeleton). An observer that re-arms while its sentinel is still in view fires again immediately, so a `loadMore` failure that only resets a `loadingMore` flag (not `enabled`) becomes an unthrottled request loop, hundreds of requests in seconds off a single 503, instead of one error state.
- **Every transform a normalize pipeline applies to content, flag-gated or unconditional, must also fold the comparison value through the SAME function, not a reimplementation**: case folding, digit masking (`ignore_numbers` turning digit runs into `#`), and even an always-on `\r\n`/`\r` to `\n` fold all break silently if the user-typed value isn't folded the same way; the condition just stops firing. Route the comparison value through one shared `foldValue()` and test each transform standalone and combined, with a value chosen to trip exactly that fold. **A fix scoped to one transform doesn't protect its siblings**: the identical bug tends to resurface in each other transform of the same pipeline one at a time. When you fix one, audit every other transform the pipeline applies, gated or not, in the same sitting.
- **Mutation-test in a `/tmp` copy, never by editing then `git checkout <file>` in the live worktree**: the checkout restores HEAD, which silently discards the uncommitted FIX under test along with the mutant, and the next suite run tests the wrong code with no signal. Build mutants in a `/tmp` copy (`git archive` or `cp -r`), or commit the fix first and undo the mutant with `git checkout HEAD -- file` only after the commit exists. After any undo, re-check `git diff --stat` to confirm the fix is still in the tree before trusting the next run.
