# Tools, data and questions

The reference behind the [README](../README.md): every tool the plugin's connection lists, what it sends and fetches, and common questions.

## What Claude can read

The connector address lists 20 tools. Every one reads, apart from the proposal to stop a campaign and the note to Mora's team.

| Tool | What it answers |
| --- | --- |
| `list_workspaces` | Which workspaces (brands or clients) the connection can read |
| `get_paid_delivery_status` | Which ad accounts are connected and which days Mora has stored for each |
| `audit_paid_account` | Mora's account scorecard: data, delivery, conversion signal, Google auction, structure |
| `get_paid_campaign_performance` | Spend, results, cost per result and ROAS per campaign, channel and currency, with the period before |
| `get_paid_trend` | Spend, clicks, leads and purchases by day, week or month |
| `get_creative_performance` | Each ad's figures inside one campaign |
| `get_campaign_review` | One campaign's review from Mora's stored figures: 30 days of readouts, its ads, target and past changes |
| `get_ad_fatigue` | Ads Mora's review marks for fatigue, as a reason to look |
| `get_ad_breakdown_results` | Each Meta ad's opening line and offer beside its results |
| `get_paid_change_log` | Budget and on/off changes on Meta and Google, made in Mora or outside it |
| `get_google_search_terms` | Google search terms by spend, and terms to review |
| `get_conversion_setup` | Conversion tracking set up in each ad account |
| `check_site_tracking` | Which ad tags a public page carries (no ad account needed) |
| `get_revenue_attribution` | Shopify revenue by channel (no ad account needed) |
| `get_paid_audience_delivery` | Who a Meta or LinkedIn campaign reached: age, gender, seniority, industry, job function, company size |
| `get_linkedin_campaign_setup` | How one LinkedIn campaign was built: its targeting and settings as stored |
| `query_ad_insights` | One question asked of Meta or Google directly, for a date range, breakdown or attribution window Mora hasn't stored |
| `refresh_ad_account` | Asks Mora to read a connected ad account again now, so a new campaign shows up (limited to a few reads a day) |
| `propose_campaign_change` | Proposes stopping a campaign or switching off an ad; nothing changes until a workspace owner or admin approves it in Mora |
| `send_mora_feedback` | Sends Mora's team a note when an answer looks wrong |

The server also offers two prompts, `ad_account_check` and `search_terms_review`. Developer details: https://www.mora-marketer.com/developers/mcp

## What it sends and fetches

The plugin is Markdown and JSON. It runs no code on your computer. Everything goes through Mora's server at `app.mora-marketer.com`, signed in with your Mora account over OAuth, and only for the workspaces you approve.

| What                                                          | Where it goes                                                             | When                                              |
| ------------------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------- |
| Each tool call's inputs (workspace, channel, dates, campaign) | Mora's server                                                             | Each time Claude calls a Mora tool                |
| A web address you give, or your workspace's website           | Mora fetches that one public page (`check_site_tracking`)                 | When Claude checks a site's tracking              |
| A note that an answer looked wrong                            | Mora's team (`send_mora_feedback`), with emails and phone numbers removed | Only when you ask Claude to report a wrong answer |
| A question for Meta or Google                                 | Mora asks the ad platform once, with your connected account (`query_ad_insights`) | When the stored figures can't answer it |
| A proposal to stop a campaign or switch off an ad             | Mora, where a workspace owner or admin approves or declines it (`propose_campaign_change`) | Only when you ask for one |

What comes back is your own account's data: campaign figures, search terms, conversion setup, change history and, with a Shopify store connected, revenue by channel. Mora's privacy policy: https://www.mora-marketer.com/legal/privacy-policy

## Questions

**Why don't Mora's numbers match Ads Manager?** Check the same dates and the same level. Meta and Google days follow the ad account's time zone, so the last day can be partial. Each platform counts its own conversions, so the same sale can appear on two platforms; Claude never adds results across channels.

**My accounts use different currencies.** Each stays in its own currency. Mora never converts or adds money across currencies.

**I run ads for several clients.** Give each client its own workspace in Mora and approve the ones Claude may read. Name the client in your question, or Claude asks which one.

**Is the data current?** Mora syncs each connected ad account. Every answer carries its window; a window Mora has not synced reads as "not measured", never zero.
