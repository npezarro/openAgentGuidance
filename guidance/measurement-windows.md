<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the log. The denominator usually comes from somewhere else: a transcript, a database, or the thing being observed. Those two sources almost never start at the same time. When they don't, the ratio is wrong in a way that looks like a finding about behaviour.

## The rule

**Align the denominator to the collector's own observation window before computing coverage.** The window starts at the first record in *the log you are reading*. It does not start when the collector was installed, and it does not start at the beginning of the observed unit's life.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the gap comes from measurement, not behaviour. Explain it before you form theories about the collector.

## Why the artifact is convincing

The bias is not random. It grows with how long the observed unit has been alive. A unit that predates the window adds its whole pre-window history to the denominator and nothing to the numerator, so the deficit concentrates in long-lived units.

Your segmentation variable may correlate with age. "Multi-turn vs single-turn", "active vs idle", "power user vs new user" and "long-running job vs one-shot" all do. When that happens, the artifact arrives packaged as a plausible mechanism:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units sit entirely inside the window and read 100%. Long units straddle it and read about 50%. No such mechanism exists.

## A rotation you performed yourself is still censoring

This trap is hard to catch because you can *know* about the rotation and still get it wrong. Knowing about it answers a different question.

- "Did the rotation lose data?" No, it was archived on purpose.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out log resets as a cause of *missing writes* does not rule them out as a cause of a *mis-specified denominator*. These are separate failures that share a name. Check the archives explicitly. If the "missing" records are in `*.v1.jsonl`, `*.archive` or the rotated file, the collector never failed.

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

This matters most when a metric has an "if the number is low, abandon the plan" branch. Censoring only ever pushes the number down, so it produces false negatives and never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, check each metric separately for **which way its bias points**. The metrics will disagree. Applying one bound everywhere is how a rig quietly gets tuned toward the answer you want.

Example: two metrics reading the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

Both bounds raise their numbers. But the decision rule shipped when demand was zero, so tightening the demand bound would have pushed toward shipping on an artifact. **Before choosing each metric's bound, state its bias direction out loud.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer reads data that already exists. Correcting the scorer re-reads the same records and cannot invalidate them.

Settle this with the fingerprint, not by argument. If your records carry a version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not restart the observation window**. If it *is* an input, treat it as part of the collector. Either way, print the pre-fix and post-fix readings side by side so the correction can be audited. Don't let a number silently move.

## Checklist

Before reporting a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Are the "missing" records in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration? If so, suspect censoring before you suspect the collector.
5. In any per-unit join, are both sides bounded by the same window?
6. Are the remaining misses real events or harness artifacts? (For prompt collectors: `/compact`, `/clear`, command-name expansions and continuation summaries show up as `type:user` but never fire `UserPromptSubmit`.)
7. Does the rule even apply to every unit in the denominator? (See "Per-rule violation rates" below.)

## Worked example

A prompt hook reported 100% coverage on single-turn sessions and 52% on multi-turn sessions. This was read as "the hook fires on a session's first prompt and unreliably after" and logged as a validity threat.

In fact, the log had been archived at a rig freeze, and the denominator counted every prompt in each session's transcript, including prompts from days earlier. One session contributed 19 prompts and 1 record. Its other records were in the archived log files, and its first prompts predated the hook entirely.

After correcting to the log's own window with a per-prompt timestamp join across all transcripts, coverage was 100% for single-turn and multi-turn sessions alike. The three remaining misses were one `/compact` operation: the command, its expansion and the continuation summary. There was no first-prompt bias.

The same censoring was also pulling the recall metric down, because half of its opportunities came from the one session split across archives and could never be won. The fix went into the scorer, with both readings printed. The collector was not touched. Recomputing the rig fingerprint from its declared inputs showed that no record was invalidated and the window did not restart.

## Related failure modes

### Differencing a weighted aggregate whose weights are re-derived each period

A level and a change need different estimators. Some weighted aggregates recompute their weights every period: a volume-weighted average price, a traffic-weighted latency, a headcount-weighted score. You CANNOT difference such an aggregate across periods to measure what it averages. The difference includes any shift in composition, and that shift looks exactly like real movement in the components.

Example: a market report said "asking price per sqft is up 1%". The figure differenced a mean of sub-market medians, weighted by each day's listing counts. The expensive sub-market had added listings and the cheap one had not. The fixed-weight move was exactly 0.00%. The bias runs in both directions: in other windows, the mix shift hid a real decline.

