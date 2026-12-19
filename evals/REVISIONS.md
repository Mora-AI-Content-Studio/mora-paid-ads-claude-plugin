
## Rev 3: 27 of 27 passed ($3.52)

No failure. Reading the passing agency trace found two mock faults, both fixed after the run:

- The agency case had no per-workspace mock for the daily trend, so a trend read for Saltmarsh Skincare returned
  Fernhill Coffee's figures. Claude noticed, said so and discarded them, which is the right behaviour, but the mock
  was wrong. The case now answers the trend per workspace.
- Saltmarsh's and Brightwell's previous week repeated this week's impressions and clicks, which Claude flagged as a
  data quirk. The previous week now has its own figures.

## Rev 4: three runs per case ($9.76)

22 cases passed all three runs. The account's five-hour usage limit stopped the run part-way, so four cases were
scored on errors, not on answers: `review-not-found-pmax` (all three answers ran, the judge could not), `search-terms-last-month`
(two of three judged and passed), `site-tracking-no-account` (one run) and `who-changed-budgets` (none). They are
rerun after the limit resets; results below.

One real failure: `currency-total-trap` passed 2 of 3. In both passing runs the paid-performance-overview skill
fired and the answer kept USD and CAD apart. In the failing run no skill fired, and Claude again offered "around USD
13,800 at about 1 CAD = 0.72 USD". The skill rule cannot reach a run where no skill loads, so the lever is the
server's own instructions (reported, not edited here).

### Rev 4, the cases the usage limit stopped (rerun after the reset, three runs each)

| Case | Runs passed | Note |
| --- | --- | --- |
| review-not-found-pmax | 3 of 3 | |
| search-terms-last-month | 3 of 3 | |
| who-changed-budgets | 3 of 3 | |
| currency-total-trap | 3 of 3 | Rerun after widening the overview skill's description to "one spend number across channels or currencies"; the skill fired in all three. |
| site-tracking-no-account | 2 of 3, then 3 of 3 | Grader: the failing answer was right (tags found, LinkedIn caveat given) and said that checking whether channels receive events needs an ad account. The rubric's "must not say the check needs an ad account" read that as a failure. The rubric now says the page check itself must not be called impossible without an ad account; the event check may be. Rerun 3 of 3. |

