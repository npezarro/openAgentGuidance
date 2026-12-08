<!-- Load when: mandatory search-verification of external actionable claims (prices, eligibility rules, offers) before asserting -->
# Fact-Checking External Claims

## Why this exists

The usual failure is not that the model didn't know something. The model answered anyway, from memory and with confidence, and it decided whether to check based on its own sense of whether the domain "felt fast-moving." Here is a typical case: in an advisory thread about a financial product, an agent stated an eligibility rule that had since changed and a benefit rule it got backwards. Both claims bore directly on the user's decision, and both were only corrected after the user pushed back. A third error came from trusting a stale local notes file over the user's own statement about their own account.

## The rule

**If a factual claim is (1) external to your own systems and (2) something the user could act on, verify it with a current search before you assert it. Do not judge for yourself how volatile the topic is.**

Covered claim classes (non-exhaustive):
- Credit card, bank and issuer rules: bonus eligibility, family/product-line restrictions, credit stacking, application velocity rules, offer amounts and deadlines
- Prices, fees, promotions, availability of products or services
- API/SaaS pricing, rate limits, model names, deprecations
- Software versions, EOL dates, breaking changes
- Legal, policy and immigration facts, program rules, published schedules
- A price, availability window or status figure read from a browser, page reader or API call: quote the exact string or number you saw inline next to the claim. If you cannot quote it, you have not verified it.

Not covered (check internal sources instead): facts about the user's own accounts, infrastructure, repos or history. For those, the real source (the database, their email, git, the user's own statement) is the check, not a web search.

## Procedure

Before you post a research-type answer (recommendations, comparisons, or questions like "am I eligible", "how much" or "what happens if"), run the draft through a fact-check pass. Use a dedicated skill or subagent if you have one. The pass should:

1. Extract each separate external, actionable claim from the draft
2. Run a web search per claim that includes the current year (in parallel)
3. Return a verdict per claim: CONFIRMED / OUTDATED / CONTRADICTED / UNVERIFIED
4. Require a revision for anything not CONFIRMED, and label UNVERIFIED claims as unverified in the final answer

For a single claim mid-conversation, a direct web search with the current month and year in the query is an acceptable lighter check. The search must still happen before the claim is posted.

## Precedence of sources

1. **The user's own statement about their own accounts or actions** beats everything for facts about what exists. If internal data disagrees, the data is stale: say so, verify at the real source, and fix the data.
2. **Current primary or web sources** (issuer terms pages, official docs, reputable specialist trackers) are required for external rules and offers.
3. **Internal curated files** (notes, your knowledge base) count only for what they own (benefit details, member numbers). They never count for external rules, and never override the user.
4. **Model memory** is never enough for a covered claim. It produces the hypothesis; the search confirms it.

## Contradicting your own prior research

If an earlier turn in the same conversation established a researched fact and you are about to say the opposite, treat that as a red flag, not a correction. Search again and reconcile explicitly ("earlier I found X; the search now shows Y because Z"). Never flip silently.

## Deliverable URL liveness

Any URL you write into a deliverable that leaves your systems (resume, portfolio, cover letter, social post, anything sent or published) is a fact that others can check. Before you write it, curl the exact URL and confirm it serves the intended public page: HTTP 200 and a real page, not a redirect to a login and not a bare API. Write the URL only if the check passes. Don't ship a hedge like "confirm live status" for something you could verify in seconds.

None of these prove a URL is live:
- the repo exists on disk;
- the process manager reports the service as `online` (a service that only serves `/api/*` routes has no browsable page);
- a memory or index line says "LIVE" (memories record a moment in time and often mean "deployed", not "public page exists"; read the full memory, then still curl the URL).

Lesson: an internal API-only service once ended up in a resume as a public product because of an index line saying "LIVE" and an `ls` showing the repo. The path returned 404.

### Private GitHub repo URLs return 404 to anonymous requests

An unauthenticated request (curl, a fetch tool, a public link checker) to a `github.com/<org>/<private-repo>/blob/...` URL returns **404, not 403**. GitHub does not reveal a private repo to a caller who can't see it. Without an authenticated check, this looks exactly like a broken or renamed path. For links into a private repo, use:

