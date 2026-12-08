# Mora AI - Paid Ads: tools and data

The detail behind the [README](../README.md): every skill and tool, what Claude can propose, and common questions.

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
