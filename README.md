# Mora for Paid Ads

Ask Claude how your Meta, Google and LinkedIn ads are doing and get an answer with the figures behind it. Mora for Paid Ads reads the ad accounts you connected in Mora (mora-marketer.com): what an account check finds, which Google search terms spent money, which ads Mora's review flags for fatigue, and which budget and on/off changes on Meta and Google were made in Mora or outside it. Money is reported per channel and per currency, never added across them.

Every tool reads, apart from an optional note to Mora's team when an answer looks wrong. Nothing in your ad account is changed from Claude.

## What you can ask

- "Audit my ad account and tell me the three things to fix first."
- "Which Google search terms spent money in the last 30 days without a conversion?"
- "How did Meta do in the last 30 days against the 30 days before?"

Claude answers with your own numbers, one channel and one currency at a time, and says what it could not measure.

## What it needs

- A Mora account. Signing up is free.
- At least one ad account (Meta Ads, Google Ads or LinkedIn Ads) connected in Mora, under **Settings** > **Connections** in the workspace you want read. Mora syncs it; figures appear after the first sync.
- **Also read ad reporting** left ticked on Mora's sign-in screen. It is ticked by default and only reads.

Two reads work before any ad account is connected: which ad tags a public page carries (`check_site_tracking`) and, with a Shopify store connected in Mora, store revenue by channel (`get_revenue_attribution`).

## Install and connect

Install Mora for Paid Ads from Claude's plugin directory. Then open **Customize** > **Plugins** > **Mora for Paid Ads** and select **Connect** under **Connectors**. In Claude Code, run `/mcp` and sign in to the server. Mora's sign-in opens in your browser. With several workspaces, tick the ones Claude may read and select **Continue**; with one, Mora uses it. On **Review access**, leave **Also read ad reporting** ticked. The other lines start unticked and this plugin needs none of them, except **Report answers that look wrong** if you want Claude to be able to tell Mora's team about a wrong answer. Then select **Allow**. No API key or token is pasted anywhere.

The connector address, for adding it by hand:

```text
https://app.mora-marketer.com/api/mcp?profile=paid
```

## Skills

| Skill                     | Run in Claude Code                         | What it does                                                                                                        |
| ------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Setup                     | `/mora-paid-ads:mora-paid-setup`           | Connecting the plugin and an ad account, and a first read                                                           |
| Ad account check          | `/mora-paid-ads:ad-account-check`          | Mora's account scorecard, tired ads and what carries a campaign                                                     |
| Paid performance overview | `/mora-paid-ads:paid-performance-overview` | Spend, results and ROAS per channel and currency, against the period before                                         |
| Wasted search spend       | `/mora-paid-ads:wasted-search-spend`       | Google search terms that spent without converting, and negatives to review (search terms exist only on Google)      |
| What changed              | `/mora-paid-ads:what-changed`              | Budget and on/off changes on Meta and Google, made in Mora or outside it (Mora does not watch LinkedIn for changes) |
| Daily check               | `/mora-paid-ads:daily-check`               | Yesterday against the 6 days before; safe to run as a scheduled task                                                |
| Weekly briefing           | `/mora-paid-ads:weekly-briefing`           | The one thing to fix this week, what is working, what to ignore                                                     |
| Budget pacing             | `/mora-paid-ads:budget-pacing`             | Month-to-date spend against budget, and the month-end projection                                                    |
| Tracking check            | `/mora-paid-ads:tracking-check`            | Pixel and tags on the site, and conversion setup in each account                                                    |
| Client portfolio          | `/mora-paid-ads:client-portfolio`          | One row per client workspace, with the ones that need attention                                                     |

In Cowork and Claude Code the plugin also adds two read-only agents: `paid-account-analyst` (one brand's accounts, in depth) and `portfolio-analyst` (every client workspace). Neither can run commands or edit files.

## What it never does

- Change, pause or switch on a campaign, ad set or ad.
- Change a budget, bid, keyword, negative keyword or audience.
- Spend money or publish anything.
- Add figures across currencies or channels.
- Say who made a change outside Mora: Mora sees that a budget or status changed, not who changed it. LinkedIn is not watched for changes.

It also does not read organic posts or your brand profile, does not check whether a landing page carries an ad's offer, and does not make ads. For ad research and drafts, use the `mora` plugin (Mora AI).

## What it sends and fetches

The plugin is Markdown and JSON. It runs no code on your computer. Everything goes through Mora's server at `app.mora-marketer.com`, signed in with your Mora account over OAuth, and only for the workspaces you approve.

| What                                                          | Where it goes                                                             | When                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| Each tool call's inputs (workspace, channel, dates, campaign) | Mora's server                                                             | Each time Claude calls a Mora tool                |
| A web address you give, or your workspace's website           | Mora fetches that one public page (`check_site_tracking`)                 | When Claude checks a site's tracking              |
| A note that an answer looked wrong                            | Mora's team (`send_mora_feedback`), with emails and phone numbers removed | Only when you ask Claude to report a wrong answer |

What comes back is your own account's data: campaign figures, search terms, conversion setup, change history and, with a Shopify store connected, revenue by channel. Mora's privacy policy: https://www.mora-marketer.com/legal/privacy-policy

## Questions

**Why don't Mora's numbers match Ads Manager?** Check the same dates and the same level. Meta and Google days follow the ad account's time zone, so the last day can be partial. Each platform counts its own conversions, so the same sale can appear on two platforms; Mora never adds them together.

**My accounts use different currencies.** Each stays in its own currency. Mora never converts or adds money across currencies.

**I run ads for several clients.** Give each client its own workspace in Mora and approve the ones Claude may read. Name the client in your question, or Claude asks which one.

**Is the data current?** Mora syncs each connected ad account. Every answer carries its window; a window Mora has not synced reads as "not measured", never zero.

## More

Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora. Support: support@mora-marketer.com. See also [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

This repository (https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin) holds the connector settings, skills and agents. The server runs inside Mora and is not published here. MIT licensed.
