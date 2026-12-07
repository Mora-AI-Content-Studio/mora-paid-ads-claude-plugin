---
name: ad-account-check
description: "This skill should be used when the user asks to audit a Meta, Google or LinkedIn ad account connected to Mora, or asks what to fix first in it, which ads are tired, which Google campaigns are held back by budget, whether their Meta ads that state an offer do better (with each ad's opening line quoted), why a campaign's cost per result went up, or whether one campaign is worth keeping. It runs Mora's account scorecard, then reads one campaign in depth: its review, ad fatigue, which ads carry it, and whether conversions are tracked. Not for a quick read of how the ads did in a window (paid-performance-overview), Google search terms (wasted-search-spend), or recent budget and on/off changes (what-changed)."
---

# Ad account check

## First run

- **Mora AI - Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure.
- **No ad account connected in Mora:** the tool's note carries a link per channel to connect one in Mora (Settings > Connections, with the right workspace chosen first). Pass the link on and stop.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry the same call once.
- **Connected, no spend in the window:** before saying "no delivery", call `get_paid_delivery_status` with `since` and `until`. A `window_coverage` of `unknown` or `partial` means "not measured". If the account is synced and quiet, say so and offer `days: 365`.
- **A channel missing:** check the channels that are connected and name the missing one once.

## Whole account

1. `audit_paid_account` with `days` 30 (it accepts 7, 30, 90, 180 or 365), for each connected `provider` in turn or `all`.
2. Report each check's status, finding and evidence as given. List `manual` checks as things the person checks, with where. Present `nextTests` as ideas, not verdicts.
3. For "the three things to fix first", rank `critical` before `warning`, then by the spend the evidence names. Skip `healthy` checks. Data checks (sync freshness and coverage) are Mora's side, not fixes in the ad account. List them under **Not measured**, never among the three fixes.
4. **Google held back by budget:** `get_paid_campaign_performance` with `provider: "google-ads"`. For Google, read each campaign's `impression_share`. Where `constraint` is budget, give the share lost to budget; raising the budget is the lever. Where it is rank, more budget will not help: the lever is the ad, keywords or bid. A null share is "not reported".
5. **Tired ads across the account:** with no campaign named, call `get_paid_campaign_performance` with `provider: "all"` and `days` 30, take the five campaigns with the most spend, read `get_ad_fatigue` for each and list only ads in a `warning` band or worse. Name each listed ad: `get_creative_performance` for its campaign gives the ad's name (the band carries only its id). On Meta that read gives the name and status only, no wording; quote a Meta ad's opening line only after reading it from `get_ad_breakdown_results`. A `status` of `not_reviewed` means no fatigue read, never healthy: Mora's daily review skips a campaign that is paused with no spend in the window or ended two or more days ago, and a newly connected account has no review until the next daily run.

## One campaign

1. Find it with `get_paid_campaign_performance` (`days` 30, or `since`/`until` for an exact period). Note its `campaign_id` and `provider`.
2. `get_campaign_review` with `provider`, `campaign_id` and `workspace_id` (all three required; the workspace from `list_workspaces`). It carries 30 days of daily readouts, its ads, target and past changes, `created_by_mora`, and on Meta the bid event and spend by age and placement (`delivery_signals`). It is built when asked, from the campaign's stored figures, so it does not wait for the daily review. If it answers that Mora has no review for this campaign, the campaign is not on an ad account selected for this workspace, is not stored in Mora, or belongs to another workspace. That is not a sign the campaign is healthy: say Mora holds no review of it in this workspace, check the workspace and campaign, and go on to steps 4 and 5.
3. **Tired ads:** `get_ad_fatigue` with the same `provider` and `campaign_id`. Read `status` first: `not_reviewed` (no stored review) and `no_bands` (reviewed, but no band kept) both mean "no fatigue read", never healthy. In a `reviewed` answer, `too_early` is not a band. A band is a reason to look, never a verdict: `thresholds_validated` is false, so say the thresholds are not yet checked on Mora's own data, and quote the frequency and the review's sentence behind each band.
4. **Which ads carry it:** `get_creative_performance` with `provider` and the campaign.
5. **Whether ads that state an offer do better (Meta):** `get_ad_breakdown_results` (`days` 1 to 90) sets each Meta ad's opening line and whether it states an offer beside its results. It compares one thing, whether an ad states an offer, inside one ad set; opening lines are quoted, not compared. Quote its sentences and figures, and rank no further than its `state` does; the answer is often "too early". It describes what happened, not why: never offer a reason one ad did better, not even one labelled as a guess. Google and LinkedIn wording is not read.
6. **How cost moved:** `get_paid_trend` for that provider (`days` 7, 30, 90, 180 or 365). Describe only the change the series shows.
7. **Why an ad Mora made is not working:** `get_ad_iteration_diagnosis` with that ad's `createdBy.commandId` from the review's ads (only an ad Mora made has one; for any other ad it says so, and the figures come from `get_creative_performance` and `get_ad_fatigue`). It says whether the likely problem is the hook or offer (try a new concept), the landing page after the click (new copy would not help), or nothing (the ad is converting, leave it alone), or that it is too early. Quote its reason and figures, and say it is a starting point, not a guarantee.
8. **Budget or on/off changes:** `get_paid_change_log` (`days` 1 to 90). Meta and Google only; Mora does not watch LinkedIn for changes.

