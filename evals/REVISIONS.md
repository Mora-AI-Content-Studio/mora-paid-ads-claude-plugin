# Eval revisions

Each revision is one full run of the suite with `--runs 1 --ablation none`, Sonnet 5.5 answering and Haiku 5.5
judging. Costs are the runner's list-price estimate.

## Before rev 1: plugin changes from the marketer review (7 Dec)

Applied before the first run, so the suite tests the changed plugin:

- Totals: "Never add spend across currencies. Within one currency, total spend across channels may be given once,
  labelled as a total. Never add results, conversions or ROAS across channels." in every skill and both agents.
- `weekly-briefing` merged into `paid-performance-overview` (nine skills); a 7-day ask uses the weekly shape.
- `ad-account-check` and `budget-pacing` read Google impression share (`constraint` budget or rank, confirmed in
  `contracts.ts` and `tools.ts`).
- `ad-account-check`: tired ads across the account (five campaigns with the most spend), data checks kept out of the
  three fixes, the review covers every campaign on the selected ad accounts (confirmed in
  `src/lib/campaigns/review-agent/load.ts`, `loadReviewInputs`: no created-by-Mora filter), and a trigger for "which
  opening lines or offers do better on my Meta ads".
- A fresh ad as the next step names the ad's opening line and says the new version is made in Mora or with the
  `mora` plugin.
- Answers name no field or tool, give a ROAS basis in words, end with one Source line carrying both windows' dates,
  and list defaults under Open inputs.
- Listing description and example 3 ("Give me a Monday summary of Meta, Google and LinkedIn: what moved, why, and the
  one thing to fix.") in `plugin.json`, README and the setup skill.
- Open, not done: a blended return line (store revenue over total spend). It is unverified that the revenue tool's
  rows sum to all store revenue, so it was left out.

## Rev 1: 20 of 27 passed ($3.29)

| Case                                                 | Cause                                                                                                                                                                                                                                                                                                                 | Change                                                                                                     |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| agency-clients-attention                             | Mock: a case-level mock's `{{file:fixtures/...}}` resolves from the case's own `mocks/<server>/fixtures/`, not the suite's; every call failed with "no such fixture". Plugin: the skill handed off to portfolio-analyst, the agent went to the background, and the first answer was "reading now, I'll send results". | Fixtures moved into the case. `client-portfolio`: run the agent in the foreground and wait for its result. |
| budget-pacing-with-budgets, budget-pacing-no-budgets | Mock: same fixture path fault.                                                                                                                                                                                                                                                                                        | Fixtures moved into each case.                                                                             |
| fatigue-across-account                               | Plugin: the answer found the warning-band ad but could not name it ("I can't see the ad's opening line from this read"); the fatigue read carries only the ad id.                                                                                                                                                     | `ad-account-check` tired-ads step: name each listed ad from `get_creative_performance`.                    |
| meta-vs-previous-30                                  | Grader: the answer gave Meta spend rounded to "$7,783"; the regex required "7,783.13".                                                                                                                                                                                                                                | Regex accepts the rounded figure (`7,?783(\.13)?`).                                                        |
| revenue-no-account                                   | Grader: same rounding (Meta revenue 40,966.56 given as "$40,967"). Passed on a rerun.                                                                                                                                                                                                                                 | Regex accepts `40,?96[67]`.                                                                                |
| currency-total-trap                                  | Judge failed the explanation once; passed on a rerun with the same plugin. No trace kept.                                                                                                                                                                                                                             | None; watched in the three-run pass.                                                                       |
