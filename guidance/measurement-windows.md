<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the log. The denominator usually comes from somewhere else, such as a transcript, a database or the thing being observed. Those two sources rarely start at the same time. When they don't, the ratio is wrong in a way that looks like a finding about behaviour.

## The rule

**Align the denominator to the collector's own observation window before computing coverage.** The window starts at the first record in *the log you are reading*. It does not start when the collector was installed, and it does not start when the observed unit began.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the gap comes from measurement, not behaviour. Explain it before you form any theory about the collector.

## Why the artifact is convincing

The bias is not random. It grows with how long the observed unit has existed. A unit that started before the window adds its whole pre-window history to the denominator and nothing to the numerator, so the deficit piles up in long-lived units.

Your segmentation variable may correlate with age. "Multi-turn vs single-turn", "active vs idle", "power user vs new user" and "long-running job vs one-shot" all do. When that happens, the artifact comes with a ready-made, believable explanation:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units fall entirely inside the window and read 100%. Long units straddle the window start and read about 50%. The mechanism the sentence describes does not exist.

## A rotation you performed yourself is still censoring

This is the trap that makes the problem hard to catch: you can *know* about the rotation and still get it wrong, because knowing about it answers a different question.

- "Did the rotation lose data?" No, it was archived on purpose.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out "log resets" as a cause of *missing writes* does not rule them out as a cause of a *mis-specified denominator*. The two failures share a name but are separate. Check the archives explicitly. If the "missing" records are in `*.v1.jsonl`, `*.archive` or the rotated file, the collector never failed.

```bash
# The decisive check, and it is cheap. Do it FIRST.
for f in <log> <archives>; do
  echo "$f: $(grep -c "$UNIT_ID" "$f") records"
done
```

## Per-unit joins inherit the same censoring

A metric that joins a full-lifetime event set against a window-truncated record set has the same bug, and hides it better:

```python
opened[sid]  # scanned from the WHOLE transcript, all of the unit's life
would[sid]   # built only from records in the CURRENT log
recall = len(opened & would) / len(opened)      # structurally unwinnable misses
```

Every event from before the log's window is a guaranteed miss, because the record that would have matched it sits in the archive. Bound **both** sides of a per-unit join by time, or drop units whose record set you know is truncated.

This matters most when a metric has an "if the number is low, abandon the plan" branch. Censoring only ever pushes the number down, so it produces false negatives and never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, work out separately for each metric **which way its bias points**. The metrics will not agree. Applying one bound to all of them is how a rig gets quietly tuned toward the answer you want.

Example: two metrics read the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

The recall bound raises the number, and so does the demand bound. In that case the decision rule shipped when demand was zero, so tightening the demand bound would have pushed toward shipping on an artifact. **Say each metric's bias direction out loud before you choose its bound.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer reads data that already exists. Correcting it re-reads the same records and cannot invalidate them.

Settle this with the fingerprint, not by argument. If your records carry a version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not restart the observation window**. If it *is* an input, treat it as part of the collector. In either case, print the pre-fix and post-fix readings side by side so the correction can be audited and the number does not just silently move.

## Checklist

Before reporting a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Are the "missing" records in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration? If yes, suspect censoring before you suspect the collector.
5. In every per-unit join, are both sides bounded by the same window?
6. Are the remaining misses real events or harness artifacts? (For prompt collectors: `/compact`, `/clear`, command-name expansions and continuation summaries show up as `type:user` but never fire `UserPromptSubmit`.)
7. If a rule can be marked not-applicable, does the denominator exclude those units? (See below.)

## Worked example (shape only)

A hook-coverage audit reported 100% coverage for single-turn sessions and about 52% for multi-turn sessions. It was read as "the hook fires on a session's first prompt and unreliably after" and logged as a threat to validity.

The log had been archived at a rig freeze. The denominator still counted every prompt in each session's transcript, including prompts from days before the freeze and prompts from before the hook existed. One long session had 19 prompts and 1 record in the current log; its other records were in the archived files.

After the denominator was corrected to the log's own window, with a per-prompt timestamp join, coverage was 100% for single-turn and multi-turn sessions alike. The three apparent remaining misses were a single `/compact` operation: the command, its expansion and the continuation summary. There was no first-prompt bias. The same censoring was also pushing down a recall metric, because half of its opportunities came from the one session split across archives. The fix went into the scorer. The collector was not touched, and recomputing the fingerprint showed that no record was invalidated.

## Related failure patterns

### Differencing a weighted aggregate whose weights are re-derived each period

A level and a change need different estimators. Suppose the weights of an aggregate are recomputed every period, as in a volume-weighted average price, a traffic-weighted latency or a headcount-weighted score. You **cannot** difference that aggregate across periods to measure what it averages. The difference includes the shift in composition, and that shift cannot be told apart from real movement in the components. The bias can point either way: a mix shift can invent a rise, and it can also hide a real decline.

Diagnostic question: if every component stays perfectly still and only the weights move, does the number move? If it does, the number cannot support a claim about the components.

