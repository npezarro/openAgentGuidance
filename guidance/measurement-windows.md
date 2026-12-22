<!-- Load when: auditing a logger/collector's coverage, or a metric whose denominator comes from a different source than its numerator -->
# Measurement Windows and Censored Denominators

A collector's coverage is `records / opportunities`. The numerator comes from the
log. The denominator usually comes from somewhere else (a transcript, a database,
the thing being observed). Those two sources almost never share a start time, and
when they don't, the ratio is wrong in a way that looks like a behavioural finding.

## The rule

**Align the denominator to the collector's own observation window before computing
coverage.** The window starts at the first record in *the log you are reading*. It does
not start when the collector was installed, and it does not start when the observed
unit's life began.

```
window_start = min(ts) over the CURRENT log file
denominator  = opportunities where window_start <= ts <= window_end
```

Compute coverage both ways. If the uncorrected and corrected numbers differ, the
gap is measurement, not behaviour, and you must explain it before theorising about
the collector.

## Why the artifact is convincing

The bias is not random. It scales with how long the observed unit has been alive:
a unit that predates the window contributes its whole pre-window history to the
denominator and nothing to the numerator. So the deficit concentrates in
long-lived units.

If your segmentation variable correlates with age, the artifact arrives
pre-packaged as a plausible mechanism. "Multi-turn vs single-turn", "active vs
idle", "power user vs new user" and "long-running job vs one-shot" all correlate
with age, and they produce sentences like this one:

> "It fires reliably on the first event and unreliably after."

That sentence is what a censored denominator sounds like. Short units are
entirely inside the window and read 100%; long units straddle it and read ~50%.
No such mechanism exists.

## A rotation you performed yourself is still censoring

This trap is hard to catch because you can *know* about the rotation and still get
it wrong. Knowing about it answers a different question.

- "Did the rotation lose data?" No, it was archived deliberately.
- "Does the denominator start where the current log starts?" Nobody asked.

Ruling out "log resets" as a cause of *missing writes* does not rule it out as a
cause of a *mis-specified denominator*. They are separate failures with the same
name. Check the archives explicitly: if the "missing" records are sitting in
`*.v1.jsonl` / `*.archive` / the rotated file, the collector never failed.

```bash
# The decisive check, and it is cheap. Do it FIRST.
for f in <log> <archives>; do
  echo "$f: $(grep -c "$UNIT_ID" "$f") records"
done
```

## The same censoring propagates into any per-unit join

A metric that joins a full-lifetime event set against a window-truncated record
set inherits the bug and hides it better:

```python
opened[sid]  # scanned from the WHOLE transcript, all of the unit's life
would[sid]   # built only from records in the CURRENT log
recall = len(opened & would) / len(opened)      # structurally unwinnable misses
```

Every event that happened before the log's window is a guaranteed miss, because
the record that would have matched it is in the archive. Time-bound **both** sides
of a per-unit join, or drop units whose record set is known to be truncated.

This matters most when a metric has a "if the number is low, abandon the plan"
branch. Censoring only ever pushes the number down, so it manufactures false
negatives, never false positives.

## Fix every direction, not just the flattering one

When you correct a censored join, check each metric separately for **which way
its bias points**. They will not agree. Applying one bound everywhere is how a rig
quietly gets tuned toward the answer you want.

Example: two metrics reading the same event set.

| metric | correct bound | why |
|---|---|---|
| recall | per-unit floor (first surviving record) | fair to the retriever: only score events whose trigger this rig actually saw |
| demand ("was it ever wanted?") | the log's global window | a fact about the user, not the retriever; the stricter floor **under-counts** it |

The recall bound raises the number. The demand bound raises it too. The decision
rule shipped when demand was zero, so tightening the demand bound would have pushed
toward shipping on an artifact. **State each metric's bias direction out loud
before choosing its bound.**

## The freeze protects the collector, not the scorer

