<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the log. The denominator usually comes from somewhere else (a transcript, a database, the thing being observed). Those two sources almost never share a start time. When they don't, the ratio is wrong in a way that looks like a finding about behaviour.

## The rule

**Align the denominator to the collector's own observation window before computing coverage.** The window starts at the first record in *the log you are reading*. It does not start when the collector was installed, and it does not start at the beginning of the observed unit's life.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the gap comes from measurement, not behaviour. Explain it before you theorise about the collector.

## Why the artifact is convincing

The bias is not random. It grows with how long the observed unit has been alive. A unit that predates the window adds its whole pre-window history to the denominator and nothing to the numerator, so the deficit concentrates in long-lived units.

Your segmentation variable may correlate with age. "Multi-turn vs single-turn", "active vs idle", "power user vs new user" and "long-running job vs one-shot" all do. When it does, the artifact comes with a ready-made, plausible mechanism:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units sit entirely inside the window and read 100%. Long units straddle it and read about 50%. No such mechanism exists.

## A rotation you performed yourself is still censoring

Here is what makes this hard to catch: you can *know* about the rotation and still get it wrong, because knowing about it answers a different question.

- "Did the rotation lose data?" No, it was archived deliberately.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out "log resets" as a cause of *missing writes* does not rule it out as a cause of a *mis-specified denominator*. They are separate failures that go by the same name. Check the archives explicitly. If the "missing" records are sitting in `*.v1.jsonl`, `*.archive` or the rotated file, the collector never failed.

```bash
# The decisive check, and it is cheap. Do it FIRST.
for f in <log> <archives>; do
  echo "$f: $(grep -c "$UNIT_ID" "$f") records"
done
```

## The same censoring carries into any per-unit join

A metric that joins a full-lifetime event set against a window-truncated record set inherits the bug and hides it better:

```python
opened[sid]  # scanned from the WHOLE transcript, all of the unit's life
would[sid]   # built only from records in the CURRENT log
recall = len(opened & would) / len(opened)      # structurally unwinnable misses
```

Every event from before the log's window is a guaranteed miss, because the record that would have matched it is in the archive. Time-bound **both** sides of a per-unit join, or drop units whose record set you know is truncated.

This matters most when a metric has an "if the number is low, abandon the plan" branch. Censoring only ever pushes the number down, so it produces false negatives and never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, check each metric separately for **which way its bias points**. They will not agree. Applying one bound everywhere is how a rig quietly gets tuned toward the answer you want.

Example: two metrics reading the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

The recall bound raises recall. The demand bound raises demand too. If the decision rule ships when demand is zero, tightening the demand bound pushes toward shipping on an artifact. **State each metric's bias direction out loud before choosing its bound.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer reads data that already exists. Correcting it re-reads the same records and cannot invalidate them.

Settle this with the fingerprint, not by argument. If your records carry a version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not restart the observation window**. If it *is* an input, treat it as part of the collector. Either way, print the pre-fix and post-fix readings side by side so the correction can be audited and doesn't show up as a number that silently moved.

## Checklist

Before reporting a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Are the "missing" records in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration? If yes, suspect censoring before you suspect the collector.
5. In any per-unit join, are both sides bounded by the same window?
6. Are the remaining misses real events or harness artifacts? (For prompt collectors: `/compact`, `/clear`, command-name expansions and continuation summaries appear as `type:user` but never fire `UserPromptSubmit`.)
7. If the scorer can mark a rule or unit not applicable (`null`), did I exclude those from the denominator? (See the last section.)

## Worked example (shape only)

An audit reported hook coverage of 100% for single-turn sessions and 52% for multi-turn sessions. It was read as "the hook fires on a session's first prompt and unreliably after", and logged as a threat to validity. In fact, the log had been archived at a rig freeze, but the denominator still counted every prompt in each session's transcript, including prompts from days earlier. One session contributed 19 prompts and 1 record. Its other records were in the archived log files, and its first prompts came from before the hook existed.

