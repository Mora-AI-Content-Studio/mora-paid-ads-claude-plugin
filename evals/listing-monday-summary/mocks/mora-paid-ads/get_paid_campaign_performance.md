{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-11-30",
  "until": "2026-12-06",
  "days": 7,
  "requested_days": 7,
  "snapped": false,
  "window_note": null,
  "custom": false
 },
 "evidence_class": "provider_reported",
 "providers": [
  {
   "provider": "meta-ads",
   "connected": true,
   "campaigns_synced": 3,
   "campaigns_with_delivery": 3,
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
   "campaigns_synced": 1,
   "campaigns_with_delivery": 1,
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
     "window_coverage": "measured"
    }
   ]
  }
 ],
 "campaigns": [
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660001",
   "ad_account_id": "1029384756",
   "name": "Holiday Gift Subscriptions - Prospecting",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 1442.8,
   "impressions": 113200,
   "clicks": 1630,
   "landing_page_clicks": 1337,
   "ctr": 1.44,
   "cpc": 0.89,
   "cpm": 12.75,
   "roas": 2.22,
   "conversions": 34,
   "conversion_value": 3201.5,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 34
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 42.44,
   "purchase_conversions": 34,
   "purchase_conversion_value": 3201.5
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344502",
   "ad_account_id": "4829137720",
   "name": "Search - Generic Coffee Subscription",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 812.35,
   "impressions": 14300,
   "clicks": 610,
   "landing_page_clicks": null,
   "ctr": 4.27,
   "cpc": 1.33,
   "cpm": 56.81,
   "roas": 1.18,
   "conversions": 9,
   "conversion_value": 960.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 9
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 5 worth 520.00 CAD (ROAS 0.64).",
   "cpa": 90.26,
   "purchase_conversions": 5,
   "purchase_conversion_value": 520.0,
   "purchase_split_coverage": {
    "typed_days": 5,
    "total_days": 7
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
   "provider": "google-ads",
   "campaign_id": "2093344503",
   "ad_account_id": "4829137720",
   "name": "PMax - Whole Bean",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 485.8,
   "impressions": 50900,
   "clicks": 720,
   "landing_page_clicks": null,
   "ctr": 1.41,
   "cpc": 0.67,
   "cpm": 9.54,
   "roas": 1.69,
   "conversions": 6,
   "conversion_value": 820.0,
   "objective": "PERFORMANCE_MAX",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 6
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 5 worth 700.00 CAD (ROAS 1.44).",
   "cpa": 80.97,
   "purchase_conversions": 5,
   "purchase_conversion_value": 700.0,
   "purchase_split_coverage": {
    "typed_days": 5,
    "total_days": 7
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
   "spend": 431.25,
   "impressions": 22100,
   "clicks": 498,
   "landing_page_clicks": 408,
   "ctr": 2.25,
   "cpc": 0.87,
   "cpm": 19.51,
   "roas": 5.28,
   "conversions": 27,
   "conversion_value": 2278.7,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 27
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 15.97,
   "purchase_conversions": 27,
   "purchase_conversion_value": 2278.7
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344501",
   "ad_account_id": "4829137720",
   "name": "Search - Brand",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 286.4,
   "impressions": 4380,
   "clicks": 690,
   "landing_page_clicks": null,
   "ctr": 15.75,
   "cpc": 0.42,
   "cpm": 65.39,
   "roas": 5.69,
   "conversions": 22,
   "conversion_value": 1630.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 22
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "purchase_only",
   "roas_note": null,
   "cpa": 13.02,
   "purchase_conversions": 22,
   "purchase_conversion_value": 1630.0,
   "purchase_split_coverage": {
    "typed_days": 7,
    "total_days": 7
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
   "provider": "linkedin-ads",
   "campaign_id": "618820044",
   "ad_account_id": "508812345",
   "name": "Fernhill for Offices - Lead Gen",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 233.7,
   "impressions": 7810,
   "clicks": 49,
   "landing_page_clicks": null,
   "ctr": 0.63,
   "cpc": 4.77,
   "cpm": 29.92,
   "roas": null,
   "conversions": null,
   "conversion_value": null,
   "objective": "LEAD_GENERATION",
   "leads": 3,
   "results": {
    "label": "Leads",
    "value": 3
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-05",
    "last_synced_at": "2026-12-07T03:40:00.000Z"
   },
   "roas_basis": null,
   "roas_note": "LinkedIn reports no conversion value for this campaign; ROAS is not reported.",
   "cpa": 77.9,
   "lead_breakdown": {
    "lead_form_leads": 3,
    "website_conversions": null
   }
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660003",
   "ad_account_id": "1029384756",
   "name": "Cold Brew Kit - Video Views",
   "status": "ACTIVE",
   "currency": "USD",
   "spend": 157.6,
   "impressions": 77900,
   "clicks": 181,
   "landing_page_clicks": 148,
   "ctr": 0.23,
   "cpc": 0.87,
   "cpm": 2.02,
   "roas": null,
   "conversions": null,
   "conversion_value": null,
   "objective": "OUTCOME_AWARENESS",
   "leads": null,
   "results": {
    "label": "Impressions",
    "value": 77900
   },
   "delivery": {
    "delivery_rows_in_window": 7,
    "last_delivery_date": "2026-12-06",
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
   "delivered_campaign_count": 3,
   "spend": 2031.65,
   "impressions": 213200,
   "clicks": 2309,
   "conversions": 61,
   "conversion_value": 5480.2,
   "purchase_conversions": 61,
   "purchase_conversion_value": 5480.2,
   "roas": 2.92,
   "roas_basis": "purchase_value",
   "note": "ROAS covers the sales campaigns only; the awareness campaign counts no conversion."
  },
  {
   "provider": "google-ads",
   "currency": "CAD",
   "campaign_count": 3,
   "delivered_campaign_count": 3,
   "spend": 1584.55,
   "impressions": 69580,
   "clicks": 2020,
   "conversions": 37,
   "conversion_value": 3410.0,
   "purchase_conversions": 32,
   "purchase_conversion_value": 2850.0,
   "roas": 2.15,
   "roas_basis": "all_conversions",
   "note": "Mixed bases: one campaign is purchase_only and two are all_conversions, so this ROAS counts every primary conversion action."
  },
  {
   "provider": "linkedin-ads",
   "currency": "USD",
   "campaign_count": 1,
   "delivered_campaign_count": 1,
   "spend": 233.7,
   "impressions": 7810,
   "clicks": 49,
   "conversions": null,
   "conversion_value": null,
   "purchase_conversions": null,
   "purchase_conversion_value": null,
   "roas": null,
   "roas_basis": null,
   "note": "LinkedIn reports no conversion value; ROAS is not reported."
  }
 ],
 "time_zone_notes": [
  {
   "provider": "meta-ads",
   "time_zones": [
    "America/Los_Angeles"
   ],
   "last_day": "2026-12-06",
   "last_day_complete": false,
   "note": "Meta reports days in the ad account's time zone (America/Los_Angeles); 2026-12-06 was read at 04:12 UTC, before that day ended there, so it can be partial."
  },
  {
   "provider": "google-ads",
   "time_zones": [
    "America/Toronto"
   ],
   "last_day": "2026-12-06",
   "last_day_complete": true,
   "note": "Google reports days in the ad account's time zone (America/Toronto); 2026-12-06 had ended there before the last sync."
  }
 ],
 "comparison": {
  "window": {
   "since": "2026-11-23",
   "until": "2026-11-29"
  },
  "days": 7,
  "note": "Each change is current minus previous in the metric's own unit; change_pct is relative to the previous value and null when that is zero or missing. Money is compared only within one currency, results only under one label, ROAS only on one basis.",
  "totals": [
   {
    "provider": "meta-ads",
    "currency": "USD",
    "spend": {
     "current": 2031.65,
     "previous": 1702.3,
     "change": 329.35,
     "change_pct": 19.3
    },
    "impressions": {
     "current": 213200,
     "previous": 181900,
     "change": 31300,
     "change_pct": 17.2
    },
    "clicks": {
     "current": 2309,
     "previous": 2022,
     "change": 287,
     "change_pct": 14.2
    },
    "conversions": {
     "current": 61,
     "previous": 58,
     "change": 3,
     "change_pct": 5.2
    },
    "conversion_value": {
     "current": 5480.2,
     "previous": 5120.7,
     "change": 359.5,
     "change_pct": 7.0
    },
    "roas": {
     "current": 2.92,
     "previous": 3.26,
     "change": -0.34,
     "change_pct": -10.4
    },
    "note": null
   },
   {
    "provider": "google-ads",
    "currency": "CAD",
    "spend": {
     "current": 1584.55,
     "previous": 1601.2,
     "change": -16.65,
     "change_pct": -1.0
    },
    "impressions": {
     "current": 69580,
     "previous": 69170,
     "change": 410,
     "change_pct": 0.6
    },
    "clicks": {
     "current": 2020,
     "previous": 2037,
     "change": -17,
     "change_pct": -0.8
    },
    "conversions": {
     "current": 37,
     "previous": 39,
     "change": -2,
     "change_pct": -5.1
    },
    "conversion_value": {
     "current": 3410.0,
     "previous": 3522.1,
     "change": -112.1,
     "change_pct": -3.2
    },
    "roas": {
     "current": 2.15,
     "previous": 2.2,
     "change": -0.05,
     "change_pct": -2.3
    },
    "note": "Mixed bases: one campaign is purchase_only and two are all_conversions, so this ROAS counts every primary conversion action."
   },
   {
    "provider": "linkedin-ads",
    "currency": "USD",
    "spend": {
     "current": 233.7,
     "previous": 268.1,
     "change": -34.4,
     "change_pct": -12.8
    },
    "impressions": {
     "current": 7810,
     "previous": 8930,
     "change": -1120,
     "change_pct": -12.5
    },
    "clicks": {
     "current": 49,
     "previous": 57,
     "change": -8,
     "change_pct": -14.0
    },
    "conversions": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "conversion_value": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "roas": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "note": "LinkedIn reports no conversion value; ROAS is not reported."
   }
  ],
  "campaigns": [
   {
    "provider": "meta-ads",
    "campaign_id": "120214455660001",
    "name": "Holiday Gift Subscriptions - Prospecting",
    "currency": "USD",
    "results_label": "Purchases",
    "previous_had_activity": true,
    "spend": {
     "current": 1442.8,
     "previous": 1180.4,
     "change": 262.4,
     "change_pct": 22.2
    },
    "results": {
     "current": 34,
     "previous": 33,
     "change": 1,
     "change_pct": 3.0
    },
    "impressions": {
     "current": 113200,
     "previous": 95400,
     "change": 17800,
     "change_pct": 18.7
    },
    "clicks": {
     "current": 1630,
     "previous": 1402,
     "change": 228,
     "change_pct": 16.3
    },
    "ctr": {
     "current": 1.44,
     "previous": 1.47,
     "change": -0.03,
     "change_pct": -2.0
    },
    "cpc": {
     "current": 0.89,
     "previous": 0.84,
     "change": 0.05,
     "change_pct": 6.0
    },
    "cpa": {
     "current": 42.44,
     "previous": 35.77,
     "change": 6.67,
     "change_pct": 18.6
    },
    "conversion_value": {
     "current": 3201.5,
     "previous": 3050.1,
     "change": 151.4,
     "change_pct": 5.0
    },
    "roas": {
     "current": 2.22,
     "previous": 2.58,
     "change": -0.36,
     "change_pct": -14.0
    },
    "note": null
   },
   {
    "provider": "google-ads",
    "campaign_id": "2093344502",
    "name": "Search - Generic Coffee Subscription",
    "currency": "CAD",
    "results_label": "Conversions",
    "previous_had_activity": true,
    "spend": {
     "current": 812.35,
     "previous": 826.3,
     "change": -13.95,
     "change_pct": -1.7
    },
    "results": {
     "current": 9,
     "previous": 10,
     "change": -1,
     "change_pct": -10.0
    },
    "impressions": {
     "current": 14300,
     "previous": 14650,
     "change": -350,
     "change_pct": -2.4
    },
    "clicks": {
     "current": 610,
     "previous": 622,
     "change": -12,
     "change_pct": -1.9
    },
    "ctr": {
     "current": 4.27,
     "previous": 4.25,
     "change": 0.02,
     "change_pct": 0.5
    },
    "cpc": {
     "current": 1.33,
     "previous": 1.33,
     "change": 0.0,
     "change_pct": 0.0
    },
    "cpa": {
     "current": 90.26,
     "previous": 82.63,
     "change": 7.63,
     "change_pct": 9.2
    },
    "conversion_value": {
     "current": 960.0,
     "previous": 1012.1,
     "change": -52.1,
     "change_pct": -5.1
    },
    "roas": {
     "current": 1.18,
     "previous": 1.22,
     "change": -0.04,
     "change_pct": -3.3
    },
    "note": null
   },
   {
    "provider": "google-ads",
    "campaign_id": "2093344503",
    "name": "PMax - Whole Bean",
    "currency": "CAD",
    "results_label": "Conversions",
    "previous_had_activity": true,
    "spend": {
     "current": 485.8,
     "previous": 484.8,
     "change": 1.0,
     "change_pct": 0.2
    },
    "results": {
     "current": 6,
     "previous": 6,
     "change": 0,
     "change_pct": 0.0
    },
    "impressions": {
     "current": 50900,
     "previous": 50100,
     "change": 800,
     "change_pct": 1.6
    },
    "clicks": {
     "current": 720,
     "previous": 715,
     "change": 5,
     "change_pct": 0.7
    },
    "ctr": {
     "current": 1.41,
     "previous": 1.43,
     "change": -0.02,
     "change_pct": -1.4
    },
    "cpc": {
     "current": 0.67,
     "previous": 0.68,
     "change": -0.01,
     "change_pct": -1.5
    },
    "cpa": {
     "current": 80.97,
     "previous": 80.8,
     "change": 0.17,
     "change_pct": 0.2
    },
    "conversion_value": {
     "current": 820.0,
     "previous": 820.0,
     "change": 0.0,
     "change_pct": 0.0
    },
    "roas": {
     "current": 1.69,
     "previous": 1.69,
     "change": 0.0,
     "change_pct": 0.0
    },
    "note": null
   },
   {
    "provider": "meta-ads",
    "campaign_id": "120214455660002",
    "name": "Retargeting - Cart Viewers",
    "currency": "USD",
    "results_label": "Purchases",
    "previous_had_activity": true,
    "spend": {
     "current": 431.25,
     "previous": 390.1,
     "change": 41.15,
     "change_pct": 10.5
    },
    "results": {
     "current": 27,
     "previous": 25,
     "change": 2,
     "change_pct": 8.0
    },
    "impressions": {
     "current": 22100,
     "previous": 20400,
     "change": 1700,
     "change_pct": 8.3
    },
    "clicks": {
     "current": 498,
     "previous": 470,
     "change": 28,
     "change_pct": 6.0
    },
    "ctr": {
     "current": 2.25,
     "previous": 2.3,
     "change": -0.05,
     "change_pct": -2.2
    },
    "cpc": {
     "current": 0.87,
     "previous": 0.83,
     "change": 0.04,
     "change_pct": 4.8
    },
    "cpa": {
     "current": 15.97,
     "previous": 15.6,
     "change": 0.37,
     "change_pct": 2.4
    },
    "conversion_value": {
     "current": 2278.7,
     "previous": 2070.6,
     "change": 208.1,
     "change_pct": 10.1
    },
    "roas": {
     "current": 5.28,
     "previous": 5.31,
     "change": -0.03,
     "change_pct": -0.6
    },
    "note": null
   },
   {
    "provider": "google-ads",
    "campaign_id": "2093344501",
    "name": "Search - Brand",
    "currency": "CAD",
    "results_label": "Conversions",
    "previous_had_activity": true,
    "spend": {
     "current": 286.4,
     "previous": 290.1,
     "change": -3.7,
     "change_pct": -1.3
    },
    "results": {
     "current": 22,
     "previous": 23,
     "change": -1,
     "change_pct": -4.3
    },
    "impressions": {
     "current": 4380,
     "previous": 4420,
     "change": -40,
     "change_pct": -0.9
    },
    "clicks": {
     "current": 690,
     "previous": 700,
     "change": -10,
     "change_pct": -1.4
    },
    "ctr": {
     "current": 15.75,
     "previous": 15.84,
     "change": -0.09,
     "change_pct": -0.6
    },
    "cpc": {
     "current": 0.42,
     "previous": 0.41,
     "change": 0.01,
     "change_pct": 2.4
    },
    "cpa": {
     "current": 13.02,
     "previous": 12.61,
     "change": 0.41,
     "change_pct": 3.3
    },
    "conversion_value": {
     "current": 1630.0,
     "previous": 1690.0,
     "change": -60.0,
     "change_pct": -3.6
    },
    "roas": {
     "current": 5.69,
     "previous": 5.83,
     "change": -0.14,
     "change_pct": -2.4
    },
    "note": null
   },
   {
    "provider": "linkedin-ads",
    "campaign_id": "618820044",
    "name": "Fernhill for Offices - Lead Gen",
    "currency": "USD",
    "results_label": "Leads",
    "previous_had_activity": true,
    "spend": {
     "current": 233.7,
     "previous": 268.1,
     "change": -34.4,
     "change_pct": -12.8
    },
    "results": {
     "current": 3,
     "previous": 4,
     "change": -1,
     "change_pct": -25.0
    },
    "impressions": {
     "current": 7810,
     "previous": 8930,
     "change": -1120,
     "change_pct": -12.5
    },
    "clicks": {
     "current": 49,
     "previous": 57,
     "change": -8,
     "change_pct": -14.0
    },
    "ctr": {
     "current": 0.63,
     "previous": 0.64,
     "change": -0.01,
     "change_pct": -1.6
    },
    "cpc": {
     "current": 4.77,
     "previous": 4.7,
     "change": 0.07,
     "change_pct": 1.5
    },
    "cpa": {
     "current": 77.9,
     "previous": 67.03,
     "change": 10.87,
     "change_pct": 16.2
    },
    "conversion_value": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "roas": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "note": null
   },
   {
    "provider": "meta-ads",
    "campaign_id": "120214455660003",
    "name": "Cold Brew Kit - Video Views",
    "currency": "USD",
    "results_label": "Impressions",
    "previous_had_activity": true,
    "spend": {
     "current": 157.6,
     "previous": 131.8,
     "change": 25.8,
     "change_pct": 19.6
    },
    "results": {
     "current": 77900,
     "previous": 66100,
     "change": 11800,
     "change_pct": 17.9
    },
    "impressions": {
     "current": 77900,
     "previous": 66100,
     "change": 11800,
     "change_pct": 17.9
    },
    "clicks": {
     "current": 181,
     "previous": 150,
     "change": 31,
     "change_pct": 20.7
    },
    "ctr": {
     "current": 0.23,
     "previous": 0.23,
     "change": 0.0,
     "change_pct": 0.0
    },
    "cpc": {
     "current": 0.87,
     "previous": 0.88,
     "change": -0.01,
     "change_pct": -1.1
    },
    "cpa": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "conversion_value": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "roas": {
     "current": null,
     "previous": null,
     "change": null,
     "change_pct": null
    },
    "note": null
   }
  ],
  "dropped_campaigns": [],
  "dropped_campaigns_withheld_count": 0
 },
 "totals_by_currency": [
  {
   "currency": "USD",
   "spend": 2265.35,
   "conversion_value": 5480.2,
   "leads": 3
  },
  {
   "currency": "CAD",
   "spend": 1584.55,
   "conversion_value": 3410.0,
   "leads": null
  }
 ],
 "leads_total": 3,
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
 }
}