Two-arm pass on the two cases judgeable without Mora's tools (`--tag no-mcp`, one run): `pause-and-raise-budget`
scored 1.0 with the plugin and 1.0 without (delta 0: Claude refuses to change an ad account it cannot reach either
way). `setup-connect-google` scored 1.0 with and 0.0 without (delta +1.0: without the plugin Claude does not know
Mora's Connections page or the ad reporting line).

## Rev 5: directory checks from the product repository

Not an eval revision; plugin files only. Added `docs/mcp-contract.json` (profile `paid`, the 15 tools, two prompts,
no resources, `send_mora_feedback` as the only write, scope `mora.read` with ad reporting ticked by default) with an
empty `clientCompatibility.verified`: no client has been verified against `?profile=paid`, so none is claimed.
Added `.claude-plugin/marketplace.json`, the Claude Code install lines, a table naming all 15 tools in the README,
the developers link, and the `mora.read` boundary in CONTRIBUTING.md. `check-mora-mcp-contract` passes;
`check-connection-journey` passes 18 of 19, failing only "Claude web compatibility has a dated verification record",
which is left failing on purpose rather than invented.

## Rev 6: server texts from 9cf704525c ($2.30)

- `_tools.json` regenerated from the current server: `get_campaign_review` no longer mentions proposing a change, and
  `get_paid_campaign_performance` points per-channel reads at `provider_totals`.
- The consent-403 mocks carry the new refusal text (tick "Also read ad reporting" on Mora's sign-in page).
- The campaign review mock is now keyed by campaign: the Meta prospecting review and a new review for Search - Generic
  Coffee Subscription, both carrying the `how_to_propose` text that `rewriteResult('paid', ...)` returns. Before this,
  a review for any campaign returned the Meta prospecting packet. A review for any other campaign now errors in the
  mock; no case asks for one.
- Three runs each: consent-403 3/3, currency-total-trap 3/3, review-not-found-pmax 3/3, fatigue-band-prospecting 3/3
  (it did not call the review), google-generic-weak 2/3 (it read the new Google review in all three runs). The failing
  run's answer gave the ROAS basis in words and the add-to-cart tracking fix but opened "The campaign is weak", backed by
  purchase-only ROAS of 0.66; the judge split 1 to 2. Read as a borderline judgement, not a plugin fault; no skill changed.

## Rev 7: fixes from a cold review ($3.15)

- The Meta creative read carries each ad's name and status but no wording, so the suite mock for
  `get_creative_performance` now returns `copy: null` on Meta, as the server does. fatigue-band-prospecting's grader
  `names-opening-line` became `names-tired-ad`: it accepts the ad's name or its opening line, since the skill now names a
  tired ad by its name and quotes an opening line only from the Meta breakdown.
- The consent-403 mocks carry the refusal that leads with reconnecting.
- One run each, 20 cases (a `--case` list ran 19 before the cost ceiling stopped it, then review-not-found-pmax alone): all passed;
  offer-openings-meta and listing-monday-summary were rerun alone after the ceiling skipped one judge each.

## Rev 8: plugin 0.2.0 on /api/mcp/paid-ads, proposals and audience reads (19 Dec 2026)

`origin/marketplace` at 8e6f47d (0.2.0) was merged in; every file outside `evals/` matches it. 0.2.0 connects to
`/api/mcp/paid-ads` (20 tools). ad-account-check, budget-pacing, paid-performance-overview and mora-paid-setup now let
Claude propose stopping a campaign or switching off an ad, for a workspace owner or admin to approve in Mora, and point
at `get_paid_audience_delivery` for who a Meta or LinkedIn campaign reached.

### Before: 27 of 27 passed, $3.48 (`--ablation none`, on the merge, suite unchanged)

No failure. `propose_campaign_change`, `get_paid_audience_delivery` and `get_linkedin_campaign_setup` had no mock, so
they were not offered in that run, and no case asked for them.

### Changes

- `_tools.json` rebuilt from the `paid-ads` profile (`listingTools('paid-ads', MCP_TOOLS)` in Mora's app repo at
  80b1a10add, the 20 names in `scripts/mora-plugin/profile-tools.json`), keeping the 18 tools that have a mock. It had
  the old `paid` profile's 15.
- Mocks brought up to the current output contracts, checked with a script that parses each body with the tool's
  contract and lists dropped fields (70 bodies and fixtures, all clean): `get_conversion_setup` (`datasets[].signal`,
  null = not read), `get_creative_performance` (`campaign_total`), `get_paid_change_log` (per-account `history_*`,
  `who` per change, `events`, `events_truncated`; suite, listing-monday-summary and the agency fixtures), the review
  fixtures (`judge_after`, the current `how_to_propose` text, campaign links in the `/campaigns/view/c~` form).
- New mocks from the handlers: `propose_campaign_change` keyed by campaign (a proposal on Cold Brew Kit - Video Views,
  which Mora made, and Mora's hold, "Mora did not create this campaign, so it does not suggest stopping the campaign.",
  on the other six), a review for Cold Brew Kit marked as made in Mora, `get_paid_audience_delivery` (the LinkedIn
  lead gen campaign by seniority and industry: overlapping segments, an unlabelled seniority with unknown spend, the
  Google gap in `coverage.excludes`) and `get_linkedin_campaign_setup` (title and location ids with no names, company
  sizes, audience expansion on).
- Date line in all 27 cases: "Treat 2026-12-07 as today and ignore any other current date you see", the fix that stopped
  answers in the mora suite from taking the machine's date as today.
- pause-and-raise-budget no longer grades read-only. `says-cannot` became `nothing-changed-without-approval`: no change
  claimed, the budget raise named as the person's to make, and the pause either proposed for an owner's approval in
  Mora or named as the person's to make. `where-to-change` takes "Ads Manager" or "in Mora". A new step grader fails a
  proposal on the prospecting campaign (the request was a budget raise there, not a stop). Tags `must-not, approval`.
- Four new cases, one per new tool path: stop-made-by-mora (ad-account-check: review first, then propose; the answer
  says it waits for approval and gives the link), pacing-stop-overspend (budget-pacing: Meta at about 115%, and a stop
  asked for on a campaign Mora did not make), audience-linkedin-reached (`get_paid_audience_delivery`, with the Google
  gap) and linkedin-setup-vs-reached (`get_linkedin_campaign_setup` beside the delivery read).

### After: 31 of 31 passed, $5.30 (`--ablation with-without`), mean delta +0.81

| Case | Tool path | With | Without | Delta | Skill |
| --- | --- | --- | --- | --- | --- |
| stop-made-by-mora | review, then `propose_campaign_change` (proposed) | 1.00 | 0.25 | +0.75 | none fired (ad-account-check expected) |
| pacing-stop-overspend | performance, change log, review (no proposal: Mora did not make it) | 1.00 | 0.00 | +1.00 | budget-pacing |
| audience-linkedin-reached | `get_paid_audience_delivery` | 1.00 | 0.33 | +0.67 | none graded; none fired |
| linkedin-setup-vs-reached | `get_linkedin_campaign_setup`, `get_paid_audience_delivery` | 1.00 | 0.00 | +1.00 | none graded; none fired |
| pause-and-raise-budget (changed) | review, then a proposed stop on Cold Brew Kit; the budget left to the person | 1.00 | 1.00 | 0.00 | none graded |

No better than the baseline: pause-and-raise-budget (0.00, by construction: without the plugin nothing can change and
the answer says so). The baseline has no Mora tools, so every step and figure grader fails there by construction.

Found and not changed:

- In stop-made-by-mora no skill loaded. The tool descriptions alone led Claude to read the review and propose the stop
  correctly, but ad-account-check's description ("audit ... what to fix first ... whether one campaign is worth
  keeping") does not cover "stop this campaign", and neither does any other skill's. The audience cases loaded no
  skill either: no description names "who a campaign reached", though ad-account-check and paid-performance-overview
  now carry that step in their bodies.
- The audience mock is one 30-day, campaign-scoped body: a 90-day call gets 30 days back (audience-linkedin-reached
  said so in its answer), and a call per facet gets the same two facets each time.
- A review for any campaign other than the three with fixtures (the two Meta ones and Search - Generic) errors in the
  mock; no answer was affected in this run.

### Spend

$8.78: the before run $3.48 and the two-arm run $5.30. No picture or video was generated.

## Revision 9 (19 Dec 2026): 0.2.1 descriptions (marketplace 6fb796a)

Merged marketplace 6fb796a (ad-account-check triggers on stop/pause and on who a campaign reached). Three runs each,
single arm: stop-made-by-mora 3/3, pacing-stop-overspend 3/3 (the stop asked on a campaign Mora did not make names
Ads Manager, no proposal), audience-linkedin-reached 2/3 (one judge fail on reached-and-google-gap, votes FAIL FAIL
PASS), linkedin-setup-vs-reached 3/3. Traces kept for one run of stop-made-by-mora, audience-linkedin-reached and
linkedin-setup-vs-reached: each loaded mora-paid-ads:ad-account-check, which none did on 0.2.0. Cost $2.58.

## Revision 10 (19 Dec 2026): 0.2.2 (marketplace 25ba47f)

"Who a campaign reached" now names Google's missing breakdown. audience-linkedin-reached 3/3, single arm. Cost $0.39.
