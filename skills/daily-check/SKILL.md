---
name: daily-check
description: "This skill should be used when the user asks for a daily or morning check of their Meta, Google and LinkedIn ad accounts in Mora, or asks whether anything is wrong with their ads today. It compares yesterday with the 6 days before it, and flags spend that stopped converting, delivery that stopped, big spend swings and accounts that need reconnecting. It asks no questions, so it is safe to run as a scheduled morning task. Not for a full audit (ad-account-check)."
---

# Daily check

This runs without asking questions, so it works as a scheduled task. If several workspaces exist and none is named, check each one and say so at the top.

## First run

- **Mora AI - Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure.
- **No ad account connected in Mora:** say so in one line with the connect link the tool's note carries (Settings > Connections in Mora), and stop.
- **A 403 asking for ad reporting:** the connection was approved without **Also read ad reporting**. Say in one line that the person reconnects Mora and leaves that line ticked (it only reads), and stop. A scheduled run cannot approve it.
- **Connected, nothing stored yet:** a new, healthy account with no stored days is waiting for its first sync. Say so and stop for that account.
- **A channel missing:** check the connected channels; name the missing one once.

## Steps

1. `get_paid_delivery_status` for the workspace (it lists every connected account). An account with `sync_healthy` false, or with `last_delivery_day` more than two days back while it was spending before, goes first in the answer. Its reconnect link is in `connection_health.reconnect_url` on the next step's result.
2. `get_paid_trend` with `days: 7` and `granularity: "daily"`, per provider. Compare yesterday with the average of the six days before it: spend, clicks, leads and purchases. Yesterday can be a partial day in the account's time zone; say so when it is. LinkedIn purchases are always null; use leads there.
3. Flag, in this order:
   - Spend that kept going while leads or purchases fell to zero for the last three days, on a channel that normally converts. Call it a possible tracking break and suggest the tracking-check skill.
   - A channel that spent the day before and nothing yesterday.
   - Spend more than 50% above or below the 6-day average.
4. Only for a flagged channel, `get_paid_campaign_performance` with `days: 7` and that `provider` to name the campaign behind it. On Meta or Google, `get_paid_change_log` with `days: 2` shows whether a budget or on/off change explains it (Mora does not watch LinkedIn for changes).

If the person is not running this on a schedule yet, offer once: Claude can run this skill every weekday morning as a scheduled task, and it asks nothing mid-run.

## Proposing a change

When the next step is to stop a campaign or switch off one of its ads, and the campaign is one Mora made:

1. Read `get_campaign_review` first. Its `created_by_mora` says whether Mora made the campaign. Quote its figures.
2. Offer once, in plain words: Claude can propose it, the workspace owner or an Admin approves it in Mora, and nothing changes in the ad account before that. A request to do it ("yes", "stop it", "switch it off") is the yes. Do not ask again.
3. Call `propose_campaign_change` with one decision that cites the review's figures by path. Only a stop or a switch-off of one ad is offered; never a rewrite of an ad's words, and never turning anything on.
4. Tell the person what Mora answered. If it was proposed, say it waits for approval in Mora and give the campaign link from the result; say the ad account is unchanged. If it was not proposed, give Mora's reasons in plain words and say the campaign is unchanged. A 403 for the proposal permission is not a failure: follow the mora-paid-setup skill (the person ticks **Propose stopping campaigns and switching off ads**), then try once more.

In a scheduled run nobody is there to say yes: only offer the proposal in the answer and never call the proposal tool. For a budget, a bid, turning anything on, or a campaign Mora did not make, nothing can be changed from here. Name where the person makes it (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).

## What this cannot do

- Change a budget or a bid, turn anything on, or change a campaign Mora did not make. Name where the person makes each change (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).
- Change a campaign Mora made without approval; see Proposing a change.
- Read today: the current day is incomplete, so the latest day read is yesterday.

## Rules

- Each channel and each currency on its own. Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use.
- A null figure is "not reported", never zero. A window Mora has not stored is "not measured".
- A move on fewer than about 10 conversions, or under 1,000 impressions, is noise.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I".

## Answer shape

1. Open with **All clear** or **Needs a look (N)**.
2. **Table:** channel | currency | yesterday's spend | 6-day average | results yesterday (with label) | flag.
3. At most three bullets, each naming the campaign and the figure behind the flag.
4. **Source:** one plain line: Mora's read of the connected ad accounts, yesterday's date, the six days compared against, and the date read.
