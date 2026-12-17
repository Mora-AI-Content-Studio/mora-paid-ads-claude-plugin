# Changelog

Repository: https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin

## 0.1.3 (2026-12-17)

- A new skill, plan-a-paid-test, sizes a paid test before money is spent: how many ads and ad sets a daily budget carries, the date the budget has bought about 40 results and a cost can be judged, the stop rule in dollars, and whether to send people to a form or a website. It shows its sums and labels the multiples as practitioner defaults, not the platforms' rules.
- For a campaign already spending it reads `judge_after` from `get_campaign_review`: the day the daily budget has bought about 40 results, and whether the campaign runs more ads than it can feed. It checks `get_conversion_setup` or `check_site_tracking` first, because a campaign with no working conversion has a tracking gap, not a cost to judge.
- `judge_after` needs Mora's server from the 17 Dec 21:05 build or later; before it, the skill works the sums by hand.

## 0.1.2 (2026-12-14)

- Install from Mora AI's plugin marketplace, `Mora-AI-Content-Studio/mora-plugins` (`/plugin install mora-paid-ads@mora-ai`), in Claude Code and the Claude app. The README and the setup skill no longer send people to Claude's directory, which doesn't list this plugin.
- The README links each skill, says to pick this plugin or Mora (which includes these reports), and moves the tool list, what the plugin sends and the questions to `docs/tools-and-data.md`.

## 0.1.1 (2026-12-11)

- The plugin is named Mora AI for Paid Ads, and its author is Mora AI, the publisher of the Mora plugin.
- The listing no longer leads with "read-only". What each skill reads and the setup steps are unchanged.

## 0.1.0 (2026-12-06)

- First release. Mora AI - Paid Ads connects to `https://app.mora-marketer.com/api/mcp?profile=paid`, which lists 15 tools: reads of the Meta, Google and LinkedIn ad accounts connected in Mora, a public page's ad tags, Shopify revenue by channel, and a note to Mora's team when an answer looks wrong. Ad reporting is ticked by default on Mora's sign-in page; the setup skill is named mora-paid-setup so it is not confused with the Mora AI plugin's mora-setup.
- Nine skills: mora-paid-setup, ad-account-check, paid-performance-overview, wasted-search-spend, what-changed, daily-check, budget-pacing, tracking-check and client-portfolio. Each says what to do when no ad account is connected yet, which windows the tools accept, and what it cannot read. The weekly briefing is part of paid-performance-overview: a 7-day ask gets one priority, what is working and what to ignore.
- Within one currency, a spend total across channels may be given once, labelled as a total; money is never added across currencies, and results, conversions and ROAS are never added across channels.
- ad-account-check and budget-pacing read Google impression share: lost to budget means more budget is the lever, lost to rank means it is not. ad-account-check reads tired ads across the five campaigns with the most spend, names each tired ad by its name, keeps data checks out of the three fixes, and reaches the Meta comparison of ads that state an offer, with each ad's opening line quoted, from a plain ask.
- Answers name no field or tool, give a ROAS basis in words, end with one Source line carrying both windows' dates, and list defaults under Open inputs instead of asking first. A missing permission is handled by reconnecting Mora and ticking the line it names.
- Two agents for Cowork and Claude Code, told to only read: paid-account-analyst and portfolio-analyst.
- An eval suite with mocked tools, kept on the `maintenance/evals` branch so the published branch holds only the plugin, `docs/mcp-contract.json`, a marketplace manifest for installing from this repository in Claude Code, and a README table naming all 15 tools.
- Split from the `mora` plugin, which keeps ad research and drafts. Nothing in an ad account is changed from Claude.
