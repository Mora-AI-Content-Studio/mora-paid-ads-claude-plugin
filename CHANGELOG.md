# Changelog

Repository: https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin

## Unreleased

- The weekly briefing is now part of paid-performance-overview: a 7-day ask gets one priority, what is working and what to ignore. Nine skills.
- Within one currency, a spend total across channels may be given once, labelled as a total; money is never added across currencies, and results, conversions and ROAS are never added across channels.
- ad-account-check and budget-pacing read Google impression share: lost to budget means more budget is the lever, lost to rank means it is not. ad-account-check reads tired ads across the five campaigns with the most spend, keeps data checks out of the three fixes, and reaches the Meta opening line and offer comparison from a plain ask.
- Answers name no field or tool, give a ROAS basis in words, end with one Source line carrying both windows' dates, and list defaults under Open inputs instead of asking first.
- An eval suite under `evals/` with mocked tools.
- `docs/mcp-contract.json`, a marketplace manifest for installing from this repository in Claude Code, and a README table naming all 15 tools.

## 0.1.0 (2026-12-06)

- First release. Mora for Paid Ads connects to `https://app.mora-marketer.com/api/mcp?profile=paid`, which lists 15 tools: reads of the Meta, Google and LinkedIn ad accounts connected in Mora, a public page's ad tags, Shopify revenue by channel, and a note to Mora's team when an answer looks wrong. Ad reporting is ticked by default on Mora's sign-in page; the setup skill is named mora-paid-setup so it is not confused with the Mora AI plugin's mora-setup.
- Ten skills: mora-paid-setup, ad-account-check, paid-performance-overview, wasted-search-spend, what-changed, daily-check, weekly-briefing, budget-pacing, tracking-check and client-portfolio. Each says what to do when no ad account is connected yet, which windows the tools accept, and what it cannot read.
- Two read-only agents for Cowork and Claude Code: paid-account-analyst and portfolio-analyst.
- Split from the `mora` plugin, which keeps ad research and drafts. Nothing in an ad account is changed from Claude.
