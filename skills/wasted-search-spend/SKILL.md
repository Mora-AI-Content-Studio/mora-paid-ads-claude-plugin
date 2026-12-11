---
name: wasted-search-spend
description: "This skill should be used when the user asks which Google search terms spent money without a conversion, where their Google Search spend is going, what people searched to trigger their ads, or which negative keywords to consider, from the Google Ads account connected to Mora. It lists top terms by spend and the terms to review, says how much of campaign spend the terms explain, and drafts a negative keyword list for the person to check. Google only: search terms exist only on Google. Not for an account-wide audit (ad-account-check)."
---

# Wasted search spend

## First run

- **Mora AI for Paid Ads not connected** (no `get_paid_campaign_performance` tool in this chat): say so in one line: open **Customize** > **Plugins** > **Mora AI for Paid Ads** and select **Connect** under **Connectors** (in Claude Code, run `/mcp`). The mora-paid-setup skill has the full steps. Give no figure until it is connected.
- **Several workspaces:** call `list_workspaces` and use the one the person named; ask when unsure.
- **No Google Ads account connected in Mora:** the tool's note carries a link to connect one (Settings > Connections, with the right workspace chosen first). Pass the link on and stop. If the person has a search terms export from Google Ads, offer to work from it instead, labelled **From what you pasted, not from Mora**.
- **A 403 asking for ad reporting:** not a failure. The connection was approved without **Also read ad reporting**. The person reconnects Mora and ticks that line on Mora's sign-in page (it only reads), then selects **Allow**; if the app opens Mora's sign-in by itself, they tick it there. Then retry the same call once.
- **Connected, no term rows in the window:** read `term_history`; Mora may not have stored terms for that period yet. Say where term history starts. A Search campaign with no spend in the window has no terms to read.
- **Only Meta or LinkedIn connected:** say search terms come from Google Search campaigns alone, and stop.

## Steps

1. `get_google_search_terms` with `days` (trailing completed days, not calendar months). Use 7, 30 or 90; default 30. 180 and 365 are accepted, but term history is shorter than campaign history, so most of a long window has no term rows. Other numbers snap to the nearest of 7, 30, 90, 180 or 365, and the result says so. Pass `campaign_name` if the person named one; `limit` up to 50.
2. Read `term_history`, `attribution_note`, `coverage_note` and `cannot_see` first. Say how much of campaign spend the term rows explain. `spend_outside_term_history` is spend from days without term rows, not hidden terms.
3. Report the top terms by spend with clicks, conversions and spend in the campaign's own currency.
4. List the review candidates (terms over Mora's spend floor with no conversions) as **terms to review**, never "waste". For each, say why it may not fit (another intent, a competitor's name, a job search, a free-version search) or why it may be fine (an early research search). Leave out any term with `already_excluded: true`. A `status` of null means not synced for that term, not "none".
5. Compare each campaign's `campaign_conversions` with its `term_conversions`. Google counts conversions differently per term than per campaign, so a large gap makes term-level zeros weak evidence; say so.
6. If the person asks why search spend moved, the what-changed skill reads Google budget and on/off changes.

## What this cannot do

- Add a negative keyword or edit a campaign. The person adds negatives in Google Ads or Google Ads Editor.
- List every term: each list holds at most 50. Spend without term rows sits in each campaign's "other / hidden terms" remainder.
- Read search terms on Meta or LinkedIn.

## Rules

- Money stays in each campaign's own currency; `totals` has one row per currency, never added together.
- A zero-conversion term is a candidate to review, never proof of waste.
- A term with fewer than about 10 clicks is thin evidence; say so.
- Never print a field name or a tool name in the answer unless the person asks. Write for the brand, not "I".

## Answer shape

1. **One line:** window (trailing days, with dates), campaigns read, and the share of campaign spend the term rows explain, per currency.
2. **Top terms:** term | campaign | clicks | conversions | spend (currency).
3. **Terms to review:** term | spend | clicks | why it may not fit or may be fine.
4. **Suggested negatives**, marked as a suggestion to check before adding:

   | Keyword | Match type | Campaign | Why | Spend in window |
   | ------- | ---------- | -------- | --- | --------------- |

   Exact match for one query, phrase match for a group sharing a two or three word phrase, broad match only for a single word that should never trigger an ad. Suggest adding the five to ten costliest first and checking again after a week.

5. **Source:** one plain line: Mora's read of the Google Ads account, the window's dates (trailing days), and the date read.