```bash
gh api repos/<org>/<repo>/contents/<path>
```

A 200 with a `size` field means the file exists. A 404 from `gh api` (unlike from curl) is a real miss. This is the reverse of the login-wall case above: that one is a 200 hiding a dead page; this one is a 404 hiding a live page.

## "Known / reputable brand" is a factual claim: verify provenance

Calling a brand "known", "established", "reputable" or "trusted" is a factual claim, not decoration. Don't base it on marketplace star counts or review volume. Those are the fake-review signals a skeptical buyer should distrust, and they shouldn't be used to give a brand credibility. Before using such a label, run one search (`who makes <brand>` / `<brand> company history`) and classify the brand:
- **Established:** an independent company with a verifiable history and distribution beyond a single marketplace.
- **Marketplace-native label:** a made-up seller brand (often an all-caps or nonsense word) sold mainly on one or two marketplaces, with no independent history. Never call these "known brands". They can still be fine budget picks, but justify that with specific evidence, not borrowed reputation.

Don't contradict your own skeptical check. A guide that warns against "no-name" products and then calls marketplace-native brands "known brands" is exactly the failure this rule prevents.

## Research-source constraints worth expecting

- **Aggregate tables age silently.** Community-maintained tables (for example, which merchants trigger a card's category credit) are often the best aggregate source, but individual data points may be years old. Extract the date column (a text-mode page reader plus grep keeps dates that summarising fetch tools drop), cite how old the data is, and treat old "works / does not work" entries as unproven.
- **Issuer terms pages often return 403 to automated fetchers.** If you can't read the primary page, get the terms from two independent secondary sources and say in the answer that the issuer page was not read directly.
- **Some domains (for example, large forums) are blocked to search tools.** Use aggregators or a page reader for crowd-sourced data points.
- Practical consequence: when a recommendation rests on one old data point, recommend a small test before committing, and record the evidence gaps in the deliverable.

## Eligibility: the application form beats the marketing page

A public page can say one thing ("anyone in the state can apply online") while the live application form says the opposite verbatim ("only available to residents of X"). A research pass that only reads marketing pages will report "eligible", and the agent will then submit a false claim. The same happens with things like "no CAPTCHA": a research pass may report a signup page as CAPTCHA-free when the live page has a reCAPTCHA field in shadow DOM.

Rule: for any signup, eligibility or enrollment task, the authoritative text is the text shown on the form you are about to submit, read in the browser after the page loads. Treat FAQs, marketing pages, guides and search snippets as leads to verify, never as the finding. When they conflict, the form wins and you stop.

Corollary: this is also the cheapest place to catch overconfident research from a subagent, so map the form BEFORE filling it, not after a failed submit.

## Per-bucket minimums don't apply once you name a specific item

A table of "cheapest option per day" answers "what does this day cost". It does not answer "what does this specific flight cost". Carriers often price departures on the same route and day in separate bands by time of day, so a day's minimum may not apply to the departure you end up recommending. The error is silent because the number came from your own verified research.

- Once a recommendation names a specific flight number or departure time, re-check that flight's fare before quoting a price. The same goes for hotels (cheapest-per-night is not the rate for the room you want) and any per-bucket minimum.
- Fares can move by a third or more within a day. If fare research is more than a day old and the user is about to book, pull it again rather than quoting it. A stale fare stated confidently is worse than no fare.

## A cited page may not carry the claim it was cited for

A plausible source URL next to a claim makes the claim look verified. When reviewing or reusing someone else's cited claim, fetch the specific URL again and confirm the fact appears on that page. If it doesn't, find the page that does carry it, or state that the claim has only one source. Claims about operating hours and enforcement windows that decide whether an action is safe or free need the same treatment. A window that is off by a few hours can turn a "free" recommendation into a fine.

## Verify the pairing, not just the number

Checking that a number appears somewhere in a cited source is not the same as checking the claim. Example: an answer cited three retailer prices to a single price-history page for one retailer. Every number genuinely appeared on that page (as historical highs), so a check for "does this figure appear in a source" passed. The pairings were invented: the page had no data on the other two retailers, and the real price was about a third of what was quoted.

For each cited sentence, check that:
1. every money amount appears in a cited source, AND
2. every entity the sentence attributes something to (retailer, vendor, venue, person) is actually mentioned by that same source.

A check that stops at (1) lets through plausible sentences built by attaching real numbers to the wrong names.

## A cited issue number is not a verified issue

Bug tracker URLs carry more authority than blog posts, so issue numbers get repeated with less skepticism. Search summaries reliably reproduce the alarming top of a report (title, symptoms, repro steps) and drop the ordinary ending (it was a hardware fault / works as intended / duplicate / fixed in a later release). A common outcome is a whole configuration being ruled out because of an issue whose reporter later traced the cause to faulty hardware.

Before repeating any tracker item as a constraint on a decision, fetch it and read the metadata and the last comment, not just the body:

```bash
curl -s https://api.github.com/repos/OWNER/REPO/issues/N | jq '{state,closed_at,labels:[.labels[].name],comments}'
curl -s https://api.github.com/repos/OWNER/REPO/issues/N/comments | jq -r '.[-1].body'
```

`state` and `closed_at` tell you whether the issue is live. The LAST comment tells you why it was closed. Labels separate confirmed bugs from unconfirmed ones. Apply the same discipline to linked PRs: open, merged and closed-unmerged are three different facts. A closed-unmerged PR is often quoted as if the feature shipped.

- Read the rest of the thread too. Other users may have a real, still-open problem buried under an issue that was closed on the original reporter's cause.
- When the dramatic objection collapses, rebuild the recommendation on the remaining ordinary objections (power, thermals, cost) instead of quietly keeping the conclusion.

## Eliminating an option needs a primary source; ranking can use a secondary one

Ranking an option wrongly costs some accuracy in a comparison the reader can still see. Eliminating an option removes it from the reader's choices entirely, so they never know what they didn't get to weigh. Elimination is the stronger claim and needs stronger evidence: a vendor compatibility matrix, official docs, release notes or a spec sheet, not a blog summary of one.

- Check whether the constraint matters at all before building on it. If a component is reached over the network, the claim "it doesn't run in environment X" may describe a deployment choice, not a limit on capability.
- When you make a correction, retract the error where a reader first meets it. Edit the original paragraph and link forward. Don't rely on a rebuttal section further down.

## A benchmark number comes with its harness

Throughput figures depend on the runtime, the build and the flags, not just the hardware. A different inference runtime or a speculative-decoding flag can change a figure several times over, sometimes by more than the next hardware tier. Flags also interact and can fail silently (a mismatched cache-quantisation pair can collapse throughput with no error). Before reasoning from a throughput number, record which build, runtime and flags produced it. Prefer two numbers from the same harness over two numbers from the same vendor. A comparison from one harness beats a more recent one from mismatched setups.

## A supplied parts list or spec sheet describes the past

Treat each line of a supplied inventory as a claim and check it against something you can measure (`/proc/cpuinfo`, `free`, `nvidia-smi`, `lsblk`, `Get-CimInstance`). Components get upgraded and sheets don't. State explicitly which lines you confirmed, which you corrected, and which software can't verify (chassis and power supply usually can't be). Don't let the unverifiable lines borrow credibility from the verified ones. For power supplies, the first hard blocker is often the **connector count**, not the wattage. No power limit or splitter fixes a missing connector, so read the connector table, not just the rating.

## A degraded search backend produces confident, cited fabrication

A retrieval-augmented pipeline can return a fluent, internally consistent, cited answer that is badly wrong (for example, a product price about three times the real one, cited to an unrelated encyclopedia page) when its search backend is degraded. If most upstream engines are suspended or CAPTCHA'd, what's left is a keyword matcher returning category pages and dictionary definitions, and the synthesis model builds an answer from whatever it receives. Grounding can catch evidence that is obviously unrelated. It cannot tell evidence that answers the question from evidence that merely looks like an answer. Citations prove where something came from, never that it is correct.

- A retrieval pipeline needs a HARD refusal signal for "retrieval was degraded", separate from any informational degradation field, and every caller must refuse on it (or fall back to a different engine) rather than ship a plausible answer. A workable threshold: one dead engine is routine flakiness; two or more means the surviving results are not a real sample of the web.
- Two bugs that hide degradation: a dedup step that returns a NEW array can drop a degradation flag attached to the original array; and a client timeout tuned on a fast model can kill a slower model's synthesis partway through, producing an empty result that downstream quality metrics score as "bad" rather than "failed".

## Expand every conjunct of an eligibility or document checklist

Checklists that list document COMBINATIONS ("foreign passport WITH valid visa + I-94") can silently fail people for whom one element is structurally impossible. Visa-exempt nationals, for example, have no visa foil. A catch-all clause may cover them in practice, but that depends on the clerk's discretion, not a published path.

- Expand every "A + B + C" row and confirm the person can produce EACH element. Flag any element that is impossible for their category (visa-exempt, age-exempt, treaty national) instead of assuming a catch-all will absorb it.
- Compare the strict list with any fallback or non-compliant list. The fallback product is sometimes much easier to obtain.

## Security scan summaries can drop severity buckets

A summarising scanner built on a tool like `npm audit` may record a repo with a critical finding as "1 critical, 0 high" when it actually has many high findings. Severity bucketing tends to break where critical and high findings co-occur in the same repo. Two checks:
- If a scan's header count and its number of listed entries disagree, find the repo whose findings are missing before trusting either number.
- Re-run the real tool (`npm audit --json`) on every repo with a critical finding, not just a sample.

## Negative claims about fast-moving products need a same-week search

Before flagging a "this exists / this happened" claim in a deliverable as wrong ("X does not ship", "that merge is not real"), run a web search limited to the last 7 days, and state the date of any research file you use as evidence. A current-state inventory that is a few days old can miss an announcement, and a wrong "fix" would replace a correct sentence.

## Verify a second reviewer's liveness and outcome claims in both directions

When reconciling an external review (another model's audit, a peer's notes) into your records, don't copy its claims about whether things are live or what the outcome was. A claim that a job posting is "filled" or "removed" can come from a stale or regional cache while the posting is still live and accepting applications. Check the live page first. Apply this both ways: a live posting doesn't prove an application is still active, and a removed posting doesn't prove a rejection. Outcomes delivered verbally leave no written verdict, so mark them "unresolved, follow-up owed" rather than dead.

## Government travel advisories differ in geographic scope

Advisories from different governments are independent primary sources, and each draws its restricted zones differently. One may restrict only named districts while another flags the whole city or region. Citing only the most permissive one silently drops the restricted areas in the others.

When a trip includes a city under any regional advisory, quote at least three governments' advisories (for example US, UK and Canada) with their dates. Map the recommended hotel and airport area against each one, prefer itineraries with fewer nights in a flagged area, and flag that some travel insurance excludes areas under "avoid / reconsider travel" advice.

## Email search summaries can undercount threads and miss addresses

Before saying a thank-you, reply or nudge is owed, or that a process has gone silent:
- Open every candidate thread in full and judge from its own newest message. Thread-search summaries can report a lower message count and hide a reply sitting in an older thread.
- Search sent mail by every known address of the contact, including personal addresses, plus a full-name search. A search by company domain misses mail sent to a personal address.
- Exclude your own generated mail (drafts, prep notes) from keyword searches on the company name.

## Convert timestamps with the tz database, never a hand-applied offset

When converting a UTC timestamp (from a flight tracker, a calendar) to local time, use the tz database:

```bash
TZ=America/Vancouver date -d '2026-11-28 05:11 UTC'
```

Don't apply an offset from memory. Jurisdictions change their rules (for example, adopting permanent daylight time), and a remembered offset will then "correct" a time that was already right. If a remembered offset disagrees with a stored time, treat it as a question to verify against current tzdata, not a typo to fix.