Diagnostic question: what happens to this number if every component holds perfectly still and only the weights move? If it moves, the number cannot support a claim about the components.

Fix: use a fixed-weight (Laspeyres) index. Weight BOTH endpoints by the same base-period weights, and include only components present in both periods. Then only a component's own value can move the result. Keep the re-weighted aggregate for the LEVEL, which is a legitimate use, and change only the DELTA. Traps:

1. Renaming the statistic does not fix it. A true pooled median differenced across periods has the same flaw, because the pool's composition also shifts.
2. Decide the fix's scope by MEASURING sibling statistics, not by comparing an error's size to a threshold's size. With a sharp cutoff on rounded integers, a 1-unit error is enough to cross a 5-unit threshold and flip the advice.
3. `Math.round()` on a small negative value returns `-0`, which fails a strict equality check against `0`. Normalize before returning a rounded percentage.

### A scan's population list is itself unmaintained data

A "recent activity across all X" scan is only as complete as the list it iterates. If that list is a hand-maintained inventory file instead of a live query (an `ls`, an API list-all endpoint, a directory glob), new items stay invisible until someone adds them by hand. Nothing in the output shows the gap, because a missing item looks exactly like an item with no activity. Stale config diffs are easy to dismiss as routine drift. A harmless stale list and a broken one produce the same `git status` signature.

How to apply:
- Periodically diff hand-maintained lists against the live source of truth.
- Where possible, derive the list at run time and keep an explicit exclude-list. An include-list fails closed without warning: new things are invisible by default. An exclude-list fails open: new things are included by default, which is the safer direction for a coverage scan.
- If you inherit a list you can't convert yet, treat "does this list still match reality" as its own periodic check.

### A membership test can silently drop units too

A correct list can still be filtered wrong. A filter predicate can assume one subtype that a valid alternative subtype fails. Example: gating on `[ -d "$repo/.git" ]` treats every git worktree as nonexistent, because in a worktree `.git` is a FILE (a `gitdir:` pointer). Use `-e` instead. Check that items are both ON the list and PASS its filter before you trust a scan's silence. Watch for worktrees, symlinks and bare repos.

### A category-shaped grep counts a confirmation line as the event it confirms

A grep keyword that names the *topic* instead of a *specific line template* double-counts whenever the subsystem also logs a separate line acknowledging the event. Example: a restart count matched both `recreating container` (the event) and `post-restart auth=ok` (the confirmation). It reported roughly twice the real number, which was still plausible enough to go unchallenged.

How to apply: before reporting a `grep -c` count, name the exact line template it should match. Check whether any other line logged near the same event would also match: an ack, a retry of the same attempt, a summary line. Match on a substring unique to the line that fires exactly once per event. Sanity-check the result against an independent estimate, such as events divided by the log's day span compared with the expected rate.

### A timeout that kills a scan mid-list yields partial data that reads as complete

`$(timeout N ./scan.sh || echo 'failed')` does NOT discard the killed process's output. Command substitution keeps whatever was already written to stdout and then appends the fallback. If the scan emits a list incrementally, the caller gets a well-formed list that stops wherever time ran out, with an error line underneath that is easy to miss. This is worse than an empty result, because downstream logic treats absence from the list as a positive fact ("this item has no open work").

Fail closed:
1. Have the producer emit a completion sentinel from exactly ONE place, as its final output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer REQUIRE the sentinel. If it is missing, discard all of the partial output and substitute an explicit "no data, here is how to get it yourself" block. Never show partial results that read as authoritative.
3. Report unreachable items as NOT SCANNED instead of skipping them. A skipped item cannot be told apart from a clean one.
4. Never compute a threshold decision (cap, quota, alert) from an incomplete scan.
5. Making the scan faster (for example, parallel fan-out) is better than raising the timeout. The input list will keep growing.

A failure line at the BOTTOM of a long output block is easy to miss. A per-run "Nth consecutive failure" tally can also undercount badly, because each run only sees its own truncated evidence.

### A per-call blind-map file clobbers the previous judge's mapping

Suppose a blind evaluation writes per-judge output files but a single shared label map, truncated and reshuffled on every call. Then judging one run with two judges destroys the first judge's decoding. Nothing errors: the file exists and parses. If two calls draw opposite shuffles, decoding the first judge's scores with the surviving map reports the winner as the loser.

Rule: key every blind or randomised label map by the same identifier as the output it decodes (for example, `blind-map-<judge>.tsv`). Recovery for an already-clobbered map: match each verdict's distinguishing claims to ground-truth features in the arm artifacts. Confirm each mapping with two independent features before you trust any score.

