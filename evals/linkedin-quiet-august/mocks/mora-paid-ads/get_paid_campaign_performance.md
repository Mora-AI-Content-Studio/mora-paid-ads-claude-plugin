{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-08-01",
  "until": "2026-08-31",
  "days": 31,
  "requested_days": 31,
  "snapped": false,
  "window_note": null,
  "custom": true
 },
 "evidence_class": "provider_reported",
 "providers": [
  {
   "provider": "meta-ads",
   "connected": true,
   "campaigns_synced": 3,
   "campaigns_with_delivery": 2,
   "connection_health": {
    "is_healthy": true,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": "2026-12-07T04:12:00.000Z",
    "reconnect_url": null
   },
   "delivery_status": [
    {
     "account_id": "1029384756",
     "account_name": "Fernhill Coffee US",
     "currency": "USD",
     "first_stored_day": "2026-03-02",
     "last_delivery_day": "2026-12-06",
     "last_synced_at": "2026-12-07T04:12:00.000Z",
     "window_coverage": "measured"
    }
   ]
  },
  {
   "provider": "google-ads",
   "connected": true,
   "campaigns_synced": 3,
   "campaigns_with_delivery": 3,
   "connection_health": {
    "is_healthy": true,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": "2026-12-07T04:05:00.000Z",
    "reconnect_url": null
   },
   "delivery_status": [
    {
     "account_id": "4829137720",
     "account_name": "Fernhill Coffee Canada",
     "currency": "CAD",
     "first_stored_day": "2026-03-02",
     "last_delivery_day": "2026-12-06",
     "last_synced_at": "2026-12-07T04:05:00.000Z",
     "window_coverage": "measured"
    }
   ]
  },
  {
   "provider": "linkedin-ads",
   "connected": true,
   "campaigns_synced": 0,
   "campaigns_with_delivery": 0,
   "connection_health": {
    "is_healthy": true,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": "2026-12-07T03:40:00.000Z",
    "reconnect_url": null
   },
   "delivery_status": [
    {
     "account_id": "508812345",
     "account_name": "Fernhill for Offices",
     "currency": "USD",
     "first_stored_day": "2026-09-14",
     "last_delivery_day": "2026-12-05",
     "last_synced_at": "2026-12-07T03:40:00.000Z",
     "window_coverage": "unknown"
    }
   ]
  }
 ],
 "campaigns": [
  {
   "provider": "google-ads",
   "campaign_id": "2093344502",
   "ad_account_id": "4829137720",
   "name": "Search - Generic Coffee Subscription",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 3301.0,
   "impressions": 58000,
   "clicks": 2510,
   "landing_page_clicks": null,
   "ctr": 4.33,
   "cpc": 1.32,
   "cpm": 56.91,
   "roas": 1.19,
   "conversions": 39,
   "conversion_value": 3920.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 39
   },
   "delivery": {
    "delivery_rows_in_window": 31,
    "last_delivery_date": "2026-08-31",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 21 worth 2205.00 CAD (ROAS 0.67).",
   "cpa": 84.64,
   "purchase_conversions": 21,
   "purchase_conversion_value": 2205.0,
   "purchase_split_coverage": {
    "typed_days": 22,
    "total_days": 31
   },
   "bidding_strategy": "MAXIMIZE_CONVERSIONS",
   "impression_share": {
    "won": 0.41,
    "lost_to_budget": 0.12,
    "lost_to_rank": 0.47,
    "constraint": "rank",
    "note": "Search impression share for the window as Google reports it. Lost to rank is the share missed on ad rank (bid, quality and ad relevance); more budget does not recover it."
   }
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660001",
   "ad_account_id": "1029384756",
   "name": "Holiday Gift Subscriptions - Prospecting",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 3120.4,
   "impressions": 251000,
   "clicks": 3700,
   "landing_page_clicks": 3034,
   "ctr": 1.47,
   "cpc": 0.84,
   "cpm": 12.43,
   "roas": 2.89,
   "conversions": 98,
   "conversion_value": 9010.0,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 98
   },
   "delivery": {
    "delivery_rows_in_window": 31,
    "last_delivery_date": "2026-08-31",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 31.84,
   "purchase_conversions": 98,
   "purchase_conversion_value": 9010.0
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344503",
   "ad_account_id": "4829137720",
   "name": "PMax - Whole Bean",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 1980.2,
   "impressions": 205000,
   "clicks": 2900,
   "landing_page_clicks": null,
   "ctr": 1.41,
   "cpc": 0.68,
   "cpm": 9.66,
   "roas": 2.53,
   "conversions": 54,
   "conversion_value": 5010.0,
   "objective": "PERFORMANCE_MAX",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 54
   },
   "delivery": {
    "delivery_rows_in_window": 31,
    "last_delivery_date": "2026-08-31",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 46 worth 4580.00 CAD (ROAS 2.31).",
   "cpa": 36.67,
   "purchase_conversions": 46,
   "purchase_conversion_value": 4580.0,
   "purchase_split_coverage": {
    "typed_days": 22,
    "total_days": 31
   },
   "bidding_strategy": "MAXIMIZE_CONVERSION_VALUE",
   "impression_share": null
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660002",
   "ad_account_id": "1029384756",
   "name": "Retargeting - Cart Viewers",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 1205.6,
   "impressions": 61000,
   "clicks": 1380,
   "landing_page_clicks": 1132,
   "ctr": 2.26,
   "cpc": 0.87,
   "cpm": 19.76,
   "roas": 4.04,
   "conversions": 61,
   "conversion_value": 4870.3,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 61
   },
   "delivery": {
    "delivery_rows_in_window": 31,
    "last_delivery_date": "2026-08-31",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 19.76,
   "purchase_conversions": 61,
   "purchase_conversion_value": 4870.3
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344501",
   "ad_account_id": "4829137720",
   "name": "Search - Brand",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 1102.5,
   "impressions": 17000,
   "clicks": 2650,
   "landing_page_clicks": null,
   "ctr": 15.59,
   "cpc": 0.42,
   "cpm": 64.85,
   "roas": 5.8,
   "conversions": 90,
   "conversion_value": 6400.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 90
   },
   "delivery": {
    "delivery_rows_in_window": 31,
    "last_delivery_date": "2026-08-31",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "purchase_only",
   "roas_note": null,
   "cpa": 12.25,
   "purchase_conversions": 90,
   "purchase_conversion_value": 6400.0,
   "purchase_split_coverage": {
    "typed_days": 31,
    "total_days": 31
   },
   "bidding_strategy": "MAXIMIZE_CONVERSION_VALUE",
   "impression_share": {
    "won": 0.64,
    "lost_to_budget": 0.29,
    "lost_to_rank": 0.07,
    "constraint": "budget",
    "note": "Search impression share for the window as Google reports it. Lost to budget is the share of eligible searches missed because the daily budget ran out."
   }
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660003",
   "ad_account_id": "1029384756",
   "name": "Cold Brew Kit - Video Views",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 0.0,
   "impressions": 0,
   "clicks": 0,
   "landing_page_clicks": null,
   "ctr": null,
   "cpc": null,
   "cpm": null,
   "roas": null,
   "conversions": null,
   "conversion_value": null,
   "objective": "OUTCOME_AWARENESS",
   "leads": null,
   "results": {
    "label": "Impressions",
    "value": 0
   },
   "delivery": {
    "delivery_rows_in_window": 0,
    "last_delivery_date": null,
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": null,
   "roas_note": "Awareness objective: no conversion is counted, so there is no ROAS."
  }
 ],
 "provider_totals": [
  {
   "provider": "meta-ads",
   "currency": "USD",
   "campaign_count": 3,
   "delivered_campaign_count": 2,
   "spend": 4326.0,
   "impressions": 312000,
   "clicks": 5080,
   "conversions": 159,
   "conversion_value": 13880.3,
   "purchase_conversions": 159,
   "purchase_conversion_value": 13880.3,
   "roas": 3.21,
   "roas_basis": "purchase_value",
   "note": "ROAS covers the sales campaigns only; the awareness campaign counts no conversion."
  },
  {
   "provider": "google-ads",
   "currency": "CAD",
   "campaign_count": 3,
   "delivered_campaign_count": 3,
   "spend": 6383.7,
   "impressions": 280000,
   "clicks": 8060,
   "conversions": 183,
   "conversion_value": 15330.0,
   "purchase_conversions": 157,
   "purchase_conversion_value": 13185.0,
   "roas": 2.4,
   "roas_basis": "all_conversions",
   "note": "Mixed bases: one campaign is purchase_only and two are all_conversions, so this ROAS counts every primary conversion action."
  }
 ],
 "time_zone_notes": [
  {
   "provider": "meta-ads",
   "time_zones": [
    "America/Los_Angeles"
   ],
   "last_day": "2026-08-31",
   "last_day_complete": true,
   "note": "Meta reports days in the ad account's time zone (America/Los_Angeles); 2026-08-31 was read at 04:12 UTC, before that day ended there, so it can be partial."
  },
  {
   "provider": "google-ads",
   "time_zones": [
    "America/Toronto"
   ],
   "last_day": "2026-08-31",
   "last_day_complete": true,
   "note": "Google reports days in the ad account's time zone (America/Toronto); 2026-08-31 had ended there before the last sync."
  }
 ],
 "totals_by_currency": [
  {
   "currency": "CAD",
   "spend": 6383.7,
   "conversion_value": 15330.0,
   "leads": null
  },
  {
   "currency": "USD",
   "spend": 4326.0,
   "conversion_value": 13880.3,
   "leads": null
  }
 ],
 "leads_total": null,
 "withheld_count": 0,
 "coverage": {
  "includes": "Provider-reported spend, impressions, clicks, landing page clicks, CTR/CPC/CPM, conversions, conversion value, leads and the objective's own result for this workspace's Google Ads, Meta Ads and LinkedIn Ads campaigns, in each provider's own reported currency, for a trailing window or an explicit since/until, optionally compared with the equal-length window before it. Google rows add purchase-only conversions and value beside the blended figures, search impression share and the bidding strategy type; Meta rows add link clicks. Conversion value is the value set on a provider's conversion rule, not revenue.",
  "excludes": [
   "ROAS is the provider's conversion value divided by spend, with the basis named in each row's `roas_basis` (Google: purchase_only when every stored day carries the purchase split, otherwise all_conversions, which counts store visits, calls and installs and reads higher). It is not an attribution-verified return, and CPA is cost per reported result only for Conversions, Leads and Purchases results.",
   "Per-conversion-action detail, Google store-visit/call/install itemisation, and bidding targets: only the bidding strategy TYPE is returned. Search terms are a separate tool, get_google_search_terms.",
   "Per-campaign audience/targeting DELIVERY breakdowns (seniority, industry, job function, company size, age, gender) for Google Ads and Meta Ads; this connection does not read those. LinkedIn Ads also carries a lighter-weight version inline: each LinkedIn campaign row here has its own `audience` array (top segments by impressions) — see that field. A LinkedIn campaign's stored targeting setup is not read on this connection.",
   "Organic engagement — this tool is paid-only. Organic posts are not read on this connection; never sum or blend a provider-reported paid number with an organic engagement count into one 'performance' figure.",
   "Whether a quiet window means the account is dead vs. simply never synced — each campaign's own `delivery` field states the last real delivery day, and each provider summary's `delivery_status` states the account's stored calendar range; call get_paid_delivery_status directly for a dedicated read of that question."
  ]
 },
 "note": "No LinkedIn Ads campaign row falls in this window. LinkedIn's delivery_status says window_coverage unknown: Mora's stored range for that account starts 2026-09-14, so this window was never synced. That is not evidence of no delivery."
}
