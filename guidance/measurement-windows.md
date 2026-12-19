<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the log. The denominator usually comes from somewhere else, such as a transcript, a database, or the thing being observed. Those two sources rarely start at the same time. When they don't, the ratio is wrong in a way that looks like a finding about behaviour.

## The rule

**Align the denominator to the collector's own observation window before you compute coverage.** The window starts at the first record in *the log you are reading*. It does not start when the collector was installed, and it does not start at the beginning of the observed unit's life.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the gap comes from measurement, not behaviour. Explain it before you form theories about the collector.

## Why the artifact is convincing

The bias is not random. It grows with how long the observed unit has been alive. A unit that predates the window adds its whole pre-window history to the denominator and nothing to the numerator, so the deficit concentrates in long-lived units.

Your segmentation variable may correlate with age. "Multi-turn vs single-turn", "active vs idle", "power user vs new user" and "long-running job vs one-shot" all do. When it does, the artifact arrives with a plausible mechanism already attached:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units sit entirely inside the window and read 100%. Long units straddle it and read about 50%. No such mechanism exists.

**Example.** A hook's coverage was reported as 100% for single-turn sessions and 52% for multi-turn sessions. It was logged as "fires on the first prompt, unreliably after." The log had been archived at a rig freeze, but the denominator still counted every prompt in each session's transcript, including prompts from days earlier. After the join was bounded to the log's own window, coverage was 100% for both groups. The few remaining misses were all one `/compact` operation. There was no first-prompt bias.

## A rotation you performed yourself is still censoring

This trap is hard to catch because you can *know* about the rotation and still get it wrong. Knowing about it answers a different question:

- "Did the rotation lose data?" No, it was archived on purpose.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out log resets as a cause of *missing writes* does not rule them out as a cause of a *mis-specified denominator*. These are separate failures that go by the same name. Check the archives directly. If the "missing" records are in `*.v1.jsonl`, `*.archive` or the rotated file, the collector never failed.

```bash
# The decisive check is cheap. Do it FIRST.
for f in <log> <archives>; do
  echo "$f: $(grep -c "$UNIT_ID" "$f") records"
done
```

## The same censoring spreads into any per-unit join

A metric that joins a full-lifetime event set against a window-truncated record set inherits the bug and hides it better:

```python
opened[sid]  # scanned from the WHOLE transcript, all of the unit's life
would[sid]   # built only from records in the CURRENT log
recall = len(opened & would) / len(opened)      # structurally unwinnable misses
```

Every event from before the log's window is a guaranteed miss, because the record that would have matched it is in the archive. Bound **both** sides of a per-unit join by time, or drop units whose record set is known to be truncated.

This matters most when a metric has a branch like "if the number is low, abandon the plan". Censoring only ever pushes the number down, so it produces false negatives and never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, check separately **which way each metric's bias points**. The metrics will not agree. Applying one bound to all of them is how a rig quietly gets tuned toward the answer you want.

Example: two metrics read the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

The recall bound raises that number. The demand bound raises demand too. The decision rule shipped when demand was zero, so tightening the demand bound would have pushed toward shipping on an artifact. **Before you choose a metric's bound, state its bias direction out loud.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer reads data that already exists. Correcting it re-reads the same records and cannot invalidate them.

Settle this with the fingerprint, not by argument. If your records carry a version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not restart the observation window**. If it *is* an input, treat it as part of the collector. Either way, print the pre-fix and post-fix readings side by side, so the correction can be audited and the number doesn't just silently move.

## Checklist

Before you report a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Are the "missing" records in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration? If yes, suspect censoring before you suspect the collector.
5. In every per-unit join, are both sides bounded by the same window?
6. Are the remaining misses real events or harness artifacts? For prompt collectors, `/compact`, `/clear`, command-name expansions and continuation summaries appear as `type:user` but never fire `UserPromptSubmit`.
7. Is the denominator the *applicable* population? A rule scored `null` (not applicable) must not count as a pass.
8. Does a count from `grep -c` match exactly one line per event?
9. Did the input come from a complete scan, and is the population list still current?

## Related failure modes

### A per-rule violation rate must divide by applicable sessions, not every session scored

A scorer may rate each rule per session as 1 (followed), 0 (violated) or `null` (not applicable: no mistake happened, no relevant change, nothing to propagate). Then `violations / total sessions scored` is the wrong ratio, because every `null` session counts as a pass. This is the same censored-denominator problem one level up. The "opportunity" is whether the rule applied at all, not a time window. Recomputing with `score is not None` as the denominator can show a true rate several times higher than a figure that divided by all sessions. If a rule is forced to `null` for a whole agent type by design, only the non-exempt population is a valid denominator.

**How to apply:** filter to `score != null` before you report a per-rule rate. If a pre-aggregated rate has many nulls, treat it as a floor, not the true number.

### Differencing a weighted aggregate whose weights are re-derived each period

A level and a change need different estimators. A weighted aggregate whose weights are recomputed each period cannot be differenced across periods to measure the thing it averages. Examples include a volume-weighted average price, a traffic-weighted latency and a headcount-weighted score. The difference includes the composition shift, which you cannot tell apart from real movement in the components. A market-price delta was once reported as "up 1%" because the expensive sub-market added listings. At fixed weights the move was exactly 0%. The bias goes both ways: on other windows, the mix shift hid a real decline.

Diagnostic question: if every component holds perfectly still and only the weights move, does this number change? If it does, the number cannot support a claim about the components.

Fix: use a fixed-weight (Laspeyres) index. Weight both endpoints by the same base-period weights and include only components present in both periods. Keep the re-weighted aggregate for the LEVEL, which is a legitimate use, and change only the DELTA. Two traps:

1. Renaming the statistic does not fix it. A true pooled median differenced across periods has the same flaw, because the pool's composition shifts too.
2. Decide the scope of the fix by measuring sibling statistics, not by comparing an error's size to a threshold's size. With a sharp cutoff on rounded integers, a 1-unit error is enough to cross a 5-unit threshold and flip the shipped advice.

Also, `Math.round()` on a small negative value returns `-0`, which fails `strictEqual` against `0`. Normalize the value before you return a rounded percentage.

### A scan's population list is itself unmaintained data