### "Last N days" windows that are not N days

Two common ways a labeled window silently fails to cover what it says:

- **Off-by-one at a seam.** A report has a "recent" section and an aggregated "historical" section. The historical loop skips yesterday (`seq 2 7`) on the assumption that the recent section covers it. But the recent section has a different data shape and does not feed the aggregate. So "last 7 days" is really 6 days, and the most recent full day is missing from every trend. A deliberate-looking range is easy to read as correct by design.
- **Calendar buckets labeled as elapsed time.** A loop over `"$TODAY" "$YESTERDAY"` labeled "last 24h" really covers anywhere from about 24h to 48h, depending on when it runs.
- **Fixed-offset "N slots back".** Comparing today's snapshot to the row 7 positions back and calling it "the past week" is only true while the collector never misses a run. After a gap, that "week" can span weeks: streaks continue across the gap and signs can flip. Pick the window by calendar date (the oldest snapshot within N days, otherwise the latest earlier one). Report the actual span covered, end streaks at a gap, and set day-over-day to null unless the prior row really is yesterday. Verify by replaying real history through the old and new code. Only the gap days should change.

Before you trust a labeled window, count how many iterations the loop actually performs and whether it counts calendar buckets or an elapsed-time boundary. A timing fix on one rendering surface does not cover a sibling surface that recomputes the same comparison on its own. Check every place a report says "vs last run" or "the past week".

### A `.jsonl` file is not guaranteed to be line-delimited

If the writer pretty-prints (jq without `-c`, `json.dumps(..., indent=...)`), `tail -N file.jsonl | jq` cuts records mid-object and always fails to parse. Use `jq -s` (slurp), which handles newlines both between and inside records, and filter by a timestamp field, not by line count:

```bash
jq -s --arg cutoff "$CUTOFF" -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...' "$FILE"
```

Filtering by timestamp also makes a "last 7 days" label true. "Last 50 lines" is not a reliable stand-in for "last N records" even in compact JSONL, because record sizes vary. Before using any line-based slice, check `wc -l` against a manual record count or look at the raw file. An empty result ("no data") and a parse error ("tool broken") can both be swallowed by a `... || echo fallback` pattern, which hides which one happened.

### A per-call figure is not an optimization target until it is a share of total usage

A large per-call number (tokens, latency, cost) looks like a target on its own. First sum the job over a real window and divide by total usage. A job that is expensive per call can still be under 1% of the total while another category is half of it. Deduplicate usage records by message ID, weight by price (for example, cache reads at about 0.1x and cache writes at about 1.25x of base input), and rank levers by each job's actual share.

Corollary: before routing a classifier to a smaller model, replay real production traffic. A small hand-picked eval set can show parity that the real traffic mix does not hold.

### A primary/fallback host migration leaves the old host's logs as a silent, stale source

Suppose a reporting job reads local files on a fixed host, and the workload it reports on fails over or migrates to another host. The report keeps rendering the old host's stale data as a normal, thin result, not an error. Real failures on the new host never reach it. Any job that reports on a workload that can move must read from wherever the workload last ran, or from a centralized log. A failover that correctly keeps the workload running can make every host-local report about it silently wrong.

### A failure logged with cost `0` is indistinguishable from a real zero once summed

If failed jobs (timeout, exception, exhausted credits) log `{cost: 0, ok: false}`, any sum of the ledger leaves out their real, possibly nonzero, cost while still counting them as jobs. Distinguish "measured zero" from "never measured" at the WRITE site: log `cost: null, costUnknown: true`, and have readers tally unknown-cost records separately instead of coercing `null` to `0`. A defensive read site (`or 0`) does not help if the writer never produces `null`.

### Per-rule violation rates

A scorer may rate each rule per unit as 1 (followed), 0 (violated) or `null` (not applicable: no relevant event occurred). For such a scorer, `violations / total units scored` is the wrong ratio, because every `null` counts as a pass. This is the same censored-denominator shape one level upstream: the "opportunity" is whether the rule applied at all, not a time window. Recomputing with `score is not None` as the denominator can show a rate several times higher than the published one.

How to apply: before reporting a per-rule rate, filter to `score != null`. If a published rate was computed over all units and the rule has many nulls, flag it as a floor, not the true number. If a rule is forced to `null` for a whole category by design, only the non-exempt population is a valid denominator.
