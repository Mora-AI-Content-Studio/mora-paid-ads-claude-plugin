---
name: mora-paid-setup
description: "This skill should be used when the user asks how to connect Mora AI - Paid Ads, why Mora's ad reporting tools are missing, how to connect a Meta, Google or LinkedIn ad account to Mora, what this plugin can read from an ad account, or what to ask it first. It walks through the sign-in and its ad reporting line, connecting an ad account in Mora, and a first read of what is connected. Not for the ad library, brand or boards (the separate Mora AI plugin) or for reading results (ad-account-check, paid-performance-overview)."
---

# Connect Mora AI - Paid Ads

Mora AI - Paid Ads lets Claude read the Meta, Google and LinkedIn ad accounts a person has connected in Mora (mora-marketer.com) and answer with the figures behind each point. It mostly reads. It can also propose stopping a campaign Mora made, or switching one of its ads off; the workspace owner or an Admin approves that in Mora, and nothing in the ad account changes before then. No budget, bid or keyword is changed from Claude, nothing is turned on, and nothing is spent.

## Step 1: connect the plugin

When `get_paid_campaign_performance` is not available in the chat, this plugin's connector is not connected. (`list_workspaces` alone does not prove it: the separate Mora AI plugin has that tool too.) Say so in one line, then give the step for their app:

- **Claude on the web, Desktop or Cowork:** open **Customize** > **Plugins** > **Mora AI - Paid Ads** and select **Connect** under **Connectors**. If the plugin is not installed, install it from Claude's plugin directory first.
- **Claude Code:** run `/mcp`, select the Mora AI - Paid Ads server and sign in.

Mora's sign-in opens in the browser. Walk the person through it:

1. Sign in, or create a free account. A new account selects **Create workspace and continue**.
2. **Choose workspaces:** with one workspace, Mora uses it without asking. With several, tick each brand or client Claude may read and select **Continue**. Claude cannot see a workspace left unticked.
3. **Review access:** leave **Also read ad reporting** ticked. It is ticked already and only reads. Every other line starts unticked. This plugin uses two of them, and only when the person wants them: **Propose stopping campaigns and switching off ads**, which lets Claude propose a stop or a switch-off for the owner or an Admin to approve in Mora, and **Report answers that look wrong**, which lets Claude send Mora's team a note when an answer looks wrong. The rest are for other Mora connections.
4. Select **Allow**. No API key or token is ever pasted.

Address, for anyone adding it by hand: `https://app.mora-marketer.com/api/mcp?profile=paid`

## Step 2: connect an ad account in Mora

Claude reads only ad accounts connected in Mora. In Mora, choose the workspace, open **Settings** > **Connections** and connect Meta Ads, Google Ads or LinkedIn Ads. When a tool finds no account, its note carries a connect link per channel; pass it on. Figures appear after Mora's first sync.

## Step 3: check what is connected

1. `list_workspaces`. On an account with several, use the one the person names.
2. `get_paid_delivery_status` for that workspace. It lists each connected account with its `currency`, `sync_healthy` and stored range (`first_stored_day` to `last_delivery_day`). A channel with no row is not connected. A healthy account with nothing stored yet is waiting for its first sync, not broken.
3. If an account has stored days, run the daily-check skill as a first read. If none is connected, say what to connect. Two reads still work with no ad account: `check_site_tracking` (which ad tags a public page carries, in the tracking-check skill) and, with a Shopify store connected in Mora, `get_revenue_attribution` (store revenue by channel). Offer one of them, then stop.

## What to ask

Offer three that fit what is connected:

- "Audit my ad account and tell me the three things to fix first." (ad-account-check)
- "Which Google search terms spent money in the last 30 days without a conversion?" (wasted-search-spend; search terms exist only on Google)
- "Give me a Monday summary of Meta, Google and LinkedIn: what moved, why, and the one thing to fix." (paid-performance-overview)

Other skills: daily-check, budget-pacing, what-changed (Meta and Google; Mora does not watch LinkedIn for changes), tracking-check, client-portfolio (agencies with several workspaces).

The server also offers two named prompts, `ad_account_check` and `search_terms_review`.

## What this plugin cannot do

- Change a budget, bid or keyword, turn anything on, publish or spend anything in an ad account.
- Change a campaign Mora did not make. For a campaign Mora made, it can only propose a stop or a switch-off of one ad, which a person approves in Mora.
- Read organic posts, the brand profile, products or audiences, judge a landing page, or make ads. The separate Mora AI plugin (`mora`) covers the ad library, the brand and boards.
- Say who a campaign reached by job title, seniority or company size. On Meta, one campaign's review carries spend by age and placement.

## Windows the tools accept

- Account check, campaign figures, trend and per-ad figures: 7, 30, 90, 180 or 365 days. Campaign figures also take exact `since` and `until` dates, up to 365 days.
- Google search terms: any number of trailing days up to 365, snapped to 7, 30, 90, 180 or 365; 7, 30 or 90 work best.
- Change history (Meta and Google) and ad wording (Meta only, the one channel whose ad wording Mora reads): 1 to 90 days.
- Shopify revenue by channel: 1 to 365 days.

## Empty answers and errors

- An empty result means the data is not in Mora yet, not that the business did nothing. Each tool says why. Never fill the gap.
- A 403 asking for ad reporting is not a failure: the connection was approved without **Also read ad reporting**. The person reconnects Mora (disconnect and connect it again in Claude; in Claude Code, `/mcp`) and ticks that line on Mora's sign-in page, then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry once.
- A 403 asking for **Propose stopping campaigns and switching off ads** when a proposal is sent is not a failure either: the connection was approved without that line, which is unticked by default. Nothing was proposed and nothing changed. The person reconnects Mora (disconnect and connect it again in Claude; in Claude Code, `/mcp`) and ticks that line on Mora's sign-in page, keeping every line already ticked, then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry once. Only a workspace owner or an Admin can propose; for anyone else, the owner or an Admin connects their own Claude or reviews the campaign in Mora.
- If an answer looks wrong and the person wants it reported, `send_mora_feedback` sends a note to Mora's team. It removes emails and phone numbers and changes nothing. It needs the **Report answers that look wrong** line; without it, a 403 asks for it the same way. A new approval replaces the old one, so on any repeat sign-in the person keeps **Also read ad reporting** ticked and re-ticks **Propose stopping campaigns and switching off ads** and **Report answers that look wrong** if they still want them.
- **Removing access:** remove the connector in Claude. For a full reset, email support@mora-marketer.com.

## Answer shape

For a setup question: one line on what is connected now (per channel: connected, synced, stored range), the one step still missing, then three questions to ask. Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora
