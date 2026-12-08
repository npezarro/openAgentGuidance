<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the log. The denominator usually comes from somewhere else: a transcript, a database, or the thing being observed. Those two sources rarely start at the same time. When they don't, the ratio is wrong in a way that looks like a finding about behaviour.

## The rule

**Align the denominator to the collector's own observation window before you compute coverage.** The window starts at the first record in *the log you are reading*. It does not start when the collector was installed, and it does not start at the beginning of the observed unit's life.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the gap comes from measurement, not behaviour. Explain it before you build any theory about the collector.

## Why the artifact is convincing

The bias is not random. It grows with how long the observed unit has been alive. A unit that predates the window adds its whole pre-window history to the denominator and nothing to the numerator, so the deficit concentrates in long-lived units.

Many segmentation variables correlate with age: "multi-turn vs single-turn", "active vs idle", "power user vs new user", "long-running job vs one-shot". If yours does, the artifact arrives already packaged as a plausible mechanism:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units sit entirely inside the window and read 100%. Long units straddle it and read about 50%. No such mechanism exists.

## A rotation you performed yourself is still censoring

This trap is hard to catch because you can *know* about the rotation and still get it wrong. Knowing about it answers a different question.

- "Did the rotation lose data?" No, it was archived on purpose.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out log resets as a cause of *missing writes* does not rule them out as a cause of a *mis-specified denominator*. These are separate failures that share a name. Check the archives explicitly. If the "missing" records are in `*.v1.jsonl`, `*.archive`, or the rotated file, the collector never failed.

```bash
# The decisive check, and it is cheap. Do it FIRST.
for f in <log> <archives>; do
  echo "$f: $(grep -c "$UNIT_ID" "$f") records"
done
```

## The same censoring propagates into any per-unit join

A metric that joins a full-lifetime event set against a window-truncated record set inherits the bug and hides it better:

```python
opened[sid]  # scanned from the WHOLE transcript, all of the unit's life
would[sid]   # built only from records in the CURRENT log
recall = len(opened & would) / len(opened)      # structurally unwinnable misses
```

Every event from before the log's window is a guaranteed miss, because the record that would have matched it is in the archive. Time-bound **both** sides of a per-unit join, or drop units whose record set you know is truncated.

This matters most when a metric has a branch like "if the number is low, abandon the plan". Censoring only ever pushes the number down, so it produces false negatives and never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, check each metric separately for **the direction its bias points**. The metrics will not agree. Applying one bound everywhere is how a rig quietly gets tuned toward the answer you want.

Example: two metrics read the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

The recall bound raises recall, and the demand bound raises demand too. Suppose the decision rule ships when demand is zero. Using the stricter bound for demand would undercount it and push the decision toward shipping on an artifact. **Say out loud which way each metric is biased before you choose its bound.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer reads data that already exists. Correcting it re-reads the same records and cannot invalidate them.

Settle this with the fingerprint instead of by argument. If your records carry a version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not restart the observation window**. If it *is* an input, treat it as part of the collector. Either way, print the pre-fix and post-fix readings side by side. That makes the correction auditable instead of a number that silently moved.

## Checklist

Before reporting a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Are the "missing" records in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration? If yes, suspect censoring before you suspect the collector.
5. In any per-unit join, are both sides bounded by the same window?
6. Are the remaining misses real events, or harness artifacts? (For prompt collectors: `/compact`, `/clear`, command-name expansions, and continuation summaries appear as `type:user` but never fire `UserPromptSubmit`.)
7. Does the denominator include units where the thing being measured could not apply? (See "A per-rule violation rate must divide by applicable sessions" below.)

## Worked example (pattern)

A prompt-hook's coverage was reported as 100% for single-turn sessions and about 50% for multi-turn sessions. It was read as "the hook fires on a session's first prompt and unreliably after." In fact the log had been archived at a rig freeze. The denominator counted every prompt in each session's full transcript, including prompts from before the archive and prompts from before the hook existed. The "missing" records were in the archived log files.

Restricting the denominator to the current log's window, with a per-prompt timestamp join, gave 100% for both segments. The few remaining misses were a single `/compact` operation (the command, its expansion, and the continuation summary). There was no first-prompt bias.

The same censoring was also pushing down a recall metric. Half of its opportunities came from one session split across the archive boundary, and those could not be won by construction. The fix went into the scorer, with both readings printed. The collector was not touched. Recomputing the rig fingerprint showed that no record was invalidated and the window did not restart.

## Related failure patterns

### Differencing a weighted aggregate whose weights are recomputed each period lets composition shifts pass as real movement

A level and a change need different estimators. Some aggregates have weights recomputed each period: a volume-weighted average price, a traffic-weighted latency, a headcount-weighted score. You **cannot** difference one of these across periods to measure the thing it averages. The difference includes the composition shift, and that shift looks exactly like real movement in the components.

Typical shape: a "price per unit is up 1%" claim that differences a weighted mean of sub-market medians, weighted by each day's own listing counts. If the expensive sub-market adds listings while the cheap one does not, the aggregate rises even though no component moved. Replayed against real history, the fixed-weight move can be exactly 0.00% while the reported number says +1%. The bias does not always point the same way. A mix shift can also hide a genuine decline.

Diagnostic question: suppose every component holds perfectly still and only the weights move. Does the number change? If it does, the number cannot support a claim about the components.

Fix: use a fixed-weight (Laspeyres) index. Weight **both** endpoints by the same base-period weights, and include only components present in both periods, so only a component's own value can move the result. Keep the re-weighted aggregate for the LEVEL, which is a legitimate use, and change only the DELTA. Traps:

1. Renaming the statistic does not fix it. A true pooled median differenced across periods has the same flaw, because the pool's composition also shifts.
2. Decide which sibling statistics need the fix by *measuring* them. Comparing an error's size to a threshold's size is not enough. A 1-unit error looks immaterial against a 5-unit reporting threshold. But with a sharp cutoff on rounded integers, 1 unit is enough to cross the threshold and flip the advice.

Also: `Math.round()` on a small negative value returns `-0`, which fails `strictEqual` against `0`. Normalize before you return a rounded percentage.

### A scan's population list is unmaintained data, and nothing detects a unit silently falling out of it

A "recent activity across all repos" digest is only as complete as the list it iterates. If that list is a separately maintained inventory file instead of a live query of what it claims to cover (for example, `ls` over the real directory), every scan built on it misses a new repo until someone adds it by hand. Nothing in the output shows the gap: a scan that skipped a repo looks the same as a scan that found no activity in it. A stale-but-harmless config diff and a stale-and-broken one produce the same `git status` signature, so "routine drift" can hide a coverage bug.

How to apply:
- For any pipeline whose population is a hand-maintained list (repos, services, accounts, feeds), periodically diff the list against the live source of truth: `ls`, an API's list-all endpoint, or a directory glob.
- Prefer deriving the list at run time with an explicit exclude-list. An include-list fails closed without notice: new things are invisible by default. An exclude-list fails open without notice: new things are included by default. For a coverage scan, failing open is the safer direction.
- If you inherit a hand-maintained list you can't convert yet, schedule "does this list still match reality?" as its own periodic check, separate from "is the data in this list correctly formatted?"

### A membership test, not just the membership list, can silently drop units from a scan

A correct list can still be filtered wrong. Scripts that gate on `[ -d "$repo_dir/.git" ]` treat every git worktree as nonexistent, because in a worktree `.git` is a FILE (a `gitdir:` pointer). Such a repo can be on the list the whole time and still have months of commits invisible to dedup gates and digests. Fix: `-d` -> `-e` (true for a directory or a gitdir file, still false for non-repos).

Generalization: a filter predicate ("is a directory", "matches this regex") can encode an assumption about one subtype that a valid alternate subtype (worktree, symlink, bare repo) fails. Before you trust a scan's silence, check that items are both ON the list and PASS its filter.

### A topic-wide grep counts a confirmation line as a second event

If you count an event by grepping a keyword that names the *topic* instead of the *specific line template*, you double-count whenever the same subsystem logs a separate line acknowledging that event. Example: a restart count grepped for restart-related lines matches both `recreating container` (the event) and `post-restart auth=ok` (a different line confirming it), which roughly doubles the true count. The inflated number can still look plausible, so it goes uncorrected.

The shape matches a censored denominator (the count looks like a fact about the system), but the mechanism differs: the log has more than one line PER event.

How to apply: before you report a count from `grep -c` or similar, name the exact line template the pattern should match. Check whether any OTHER line logged near the same event would also match it: an ack, a retry of the same attempt, or a summary line restating counts. Match on a substring unique to the one line that fires exactly once per event. Then sanity-check the result against an independent estimate, such as events divided by the log's day-span. That rate should be plausible.

### A timeout that kills a scan mid-list returns partial data that looks complete

`$(timeout N ./scan.sh || echo 'failed')` does NOT discard the killed process's output. Command substitution keeps whatever the process already wrote to stdout and then appends the fallback string. If the scan emits a list incrementally, the caller gets a well-formed list that stops wherever the clock ran out, followed by an error line that is easy to miss.

This is worse than an empty result, because downstream logic treats absence from the list as a positive fact. If the list feeds a "do not duplicate any work listed below" gate, "not in the list" silently becomes "has no open work". Scans grow past their timeouts as the input list grows.

Fail closed:
1. Have the producer emit a completion sentinel from exactly ONE place, as its final output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer REQUIRE the sentinel. If it is missing, discard the whole partial output and substitute an explicit "no data, here is how to get it yourself" block. Never show partial results that look authoritative.
3. Report unreachable items as NOT SCANNED instead of skipping them. A skipped item looks the same as a clean one. (Doing this often surfaces items that have been silently counted as clean for a long time, such as repos with no remote.)
4. Never compute a threshold decision (cap, quota, alert) from an incomplete scan.
5. Making the scan faster (parallel fan-out) beats raising the timeout. The input list will keep growing.

Detection: a failure line at the BOTTOM of a long block is easy to miss. A per-run "Nth consecutive failure" tally can also badly undercount, because each run only sees its own truncated evidence.

### A per-call blind-map file overwrites the previous judge's mapping and silently inverts multi-judge results

Suppose a blind-judging script truncates and reshuffles a single `blind-map.tsv` on every call while writing each judge's verdict to its own per-judge file. Judging one run with two judges then destroys the first judge's mapping. If the two calls drew opposite shuffles, reading the surviving map against the first judge's scores reports the winner as the loser. Nothing errors, and the file exists and parses.

Rule: key any blind or randomized label map by the same identifier as the output it decodes (for example, `blind-map-<judge>.tsv`). To recover an already-overwritten map, match each verdict's distinguishing claims to ground-truth features in the arm artifacts (for example, which arm actually built a specific harness). Confirm each mapping with two independent features before trusting any score.

### A trailing-N-days loop that skips "yesterday" on the assumption that another section covers it

A report built a "last 7 days, aggregated" table with `for i in $(seq 2 7)`, starting at two days ago on the theory that the "recent" block above it (today and yesterday) already covered day 1. It didn't: the recent block printed raw per-session lines, not the aggregated per-day rollup. A section labeled "last 7 days" therefore covered 6 days, and the most recent full day was missing from every 7-day rate on every run.

How to apply: any report that builds "last N days" from two adjacent sections risks an off-by-one at the seam when the sections pull from different data shapes. Before trusting a labeled window, count how many iterations its loop actually performs. Check whether the boundary day is really covered elsewhere or just assumed to be. A range that looks deliberate (`seq 2 7` rather than an obvious typo) is easy to accept without checking the assumption behind it. Verify a fix by re-running the loop body against live data before and after.

### A fixed "N slots back" window silently stretches after a missed run

Comparing today's snapshot to the row 7 slots back and labeling it "the past week" is true only while the collector never misses a day. After a multi-week cron gap, that "week" can span three weeks for several consecutive reports. Streaks keep counting across the gap, and a reported change can flip sign compared with the real short-window move.

