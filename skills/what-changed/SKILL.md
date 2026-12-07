---
name: what-changed
description: "This skill should be used when the user asks what changed in their Meta or Google ad account, who changed a budget, why spend jumped or dropped, or what was switched on or off recently. It reads the budget and on/off changes Mora's watch saw, each marked as made in Mora or outside it, and lines them up with the spend move they may explain. Meta and Google only: Mora does not watch LinkedIn for changes. Not for how the ads performed in a window (paid-performance-overview) or an account audit (ad-account-check)."
---

# What changed

## First run

- **Mora AI - Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure.
- **No Meta or Google account connected in Mora:** the tool's note carries a link to connect one (Settings > Connections, with the right workspace chosen first). Pass the link on and stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry the same call once.
- **An empty change list:** read `watched_since` per account. When it is null, Mora has not started watching that account, so an empty list proves nothing; say that, not "nothing changed". The watch starts after an account is connected, so a new account has no history yet.
- **Only LinkedIn connected:** say Mora does not watch LinkedIn for budget or on/off changes, and offer the spend trend instead (step 3).

## Steps

1. `get_paid_change_log` with `days` 1 to 90 (default 30), `provider` `all`, `meta-ads` or `google-ads`, and `limit` up to 200. Rows come newest first.
2. For each change, report the campaign or ad set, before and after in the provider's own unit and the account's currency, when it happened (between which two syncs), and `made_by`: `mora` (a Mora command explains it) or `outside_mora` (changed in the ad tool or another app). Quote the row's own sentence.
3. To tie a change to a spend move, `get_paid_trend` for the same channel with `days` 7 or 30 and `granularity` `daily`, and say whether spend moved after the change. Describe only what the series shows; a change and a move on the same days are a likely reason, not proof.
4. If the person asks how the period compared overall, `get_paid_campaign_performance` with `compare_to_previous: true` and the same channel, and use only its `comparison`.

## What this cannot do

- Say who made an outside change. Mora reads that it changed, not who changed it (`not_covered` says so). Name the ad tool's own history (Meta's activity history, Google Ads change history) as the place to find the person.
- See bid, targeting or ad edits. Only daily budgets and on/off status are watched.
- See LinkedIn changes. LinkedIn is not watched.
- See anything before `watched_since`.
- Undo or make a change to a budget, or turn anything on. Name where the person does it (Meta Ads Manager, Google Ads).
- Change a campaign Mora made without approval; see Proposing a change.

## Proposing a change

When the next step is to stop a campaign or switch off one of its ads, and the campaign is one Mora made:

1. Read `get_campaign_review` first. Its `created_by_mora` says whether Mora made the campaign. Quote its figures.
2. Offer once, in plain words: Claude can propose it, the workspace owner or an Admin approves it in Mora, and nothing changes in the ad account before that. A request to do it ("yes", "stop it", "switch it off") is the yes. Do not ask again.
3. Call `propose_campaign_change` with one decision that cites the review's figures by path. Only a stop or a switch-off of one ad is offered; never a rewrite of an ad's words, and never turning anything on.
4. Tell the person what Mora answered. If it was proposed, say it waits for approval in Mora and give the campaign link from the result; say the ad account is unchanged. If it was not proposed, give Mora's reasons in plain words and say the campaign is unchanged. A 403 for the proposal permission is not a failure: follow the mora-paid-setup skill (the person ticks **Propose stopping campaigns and switching off ads**), then try once more.

If a change that Mora saw was a switch-on or a budget raise that the person now wants undone, that is not offered: name where to undo it. For a budget, a bid, turning anything on, or a campaign Mora did not make, nothing can be changed from here. Name where the person makes it (Meta Ads Manager, Google Ads).

## Rules

- Each channel and each currency on its own. Budgets are never added across rows or currencies.
- A null figure is "not reported", never zero.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I": agencies forward these answers.

## Answer shape

1. **One line:** window, channels read, how many changes, how many made in Mora and how many outside it, and since when each account is watched.
2. **Changes, newest first:** date | channel | campaign or ad set | what changed (before and after, with currency) | made in Mora or outside.
3. **What it explains:** one or two sentences tying a change to a spend move, with the daily spend figures before and after.
4. **Not covered:** LinkedIn, bids, targeting and ad edits, who made outside changes, and any account not yet watched.
5. **Source:** one plain line: Mora's read of the connected ad accounts, the window's dates (and the comparison window's dates when one was read), and the date read.