After correcting to the log's own window with a per-prompt timestamp join, coverage was 100% for single-turn and multi-turn sessions alike. The few remaining misses were all one `/compact` operation (the command, its expansion and the continuation summary). There was no first-prompt bias. The same censoring was also pushing a recall metric down: half its opportunities came from the one session split by the archive, and those could not be won by construction. The fix went into the scorer, with both readings printed. The collector was not touched, and recomputing the fingerprint showed that no record was invalidated.

## Related failure modes

### Differencing a weighted aggregate whose weights are re-derived each period

A level and a change need different estimators. Some weighted aggregates recompute their weights each period: a volume-weighted average price, a traffic-weighted latency, a headcount-weighted score. You CANNOT difference these across periods to measure the thing they average. The difference includes the composition shift, and that shift looks exactly like real movement in the components.

Typical case: a "price per unit is up 1%" claim built from the mean of sub-market medians, weighted by each day's own listing counts. When an expensive sub-market gains listings and a cheap one doesn't, the aggregate rises even though no component moved. A fixed-weight replay over real history can show 0.00% where the shipped number said +1%. The bias goes both ways: on other windows the mix shift can hide a real decline.

Diagnostic question: if every component holds perfectly still and only the weights move, what happens to this number? If it moves, the number cannot support a claim about the components.

Fix: use a fixed-weight (Laspeyres) index. Weight BOTH endpoints by the same base-period weights, and keep only components present in both periods, so only a component's own value can move the result. Keep the re-weighted aggregate for the LEVEL (a legitimate use) and change only the DELTA.

Traps:
1. Renaming the statistic does not fix it. A true pooled median differenced across periods has the same flaw, because the pool's composition also shifts.
2. Decide which sibling statistics need the fix by MEASURING them, not by comparing an error's size to a threshold's size. A 1-unit error against a 5-unit reporting threshold looks immaterial. But with a sharp cutoff on rounded integers, a 1-unit error is exactly enough to cross the threshold and flip the advice.
3. `Math.round()` on a small negative value returns `-0`, which fails a strict equality check against `0`. Normalise before returning a rounded percentage.

### A scan's population list is itself unmaintained data

A "recent activity across all repos" digest is only as complete as the list it iterates. If that list is a hand-maintained inventory file and not a live query of what it claims to cover, every new item stays invisible to every scan built on it until someone adds it by hand. Nothing in the output signals the gap. A scan missing a repo looks identical to a scan that correctly found no activity there. A drifted list can show up as an ordinary-looking `git status` diff on a config file, and "stale but harmless" and "stale and broken" look the same in that diff.

