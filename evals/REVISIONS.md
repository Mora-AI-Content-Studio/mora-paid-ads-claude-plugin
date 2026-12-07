
## Rev 3: 27 of 27 passed ($3.52)

No failure. Reading the passing agency trace found two mock faults, both fixed after the run:

- The agency case had no per-workspace mock for the daily trend, so a trend read for Saltmarsh Skincare returned
  Fernhill Coffee's figures. Claude noticed, said so and discarded them, which is the right behaviour, but the mock
  was wrong. The case now answers the trend per workspace.
- Saltmarsh's and Brightwell's previous week repeated this week's impressions and clicks, which Claude flagged as a
  data quirk. The previous week now has its own figures.
