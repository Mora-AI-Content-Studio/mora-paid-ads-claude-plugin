# Mora AI - Paid Ads

Ask how your Meta, Google and LinkedIn ads did this week or this month and get each channel's spend, results, cost per result and ROAS against the period before, in its own currency. It finds Google search terms that spent without a conversion, Google campaigns held back by budget, and budget or on/off changes on Meta and Google, and sets each Meta ad's opening line and offer beside its results. Claude can also propose stopping a campaign Mora made or switching off one of its ads; a person approves it in Mora before anything changes in your ad account. Money is never added across currencies.

Most tools read. Two do more: one proposes a campaign change for a person to approve in Mora, and one sends an optional note to Mora's team when an answer looks wrong. Claude never changes your ad account on its own.

## What you can ask

- "Audit my ad account and tell me the three things to fix first."
- "Which Google search terms spent money in the last 30 days without a conversion?"
- "Give me a Monday summary of Meta, Google and LinkedIn: what moved, why, and the one thing to fix."
- "Stop the Cold Brew Kit campaign on Meta, it has spent for weeks with no results." (a campaign Mora made; Claude reads its review first and proposes the stop for you to approve in Mora)

Claude answers with your own numbers, one channel and one currency at a time, and says what it could not measure.

## What it needs

- A Mora account. Signing up is free.
- At least one ad account (Meta Ads, Google Ads or LinkedIn Ads) connected in Mora, under **Settings** > **Connections** in the workspace you want read. Mora syncs it; figures appear after the first sync.
- **Also read ad reporting** left ticked on Mora's sign-in screen. It is ticked by default and only reads.
- To propose changes, **Propose stopping campaigns and switching off ads** ticked on the same screen. It is unticked by default; tick it only if you want Claude to be able to propose a stop or a switch-off. Only a workspace owner or an Admin can use it.

Two reads work before any ad account is connected: which ad tags a public page carries (`check_site_tracking`) and, with a Shopify store connected in Mora, store revenue by channel (`get_revenue_attribution`).

## Install and connect

Install Mora AI - Paid Ads from Claude's plugin directory. Then open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors**. In Claude Code, run `/mcp` and sign in to the server. Mora's sign-in opens in your browser. With several workspaces, tick the ones Claude may read and select **Continue**; with one, Mora uses it. On **Review access**, leave **Also read ad reporting** ticked. The other lines start unticked. This plugin uses two of them, and only when you want them: **Propose stopping campaigns and switching off ads**, so Claude can propose those changes for you to approve in Mora, and **Report answers that look wrong**, so Claude can tell Mora's team about a wrong answer. Then select **Allow**. No API key or token is pasted anywhere.

In Claude Code you can also install it from this repository:

```text
claude plugin marketplace add https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin
claude plugin install mora-paid-ads
```

On Claude Code 2.1.275 or later, one line in a session does both:

```text
/plugin install mora-paid-ads --marketplace Mora-AI-Content-Studio/mora-paid-ads-claude-plugin
```

The connector address, for adding it by hand:

```text
https://app.mora-marketer.com/api/mcp?profile=paid
```

## Tools

The connector address lists 17 tools. Every one reads, apart from the proposal tool and the note to Mora's team.

| Tool | What it answers |
| --- | --- |
| `list_workspaces` | Which workspaces (brands or clients) the connection can read |
| `get_paid_delivery_status` | Which ad accounts are connected and which days Mora has stored for each |
| `audit_paid_account` | Mora's account scorecard: data, delivery, conversion signal, Google auction, structure |
| `get_paid_campaign_performance` | Spend, results, cost per result and ROAS per campaign, channel and currency, with the period before |
| `get_paid_trend` | Spend, clicks, leads and purchases by day, week or month |
| `get_creative_performance` | Each ad's figures inside one campaign |
| `get_campaign_review` | One campaign's review from Mora's stored figures: 30 days of readouts, its ads, target and past changes |
| `propose_campaign_change` | Proposes stopping a campaign Mora made or switching one of its ads off, for a person to approve in Mora; also records a hold, or that tracking comes first |
| `get_ad_iteration_diagnosis` | Why an ad Mora made is not working: a weak hook or offer, a landing page problem, or an ad to leave alone |
| `get_ad_fatigue` | Ads Mora's review marks for fatigue, as a reason to look |
| `get_ad_breakdown_results` | Each Meta ad's opening line and offer beside its results |
| `get_paid_change_log` | Budget and on/off changes on Meta and Google, made in Mora or outside it |
| `get_google_search_terms` | Google search terms by spend, and terms to review |
| `get_conversion_setup` | Conversion tracking set up in each ad account |
| `check_site_tracking` | Which ad tags a public page carries (no ad account needed) |
| `get_revenue_attribution` | Shopify revenue by channel (no ad account needed) |
| `send_mora_feedback` | Sends Mora's team a note when an answer looks wrong |

The server also offers two prompts, `ad_account_check` and `search_terms_review`. Developer details: https://www.mora-marketer.com/developers/mcp

## Skills