A "recent activity across all repos" digest is only as complete as the list it iterates over. If that list is a hand-maintained inventory file instead of a live query (`ls` over the real directory, or an API's list-all endpoint), every scan built on it misses each new item until someone adds it by hand. Nothing in the output shows the gap. A scan that skipped an item looks exactly like a scan that correctly found no activity in it. A stale-but-harmless config diff and a stale-and-broken one also produce the same `git status` output, so check what the drift *contains*.

How to apply:
- From time to time, diff any hand-maintained population list against the live source of truth.
- Derive the list at run time with an explicit exclude-list, not a hand-maintained include-list. An include-list fails closed without warning (new things are invisible by default). An exclude-list fails open without warning (new things are included by default), which is the safer direction for a coverage scan.
- When you inherit a list you can't convert right away, make "does this list still match reality" its own periodic check, separate from "is the data correctly formatted".

### A membership test, not just the membership list, can silently drop units

A correct list can still be filtered wrong. Many scripts gate on `[ -d "$repo_dir/.git" ]`. In a git worktree, `.git` is a FILE (a `gitdir:` pointer), so the test fails and the repo looks like it doesn't exist. Its commits then never reach duplicate-work gates or digests, even though the repo is on the list. Fix: use `-e` instead of `-d`. It is true for a directory or a gitdir file and still excludes non-repos. In general, a filter predicate ("is a directory", "matches this regex") can assume one subtype and fail a valid alternative (worktree, symlink, bare repo). Before you trust a scan's silence, check that items are both ON the list and PASS its filter.

### A category-shaped grep counts a confirmation line as if it were the event

Grepping for a keyword that names the *topic* instead of the *specific line template* double-counts when the same subsystem also logs a separate line acknowledging the event. For example, a restart count matched both `recreating container` (the event) and `post-restart auth=ok` (the confirmation). The result was 549 when the real count was 248. The inflated number still supported the qualitative conclusion, so nobody questioned it.

How to apply: before you report a `grep -c` count, name the exact line template the pattern should match. Check whether any other line logged around the same event also matches, such as an ack, a retry of the same attempt, or a summary line. Match on a substring unique to the one line that fires exactly once per event. Sanity-check the result against an independent estimate (events divided by the log's span in days should give a plausible rate).

### A timeout that kills a scan mid-list yields partial data that reads as complete

`$(timeout N ./scan.sh || echo 'failed')` does NOT discard the killed process's output. Command substitution keeps whatever the process already wrote to stdout and then appends the fallback string. If the scan emits a list incrementally, the caller gets a well-formed list that stops wherever time ran out, with an error line underneath that is easy to miss.

This is worse than an empty result, because downstream logic reads absence from the list as a fact. In one case, a truncated list was injected under "DO NOT create PRs for any work listed below". "Repo not in the list" then silently meant "repo has no open branches", and agents were told the slate was clean.

Fail closed instead:
1. Have the producer emit a completion sentinel from exactly ONE place, as its final output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer REQUIRE the sentinel. If it is missing, discard the partial output entirely and substitute an explicit "no data, here is how to get it yourself" block. Never show partial results that look authoritative.
3. Report unreachable items as NOT SCANNED instead of skipping them. A skipped item looks the same as a clean one.
4. Never compute a threshold decision (a cap, a quota, an alert) from an incomplete scan.
5. Make the scan faster (parallel fan-out) instead of raising the timeout. The input list grows, which is what breaks these scans, and it will keep growing.

Detection: a failure line at the BOTTOM of a long block is easy to miss. A per-run "Nth consecutive failure" tally can also badly undercount, because each run sees only its own truncated evidence.

**Same failure through a fixed-size slice:** `RESULT=$(tail -c 16000 "$RUN_LOG")` assumes the final report always fits in 16 KB. Once a clean report grew past that, the completion marker near its top fell outside the slice, and a fully complete scan was flagged as incomplete. This is the opposite direction from the timeout case. Read the whole log and take everything from the LAST occurrence of the marker to EOF:

```bash
awk '/SCAN_DATE:/{buf=""} {buf=buf $0 "\n"} END{printf "%s", buf}' "$RUN_LOG"
```

Any consumer that slices a growing report with a fixed `tail -c`, `tail -N` or `head -c` bound will eventually outgrow it. Anchor on a content marker instead.

### A per-call blind-map file clobbers the previous judge's mapping

A blind-judging script truncated and reshuffled a single label-map file on every call, while its JSON output was already saved per judge. When one run was judged by two judges, only the last call's mapping survived. Reading it against the first judge's scores reversed the result: a win by 5 read as a loss by 5. Nothing errored, and the file existed and parsed. Rule: key any blind or randomized label map by the same identifier as the output it decodes (for example, `blind-map-<judge>.tsv`). To recover a clobbered map, match each verdict's distinguishing claims to ground-truth features in the arm artifacts, and confirm each mapping with two independent features before you trust any score.

### "Last N days" windows that silently drop or inflate days

- **Off-by-one at a section seam.** A "last 7 days" table built with `seq 2 7` assumed a "recent" block above it already covered yesterday. That block printed raw lines, not the aggregated rollup, so the most recent full day was missing from every 7-day rate. A deliberate-looking range is easy to read as correct by design. Count the loop's iterations, and check whether the boundary day is really covered elsewhere.
- **Calendar buckets labeled as elapsed time.** A block labeled "last 24h" that loops over `today` and `yesterday` covers anywhere from about 24h to about 48h, depending on when it runs. Before you trust the label, check whether the loop counts calendar buckets or uses a real elapsed-time boundary.
- **Fixed offset "N snapshots back".** Comparing today with the row 7 slots back is "the past week" only while the collector never misses a day. After a missed-run gap, the "week" can span weeks. Streaks continue across the gap, and deltas can flip sign. Fix: choose the window by calendar date (the oldest snapshot within N days, otherwise the latest earlier one). Report the actual span covered, end streaks at a gap, and set day-over-day to null unless the prior row really is yesterday. Verify by replaying real history through the old and new code; only the gap days should change.
- **Fix every surface that makes the same comparison.** A gap fix in the narrative text does not cover a numbers block or a one-line teaser that recomputes "vs last run" on its own, or a flow-rate comparison feeding an LLM brief. For averages, average prior snapshots as `sum(counts) / sum(calendar spans)` instead of a per-snapshot mean. The two are equal when nothing was missed. Divide today's count by its real span before you compare. Say "since <date>" instead of "today" when the span is more than one day, and pass the span into downstream fields. Find every comparison fed by a since-last-run count or average, including thresholds and hot/cold wording.

### A file named .jsonl is not guaranteed to be line-delimited

`tail -50 file.jsonl | jq -r ...` assumes one compact object per line. If the writer pretty-prints (jq without `-c`, `json.dumps(indent=...)`), `tail` cuts records in the middle and the parse always fails. The section then shows "(parse error)" on every run. Use slurp mode with a timestamp filter instead:

```bash
jq -s --arg cutoff "$CUTOFF" -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...' file.jsonl
```

This doesn't depend on newlines, and it makes a "last 7 days" label true instead of relying on "last 50 lines" as an untested proxy. Before you slice a JSON log by line count, confirm it really has one object per line. Also watch for `... || echo fallback`, which can hide whether the result was empty or a parse error.

### A per-call figure is not an optimization target until it is a share of total usage

A large per-call number (for example, 45K tokens per call, mostly injected startup context) looks like an obvious target. Sum the job over a real window and divide by total usage first. Jobs that look expensive per call can turn out to be under 1% of tokens and cost, while one model tier accounts for about half. Deduplicate transcript usage by message ID, weight by model price (cache read about 0.1x, cache write about 1.25x), and rank levers by each job's actual share.

Corollary: replay real production traffic before you route a classifier to a smaller model. A small hand-picked golden set can show parity that does not hold on the real traffic mix.

### After a host migration, reports can keep reading the old host's logs

If a scheduled job fails over or moves to a new primary host, every job that reports on its output must read from wherever it actually last ran, or from a central log. It must not use a fixed path on one host. Otherwise the workload keeps running correctly while every report about it reads stale local files. That shows up as a normal-looking thin result, not an error, and it can hide real violations, including a run scored 0%. To catch it, compare the active host's logs directly with what the report shows.

### A failure logged with cost `0` is indistinguishable from a legitimate zero once summed

A job that dies before producing a result (timeout, thrown error, exhausted credits) and is logged as `{costUsd: 0, ok: false}` gets added to spend totals as if it cost nothing. The ledger undercounts spend and shows no error. Log `costUsd: null, costUnknown: true` on every failure path, and have the aggregator count unknown-cost jobs separately instead of coercing `null` to `0`. Any ledger that sums a numeric field (cost, duration, bytes) must separate "measured zero" from "never measured" where the value is written, not only where it is read.
