---
name: budget-pacing
description: "This skill should be used when the user asks whether their Meta, Google or LinkedIn ad spend is on track this month, asks for budget pacing, or asks whether an account will overspend or underspend by month end, from the accounts connected to Mora. It reads month-to-date spend per channel and currency, projects the month, and flags accounts heading over or under budget, with any budget changes that explain it. Not for whether the spend is working (ad-account-check, paid-performance-overview)."
---

# Budget pacing

## First run

- **Mora AI for Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected. If the person has a spend export with budgets, offer to work from it, labelled **From what you pasted, not from Mora**.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure. For every client at once, use the client-portfolio skill.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one (Settings > Connections, with the right workspace chosen first). Pass the link on and stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry the same call once.
- **The first day of the month:** no completed day exists yet (`until` cannot be today). Say so, and offer last month's full pacing instead.
- **Connected, no spend this month:** call `get_paid_delivery_status` with the same `since` and `until`. `unknown` or `partial` coverage means "not measured", not "no spend".
- **A channel missing:** pace the connected channels and name the missing one once.

## Budgets

Use the monthly budgets the person gave, per channel and currency. Mora does not hold the person's monthly budget. If they gave none, do not hold the answer: use last month's spend per account as the reference, say so plainly, and list it under **Open inputs** so they can give real budgets.

## Steps

1. `get_paid_campaign_performance` with `since` = the first day of this month and `until` = yesterday (both YYYY-MM-DD, UTC days). Read `provider_totals`, one row per channel and currency (`totals_by_currency` adds channels together, so it cannot pace one account). Read `time_zone_notes`: Google and Meta days follow the account's time zone, so the last day can be partial.
2. With no budget given, the same call with `since` and `until` set to last month's first and last day gives the reference.
3. Days elapsed = the number of days from `since` to `until`, inclusive. Projected month spend = spend to date ÷ days elapsed × days in the month. Flag above 110% or below 90% of budget.
4. For Google, read each campaign's `impression_share` from the same call. Where `constraint` is budget, give the share lost to budget; raising the budget is the lever. Where it is rank, more budget will not help. A null share is "not reported".
5. For a flagged Meta or Google account, `get_paid_change_log` with `days` set to the days elapsed (1 to 90) shows budget or on/off changes this month, which often explain a jump. LinkedIn is not watched for changes; say so for a flagged LinkedIn account.

## What this cannot do

- Change a budget. Name where the person does it (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager). To stop an overspending campaign, `propose_campaign_change` proposes the stop; it happens only after a workspace owner or admin approves it in Mora.
- Know a planned spend shift later in the month. The projection assumes the daily rate so far continues; say so.

## Rules

- Each channel and each currency on its own. Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use.
- A null figure is "not reported", never zero. A window Mora has not stored is "not measured".
- In the first week of a month the projection swings with every day; say so when fewer than 7 days have elapsed.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I".

## Answer shape

1. **One line:** month, days elapsed, and how many accounts are flagged.
2. **Table:** channel | currency | budget (and where it came from) | spent to date | projected month | % of budget | flag.
3. **One line per flagged account** with the likely reason, citing the budget change or the campaign behind the spend, and for Google the share of impressions lost to budget.
4. **Open inputs:** any budget taken from last month's spend instead of from the person.
5. **Source:** one plain line: Mora's read of the connected ad accounts, this month's dates read (and last month's dates when used as the reference), and the date read.
