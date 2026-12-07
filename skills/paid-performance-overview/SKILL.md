---
name: paid-performance-overview
description: "This skill should be used when the user asks how their Meta, Google or LinkedIn ads are doing in Mora, how a channel did in the last 7, 30 or 90 days against the period before, how spend, clicks, leads or purchases moved over time, or what Shopify revenue each channel brought in. It reports spend, results, cost per result and ROAS per channel and per currency, using the comparison Mora returns. Not for an audit or tired ads (ad-account-check), Google search terms (wasted-search-spend), or which budget and on/off changes explain a move (what-changed)."
---

# Paid performance overview

The first question most people ask: how are the ads doing. Answer it with one shape: each channel on its own, the window stated, the change against the period before, and one next step tied to the figures.

## First run

- **Mora for Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one in Mora (Settings > Connections, with the right workspace chosen first). Pass the link on. If the person asked what the ads earned and a Shopify store is connected, step 5 still works without an ad account; otherwise stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. Mora's sign-in opens again; the person ticks that line (it only reads) and selects **Allow**, then retry the same call once.
- **Connected, no spend in the window:** read each provider's `delivery_status`. `unknown` or `partial` means Mora has not stored that window: write "not measured", not "no delivery". If it is synced and quiet, say the account delivered nothing in the window and offer `days: 365`.
- **A channel missing:** report the connected channels and name the missing one once.

## Steps

1. `get_paid_campaign_performance` with `compare_to_previous: true`.
   - Window: `days` 7, 30, 90, 180 or 365 (default 30). Any other number snaps to the nearest and the result says so; read back the resolved window. For a calendar period ("last month"), pass `since` and `until` instead, never both. `until` cannot be today.
   - `provider`: the channel the person named, otherwise `all`.
   - Use only the `comparison` block for changes (`comparison.totals` per channel and currency, `comparison.campaigns` per campaign). Never work out a change from two separate calls.
2. Read `time_zone_notes`: Google and Meta days follow the ad account's time zone, so the last day can be partial.
3. Read `connection_health` per provider. An unhealthy connection carries a reconnect link; offer it instead of reporting the gap as zero.
4. For a shape over time, `get_paid_trend` with the same channel and `days` (7, 30, 90, 180 or 365; `granularity` daily, weekly or monthly). Describe only the change the series shows.
5. If the person asks what the ads earned and a Shopify store is connected, `get_revenue_attribution` with `days` (1 to 365) and `attribution_model` `first_touch` or `last_touch`. Name the model: it is Mora's attribution from Shopify orders, not the ad platforms' own count. Each channel appears once per currency; never add `revenue_cents` across currencies. With no store in the workspace, its note says so.
6. If a channel's cost per result jumped, `get_conversion_setup` before calling it weak: no working conversion is a tracking gap.

## What this cannot do

- Organic posts are not read on this connection. Say the overview covers paid alone.
- Who a campaign reached by job title, seniority or company size is not read here. On Meta, the ad-account-check skill reads one campaign's spend by age and placement.
- Nothing is changed in any ad account.

## Rules

- Report each channel and each currency on its own; read `provider_totals` (one row per channel and currency). `totals_by_currency` adds channels together within a currency, so never use it for a per-channel figure. Never add spend across currencies or channels. Different result labels (Leads, Purchases, Landing page clicks) are different units; `leads_total` is the only cross-channel sum the tool gives.
- A null figure is "not reported", never zero.
- Quote `roas_basis` with every ROAS. A Google ROAS on `all_conversions` counts store visits, calls and installs, and reads far higher than purchases alone.
- `cpa` exists only for Conversions, Leads and Purchases results.
- A change on fewer than about 10 conversions, or under 1,000 impressions, is noise; say so.
- Write for the brand, not "I".

## Answer shape

1. **One line:** window (with dates), channels read, and the headline change.
2. **A table per currency:** channel | spend | change | results (with label) | cost per result | ROAS and its basis.
3. **What drove it:** the one or two campaigns behind the change, by name, with spend and results.
4. **One next step**, tied to a figure above. If nothing delivered, the next step is what is missing.
5. **How this was read:** one line per tool call (tool, window, channel).