"The rig is frozen" usually means *stop changing what gets recorded*. A scorer
reads data that already exists; correcting it re-reads the same records and
cannot invalidate them.

Settle this with the fingerprint rather than by argument. If your records carry a
version hash, recompute it from its declared inputs and compare:

```python
h = sha256(collector_source + input_set_a + input_set_b + thresholds)
assert h.hexdigest()[:12] == recorded_rig     # scorer absent -> scorer is free
```

If the scorer is not an input, editing it changes no record and **does not
restart the observation window**. If it *is* an input, treat it as the collector.
Either way, print the pre-fix and post-fix readings side by side so the correction
can be audited and the number does not just silently move.

## Checklist

Before reporting a coverage or recall figure:

1. What is the first timestamp in the log file I am actually reading?
2. Were there earlier log files? Do the "missing" records live in them?
3. Is my denominator filtered to `[window_start, window_end]`?
4. Does the apparent deficit correlate with the observed unit's age or duration?
   If yes, suspect censoring before suspecting the collector.
5. In any per-unit join, are both sides bounded by the same window?
6. Are the residual misses real events, or harness artifacts? (For prompt
   collectors: `/compact`, `/clear`, command-name expansions, and continuation
   summaries appear as `type:user` but never fire `UserPromptSubmit`.)
7. Does the metric's rule apply in every unit counted? Units where it does not
   apply (`null` scores) belong out of the denominator.

## Worked example

A prompt hook's reported coverage was single-turn 100% and multi-turn 52%. This was
read as "the hook fires on a session's first prompt and unreliably after" and logged
as a validity threat.

The log had been archived when the rig was frozen. The denominator, however, counted
every prompt in each session's transcript, including prompts from days before the
archive. One session contributed 19 prompts and 1 record. Its other records were in
the archived log files, and its first prompts predated the hook entirely.

After correcting to the log's own window with a per-prompt timestamp join, coverage
was 100% for single-turn and multi-turn sessions alike. The few apparent residuals
were one `/compact` operation (the command, its expansion, and the continuation
summary). There was no first-prompt bias.

The same censoring was also pushing the recall metric down: half of its
opportunities came from the one archive-split session and could never be won.
The fix went into the scorer and roughly doubled the reading; both values were
printed. The collector was not touched. Recomputing the rig fingerprint from its
declared inputs showed that no record was invalidated and the window did not restart.

## Differencing a weighted aggregate whose weights are re-derived each period lets composition masquerade as the measurement

A level and a change need different estimators. Some weighted aggregates recompute
their weights each period: a volume-weighted average price, a traffic-weighted
latency, a headcount-weighted score. You **cannot** difference one of these across
periods to measure the thing it averages. The composition shift comes along with the
difference, and you cannot tell it apart from real movement in the components.

Example: a daily market report said "asking $/sqft is up 1%". The figure was the
change in a mean of sub-market medians, weighted by each day's own listing counts.
During that week the expensive sub-market added many listings and the cheap one
added none. A fixed-weight comparison of the same week moved exactly 0.00%. Replayed
over real history, the shipped number was wrong on about a quarter of windows. The
bias went both ways: on some windows the mix shift hid a real decline.

Diagnostic question, cheap to ask: **what happens to this number if every component
holds perfectly still and only the weights move?** If the answer is "it moves", the
number cannot support a claim about the components.

Fix shape: a fixed-weight (Laspeyres) index. Weight BOTH endpoints by the same
base-period weights and restrict to components present in both periods, so only a
component's own value can move the result. Keep the re-weighted aggregate for the
LEVEL (a legitimate use) and change only the DELTA. Two traps:

1. Renaming the statistic does not fix it. A true pooled median differenced across
   periods has the same flaw, because the pool's composition also shifts.