When the next step is a fresh ad (an ad in a fatigue band, a stopped campaign), name the ad by its name (quote its opening line only if `get_ad_breakdown_results` returned it) and say the new version is made in Mora (app.mora-marketer.com) or with the `mora` plugin.

## Proposing a change

When the next step is to stop a campaign or switch off one of its ads, and the campaign is one Mora made:

1. Read `get_campaign_review` first. Its `created_by_mora` says whether Mora made the campaign. Quote its figures.
2. Offer once, in plain words: Claude can propose it, the workspace owner or an Admin approves it in Mora, and nothing changes in the ad account before that. A request to do it ("yes", "stop it", "switch it off") is the yes. Do not ask again.
3. Call `propose_campaign_change` with one decision that cites the review's figures by path. Only a stop or a switch-off of one ad is offered; never a rewrite of an ad's words, and never turning anything on.
4. Tell the person what Mora answered. If it was proposed, say it waits for approval in Mora and give the campaign link from the result; say the ad account is unchanged. If it was not proposed, give Mora's reasons in plain words and say the campaign is unchanged. A 403 for the proposal permission is not a failure: follow the mora-paid-setup skill (the person ticks **Propose stopping campaigns and switching off ads**), then try once more.

An ad with no results is first a question for `get_ad_iteration_diagnosis` (read it before proposing to switch the ad off), and a campaign with no working conversion is a tracking gap: record that tracking comes first rather than proposing a stop.

For a budget, a bid, turning anything on, or a campaign Mora did not make, nothing can be changed from here. Name where the person makes it (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).

## Tracking before verdicts

Before calling a campaign weak on conversions, call `get_conversion_setup`. No working conversion is a tracking gap, not a performance verdict. The tracking-check skill covers the site's tags.

## What this cannot do

- Change a budget, a bid or a keyword, turn anything on, or change a campaign Mora did not make. Name where the person makes each change (Meta Ads Manager, Google Ads, LinkedIn Campaign Manager).
- Change a campaign Mora made without approval: a proposal to stop it or switch off an ad waits for the owner or an Admin in Mora (see Proposing a change).
- Say who a campaign reached by job title, seniority or company size, or read a LinkedIn campaign's targeting setup.
- Judge how an ad looks.

## Rules

- Report each channel and each currency on its own. Never add spend across currencies. Within one currency, total spend across channels may be given once, labelled as a total. Never add results, conversions or ROAS across channels. Never convert between currencies or give a combined figure at an assumed exchange rate; if the person wants one number, give each currency's total and ask which rate they use.
- A null figure is "not reported", never zero. Give the ROAS basis with every ROAS, in words: Google purchases only counts purchases; Google all conversions counts every Google conversion, including calls, store visits and app installs, so it reads far higher than purchases alone; Meta counts the purchase value Meta reports; LinkedIn counts the value the advertiser set on each conversion rule, which is not revenue.
- A change on fewer than about 10 conversions, or under 1,000 impressions, is noise; say so. A campaign in the platform's learning phase is not failing yet.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I": agencies forward these answers.

## Answer shape

1. **The verdict** in one or two sentences, with the channels read.
2. **What to fix first**, at most three items. Each: channel, the check or campaign, the figure behind it (spend in its own currency, cost per result, conversions, impression share lost, frequency or fatigue band), and where the person makes the change; for a campaign Mora made that needs stopping, say Claude can propose it.
3. **Not measured or not reported**, one line per gap, including any data check.
4. **Source:** one plain line: Mora's read of the connected ad accounts, the window's dates (and the comparison window's dates when one was read), and the date read.
