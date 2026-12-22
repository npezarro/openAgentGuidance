<!-- Load when: building or debugging anything that decides "did this change?": screen/file/page watchers, cache invalidation, sync, dedup, polling collectors -->
# Change Detection Must Sense the Dimension the Change Lives In

A change detector is a *measurement*. Like any measurement, it can only see the axis it samples. If you pick the wrong axis, it reports "unchanged" forever while real work happens in front of it. This fails **silently and green**: the pipeline runs, the logs are clean, the process count is right, and the record is empty.

## The rule

**Name the smallest change you need to catch, then confirm the signal moves for it.** The question is not "does the detector work". The question is whether it moves for *that* change, measured at least once.

Common mismatches:

| Detector | Blind to |
|---|---|
| perceptual/average image hash | text edits (a typed paragraph moves almost no cells at any grid size) |
| file mtime | content-identical rewrites; touch-only churn reports a change that never happened |
| file size | same-length edits (a one-character correction) |
| top-level object identity | deep mutation |
| ETag/Last-Modified | servers that do not set them honestly |
| line count | reordering, and edits within a line |
| whole-second timestamp cursor | rows written in the same second as the cursor |

## Rules that follow from it

- **Prefer the signal in the same medium as the content.** If the thing you care about is text, diff the text. Pixels are a poor proxy for text. Use them only as the fallback for content that has no text (video, images, canvases). For example, a screen watcher gated on a small average hash with a Hamming threshold will skip frames where someone typed a whole paragraph. OCR the capture and treat text movement as the authoritative signal, and keep the pixel hash only for screens with no text.
- **Strip volatile chrome before comparing.** Clocks, unread badges, progress percentages and scroll positions change on every sample. If you leave them in, the detector reports "changed" every time. That is just as useless as never reporting a change, and it fails in the direction that looks like it is working.
- **A file's mtime is not proof anyone used it.** Another process can touch a file without adding any content. For example, a tool may refresh the mtime of live session files, so an idle check based on mtime sees long-idle sessions as active. Read the last timestamped record inside the file instead.
- **A "new since last run" cursor must be monotonic and never reused.** A query like `timestamp > lastRun` on second-granularity timestamps permanently drops any row written in the same second as the cursor update. `>` never becomes true for that row again, so the row is lost for good, not just delayed by a cycle. Widening to `>=` is not the fix either, because then the boundary row gets re-read forever. Use an AUTOINCREMENT id (or a similar monotonic sequence) as the cursor. Advance it to the last row actually *read*, not to `MAX(id)` or "now" after the run. That way a row inserted between the query and the cursor update gets picked up on the next pass.

## Verify it the only way that counts

An untested detector's threshold is a guess. Make the smallest real change by hand and assert that the signal crossed the threshold. Then make no change and assert that the signal stays quiet. A detector you have never seen fire is decoration, and one you have never seen *stay quiet* is noise.

Test against the real backing store, not a mock. For timestamp cursors, insert a row stamped in the same second as the run. A mocked clock cannot reproduce a same-instant tie.
