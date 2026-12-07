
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
