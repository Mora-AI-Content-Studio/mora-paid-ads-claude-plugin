---
name: weekly-briefing
description: "This skill should be used when the user asks for a weekly briefing or Monday summary of their paid ads in Mora, or asks what to focus on this week across Meta, Google and LinkedIn. It compares the last 7 days with the 7 before, and names the one thing to fix this week, what is working and what to ignore, with Shopify revenue by channel when a store is connected. Paid only: organic posts are not read on this connection. Not for a deep dive into one campaign (ad-account-check)."
---

# Weekly briefing

## First run

- **No Mora tools in this chat:** the connector is not connected. Say so in one line: open **Customize** > **Plugins** > **Mora for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure. For every client at once, use the client-portfolio skill.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one (Settings > Connections, with the right workspace chosen first). Pass the link on and stop.
- **A request for ad-reporting approval:** Mora needs the person to approve ad reporting, which only reads. Once they approve, retry the same call once.
- **Connected, no spend this week:** read each provider's `delivery_status`. `unknown` or `partial` means "not measured". A synced, quiet account: say it delivered nothing this week and offer the paid-performance-overview skill for a longer window.
- **A channel missing:** brief on the connected channels; name the missing one once.

## Steps

1. `get_paid_campaign_performance` with `days: 7` and `compare_to_previous: true`. Use only the `comparison` it returns for week-on-week changes.
2. If a Shopify store is connected, `get_revenue_attribution` with `days: 7`, and name the attribution model (`first_touch` by default).
3. Look for what a single-channel report misses:
   - Results rising on a channel while Shopify revenue or leads stay flat, or the reverse. That points at tracking and outranks everything else: call `get_conversion_setup`.
   - A channel's share of spend rising faster than its share of results.
   - The ad carrying the biggest campaign starting to tire: `get_ad_fatigue` with that campaign's `provider` and `campaign_id`. A band is a reason to look, never a verdict; `not_reviewed` is not healthy.
4. If spend jumped on Meta or Google, `get_paid_change_log` with `days: 7` for budget or on/off changes. Mora does not watch LinkedIn for changes.

## What this cannot do

- Read organic posts. Say the briefing covers paid ads alone.
- Change anything. Name where the person makes each change.
- Compare a week with a week other than the one before. For another period, use the paid-performance-overview skill with `since` and `until`.

## Rules

- Each channel and each currency on its own. Never add spend across currencies or channels, or add different result types.
- A null figure is "not reported", never zero. Quote `roas_basis` with every ROAS.
- A move on fewer than about 10 conversions, or under 1,000 impressions, is noise.
- Write for the brand, not "I": agencies forward these.

## Answer shape

1. **The one priority this week:** the single change with the most effect, the figures behind it (channel, currency, spend, cost per result, change against last week) and where the person makes it.
2. **What is working:** two or three things to keep, each with its figure.
3. **What to ignore:** moves that look alarming but are noise (under about 10 conversions) or explained by a change log row.
4. **Not measured:** channels or windows Mora has not stored.
5. **How this was read:** one line per tool call.