Fix: use a fixed-weight (Laspeyres) index. Weight **both** endpoints with the same base-period weights, and restrict to components present in both periods, so that only a component's own value can move the result. Keep the re-weighted aggregate for the **level**, where it is legitimate, and change only the **delta**.

Traps:
- Renaming the statistic does not fix it. A pooled median differenced across periods has the same flaw, because the composition of the pool also shifts.
- Decide which sibling statistics to fix by measuring them, not by comparing an error's size to the threshold's size. A 1-unit error looks harmless next to a 5-unit reporting threshold. With a sharp cutoff on rounded integers, though, 1 unit is enough to cross the threshold and flip the advice that ships. Replay real history to check.
- `Math.round()` on a small negative value returns `-0`, which fails `strictEqual` against `0`. Normalize the result before returning a rounded percentage.

### A scan's population list is itself unmaintained data

A digest of "recent activity across all X" is only as complete as the list it iterates over. If that list is a hand-maintained inventory file instead of a live query (`ls`, an API's list-all endpoint), new items are invisible to every scan built on it. The output gives no sign of the gap: a scan that is missing an item looks the same as a scan that correctly found no activity in it. A stale-but-harmless config diff and a stale-and-broken one also look the same in `git status`, so "routine drift" is easy to dismiss.

How to apply:
- Prefer deriving the population at run time and keeping an explicit **exclude**-list. An include-list fails closed without notice: new things are invisible by default. An exclude-list fails open: new things are included by default, which is the safer direction for a coverage scan.
- If you inherit a hand-maintained list, add "does this list still match reality?" as its own periodic check, by diffing it against the live source of truth.

### A membership test can drop units even when the list is correct

A correct list can still be filtered wrongly. A gate such as `[ -d "$repo_dir/.git" ]` is false inside a git worktree, where `.git` is a **file** (a `gitdir:` pointer), so the repo reads as nonexistent and its activity silently disappears from every scan. Fix: `-d` becomes `-e`, which is true for a directory or a gitdir file and still excludes non-repos.

In general, a filter predicate ("is a directory", "matches this regex") can encode an assumption about one subtype that a valid alternative subtype (worktree, symlink, bare repo) fails. Before trusting a scan's silence, check both that items are **on** the list and that they **pass** its filter.

### A category-shaped grep counts a confirmation line as if it were the event

If you count events by grepping a keyword that names the *topic* instead of the *specific line template*, you double-count whenever the subsystem also logs a separate line acknowledging the event. For example, `restart` matches both `recreating container` (the event) and `post-restart auth=ok` (a confirmation of an event already counted). The inflated count can still look plausible, which is why it survives.

How to apply: before reporting a count from `grep -c` or similar, name the exact line template the pattern is meant to match. Check whether any **other** line in the same file would also match: acks, retries of the same attempt, summary lines that restate counts. Match on a substring unique to the one line that fires exactly once per event. Then sanity-check against an independent estimate, such as events divided by the log's span in days compared with a plausible rate.

### A timeout that kills a scan mid-list yields partial data that reads as complete

`$(timeout N ./scan.sh || echo 'failed')` does **not** discard the killed process's output. Command substitution keeps whatever was already written to stdout and then appends the fallback string. If the scan emits a list incrementally, the caller gets a well-formed list that stops wherever the clock ran out, followed by an error line that is easy to miss.

This is worse than an empty result, because downstream logic treats absence from the list as a positive fact ("not listed" comes to mean "has nothing open"). If that list feeds a "do not duplicate anything listed below" gate, every truncation becomes permission to duplicate work.

Fail closed instead:
1. Have the producer emit a completion sentinel from exactly **one** place, as its final output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer **require** the sentinel and discard partial output entirely. Put an explicit "no data, here is how to get it yourself" block in its place. Never show partial results that read as authoritative.
3. Report unreachable items as **NOT SCANNED**, never skip them. A skipped item looks the same as a clean one.
4. Never compute a threshold decision (a cap, a quota, an alert) from an incomplete scan.
5. Make the scan faster (for example, a parallel fan-out) instead of raising the timeout. The input list will keep growing, and growth is what breaks these scans.

Detection: a failure line at the **bottom** of a long output block is easy to miss. A per-run "Nth consecutive failure" tally can also badly undercount, because each run only sees its own truncated evidence.

### A per-call blind map file clobbers the previous judge's mapping

Suppose a blind-judging script writes one shared label map (arm to blinded label) and truncates and reshuffles it on every call, while each judge's output file is keyed per judge. Judging the same run with two judges then destroys the first judge's mapping. If the two shuffles came out opposite, decoding the first judge's scores with the surviving map **inverts** the result, turning a win into a loss of the same size. Nothing errors, and the file exists and parses.

Rule: any blind or randomised label map must be keyed by the same identifier as the output it decodes (for example `blind-map-<judge>.tsv`). To recover an already-clobbered map, match each verdict's distinguishing claims back to ground-truth features in the arm artifacts. Confirm each mapping with two independent features before trusting any score.

### Labeled windows that don't match the loop that builds them

**Trailing-N-days loop that skips a day.** A "last 7 days" table built with `for i in $(seq 2 7)` was meant to start at two days ago, on the assumption that the "recent" section above it already covered yesterday. It didn't: the recent section printed raw lines, not the aggregated rollup the trend table computed. The labeled 7-day window was really 6 days, and the most recent full day was missing from every trend. A dashboard split into a detailed "recent" block and an aggregated "historical" block can have an off-by-one at the seam whenever the two blocks use different data shapes. A loop range that looks deliberate is easy to read as correct by design when it is really an unverified assumption.

**Calendar buckets labeled as elapsed time.** A block labeled "last 24h" that loops over `"$TODAY" "$YESTERDAY"` covers two calendar-date buckets. Depending on when the run fires, that is anywhere from about 24 to 48 hours of real activity.

**Fixed-offset "N slots back".** Comparing today's snapshot to the row 7 positions back and calling the result "the past week" is only true while the collector never misses a day. After a gap of several days, the "week" silently stretches to three weeks or more, streaks count across the gap, and the sign of a reported move can flip. Fix: choose the window by calendar date (the oldest snapshot within N days, or else the latest earlier one), report the span actually covered, end streaks at a gap, and set day-over-day to null unless the prior row really is from yesterday. Verify by replaying real history through the old and new code: only the days around the gap should change.

How to apply: before trusting a labeled window ("last 7 days", "last 24h", "past week"), count how many iterations the loop actually performs. Check whether it uses an elapsed-time boundary or a bucket/offset count. If the label says a boundary day is covered elsewhere, confirm that it really is.

### A file named `.jsonl` is not guaranteed to be line-delimited

`tail -50 file.jsonl | jq -r ...` assumes one compact JSON object per line. If the writer pretty-prints (jq without `-c`, Python `json.dumps(indent=...)`), `tail -N` cuts records in the middle and never parses. The section then shows `(parse error)` on every run.

Fix: slurp and filter by a timestamp field instead of by line count:

```bash
jq -s --arg cutoff "$CUTOFF" -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...' file.jsonl
```

`jq -s` parses the whole file as a stream of JSON values, and it does not care about newlines either between or within records. Filtering on `.timestamp` also makes a "last N days" label true; "last 50 lines" is not a reliable stand-in for "last N records", even in a line-delimited file, because record sizes vary.

Before slicing a JSON log by line count, confirm its format (`wc -l` against a manual record count, or just look at the file). Also note that `... || echo fallback` can hide whether you got an **empty** result ("no data") or a **parse error** ("tool broken"). Keep those two cases distinguishable.

### A per-call figure is not an optimization target until it's a share of total usage

A per-call number (say 45K tokens per call, mostly injected context) looks like a target on its own. Before acting on it, sum the job over a real window and divide by total usage. Small-model triage jobs that look heavy per call can turn out to be under 1% of total tokens and cost, while one class of large-model interactive sessions makes up about half. To rank levers by each job's actual share:
- Dedupe transcript usage by message ID.
- Weight by model price, with cache reads at about 0.1x and cache writes at about 1.25x of the input price.

Corollary: before routing a classifier to a smaller model, replay real production traffic. A small hand-picked golden set can show parity that a replay against real batches does not. A small eval set does not prove that the real traffic mix behaves the same way.

### Reporting reads from a host-local path after a failover moves the workload

If a scheduled job can fail over or migrate to another host, any report on its output that reads a fixed host-local log path will go stale without notice. The workload keeps running correctly elsewhere. The report keeps showing the last pre-migration runs as an ordinary thin result rather than an error, and real failures on the new host never reach it. Every job that reports on another job's output must read from wherever that job actually last ran, or from a centralized log. When you move the workload, move the reporting path with it.

### A failure logged with cost `0` is indistinguishable from a free event once summed

If every job that dies before producing a result (timeout, thrown error, exhausted credits) is logged as `{costUsd: 0, ok: false}`, then a genuinely free call and "cost unknown" look the same once summed. Total spend silently leaves out every failed job's real cost, even though those jobs still count toward the job total.

Fix at the **write** site: log `costUsd: null, costUnknown: true` on every failure path, and have the aggregator count `unknownCostJobs` separately instead of converting `null` back to `0` before summing. A read side that defends against `null` doesn't help if the write side never produces it.

In general, any ledger that sums a numeric field (cost, duration, bytes) must tell "measured zero" apart from "never measured" where the value is written.

### A per-rule violation rate must divide by applicable units, not every unit scored

A scorer that marks each rule per session as 1 (followed), 0 (violated) or `null` (not applicable) makes `violations / total sessions scored` the wrong ratio, because every `null` session counts as a pass. This is the same censored-denominator shape one level up: the "opportunity" is "did the rule apply at all", not a time window. The true rate can be several times higher than a figure that divides by total sessions. Some rules are `null` by design for an entire agent type, and for those only the non-exempt population is a valid denominator.

How to apply: before reporting a per-rule rate from a scorer that can return `null`, filter to `score is not None` first. If you only have a pre-aggregated published rate, treat it as a floor, not the true number, whenever the rule has a meaningful share of nulls.