| Skill                     | Run in Claude Code                         | What it does                                                                                                        |
| ------------------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Setup                     | `/mora-paid-ads:mora-paid-setup`           | Connecting the plugin and an ad account, and a first read                                                           |
| Ad account check          | `/mora-paid-ads:ad-account-check`          | Mora's account scorecard, tired ads, Google campaigns held back by budget, and whether Meta ads that state an offer do better |
| Paid performance overview | `/mora-paid-ads:paid-performance-overview` | Spend, results and ROAS per channel and currency against the period before; a weekly summary with one priority      |
| Wasted search spend       | `/mora-paid-ads:wasted-search-spend`       | Google search terms that spent without converting, and negatives to review (search terms exist only on Google)      |
| What changed              | `/mora-paid-ads:what-changed`              | Budget and on/off changes on Meta and Google, made in Mora or outside it (Mora does not watch LinkedIn for changes) |
| Daily check               | `/mora-paid-ads:daily-check`               | Yesterday against the 6 days before; safe to run as a scheduled task                                                |
| Budget pacing             | `/mora-paid-ads:budget-pacing`             | Month-to-date spend against budget, and the month-end projection                                                    |
| Tracking check            | `/mora-paid-ads:tracking-check`            | Pixel and tags on the site, and conversion setup in each account                                                    |
| Client portfolio          | `/mora-paid-ads:client-portfolio`          | One row per client workspace, with the ones that need attention                                                     |

In Cowork and Claude Code the plugin also adds two agents: `paid-account-analyst` (one brand's accounts, in depth) and `portfolio-analyst` (every client workspace). Neither can run commands or edit files. They analyse and recommend; they do not send proposals. Claude's main conversation does that, with your say-so.

## Changes Claude can propose

Claude can propose two changes, and only for a campaign Mora made:

- Stop the campaign.
- Switch one of its ads off.

It can also record a hold, or that fixing tracking comes first. Claude reads the campaign's review first and quotes its figures. Mora checks every figure, runs its own second check on a stop or a switch-off, and holds a proposal the evidence does not carry. The proposal then waits on the campaign's page in Mora. Nothing changes in your ad account until the workspace owner or an Admin approves it in Mora. Claude gives you the link. Mora reviews one campaign once a day for a connected assistant.

Claude cannot change a budget or a bid, turn anything on, rewrite an ad's words, or change a campaign Mora did not make. For those, it says where to make the change: Meta Ads Manager, Google Ads or LinkedIn Campaign Manager.

## What it never does

- Change anything in your ad account by itself. A stop or a switch-off happens only after a person approves it in Mora.
- Turn on a campaign, ad set or ad.
- Change a budget, bid, keyword, negative keyword or audience.
- Spend money or publish anything.
- Add money across currencies, or add results, conversions or ROAS across channels. Within one currency, a total of spend across channels is given once and labelled as a total.
- Say who made a change outside Mora: Mora sees that a budget or status changed, not who changed it. LinkedIn is not watched for changes.

It also does not read organic posts or your brand profile, does not check whether a landing page carries an ad's offer, and does not make ads. For ad research and drafts, use the `mora` plugin (Mora AI).

## What it sends and fetches

The plugin is Markdown and JSON. It runs no code on your computer. Everything goes through Mora's server at `app.mora-marketer.com`, signed in with your Mora account over OAuth, and only for the workspaces you approve.

| What                                                          | Where it goes                                                             | When                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| Each tool call's inputs (workspace, channel, dates, campaign) | Mora's server                                                             | Each time Claude calls a Mora tool                |
| A web address you give, or your workspace's website           | Mora fetches that one public page (`check_site_tracking`)                 | When Claude checks a site's tracking              |
| A proposal to stop a campaign or switch off an ad | Mora (`propose_campaign_change`), where it waits for the owner or an Admin to approve it | Only when you ask Claude to propose it |
| A note that an answer looked wrong                            | Mora's team (`send_mora_feedback`), with emails and phone numbers removed | Only when you ask Claude to report a wrong answer |

What comes back is your own account's data: campaign figures, search terms, conversion setup, change history and, with a Shopify store connected, revenue by channel. Mora's privacy policy: https://www.mora-marketer.com/legal/privacy-policy

## Questions

**Why don't Mora's numbers match Ads Manager?** Check the same dates and the same level. Meta and Google days follow the ad account's time zone, so the last day can be partial. Each platform counts its own conversions, so the same sale can appear on two platforms; Claude never adds results across channels.

**My accounts use different currencies.** Each stays in its own currency. Mora never converts or adds money across currencies.

**I run ads for several clients.** Give each client its own workspace in Mora and approve the ones Claude may read. Name the client in your question, or Claude asks which one.

**Is the data current?** Mora syncs each connected ad account. Every answer carries its window; a window Mora has not synced reads as "not measured", never zero.

## More

Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora. Support: support@mora-marketer.com. See also [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [CHANGELOG.md](CHANGELOG.md).

This repository (https://github.com/Mora-AI-Content-Studio/mora-paid-ads-claude-plugin) holds the connector settings, skills and agents. The server runs inside Mora and is not published here. MIT licensed.
