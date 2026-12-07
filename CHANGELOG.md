# Changelog

Repository: https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin

## 0.1.0 (2026-12-06)

- First release. Mora for Paid Ads connects to `https://app.mora-marketer.com/api/mcp?profile=paid`, which lists 15 tools, all reads of the Meta, Google and LinkedIn ad accounts connected in Mora, plus a note to Mora's team when an answer looks wrong.
- Ten skills: mora-setup, ad-account-check, paid-performance-overview, wasted-search-spend, what-changed, daily-check, weekly-briefing, budget-pacing, tracking-check and client-portfolio. Each says what to do when no ad account is connected yet, which windows the tools accept, and what it cannot read.
- Two read-only agents for Cowork and Claude Code: paid-account-analyst and portfolio-analyst.
- Split from the `mora` plugin, which keeps ad research and drafts. Nothing in an ad account is changed from Claude.