An index offset stands in for elapsed time, and it stops matching elapsed time as soon as a run is skipped. Fix:
- Choose the window by calendar date: the oldest snapshot within N days, or else the latest earlier one.
- Report the real span covered.
- End streaks at a gap.
- Set day-over-day values to null unless the prior row really is yesterday.

Verify by replaying real history through the old and new code. Only the gap days should change.

### A file named `.jsonl` is not guaranteed to be line-delimited

`tail -50 file.jsonl | jq -r '...'` assumes one compact JSON object per line. If the writer pretty-prints (for example, jq without `-c` or Python `json.dumps(..., indent=...)`), `tail -N` cuts records mid-object, the result never parses, and the report renders "(parse error)" on every run.

Fix: `jq -s --arg cutoff ... -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...'`. Slurp mode parses the whole file as a stream of JSON values, whether the writer emits compact or pretty-printed records. Filtering on `.timestamp` also makes a "last N days" label true, unlike "last N lines", which would miscount even on a properly line-delimited file because record sizes vary.

Before using any line-count slice to sample the "last N" entries of a JSON log, confirm the file has one compact object per line: compare `wc -l` against a record count, or look at the raw file. An EMPTY result ("no data") and a PARSE ERROR ("the tool is broken") can both be swallowed by a `... || echo fallback` pattern, which hides which one happened.

### A per-call figure is not an optimization target until you know its share of total usage

A per-call number such as "45K tokens per call, 95% of it injected context" looks like a target in isolation. First, sum the job over a real window and divide by total usage. A job that is expensive per call can still be well under 1% of total spend, while a different category (for example, sessions on the largest model) accounts for half. When working from transcripts, dedupe usage by `message.id`, weight by model price (cache read about 0.1x, cache write about 1.25x), and rank changes by each job's actual share, not its per-call size.

Corollary: before routing a classifier to a smaller model, replay real production traffic. A small hand-picked golden set can show parity that a replay against real batches does not hold.

### A primary/fallback host migration leaves the old host's local logs as a report's stale source

If a scheduled job moves its primary execution host (with the old host kept as fallback), every job that *reports* on its output must move too. Otherwise the report keeps reading host-local files from the old machine. Runs on the new host, including real violations and failures, never reach the report. The stale section shows up as a normal thin result, not an error.

How to apply: when a job's execution host can fail over, have every report read from wherever the job actually last ran, or centralize the log. Catch the problem by comparing the active host's run logs and state directly against what the report shows.

### A failure logged with cost `0` looks the same as a legitimate zero-cost event once summed

If every job that dies before producing a result (timeout, thrown error, exhausted credits) is logged as `{costUsd: 0, ok: false}`, the spend total silently excludes failed jobs' real cost while still counting them as jobs. A genuine zero and a zero meaning "cost unknown" are identical once summed.

Fix: log `costUsd: null, costUnknown: true` on every failure path, and have the consumer count `unknownCostJobs` separately instead of coercing `null` back to `0`. A read side that already defends against `null` does nothing if the write side never produces it.

How to apply: any ledger or metric that sums a numeric field (cost, duration, bytes) must distinguish "measured zero" from "never measured" where the value is written, not only where it is read.

### A per-rule violation rate must divide by applicable sessions, not every session scored

Suppose a scorer rates each rule per session as 1 (followed), 0 (violated), or `null` (not applicable: no mistake occurred, no relevant change, nothing to propagate). Then `violations / total sessions scored` is the wrong ratio, because every `null` session counts as a pass. This is the same censored-denominator shape one level up: the "opportunity" is whether the rule applied at all, not a time window. Recomputing from raw per-session scores with `score is not None` as the denominator can give a true rate several times higher than the published figure. Some rules are forced to `null` for whole agent types by design. For those rules, only the non-exempt population is a valid denominator.

How to apply: before reporting a per-rule rate from any scorer that can mark a rule `null`, filter to `score != null`. If you can only get a pre-aggregated rate and the rule has many nulls, report it as a floor, not the true number.
