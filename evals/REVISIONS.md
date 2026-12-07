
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
