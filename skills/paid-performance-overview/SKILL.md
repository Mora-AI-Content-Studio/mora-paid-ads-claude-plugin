---
name: paid-performance-overview
description: "This skill should be used when the user asks how their Meta, Google or LinkedIn ads are doing in Mora, what they spent on ads in total or for one spend number across channels or currencies, how a channel did in the last 7, 30 or 90 days against the period before, for a weekly briefing or Monday summary, what to focus on this week, how spend, clicks, leads or purchases moved over time, or what Shopify revenue each channel brought in. It reports spend, results, cost per result and ROAS per channel and per currency against the period before; a week's ask gets one priority, what is working and what to ignore. Paid only: organic posts are not read. Not for an audit or tired ads (ad-account-check), Google search terms (wasted-search-spend), or which budget and on/off changes explain a move (what-changed)."
---

# Paid performance overview

The first question most people ask: how are the ads doing. Answer it with one shape: each channel on its own, both windows stated, the change against the period before, and one next step tied to the figures.

## First run

- **Mora AI - Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure. For every client at once, use the client-portfolio skill.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one in Mora (Settings > Connections, with the right workspace chosen first). Pass the link on. If the person asked what the ads earned and a Shopify store is connected, step 5 still works without an ad account; otherwise stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry the same call once. Give no figure until then.
- **Connected, no spend in the window:** read each provider's `delivery_status`. `unknown` or `partial` means Mora has not stored that window: write "not measured", not "no delivery". If it is synced and quiet, say the account delivered nothing in the window and offer a longer window.
- **A channel missing:** report the connected channels and name the missing one once.

## Steps

