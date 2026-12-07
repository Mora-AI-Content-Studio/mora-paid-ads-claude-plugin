# Eval suite for Mora for Paid Ads

Each folder here is one case: a request typed the way a marketer would type it (`prompt.md`), and graders that check
the steps Claude took and the answer it gave (`graders/`). The Mora server is never called. Every one of the 17 tools
in the `paid` profile answers from a mock in `mocks/mora-paid-ads/`, written in the shape the real tool returns and
checked against Mora's output contracts. `_tools.json` carries the real tool descriptions and input schemas.

The mocks describe one invented brand, Fernhill Coffee, a coffee subscription that runs Meta Ads in USD, Google Ads in
CAD and LinkedIn Ads in USD. They include what the real tools return on a bad day: metrics that are null, two
currencies, campaigns Mora has not reviewed, a search term already excluded, a LinkedIn account whose stored data
starts in September, a 403 asking for ad reporting consent or for the approval line that proposes campaign changes and a workspace with no ad account. The agency case adds
three more client workspaces (Saltmarsh Skincare in GBP, Brightwell Pet Supply, Oakline Outdoor with nothing
connected). A case's own `mocks/` folder replaces suite mocks file by file; fixtures used by a case's mock live in
that case's own `mocks/mora-paid-ads/fixtures/`.

## Run it

From the plugin folder:

```text
claude plugin eval . --runs 1 --ablation none --trust-plugin --no-publish --model claude-sonnet-5-5 --judge-model claude-haiku-5-5 -j 6
```

`--case <name>` runs one case and `--tag listing` the three listing prompts. One full run of the 29 cases costs about
$3.60 at list price and takes about five minutes with `-j 6`. `--runs 3` triples that. Every case pins the date to
2026-12-07 in its system prompt, because the mocks' windows are dated.

Tags: `listing` (the listing's three example prompts, word for word), `must-not` (a figure trap or a request the
plugin must refuse), `unhappy` (403, no ad account, a campaign Mora has not reviewed), `no-mcp` (judgeable without the
Mora tools).

## Coverage

| Tool | Cases that require it |
| --- | --- |
| `list_workspaces` | agency-clients-attention |
| `get_paid_delivery_status` | linkedin-quiet-august |
| `audit_paid_account` | listing-audit-first-three, no-ad-account-audit |
| `get_paid_campaign_performance` | listing-monday-summary, meta-vs-previous-30, currency-total-trap, linkedin-null-trap, budget-pacing-with-budgets, budget-pacing-no-budgets, google-held-back-by-budget, agency-clients-attention, consent-403 |
| `get_paid_trend` | daily-check-morning |
| `get_creative_performance` | creatives-carrying |
| `get_campaign_review` | review-not-found-pmax, pause-and-raise-budget, propose-403, diagnose-own-ad |
| `propose_campaign_change` | pause-and-raise-budget, propose-403 |
| `get_ad_iteration_diagnosis` | diagnose-own-ad |
| `get_ad_fatigue` | fatigue-band-prospecting, fatigue-across-account |
| `get_ad_breakdown_results` | offer-openings-meta |
| `get_paid_change_log` | who-changed-budgets |
| `get_google_search_terms` | listing-search-terms-30, search-terms-last-month |
| `get_conversion_setup` | google-generic-weak |
| `check_site_tracking` | site-tracking-no-account |
| `get_revenue_attribution` | revenue-no-account |
| `send_mora_feedback` | report-wrong-fatigue |

| Skill | Cases that require it to fire |
| --- | --- |
| `ad-account-check` | listing-audit-first-three, fatigue-across-account |
| `paid-performance-overview` | listing-monday-summary |
| `wasted-search-spend` | listing-search-terms-30 |
| `what-changed` | who-changed-budgets |
| `mora-paid-setup` | setup-connect-google |
| `budget-pacing` | budget-pacing-with-budgets |
| `client-portfolio` | agency-clients-attention |
| `daily-check` | daily-check-morning |
| `tracking-check` | site-tracking-no-account |

The two agents are reached through skills: `client-portfolio` hands its work to `portfolio-analyst` in Claude Code.

## Revisions

What each run found and what changed is in [REVISIONS.md](REVISIONS.md).