2. Scope the fix by MEASURING sibling statistics, not by comparing an error's size
   to the threshold's size. A sibling metric was judged immaterial because it swung
   1 unit against a 5-unit reporting threshold. But the threshold is a sharp cutoff
   on rounded integers, so a 1-unit error is enough to cross it, and on real days it
   did, changing the advice the report gave. Fix siblings the same way.

Also: `Math.round()` on a small negative value returns `-0`, which fails `strictEqual`
against `0`. Normalize before returning a rounded percentage.

## A scan's population list is itself unmaintained data, and nothing detects a unit silently falling out of it

A "recent activity across all repos" digest is only as complete as the list of repos
it iterates. If that list is a separately maintained inventory file, not a live query
of what it claims to cover (for example, `ls` over the actual directory), every new
repo stays invisible to every scan built on the list until someone adds it by hand.
Nothing in the output shows the gap: a scan that skipped a repo looks the same as a
scan that found no activity in it.

Such a list can drift dozens of entries behind reality, including actively developed
projects, and the omission shows up only as an ordinary-looking config diff that
reviewers file as "routine drift". A harmless stale diff and a stale diff that breaks
coverage look identical in `git status`.

How to apply:
- For any pipeline whose population is a hand-maintained list (repos, services,
  accounts, feeds), periodically diff the list against the live source of truth
  (`ls`, an API's list-all endpoint, a directory glob).
- Prefer deriving the list at run time with an explicit **exclude**-list. An
  include-list fails silently closed: new things are invisible by default. An
  exclude-list fails silently open: new things are included by default, which is the
  safer direction for a coverage scan.
- If you inherit a hand-maintained list you can't convert yet, make "does this list
  still match reality" its own periodic check, separate from "is the list correctly
  formatted".

## A membership test, not just the membership list, can silently drop units from a scan

A correct list can still be filtered wrong. Scripts gated on `[ -d "$repo_dir/.git" ]`
treat every git worktree as nonexistent, because in a worktree `.git` is a FILE (a
`gitdir:` pointer). Repos that were correctly on the list had months of commits
invisible to a duplicate-work gate and an activity digest.

Fix: `-d` -> `-e` (true for a directory OR a gitdir file; still excludes non-repos).

Generalizes: a filter predicate (`is a directory`, `matches this regex`) can encode an
assumption about one subtype that a valid alternate subtype fails (worktree, symlink,
bare repo). Before trusting a scan's silence, check that items are both ON the list
and PASS its filter.

## A category-shaped grep counts a confirmation line as if it were the event it confirms

Counting events by grepping a keyword that names the *topic*, not the *specific line
template*, silently double-counts whenever the same subsystem logs a separate line
acknowledging the event.

Example: a restart count came back 549. The real number, counting only the line that
records the recreation itself, was 248. The broad pattern matched both
`recreating container` (the event) and `post-restart auth=ok` (a separate
confirmation line logged right after). The inflated number still supported "restarts
happen often", so nobody questioned it.

The result looks like a fact about the system when it is really an artifact of the
query, the same as a censored denominator. The mechanism differs, though: the log has
more than one line PER event.

How to apply:
- Before reporting a count from `grep -c` (or equivalent), name the exact line template
  the pattern should match. Check whether any OTHER line logged near the same event
  would also match it: an ack, a retry of the same attempt, a summary line that
  restates counts.
- Match on a substring unique to the one line that fires exactly once per event.
- Sanity-check against an independent estimate (count divided by the log's day-span
  gives a rate; ask whether the rate is plausible). Here that would have caught the
  roughly 2x inflation before it shipped.

## A timeout that kills a scan mid-list yields partial data that reads as complete data

`$(timeout N ./scan.sh || echo 'failed')` does NOT discard the killed process's
output. Command substitution keeps whatever the process already wrote to stdout, then
appends the fallback string. If the scan emits a list incrementally, the caller gets
a well-formed list that stops wherever the clock ran out. The error line under it is
easy to read past.

This is worse than an empty result, because downstream logic treats absence from the
list as a positive fact. Example: a dedup gate injected the list under "do NOT create
PRs for any work listed below". A truncated list therefore silently meant "this repo
has no open branches". The scan had grown to ~87s against a 60s timeout, so every
briefing was affected, and several showed a falsely clean slate.

Fail closed instead:
1. Have the producer emit a completion sentinel from exactly ONE place, as its final
   output (`<!-- SCAN_COMPLETE ... -->`).
2. Have the consumer REQUIRE that sentinel. Discard partial output WHOLE and put an
   explicit "no data, here is how to get it yourself" block in its place. Never show
   partial results that read as authoritative.
3. Report unreachable items as NOT SCANNED rather than skipping them. A skipped item is
   indistinguishable from a clean one. (Doing this surfaced repos with no git remote
   that had been counted as clean for months.)
4. Never compute a threshold decision (a cap, a quota, an alert) from an incomplete scan.
5. Prefer making the scan faster (parallel fan-out took 87s to under 8s) over raising
   the timeout. Growth in the input list is what breaks these, and it will grow again.

Detection: a failure line at the BOTTOM of a long block is easy to miss. A per-run
"Nth consecutive failure" tally can also badly undercount, because each run sees only
its own truncated evidence.

**The same failure without a timeout: a fixed tail window.** `RESULT=$(tail -c 16000 "$RUN_LOG")`
assumes the final report always fits in 16 KB. Once a clean, complete report grew past
that, its completion marker (near the top of the report) fell outside the window, and
the fail-closed check marked a complete scan as incomplete. This is the opposite
direction from the timeout case. Fix: read the whole log and take everything from the
LAST occurrence of the marker to EOF:

```bash
awk '/SCAN_DATE:/{buf=""} {buf=buf $0 "\n"} END{printf "%s", buf}' "$RUN_LOG"
```

Any consumer that slices a growing report with a fixed `tail -c`, `tail -N` or `head -c`
bound will eventually outgrow it. Anchor to a content marker instead.

## A per-call blind-map file clobbers the previous judge's arm mapping, silently inverting multi-judge results

A judging script truncated and RESHUFFLED a single `blind-map.tsv` on every invocation.
The judge outputs were already per-judge files, but the map that DECODES them was not.
Judging one run with two judges therefore destroyed the first judge's mapping and kept
only the last call's. When the two calls drew opposite shuffles, reading the surviving
map against the first judge's scores would have reported a 5-point WIN as a 5-point
LOSS. Nothing errors and nothing looks wrong; the file exists and parses.

Rule: **any blind or randomised label map must be keyed by the same identifier as the
output it decodes** (for example, `blind-map-<judge>.tsv`).

Recovery for an already-clobbered map: match each verdict's distinguishing claims back
to ground-truth features in the arm artifacts (which arm actually built a repro
harness, which used a particular technique), and confirm each mapping with two
independent features before trusting any score.

## A trailing-N-days loop that skips the boundary day silently understates every trend

A report built its "last 7 days, aggregated" table with `for i in $(seq 2 7)`. It
started at two days ago deliberately, on the theory that the "recent" block just above
(today + yesterday) already covered "1 day ago". It didn't: the recent block printed
raw per-session lines, not the per-day rollup the historical table computes. The
section labeled "last 7 days" was really 6 days, and the most recent full day's
violations were missing from every 7-day rate, on every run. Fix: `seq 1 7`. Verify by
running the loop body against the live data before and after the change.

**Calendar buckets labeled as elapsed time.** In the same report, the "recent" block was
labeled "last 24h", but its loop (`for day in "$TODAY" "$YESTERDAY"`) pulls two full
calendar-date buckets. Depending on what time of day the run fires, that covers anywhere
from ~24h to ~48h of real activity.

Generalizes:
- A dashboard that computes "last N days" as two adjacent sections (a detailed "recent"
  block plus an aggregated "historical" block) risks an off-by-one at the seam when the
  sections draw on different data shapes.
- Before trusting a labeled window, count how many iterations the loop that builds it
  actually performs. Check whether the boundary day really is covered elsewhere or only
  assumed to be.
- Check whether the loop counts calendar buckets or an actual elapsed-time boundary.
- A range that looks deliberate (`seq 2 7` rather than an obvious typo) is easy to read
  as correct by design rather than as an unverified assumption.

## A fixed-offset "N slots back" window silently inflates after a missed run

A report compared today's snapshot with the row 7 slots back and labeled the difference
"the past week". That holds only while the collector never misses a day. After a
16-day cron gap, the "week" was really 22 days for 7 consecutive reports. Streaks kept
counting across the gap, and one report got the direction wrong: it said +164 units
when the real 6-day move was -2. An index offset stands in for elapsed time and drifts
away from it as soon as a run is skipped.

Fix:
- Choose the window by calendar date: the oldest snapshot within N days, otherwise the
  latest earlier one.
- Report the span the comparison actually covers.
- End streaks at a gap.
- Report day-over-day as null unless the prior row really is yesterday.
- Verify by replaying real history through the old and new code. Only the gap days
  should change.

**Fix every surface that recomputes the comparison.** The same script needed the same
fix three times in a row:
1. The narrative window.
2. The numbers block and its one-line notification teaser. These kept diffing against
   the last saved snapshot with no check on its age, so a 9-day gap read as one day's
   flow (`inventory ▲180 vs last run`, no caption).
3. The flow-rate comparison. A post-gap multi-day count was compared with a
   per-snapshot average, so 24 events over 6 days (4/day) read as "running hot today
   (24 vs a ~5/day average)". Multi-day snapshots inside the averaging window inflated
   the baseline as well. Fix: average prior snapshots as
   `sum(counts) / sum(calendar spans)`, which equals the plain mean when nothing was
   missed. Divide today's count by its real span before comparing, say "since <date>"
   instead of "today" once the span exceeds one day, and pass the span into any
   downstream summary or LLM brief.

When you fix a missed-run bug in a reporting script, list every comparison fed by a
since-last-run count or average, including thresholds and hot/cold wording, not just
the label that triggered the report.

## A file named .jsonl is not guaranteed to be line-delimited

A report read an outcomes log with `tail -50 "$FILE" | jq -r '...'`. The `.jsonl`
extension implies one compact JSON object per line, but the writer emitted
pretty-printed multi-line JSON (~9 lines per record). `tail -50` grabbed a fragment cut
partway through records, which is never valid JSON. Every report rendered
"(parse error)" for that section and silently skipped its own "is the system producing
value" check.

Fix: slurp and filter by timestamp, not line count:

```bash
jq -s --arg cutoff "$CUTOFF" -r '[.[] | select(.timestamp >= $cutoff)] | .[] | ...' "$FILE"
```

`jq -s` parses the file as a stream of JSON values, so it works whether the writer emits
compact or pretty-printed JSON. Filtering on `.timestamp` also makes a "last 7 days"
label true. "Last 50 lines" was an untested proxy for "last N records/days", and it
would miscount even in a properly line-delimited file, because records vary in size.

Generalizes:
- Before using `tail -N | jq` or any other line-count slice to sample the "last N"
  entries of a JSON log, confirm the file really is one compact object per line. Compare
  `wc -l` with a manual record count, or look at the raw file.
- If the writer ever pretty-prints (jq without `-c`, Python `json.dumps(indent=...)`),
  every line-based consumer breaks.
- An EMPTY result (looks like "no data") and a PARSE ERROR (looks like "the tool doesn't
  work") can both be swallowed by `... || echo fallback`, which hides which one happened.

## A primary/fallback host migration leaves the old host's local logs as a report's silent, stale source

A supervisor report built its prompt from local score and outcome files on the host
where the supervisor ran. The workload it reported on moved its PRIMARY host to a new
machine and kept the old one only as a fallback, but the supervisor job never moved.
From then on, every run (including one that scored 0% on a real violation) executed and
was scored on the new host, and none of it reached the report. The report kept showing
the same few stale pre-migration runs and zero violations. The stale section rendered as
a normal thin result, not an error. It was caught only by logging into the new host and
diffing its logs against the report's input.

Generalizes: when a scheduled job's execution host can fail over, every job that reports
on its output must read from wherever the job actually last ran, not a fixed per-host
path. A failover can keep the workload running correctly and still make every host-local
report about it silently wrong, unless the reporting path moves with it or the logs are
centralized.

## A per-event failure logged with cost 0 is indistinguishable from a legitimate zero-cost event once summed

A shared API template logged every job that died before producing a result (timeout,
thrown error, credits exhausted) as `{costUsd: 0, ok: false}` to a spend ledger that a
monitor summed across hosts. Once summed, a `0` from a genuinely free call looks the same
as a `0` that means "cost unknown". Total spend silently left out every failed job's
real, possibly nonzero, cost while still counting it toward `jobs`. No error appeared.

Fix: log `costUsd: null, costUnknown: true` on every failure path, and have the monitor
tally `unknownCostJobs` separately rather than coercing `null` to `0` before summing.
The read side already handled `null` (`float(r.get("costUsd") or 0)`). The gap was that
the write side never produced it.

Generalizes: any ledger or metric that sums a numeric field (cost, duration, bytes) must
distinguish "measured zero" from "never measured" **at the write site**, not just the
read site. If a failure is logged with its natural zero value instead of `null`, every
later sum treats it as having legitimately contributed nothing.

## A per-rule violation rate must divide by applicable sessions, not every session scored

Suppose a scorer rates each rule per session as 1 (followed), 0 (violated) or `null`
(not applicable: no mistake occurred, no relevant change, nothing to propagate). Then
`violations / total sessions scored` is the wrong ratio, because every `null` session
counts as a pass. This is the same censored-denominator shape one level upstream: the
"opportunity" is "did the rule even apply", not a time window.

Recomputing from raw per-session scores with `score is not None` as the denominator
found true rates 4 to 6 times higher than a previously reported figure that divided by
all sessions. Some rules are `null` for an entire agent type by design; for those, only
the non-exempt population is a valid denominator.

**How to apply:** before reporting a per-rule rate from a scorer that can mark a rule
`null`, filter to `score != null` first. If you only have a pre-aggregated published
rate and the rule has many nulls, flag it as a floor, not the true number.

## A per-call figure is not an optimization target until it's a share of total usage

A per-call number (45K tokens/call, ~95% of it injected startup context) looks like a
target on its own. First sum the job over a real window and divide by total usage. Two
small-model triage jobs at 45K/call were under 1% of 30-day tokens and API-priced cost,
while sessions on the largest model were about half.

How to measure:
- Dedupe transcript usage by `message.id`.
- Weight by model price (cache read ~0.1x, cache write ~1.25x).
- Rank levers by each job's actual share, not its per-call size.

Corollary: replay real production traffic before routing a classifier to a smaller
model. A 27-case golden set showed parity that a replay against 154 real batches did
not. A small hand-picked eval set does not prove the real traffic mix behaves the same.

## Don't put an average through a tiered or minimum-based rule

Two reward plans were compared at a customer's average monthly spend of about $345, and
the proportional plan looked better. The real months were five near zero and one of
about $1,760. The other plan paid a fixed minimum in each quiet month and reached a tier
in the big one, so on the real months it came out ahead by about a third.

**How to apply:** when a rule has a minimum, cap or tier per period (card rewards, usage
pricing, overtime, quotas), run it on each actual period and add up the results. Use an
average only as a labelled "if it were steady" scenario. Also solve for the break-even
against the minimum: "wins at any spending above zero" is usually false.
