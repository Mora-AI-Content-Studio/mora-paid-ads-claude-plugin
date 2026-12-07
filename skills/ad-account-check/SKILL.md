---
name: ad-account-check
description: "This skill should be used when the user asks to audit a Meta, Google or LinkedIn ad account connected to Mora, or asks what to fix first in it, which ads are tired, why a campaign's cost per result went up, or whether one campaign is worth keeping. It runs Mora's account scorecard, then reads one campaign in depth: its review, ad fatigue, which ads carry it, and whether conversions are tracked. Not for a quick read of how the ads did in a window (paid-performance-overview), Google search terms (wasted-search-spend), or recent budget and on/off changes (what-changed)."
---

# Ad account check

## First run

- **Mora for Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one in Mora (Settings > Connections, with the right workspace chosen first). Pass the link on and stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. Mora's sign-in opens again; the person ticks that line (it only reads) and selects **Allow**, then retry the same call once.
- **Connected, no spend in the window:** before saying "no delivery", call `get_paid_delivery_status` with `since` and `until`. A `window_coverage` of `unknown` or `partial` means "not measured". If the account is synced and quiet, say so and offer `days: 365`.
- **A channel missing:** check the channels that are connected and name the missing one once.

## Whole account

1. `audit_paid_account` with `days` 30 (it accepts 7, 30, 90, 180 or 365), for each connected `provider` in turn or `all`.
2. Report each check's status, finding and evidence as given. List `manual` checks as things the person checks, with where. Present `nextTests` as ideas, not verdicts.
3. For "the three things to fix first", rank `critical` before `warning`, then by the spend the evidence names. Skip `healthy` checks.

## One campaign

1. Find it with `get_paid_campaign_performance` (`days` 30, or `since`/`until` for an exact period). Note its `campaign_id` and `provider`.
2. `get_campaign_review` with `provider`, `campaign_id` and `workspace_id` (all three required; the workspace from `list_workspaces`). It carries 30 days of daily readouts, its ads, target and past changes, `created_by_mora`, and on Meta the bid event and spend by age and placement (`delivery_signals`). Ignore its `how_to_propose` field: proposing a change is not possible on this connection. If it answers that Mora has no review for this campaign, that is not a sign the campaign is healthy: Mora's daily review may not have reached it, and whether that review covers campaigns made outside Mora is not confirmed. Say "not reviewed by Mora" and go on to steps 4 and 5.
3. **Tired ads:** `get_ad_fatigue` with the same `provider` and `campaign_id`. Read `status` first: `not_reviewed` (no stored review) and `no_bands` (reviewed, but no band kept) both mean "no fatigue read", never healthy. In a `reviewed` answer, `too_early` is not a band. A band is a reason to look, never a verdict: `thresholds_validated` is false, so say the thresholds are not yet checked on Mora's own data, and quote the frequency and `review_sentence` behind each band.
4. **Which ads carry it:** `get_creative_performance` with `provider` and the campaign. On Meta, the only channel whose ad wording Mora reads, `get_ad_breakdown_results` (`days` 1 to 90) sets each ad's opening line and offer beside its results; quote its `state` and rank no further than it does.
5. **How cost moved:** `get_paid_trend` for that provider (`days` 7, 30, 90, 180 or 365). Describe only the change the series shows.
6. **Budget or on/off changes:** `get_paid_change_log` (`days` 1 to 90). Meta and Google only; Mora does not watch LinkedIn for changes.

## Tracking before verdicts

Before calling a campaign weak on conversions, call `get_conversion_setup`. No working conversion is a tracking gap, not a performance verdict. The tracking-check skill covers the site's tags.

## What this cannot do

- Change anything. Name where the person makes each change (Ads Manager, Google Ads, Campaign Manager).
- Say who a campaign reached by job title, seniority or company size, or read a LinkedIn campaign's targeting setup.
- Judge how an ad looks.

## Rules

- Report each channel and each currency on its own. Never add spend across currencies or channels, or add different result types.
- A null figure is "not reported", never zero. Quote `roas_basis` with every ROAS.
- A change on fewer than about 10 conversions, or under 1,000 impressions, is noise; say so. A campaign in the platform's learning phase is not failing yet.
- Write for the brand, not "I": agencies forward these answers.

## Answer shape

1. **The verdict** in one or two sentences, with the window and channels read.
2. **What to fix first**, at most three items. Each: channel, the check or campaign, the figure behind it (spend in its own currency, cost per result, conversions, frequency or fatigue band), and where the person makes the change.
3. **Not measured or not reported**, one line per gap.
4. **How this was read:** one line per tool call (tool, window, channel).
