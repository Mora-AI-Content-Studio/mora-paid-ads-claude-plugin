---
name: mora-setup
description: "This skill should be used when the user asks how to connect Mora for Paid Ads to Claude, why Mora's tools are missing, how to connect a Meta, Google or LinkedIn ad account, what this plugin can read, or what to ask it first. It walks through connecting the plugin, approving ad reporting, connecting an ad account in Mora, and a first read of what is connected. Not for reading the ad results themselves (ad-account-check, paid-performance-overview)."
---

# Connect Mora for Paid Ads

Mora for Paid Ads lets Claude read the Meta, Google and LinkedIn ad accounts a person has connected in Mora (mora-marketer.com) and answer with the figures behind each point. Everything is a read. Nothing in an ad account is changed from Claude: no budget, bid, keyword or on/off change, and no spending.

## Step 1: connect the plugin

When no Mora tools are available in the chat (`list_workspaces` is missing), the connector is not connected. Say so in one line, then give the step for their app:

- **Claude on the web, Desktop or Cowork:** open **Customize** > **Plugins** > **Mora for Paid Ads** and select **Connect** under **Connectors**. If the plugin is not installed, install it from Claude's plugin directory first.
- **Claude Code:** run `/mcp`, select the Mora for Paid Ads server and sign in.

The browser opens Mora's sign-in. Someone with no account creates one there for free. They tick the workspaces Claude may read and select **Allow**. Ad reporting is its own approval, asked for on that screen or on the first ad read; it only reads. No API key or token is ever pasted.

Address, for anyone adding it by hand: `https://app.mora-marketer.com/api/mcp?profile=paid`

## Step 2: connect an ad account in Mora

Claude reads only ad accounts connected in Mora. In Mora, choose the workspace, open **Settings** > **Connections** and connect Meta Ads, Google Ads or LinkedIn Ads. When a tool finds no account, its note carries a connect link per channel; pass it on. Figures appear after Mora's first sync.

## Step 3: check what is connected

1. `list_workspaces`. On an account with several, use the one the person names.
2. `get_paid_delivery_status` for that workspace. Per channel: connected or not, `sync_healthy`, and the stored range (`first_stored_day` to `last_delivery_day`). A healthy account with nothing stored yet is waiting for its first sync, not broken.
3. If an account has stored days, run the daily-check skill as a first read. If none has, say what to connect and stop.

## What to ask

Offer three that fit what is connected:

- "Audit my ad account and tell me the three things to fix first." (ad-account-check)
- "Which Google search terms spent money in the last 30 days without a conversion?" (wasted-search-spend; search terms exist only on Google)
- "How did Meta do in the last 30 days against the 30 days before?" (paid-performance-overview)

Other skills: daily-check, weekly-briefing, budget-pacing, what-changed (Meta and Google; Mora does not watch LinkedIn for changes), tracking-check, client-portfolio (agencies with several workspaces).

The server also offers two named prompts, `ad_account_check` and `search_terms_review`.

## What this plugin cannot do

- Change, pause, publish or spend anything in an ad account.
- Read organic posts, the brand profile, products, audiences or landing pages, or make ads. The `mora` plugin (Mora AI) covers ad research and drafts.
- Say who a campaign reached by job title, seniority or company size. On Meta, one campaign's review carries spend by age and placement.

## Windows the tools accept

- Account check, campaign figures, trend and per-ad figures: 7, 30, 90, 180 or 365 days. Campaign figures also take exact `since` and `until` dates.
- Google search terms: trailing days, best at 7, 30 or 90.
- Change history (Meta and Google) and ad wording (Meta only, the one channel whose ad wording Mora reads): 1 to 90 days.
- Shopify revenue by channel: 1 to 365 days.

## Empty answers and errors

- An empty result means the data is not in Mora yet, not that the business did nothing. Each tool says why. Never fill the gap.
- A request for ad-reporting approval: the person approves it, then retry once.
- If an answer looks wrong and the person wants it reported, `send_mora_feedback` sends a note to Mora's team (it needs its own approval, removes emails and phone numbers, and changes nothing).
- **Removing access:** remove the connector in Claude. For a full reset, email support@mora-marketer.com.

## Answer shape

For a setup question: one line on what is connected now (per channel: connected, synced, stored range), the one step still missing, then three questions to ask. Setup guide: https://www.mora-marketer.com/help/ai-assistants/connect-claude-to-mora
