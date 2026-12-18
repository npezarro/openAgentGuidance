<!-- Load when: writing and running tests, cross-layer invariants -->
# Testing Guidance

Detailed testing standards for writing, running and judging tests.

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
- **A dependency hook that owns real stateful/side-effecting logic (observers, timers, retry/backoff state) isn't safe to blanket-mock either**, even when it isn't the unit under test. A mock that only asserts on the inputs it was given (e.g. `enabled === true`) can't see a bug in the hook's own arming/re-arming. Test through the REAL hook with a stub that honors its actual lifecycle API (e.g. a fake `IntersectionObserver` that calls `disconnect()` and reports `isIntersecting: el.isConnected`). See "A page test that mocks a hook..." in the Rule Digest.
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

One line per lesson, in the order they were learned. Each is a failure mode that produced a green suite over broken code, or a test that looked right and proved nothing.

- **Fallback chains hide dead rungs (test each branch in isolation)**: A fallback/waterfall (try A, else B, else C) is the highest-risk structure for a silent miss: if an early rung dies, a later rung catches everything and the end-to-end result still looks fine. Force each rung to be the one that answers, and assert which rung did.
- **Testing shell scripts: don't stub a binary on PATH, stand up the real sink**: Scripts that alert (webhook, email, HTTP callback) need their alert path tested. Instead of dropping a fake `curl` earlier on `PATH`, run a local listener and point the script at it, then assert on what arrived.
- **Making Node.js servers testable**: guard auto-start (`if (require.main === module) listen()`), isolate tests via environment variables (DB path, port, data dir), and use a factory (`createApp(deps)`) for dependency injection.
- **Test fixture schema drift**: When tests embed their own DDL (CREATE TABLE) or data shapes, they silently drift from the real schema as the application evolves. Build fixtures from the real migrations/schema, not a hand copy.
- **CI test workflow**: Most repos benefit from a standard `.github/workflows/test.yml` that runs tests on every push and PR to the default branch.
- **Mock fidelity**: Mocks that diverge from production are worse than no mocks; they give false confidence. Derive mock shapes from recorded real responses.
- **Cross-layer invariant tests**: An invariant is a rule that must hold across layers (e.g. every enum value the backend emits has a UI label; every route the client calls exists on the server). Write one when two layers share a list or contract that can drift; assert it by enumerating both sides, name it `invariant: <rule>`, and keep it in the normal suite.
- **Zod validation in API routes**: Every API route that parses input with Zod must catch `ZodError` and return a 400, not let it bubble to a 500.
- **Live browser testing**: For testing web apps in a real browser during development, drive a real browser (Playwright, CDP) rather than trusting unit tests for rendered behavior.
- **Don't grep test output to detect pass/fail**: Parsing runner output with `grep` is fragile. Use the runner's exit code or its machine-readable reporter (JSON, JUnit).
- **CI workflow gotchas**: quote test globs on GitHub Actions so the runner, not the shell, expands them; commit `package-lock.json` or `npm ci` fails; Vitest fails the whole file when any imported module throws at import time.
- **Accessibility: focus management after modal close**: When a modal, dialog, or lightbox closes (Escape, close button, backdrop click), focus must return to the element that opened it. Test all three close paths.
- **Boundary validation: non-negative quantities from external sources**: `!x` and `x === 0` guards do NOT reject negative numbers. Validate `typeof x === 'number' && Number.isFinite(x) && x >= 0` and test with a negative value.
- **Batch loop resilience: isolate per-item failures**: When a loop processes a batch and each iteration can throw on bad data, an unguarded throw aborts the ENTIRE batch, not just the bad item. Wrap per item, log, continue; test with one bad item in the middle.
- **Test a statistic at both sample parities**, or an even-length median bug survives.
- **A fix proven on one app's corpus is NOT proven for a sibling app**: Before sharing a module across sibling apps built from the same template, run it over the sibling's OWN stored production rows and read the diff by hand.
- **A hand-built fixture never tests the loader**: When a config file gains a field, add at least one test that goes through the real loader: write a temp config, load it, assert the consumer sees the value.
- **A measurement rig fails the same ways the thing it measures does**: check it is measurable by construction before collecting data.
- **A metadata-only log is still replayable**: a telemetry log that omits sensitive fields can be rejoined to the original transcripts/records by id to build a regression set; don't wait to "collect the real thing".
- **Touch drag needs Pointer Events**, and raw CDP touch events in tests do not auto-scroll.
- **A generated page passing `node --check` and a DOM-stub run proves nothing about whether a chart is readable**: screenshot it and look.
- **A bare URL in body text overflows the document without any element's bounding box reporting it**: compare `scrollWidth` to `clientWidth` per element.
- **Test the whole field set a boundary forwards**, not just the fields it happens to implement.
- **A response that narrates the work is not the work**: guard output SHAPE, not just error strings.
- **Ordering tests must assert the exact sequence, not set completeness**: When fixing a non-total ORDER BY (ties, no unique tiebreaker), "page 1 union page 2 covers all N rows exactly once" passes on the unfixed code. Assert the exact order with tied keys in the fixture.
- **Re-deriving a metric breaks every site that differences it against a source still computed the old way**: grep every consumer.
- **A push gate flagging a dirty file during a live verifier run may be flagging the UNFIXED source**: check what the verifier is reading before "fixing" it.
- **A server-side-only default is invisible to JS-rendered markup**: a default exposed through a server-template accessor is correct wherever the server prints it and missing wherever client JS renders the same element. Test both render paths.
- **Test design variants against per-variant expectations**, not one generic assertion.
- **Run a throwaway WordPress locally with the SQLite drop-in**: no MySQL needed for testing themes/plugins.
- **A hidden filter button must not hide the work**: split the list the UI reads so hidden items are still counted and reachable.
- **`git show ref:file > file` truncates the target before git runs**, so a bad ref empties the file. Write to a temp file and move it on success.
- **A filter, count badge, or search box over a capped list silently under-reports**: compute against the full set.
- **A ranking over a capped list is not a ranking**, and clamped weights collapse the ranking you did compute.
- **A headless `claude --print` run inherits the host's CLAUDE.md and SessionStart hooks**: isolate the config before measuring anything with it.
- **Two mutation-testing traps for data-store write paths**: an assertion that a call happened (not what was written) and an assertion on the in-memory object (not the re-read stored row) both stay green over a broken write. Re-read from the store and assert the persisted value.
- **A builder generating a deliverable from source lists must assert every entry appears exactly once before writing.**
- **A verdict parsed from a tool's stdout format can report all-failures on all-successes**: confirm against system state.
- **A rotted LIVE control is indistinguishable from a detector regression** unless a second, independent source is asked.
- **Playwright `allInnerTexts()` returns empty strings for SVG `<text>` nodes**: assert on `textContent`.
- **A stale-tolerant cached health probe is correct for a sampler and wrong for an explicit user choice**: re-probe when the user picks.
- **Stamp a per-request marker in the shared builder every path already calls**, not at each call site.
- **A worktree created inside the repo makes the test runner double-count every test file**, inflating the baseline exactly 2x. Create worktrees outside the repo or exclude them in runner config.
- **A negative assertion passes vacuously when the harness never produced the positive**: assert the positive case ran first.
- **A build that imports every module runs any script's top-level `process.exit`**, silently skipping its own checks. Guard script entry points.
- **A config flag that alters generation behavior must be benchmarked on the hard case**, not the easy one.
- **Extracting JSON from an LLM response: match the first BALANCED run**, not greedy to the last bracket and not lazy to the first closing bracket (applies to objects `{}` as well as arrays).
- **A `tsx` test script's delayed dynamic import cannot pull a type-only member out with `type X`.**
- **Headless-smoke-test a static prototype via raw CDP + Node 22's global WebSocket** (no puppeteer needed).
- **Playwright input events leak across a same-page navigation**: a reload after an interaction must reopen in a fresh page/context.
- **Prefer in-process route tests over a real loopback listener**: `server.listen(0, '127.0.0.1')` per test can hit `EPERM` in restricted sandboxes; drive the app via an in-process request helper, supertest, or `app.handle()` with mock req/res instead. But see Mock Fidelity: a hand-rolled req/query object that normalizes input can make real-parser edge cases silently untestable.
- **Desktop key-injection E2E must confirm the target window is foregrounded before every keystroke burst**: `GetForegroundWindow()` right after launching an app can return whatever the user already had focused (Windows foreground lock), so keystrokes go to the user's live desktop instead of the test target.
- **A Playwright route handler that fulfills a redirect for a navigation doesn't route the follow-up request, and a `route.fetch` error can leak cookies into logs**: navigation handling needs a same-origin client-side redirect, not a fulfilled 3xx; log only the first line of a `route.fetch` error.
- **Isolating state is not isolating sinks**: a test override that points a job at scratch state (an env var, a temp DB) still sends to the real notification channel/inbox unless the sink is redirected too.
- **A packaged app's selftest passing on CI only proves the CI machine, not the shipped bundle**: check what the app reads from the machine at runtime (CA paths, fonts, codecs, PATH tools) and assert it comes from the bundle, not the build host.
- **A per-item filter tested against a SET built from other items' outcomes flips for every item once any one item satisfies it**: e.g. a fallback gate that checks "already matched names" instead of re-testing the current entry reads "nothing left to match" for the whole list after one deterministic match. All-match or all-miss fixtures can't catch this; use a MIXED list (one hit, one miss) and confirm the fallback still runs on the miss.
- **Moving UI state (filter, sort, tab) into the URL breaks a test that mocks the router's `navigate()`, and makes a previously unreachable value user-reachable**: drive the real router over an in-memory location so clicks really navigate and Back can be simulated, and give a hand-edited invalid value its own distinct UI state rather than letting it fall into the empty-results state.
- **A `useCallback` that reads current URL/query state it omits from deps needs a two-step test**: a fresh render plus ONE change still gets the right answer because the stale copy equals the initial value. Only a second sequential change exposes it.
- **An empty string reused as a wildcard/sentinel collides with `.includes('')` being vacuously true**: a condition shared across branches flips to always-true when unnegated, or always-false once negated and ANDed with a sibling term. Test the empty comparison value in EVERY branch that shares it.
- **A stale-response guard keyed on query identity misses A->B->A**: a hook-level abort flag only protects state the hook sets, so a fetcher that sets component state itself must check the signal after every await; a secondary in-flight request (e.g. infinite scroll's next page) needs its own guard, keyed on a per-load counter, not the query identity. Test with manually resolved deferreds and include A->B->A, which passes on a key-based guard despite being stale.
- **A SQL `LIKE ... ESCAPE` helper must escape the escape character itself, not just the wildcards**: escaping only `%`/`_` leaves `\` live, so a literal backslash consumes what follows (false negative), turns `\n` into a bare letter (false positive), or lets `\%` re-enable a wildcard (bypass). Fix in one self-including pass: `input.replace(/[\\%_]/g, (ch) => '\\' + ch)`. This recurs; grep for `ESCAPE` and check the helper's character class before trusting any hand-rolled one.
- **A dedup/merge cleanup must skip degenerate grouping keys and pick the keeper by surviving content, not recency**: group only on a valid non-empty key (rows with no key are not a group), dedupe by primary id before grouping (a repeated id can land in both keep and drop sets), choose the oldest row whose backing content actually exists, and skip the group if none does. Pin timestamps in tests; same-millisecond saves make "oldest" ambiguous and mask the bug.
- **A guard on ONE field doesn't make the record safe for consumers of any OTHER field**: validating a dedup key reads like "records are clean", but every other field is still unguarded. A consumer dereferencing a different field needs its own guard, and one inside a top-level orchestrator with no try/catch turns one malformed record into a whole-run crash.
- **An unvalidated write endpoint can break a batch consumer for every row**: if a write route persists a field with no type check and a shared consumer (search/list) calls `.toLowerCase()` or `.some()` across all rows, one bad write 500s the WHOLE dataset. Validate types at the write boundary (400, write nothing); one write-time guard protects every reader. Test with a wrong-TYPE value (not just a missing one) and assert the batch consumer still works after the rejected write.
- **A green suite after a fix doesn't prove a new regression test discriminates: check the PRE-FIX failure per test**: `git stash push <source-file>` (keep the tests), run the affected tests, and confirm the failure count equals the number of tests meant to discriminate. A test can pass pre-fix if its fixture is too weak; add a DECOY input the buggy code mishandles in the opposite direction.
- **A regression test can pass on buggy code when an earlier `||`/`&&`/`?.`/early-return branch short-circuits before the faulty one runs**: in `url.includes(q) || title... || notes.toLowerCase().includes(q) || tags.some(...)`, a query term present in the URL never reaches the crashing `notes` branch. Pick a query that fails every earlier branch, and confirm the pre-fix failure happens at the EXPECTED branch, not just that it failed.
- **A page number moved into the URL makes "page past the end" reachable, and a clamped/OFFSET server returns 200 + empty for it, not 400**: the page then renders its genuine empty state, a false claim. Detect `items.length === 0 && total > 0 && page > totalPages` and render a distinct "no page N" state with a jump to the last page. Test with a fixture empty only past `totalPages` plus a genuinely empty control.
- **A backlog note's impact claim ("500, no partial write") is a hypothesis, not a fact**: before scoping a fix, reproduce the payload and check the HTTP status, the persisted state (rows, files on disk), and a downstream read across all rows. Falsy non-string values (`0`, `false`) can pass a `!x` check and be stored with a 200, and `x?.toLowerCase()` only guards `null`/`undefined`, not other types. Prefer `x != null && typeof x === 'string'` whenever stored data may be any JSON type.
- **A one-shot CLI that reuses a daemon's "since last run" function inherits a window baselined at import, and module-mocked unit tests never execute the real top-level dispatch**: pass the window explicitly and spawn the real process against scratch state to catch both the stale window and import-order crashes (e.g. a TDZ error) mocked tests miss.
- **A regex/prefix guard used as a security boundary needs anchor-drop mutants in its test suite**: plain traversal strings (`'..'`, `'../x'`, `'/tmp'`) are rejected even by a regex missing `^`/`$`. Test valid-shaped input with a hostile suffix and prefix (`'<valid>/../..'`, `'../dir/<valid>'`), aimed at a target that actually exists, so dropping either anchor fails a test.
- **A static detector that reads a user's regex/config to predict runtime behavior must be checked per case against the real engine**: hand-parsing regex syntax goes wrong in both directions (escapes inside a character class, a class containing the mask character, `\u{0030}` without the `u` flag being a literal `u` plus a quantifier). For each case, build the real `RegExp` with the SAME flags production uses, run it on raw vs. transformed input, and assert the detector's verdict equals the real outcome. Generalizes to any detector that statically classifies a config, query, or template: run the logic for real, don't re-derive it from syntax.
- **Serving a built app from inside a dot-directory checkout (e.g. a worktree under `.claude/`) 404s every SPA deep-link route**: Express `res.sendFile`/`send` (dotfiles `'ignore'` by default) rejects absolute paths containing a dot-segment, so `/` and static assets work but the SPA fallback 404s, which looks exactly like a broken catch-all. Copy `dist/` to a plain path before browser-checking it.
- **After refactoring code you only tested ad hoc, rerun the earlier ad-hoc checks, or save them as a test file the first time**: a stub test that only covers the branch the refactor didn't touch proves nothing about the branch it did.
- **A self-authored synthetic test can share the bug's own assumption and still pass**: built to a belief about the system rather than measured against it, it agrees with the code instead of checking it. Ask what it would do if your model were wrong; if the answer is "pass", it's an echo, not a check.
- **A text-range splice keyed on the next section's header silently deletes everything between**: anchor the END of a splice on the target block's own terminator (or assert the span size before writing). A deleted test never fails, so after editing a test file compare the test COUNT before and after, not just "tests pass".
- **A concurrency-lock test that relies on event-loop timing catches a missing lock probabilistically**: two mutators via `Promise.all` only exercise the lock if the runtime happens to interleave them. Force the interleaving (pause one op mid-write via a controllable hook, run the op under test while it holds) so a lock regression fails every run.
- **A URL query-string writer that rebuilds the search from scratch drops every param it doesn't know about**: a fresh `URLSearchParams` with only the page's own keys discards ambient params (tracking codes, referral ids). Merge a patch onto the CURRENT query via a shared `withParams(path, search, patch)`-style helper, and test that an unrelated param survives a change to one the page owns.
- **A page test that mocks a hook cannot see bugs in the hook's own arming; test through the real hook with a stub that behaves like the real API, and gate a failed fetch into `enabled` itself**: an infinite-scroll hook that keeps its sentinel in a ref and only re-runs on `[enabled, rootMargin]` can stop re-arming after a remount; and an observer that re-arms while the sentinel is still in view fires again immediately, so a `loadMore` failure that only resets `loadingMore` becomes an unthrottled request loop (hundreds of requests in seconds on one 503) instead of a single error state.
- **Every transform a normalize pipeline applies to content, flag-gated or unconditional, must also fold the comparison value through the SAME function**: lowercasing, digit masking, and line-ending normalization applied to content but not to the user's value break silently; the condition just stops firing. Route the value through one shared `foldValue()`, test each transform standalone and combined with a value chosen to trip exactly that fold. A fix scoped to one transform doesn't protect its siblings: when you fix one, audit every other transform in the pipeline for the identical bug in the same sitting.
- **Mutation-test in a `/tmp` copy, never by editing then `git checkout <file>` in the live worktree**: the checkout restores HEAD, silently discarding the uncommitted FIX too. Build mutants in a copy (`git archive` or `cp -r`), or commit the fix first; after any undo, re-check `git diff --stat` to confirm the fix is still there before trusting the next run.
- **Headless-testing an MV3 extension popup needs a copy with a host permission, not `activeTab`**: `chrome.scripting.executeScript` under `activeTab` needs a user gesture no headless script can produce. Grant the test origin a host permission in a throwaway copy, point the popup at the target tab, and call the service worker's functions directly as the command listener would.
