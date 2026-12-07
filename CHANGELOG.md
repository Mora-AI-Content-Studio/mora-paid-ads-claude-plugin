# Changelog

Repository: https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin

## 0.2.0 (2026-12-07)

- Claude can now propose stopping a campaign Mora made, or switching off one of its ads, and can record a hold or that fixing tracking comes first. The proposal waits in Mora until the workspace owner or an Admin approves it, and nothing in the ad account changes before then. It needs its own line on Mora's sign-in page, **Propose stopping campaigns and switching off ads**, which is unticked by default. A budget or a bid cannot be changed, nothing is turned on, ad copy is not rewritten and a campaign Mora did not make cannot be changed from Claude.
- A new read for ads Mora made: why an ad is not working (a weak hook or offer, a landing page problem, an ad to leave alone, or too early to tell). The connector address now lists 17 tools.
- The plugin no longer calls itself read-only. The README, the manifest and the skills say what can be proposed and what cannot. ad-account-check, paid-performance-overview, what-changed, daily-check and budget-pacing offer a proposal once, with the campaign review's figures, when the next step is to stop a campaign Mora made. mora-paid-setup explains the new sign-in line and what to do when it is missing. The two agents recommend a proposal but never send one.

## 0.1.0 (2026-12-06)

- First release. Mora AI - Paid Ads connects to `https://app.mora-marketer.com/api/mcp?profile=paid`, which lists 15 tools: reads of the Meta, Google and LinkedIn ad accounts connected in Mora, a public page's ad tags, Shopify revenue by channel, and a note to Mora's team when an answer looks wrong. Ad reporting is ticked by default on Mora's sign-in page; the setup skill is named mora-paid-setup so it is not confused with the Mora AI plugin's mora-setup.
- Nine skills: mora-paid-setup, ad-account-check, paid-performance-overview, wasted-search-spend, what-changed, daily-check, budget-pacing, tracking-check and client-portfolio. Each says what to do when no ad account is connected yet, which windows the tools accept, and what it cannot read. The weekly briefing is part of paid-performance-overview: a 7-day ask gets one priority, what is working and what to ignore.
- Within one currency, a spend total across channels may be given once, labelled as a total; money is never added across currencies, and results, conversions and ROAS are never added across channels.
- ad-account-check and budget-pacing read Google impression share: lost to budget means more budget is the lever, lost to rank means it is not. ad-account-check reads tired ads across the five campaigns with the most spend, names each tired ad by its name, keeps data checks out of the three fixes, and reaches the Meta comparison of ads that state an offer, with each ad's opening line quoted, from a plain ask.
- Answers name no field or tool, give a ROAS basis in words, end with one Source line carrying both windows' dates, and list defaults under Open inputs instead of asking first. A missing permission is handled by reconnecting Mora and ticking the line it names.
- Two agents for Cowork and Claude Code, told to only read: paid-account-analyst and portfolio-analyst.
- An eval suite with mocked tools, kept on the `maintenance/evals` branch so the published branch holds only the plugin, `docs/mcp-contract.json`, a marketplace manifest for installing from this repository in Claude Code, and a README table naming all 15 tools.
- Split from the `mora` plugin, which keeps ad research and drafts. Nothing in an ad account is changed from Claude.
