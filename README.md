# Mora AI - Paid Ads

[![Mora AI MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.github.Mora-AI-Content-Studio/mora/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Mora-AI-Content-Studio/mora)

Ask Claude how your Meta, Google and LinkedIn ads are doing, and get answers from your own ad accounts.

Each answer gives spend, results, cost per result and ROAS per channel, in each account's own currency, compared with the period before. Claude finds Google search terms that spent without a conversion, ads that have gone stale and budget changes made outside Mora. When a campaign Mora made should stop, Claude proposes it, and nothing changes until a person approves it in Mora.

No API keys to paste. You sign in with your Mora account; signing up is free. MIT licensed.

## What you can ask

| Ask | Skill |
| --- | --- |
| "Audit my ad account and tell me the three things to fix first." | Ad account check |
| "How did Meta, Google and LinkedIn do this month against last month?" | Paid performance overview |
| "Which Google search terms spent money without a conversion?" | Wasted search spend |
| "What budget or on/off changes happened on Meta and Google this week?" | What changed |
| "Anything unusual yesterday?" (safe to run every morning) | Daily check |
| "Will we overspend this month?" | Budget pacing |
| "Which ad tags does my site carry, and is conversion tracking set up?" | Tracking check |
| "Which of my clients needs attention?" | Client portfolio |
| "Stop the Cold Brew Kit campaign, it has spent for weeks with no results." | Proposes the stop for you to approve in Mora |

## Install

In Claude, add **Mora AI - Paid Ads** from the plugin directory, then open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect**.

In Claude Code:

```text
/plugin install mora-paid-ads --marketplace Mora-AI-Content-Studio/mora-paid-ads-claude-plugin
```

Then run `/mcp` and sign in. Connect at least one ad account in Mora under **Settings** > **Connections** first. Leave **Also read ad reporting** ticked on the sign-in screen. Tick **Propose stopping campaigns and switching off ads** only if you want Claude to propose those changes.

## What it sends and fetches

The plugin is Markdown and JSON and runs no code on your computer. Claude sends each question's inputs (workspace, channel, dates, campaign) to Mora's server at `app.mora-marketer.com`, signed in over OAuth, for the workspaces you approve. Mora fetches a public page only when you ask Claude to check a site's tracking. A proposal waits in Mora for the workspace owner or an Admin to approve it. If you ask Claude to report a wrong answer, it sends Mora's team a note with emails and phone numbers removed. Claude never changes a budget, bid, keyword or audience, never turns anything on and never spends money.

Every tool, the full data table and common questions: [docs/tools-and-data.md](docs/tools-and-data.md).

## More

Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora. Support: support@mora-marketer.com. For ad research, briefs and copy, use the `mora` plugin (Mora AI).