1. `get_paid_campaign_performance` with `compare_to_previous: true`.
   - Window: `days` 7, 30, 90, 180 or 365 (default 30). "This week", "weekly" or "Monday summary" means `days: 7`. Any other number snaps to the nearest and the result says so; read back the resolved window. For a calendar period ("last month"), pass `since` and `until` instead, never both. `until` cannot be today.
   - `provider`: the channel the person named, otherwise `all`.
   - Use only the `comparison` block for changes (`comparison.totals` per channel and currency, `comparison.campaigns` per campaign, `comparison.window` for the earlier period's dates). Never work out a change from two separate calls.
2. Read `time_zone_notes`: Google and Meta days follow the ad account's time zone, so the last day can be partial.
3. Read `connection_health` per provider. An unhealthy connection carries a reconnect link; offer it instead of reporting the gap as zero.
4. For a shape over time, `get_paid_trend` with the same channel and `days` (7, 30, 90, 180 or 365; `granularity` daily, weekly or monthly). Describe only the change the series shows.
5. If the person asks what the ads earned, or for a weekly briefing, and a Shopify store is connected, `get_revenue_attribution` with the same number of `days` (1 to 365) and `attribution_model` `first_touch` (default) or `last_touch`. Say which model in words: it is Mora's attribution from Shopify orders, not the ad platforms' own count. Each channel appears once per currency; `revenue_cents` is in cents. It has no previous-period figure, so never describe store revenue as rising or falling. With no store in the workspace, its note says so.
6. If a channel's cost per result jumped, or it spent with results falling to zero, `get_conversion_setup` before calling it weak: no working conversion is a tracking gap, not a performance verdict.

## The weekly shape (a 7-day ask)

For "this week", a weekly briefing or a Monday summary, after the steps above look for what a single-channel report misses, and answer in the weekly shape below:

- A channel reporting many purchases while Shopify attributes little revenue to it, or the reverse. That can point at tracking and outranks everything else: call `get_conversion_setup`.
- A channel's share of spend rising faster than its share of results.
- The ad carrying the biggest campaign starting to tire: `get_ad_fatigue` with that campaign's `provider` and `campaign_id`. A band is a reason to look, never a verdict, and its thresholds are not yet checked on Mora's own data; say so. A `status` of `not_reviewed` or `no_bands` means Mora has no fatigue read for that campaign, never that it is healthy: the daily review skips a campaign that is paused with no spend in the window or ended two or more days ago, and a newly connected account has no review until the next daily run. When the next step is a fresh ad, name the tired ad by its name (`get_creative_performance` gives it; on Meta that read carries no wording, so quote an opening line only after reading it from `get_ad_breakdown_results`) and say the new version is made in Mora (app.mora-marketer.com) or with the `mora` plugin.
- Spend that jumped on Meta or Google: `get_paid_change_log` with `days: 7` for budget or on/off changes. Mora does not watch LinkedIn for changes.

## What this cannot do

- Organic posts are not read on this connection. Say the overview covers paid alone.
- Who a campaign reached by job title, seniority or company size is not read here. On Meta, the ad-account-check skill reads one campaign's spend by age and placement.
- Change a budget or a bid, turn anything on, or change a campaign Mora did not make. Name where the person makes each change (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).
- Change a campaign Mora made without approval; see Proposing a change.

## Proposing a change

When the next step is to stop a campaign or switch off one of its ads, and the campaign is one Mora made:

1. Read `get_campaign_review` first. Its `created_by_mora` says whether Mora made the campaign. Quote its figures.
2. Offer once, in plain words: Claude can propose it, the workspace owner or an Admin approves it in Mora, and nothing changes in the ad account before that. A request to do it ("yes", "stop it", "switch it off") is the yes. Do not ask again.
3. Call `propose_campaign_change` with one decision that cites the review's figures by path. Only a stop or a switch-off of one ad is offered; never a rewrite of an ad's words, and never turning anything on.
4. Tell the person what Mora answered. If it was proposed, say it waits for approval in Mora and give the campaign link from the result; say the ad account is unchanged. If it was not proposed, give Mora's reasons in plain words and say the campaign is unchanged. A 403 for the proposal permission is not a failure: follow the mora-paid-setup skill (the person ticks **Propose stopping campaigns and switching off ads**), then try once more.

For a budget, a bid, turning anything on, or a campaign Mora did not make, nothing can be changed from here. Name where the person makes it (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).

## Rules

- Report each channel and each currency on its own; build each channel's row from `provider_totals` (one row per channel and currency). `totals_by_currency` adds channels together within a currency, so never use it for a per-channel figure; its spend may be quoted once as the labelled total for that currency, and its other figures are not quoted.
- Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use. Different result labels (Leads, Purchases, Landing page clicks) are different units.
- A null figure is "not reported", never zero.
- Give the ROAS basis with every ROAS, in words. Google purchases only (`purchase_only`) counts purchases. Google all conversions (`all_conversions`) "counts every Google conversion, including calls, store visits and app installs, not only purchases" and reads far higher than purchases alone. Meta (`purchase_value`) counts the purchase value Meta reports. LinkedIn (`conversion_rule_value`) counts the value the advertiser set on each conversion rule, which is not revenue.
- Cost per result exists only for Conversions, Leads and Purchases results.
- A change on fewer than about 10 conversions, or under 1,000 impressions, is noise; say so.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I": agencies forward these answers.
- Do not hold the answer for inputs that have a default (window, channel). Answer, then list each default used under **Open inputs**.

## Answer shape

For a window of 30 days or more, or a named channel:

1. **One line:** channels read and the headline change.
2. **A table per currency:** channel | spend | change | results (with label) | cost per result | ROAS and its basis.
3. **What drove it:** the one or two campaigns behind the change, by name, with spend and results.
4. **One next step**, tied to a figure above, and where the person makes it (or, for a campaign Mora made that should stop, an offer to propose it). If nothing delivered, the next step is what is missing.
5. **Open inputs**, if any default was used.
6. **Source:** one plain line: Mora's read of the connected ad accounts (and Shopify, when used), the window's dates, the comparison window's dates, and the date read.

For a 7-day ask (the weekly shape):

1. **The one priority this week:** the single change with the most effect, the figures behind it (channel, currency, spend, cost per result, change against the week before) and where the person makes it.
2. **What is working:** two or three things to keep, each with its figure.
3. **What to ignore:** moves that look alarming but are noise (under about 10 conversions) or explained by a budget change.
4. **Not measured:** channels or windows Mora has not stored.
5. **Open inputs**, if any default was used.
6. **Source:** the same one plain line, with this week's dates and the week before's dates.