How to apply:
- Periodically diff any hand-maintained population list (repos, services, accounts, feeds) against the live source of truth (`ls`, an API's list-all endpoint, a directory glob).
- Prefer deriving the list at run time with an explicit exclude-list over maintaining an include-list. An include-list fails closed without warning (new things are invisible by default). An exclude-list fails open (new things are included by default), which is the safer direction for a coverage scan.
- If you inherit a list you can't convert right away, make "does this list still match reality" its own periodic check, separate from "is this list correctly formatted".

### A membership test can drop units even when the list is correct

A correct list can still be filtered wrong. `[ -d "$repo_dir/.git" ]` is false in a git worktree, where `.git` is a FILE (a `gitdir:` pointer), so the repo reads as nonexistent and its commits drop out of every scan that uses the test. Use `-e` instead: it is true for a directory or a gitdir file and still excludes non-repos.

General point: a filter predicate ("is a directory", "matches this regex") can encode an assumption about one subtype that a valid alternate subtype (worktree, symlink, bare repo) fails. Check that items are both ON the list and PASS its filter before you trust a scan's silence.

### A topic-shaped grep counts a confirmation line as the event it confirms

When you count an event in a log by grepping a keyword that names the *topic* rather than the *specific line template*, you double-count whenever the subsystem also logs a separate line acknowledging that event. For example, grepping "restart" matches both `recreating container` (the event) and `post-restart auth=ok` (a confirmation of the same restart), and the count comes out about 2x. The inflated number is often still plausible, so nobody corrects it.

This has the same shape as a censored denominator (the count looks like a fact about the system but is an artifact of the query). The mechanism differs: the log has more than one line PER event.

How to apply: before reporting a count from `grep -c` or similar, name the exact line template the pattern should match. Check whether any OTHER line logged around the same event also matches: an ack, a retry of the same attempt, a summary line restating counts. Match on a substring unique to the one line that fires exactly once per event. Sanity-check against an independent estimate, such as events divided by the log's span in days, which gives a rate you can judge.

### A timeout or fixed-size slice yields partial data that reads as complete

`$(timeout N ./scan.sh || echo 'failed')` does NOT discard the killed process's output. Command substitution keeps whatever the process already wrote to stdout and then appends the fallback string. If the scan emits a list incrementally, the caller gets a well-formed list that stops wherever the clock ran out, with an error line underneath that is easy to read past.

This is worse than an empty result, because downstream logic treats absence from the list as a positive fact. In a dedup gate that says "do not duplicate any work listed below", "repo not in the list" silently becomes "repo has no open branches", and every truncated briefing claims a clean slate.

Fail closed:
1. Have the producer emit a completion sentinel from exactly ONE place, as its final output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer REQUIRE the sentinel and discard partial output WHOLE. Replace it with an explicit "no data, here is how to get it yourself" block. Never show partial results that read as authoritative.
3. Report unreachable items as NOT SCANNED instead of skipping them. A skipped item looks the same as a clean one. (Doing this often surfaces items that have been counted as clean for months, such as repos with no remote.)
4. Never compute a threshold decision (a cap, a quota, an alert) from an incomplete scan.
5. Make the scan faster (parallel fan-out) rather than raising the timeout. The input list will keep growing, and growth is what breaks these.

The same failure happens with no timeout at all. `RESULT=$(tail -c 16000 "$RUN_LOG")` assumes the final report always fits in a fixed tail. Once the report outgrows it, the completion marker near the top falls outside the window, and a complete run is flagged as incomplete. That is the opposite failure direction, from the same cause. Anchor to a content marker, not a fixed byte or line window. Read the whole log and take everything from the LAST occurrence of the marker to EOF:

```bash
awk '/SCAN_DATE:/{buf=""} {buf=buf $0 "\n"} END{printf "%s", buf}' "$RUN_LOG"
```

Any consumer that slices a growing report with a fixed `tail -c`, `tail -N` or `head -c` bound will eventually outgrow it.

Detection: a runner whose failure line appears at the BOTTOM of a long block is easy to miss. A per-run "Nth consecutive failure" tally can also badly undercount, because each run sees only its own truncated evidence.

### A file named .jsonl is not guaranteed to be line-delimited

`tail -50 outcomes.jsonl | jq -r '...'` assumes one compact JSON object per line. If the writer pretty-prints (jq without `-c`, Python `json.dumps(indent=...)`), `tail -N` cuts records mid-object and the parse always fails. A `|| echo fallback` then hides whether the result was empty ("no data") or a parse error ("tool broken").

Fix: slurp and filter by a timestamp field instead of a line count:

```bash
jq -s --arg cutoff "$CUTOFF" -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...' "$FILE"
```

`jq -s` doesn't care about newlines between or within records. Filtering on `.timestamp` also makes a "last 7 days" label true, where "last 50 lines" is an untested proxy that miscounts even on line-delimited files, because record sizes vary. Before using any line-based slice on a JSON log, confirm the format: compare `wc -l` against a manual record count, or look at the raw file.

### A randomised blind map must be keyed like the output it decodes

If a judging script truncates and reshuffles a single `blind-map.tsv` on every call while writing per-judge output files, judging one run with two judges destroys the first judge's mapping. If the two calls draw opposite shuffles, reading the surviving map against the first judge's scores fully inverts the result, and nothing errors because the file exists and parses.

Rule: key any blind or randomised label map by the same identifier as the output it decodes (for example `blind-map-<judge>.tsv`). To recover from an already-overwritten map, match each verdict's distinguishing claims back to verifiable features of the arm artifacts. Confirm each mapping with two independent features before you trust any score.

### "Last N days" windows that aren't N days

**Off-by-one at a seam.** A report with a detailed "recent" block (today plus yesterday) and an aggregated "historical" block may build the latter with `seq 2 7`, assuming the recent block covers day 1. If the two blocks have different data shapes (raw lines vs a per-day rollup), the most recent full day is missing from every 7-day rate, on every run. A deliberate-looking range like `seq 2 7` is easy to read as correct by design. Count the loop's iterations, and check whether a boundary day that is "covered elsewhere" really is.

**Calendar buckets labelled as elapsed time.** A block labelled "last 24h" that loops over `"$TODAY" "$YESTERDAY"` pulls two full calendar-date buckets. Depending on when the run fires, that is anywhere from about 24h to 48h. Check whether the loop counts calendar buckets or an actual elapsed-time boundary before you trust the label.

**Fixed offset after a missed run.** Comparing today's snapshot to the row 7 slots back and calling it "the past week" is true only while the collector never misses a day. After a multi-week cron gap, the "week" can be three weeks long, streaks count across the gap, and reported moves can flip sign. An index offset is a proxy for elapsed time that drifts away from it as soon as anything is skipped.

Fix: choose the window by calendar date (the oldest snapshot within N days, otherwise the latest earlier one), report the actual span covered, end streaks at a gap, and set day-over-day to null unless the prior row really is from yesterday. Verify by replaying real history through the old and new code: only the gap days should change.

**Fix every rendering surface.** A timing fix in one part of a report does not cover a sibling part that recomputes the same comparison on its own: a numbers block, a one-line teaser, a notification summary. Find every place that renders "vs last run" or "the past week" language. Pass the baseline's date through to each one, and label the span whenever it is longer than expected.

### A failover leaves the old host's local logs as a report's stale source

If a scheduled workload can fail over to another host but the job that reports on it reads fixed host-local paths, the report keeps reading the old host. Real runs, including real violations, happen elsewhere and never reach it. The stale section shows up as an ordinary thin result, not an error. You catch it only by checking the new host directly and comparing its logs against the report.

Rule: any job that reports on another job's output must read from wherever that job actually last ran (or from a centralised log). When the workload moves, the reporting path has to move with it.

### A failure logged with cost `0` disappears into the sum

If every job that dies before producing a result (timeout, thrown error, credits exhausted) is logged as `{costUsd: 0, ok: false}`, a real zero and "cost unknown" look identical once summed. Total spend then silently excludes every failed job's real cost while still counting the job.

Fix at the write site: log `costUsd: null, costUnknown: true` on every failure path, and tally unknown-cost jobs separately. Don't coerce `null` back to `0` before summing. A defensive read (`r.get("costUsd") or 0`) doesn't help if the writer never produces `null` in the first place. Any ledger that sums a numeric field (cost, duration, bytes) must separate "measured zero" from "never measured" where the value is written.

### A per-rule violation rate must divide by applicable sessions

If a scorer rates each rule per session as 1 (followed), 0 (violated) or `null` (not applicable), then `violations / total sessions scored` is the wrong ratio, because every `null` counts as a pass. This is the censored-denominator shape one level upstream: the "opportunity" is whether the rule applied at all, not a time window. Recomputing from raw per-session scores with `score is not None` as the denominator can show a true rate several times higher than the published figure.

How to apply: filter to `score != null` before reporting a per-rule rate. If a rule is forced to `null` for a whole agent type by design, only the non-exempt population is a valid denominator. Treat any pre-aggregated rate computed over all sessions as a floor, not the true number.

### A per-call figure is not an optimisation target until it's a share of total usage

A large per-call number (say 45K tokens per call, mostly injected context) looks like a target on its own. Sum the job over a real window and divide by total usage first. A job that looks expensive per call can be under 1% of total cost while one model tier accounts for half. When summing transcript usage, dedupe by message ID and weight by model price (cache reads around 0.1x, cache writes around 1.25x). Rank levers by each job's actual share, not its per-call size.

Corollary: replay real production traffic before routing a classifier to a smaller model. A small hand-picked golden set can show parity that a replay against real traffic does not.
