---
name: client-portfolio
description: "This skill should be used when an agency or a business with several brands asks which clients need attention, asks to check all their clients' ad accounts, or asks which brands will overspend this month, across every Mora workspace they can read. It returns one row per workspace, channel and currency for Meta, Google and LinkedIn, flags the ones that moved, and says why for each flagged one. Not for one brand in depth (ad-account-check, paid-performance-overview)."
---

# Client portfolio

In Cowork and Claude Code, hand this to the portfolio-analyst agent in the foreground and wait for its result before answering; never answer that the read is still running. In chat, follow the steps below.

## First run

- **Mora AI - Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Only one workspace:** say so and run the paid-performance-overview skill's weekly shape for it instead.
- **A workspace with no ad account connected:** put it under **Not read** with the reason, and carry on with the rest. The tool's note carries a connect link; list it beside that workspace.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry once. If a workspace the person expected is missing or refused, it was not ticked for Claude at sign-in; to add it, the person reconnects Mora and ticks it.
- **Connected, no spend in the window:** `unknown` or `partial` coverage from `get_paid_delivery_status` means "not measured", not "no spend". Put a synced, quiet account in the table with its zero spend and no flag.

## Steps

1. `list_workspaces`. Read the ones the person named, otherwise all of them, and say how many.
2. For each workspace, `get_paid_delivery_status` (with that workspace's `workspace_id`). A disconnected or unsynced account goes under **Not read** with the reason.
3. `get_paid_campaign_performance` with the same `workspace_id`, `days: 7` and `compare_to_previous: true` (or `since` = the first of the month and `until` = yesterday for pacing). Build each row from `provider_totals` (one per channel and currency) and its change from `comparison.totals` (also per channel and currency). `totals_by_currency` adds channels together, so never use it for a row.
4. Flag: spend up or down more than 30%; cost per result more than 50% worse than the period before; spend continuing while results fell to zero (often tracking: `get_conversion_setup` for that workspace); for pacing, a projected month above 110% or below 90% of a budget the person gave.
5. Only for a flagged workspace, `get_paid_change_log` (Meta and Google; LinkedIn is not watched; `days` 7 or 30) or `get_paid_trend` (`days` 7 or 30) to say why. At most ten flagged workspaces in depth; list the rest.

## What this cannot do

- Change anything in a client's account. For one client's campaign that Mora made, a stop or a switch-off of an ad can be proposed in a single-workspace conversation (see ad-account-check); the owner or an Admin approves it in Mora. Never send proposals for a whole portfolio at once.
- Compare clients in one currency. Each row keeps its own currency.
- Read changes on LinkedIn; a LinkedIn flag is explained from the trend alone.

## Rules

- Never put one client's figures in another's row. Each channel and currency on its own. Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use.
- A null figure is "not reported", never zero. Under about 10 conversions is noise.
- Never print a field name or a tool name in the answer unless the person asks. Write for the agency, not "I": these rows are forwarded to clients.

## Answer shape

1. **One line:** workspaces read, window (with dates), how many flagged.
2. **Table:** client | channel | currency | spend | change vs period before | main result (with label) | flag.
3. **Two or three sentences per flagged client**, with the figures and the reason found.
4. **Not read:** workspaces with the reason.
5. **Source:** one plain line: Mora's read of the connected ad accounts, the window's dates (and the comparison window's dates when one was read), and the date read.
