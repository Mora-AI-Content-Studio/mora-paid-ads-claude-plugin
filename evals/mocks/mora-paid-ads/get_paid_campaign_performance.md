{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-11-07",
  "until": "2026-12-06",
  "days": 30,
  "requested_days": 30,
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
   "spend": 5240.18,
   "impressions": 412300,
   "clicks": 6104,
   "landing_page_clicks": 5005,
   "ctr": 1.48,
   "cpc": 0.86,
   "cpm": 12.71,
   "roas": 2.65,
   "conversions": 142,
   "conversion_value": 13876.4,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 142
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 36.9,
   "purchase_conversions": 142,
   "purchase_conversion_value": 13876.4
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344502",
   "ad_account_id": "4829137720",
   "name": "Search - Generic Coffee Subscription",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 3486.9,
   "impressions": 61200,
   "clicks": 2645,
   "landing_page_clicks": null,
   "ctr": 4.32,
   "cpc": 1.32,
   "cpm": 56.98,
   "roas": 1.18,
   "conversions": 41,
   "conversion_value": 4120.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 41
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 22 worth 2310.00 CAD (ROAS 0.66).",
   "cpa": 85.05,
   "purchase_conversions": 22,
   "purchase_conversion_value": 2310.0,
   "purchase_split_coverage": {
    "typed_days": 21,
    "total_days": 30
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
   "spend": 2105.6,
   "impressions": 220400,
   "clicks": 3110,
   "landing_page_clicks": null,
   "ctr": 1.41,
   "cpc": 0.68,
   "cpm": 9.55,
   "roas": 2.56,
   "conversions": 58,
   "conversion_value": 5380.0,
   "objective": "PERFORMANCE_MAX",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 58
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "all_conversions",
   "roas_note": "all_conversions: conversion value from every primary conversion action, including Add to cart; purchases alone were 49 worth 4870.00 CAD (ROAS 2.31).",
   "cpa": 36.3,
   "purchase_conversions": 49,
   "purchase_conversion_value": 4870.0,
   "purchase_split_coverage": {
    "typed_days": 21,
    "total_days": 30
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
   "spend": 1930.55,
   "impressions": 98400,
   "clicks": 2210,
   "landing_page_clicks": 1812,
   "ctr": 2.25,
   "cpc": 0.87,
   "cpm": 19.62,
   "roas": 3.68,
   "conversions": 88,
   "conversion_value": 7105.2,
   "objective": "OUTCOME_SALES",
   "leads": null,
   "results": {
    "label": "Purchases",
    "value": 88
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:12:00.000Z"
   },
   "link_clicks": null,
   "link_ctr": null,
   "link_cpc": null,
   "roas_basis": "purchase_value",
   "roas_note": null,
   "cpa": 21.94,
   "purchase_conversions": 88,
   "purchase_conversion_value": 7105.2
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344501",
   "ad_account_id": "4829137720",
   "name": "Search - Brand",
   "status": "ENABLED",
   "currency": "CAD",
   "spend": 1210.35,
   "impressions": 18450,
   "clicks": 2890,
   "landing_page_clicks": null,
   "ctr": 15.66,
   "cpc": 0.42,
   "cpm": 65.6,
   "roas": 5.73,
   "conversions": 96,
   "conversion_value": 6940.0,
   "objective": "SEARCH",
   "leads": null,
   "results": {
    "label": "Conversions",
    "value": 96
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-06",
    "last_synced_at": "2026-12-07T04:05:00.000Z"
   },
   "roas_basis": "purchase_only",
   "roas_note": null,
   "cpa": 12.61,
   "purchase_conversions": 96,
   "purchase_conversion_value": 6940.0,
   "purchase_split_coverage": {
    "typed_days": 30,
    "total_days": 30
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
   "spend": 1148.0,
   "impressions": 38210,
   "clicks": 241,
   "landing_page_clicks": null,
   "ctr": 0.63,
   "cpc": 4.76,
   "cpm": 30.04,
   "roas": null,
   "conversions": null,
   "conversion_value": null,
   "objective": "LEAD_GENERATION",
   "leads": 17,
   "results": {
    "label": "Leads",
    "value": 17
   },
   "delivery": {
    "delivery_rows_in_window": 30,
    "last_delivery_date": "2026-12-05",
    "last_synced_at": "2026-12-07T03:40:00.000Z"
   },
   "roas_basis": null,
   "roas_note": "LinkedIn reports no conversion value for this campaign; ROAS is not reported.",
   "cpa": 67.53,
   "lead_breakdown": {
    "lead_form_leads": 17,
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
   "spend": 612.4,
   "impressions": 301200,
   "clicks": 702,
   "landing_page_clicks": 576,
   "ctr": 0.23,
   "cpc": 0.87,
   "cpm": 2.03,
   "roas": null,
   "conversions": null,
   "conversion_value": null,
   "objective": "OUTCOME_AWARENESS",
   "leads": null,
   "results": {
    "label": "Impressions",
    "value": 301200
   },
   "delivery": {
    "delivery_rows_in_window": 30,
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
   "spend": 7783.13,
   "impressions": 811900,
   "clicks": 9016,
   "conversions": 230,
   "conversion_value": 20981.6,
   "purchase_conversions": 230,
   "purchase_conversion_value": 20981.6,
   "roas": 2.93,
   "roas_basis": "purchase_value",
   "note": "ROAS covers the sales campaigns only; the awareness campaign counts no conversion."
  },
  {
   "provider": "google-ads",
   "currency": "CAD",
   "campaign_count": 3,
   "delivered_campaign_count": 3,
   "spend": 6802.85,
   "impressions": 300050,
   "clicks": 8645,
   "conversions": 195,
   "conversion_value": 16440.0,
   "purchase_conversions": 167,
   "purchase_conversion_value": 14120.0,
   "roas": 2.42,
   "roas_basis": "all_conversions",
   "note": "Mixed bases: one campaign is purchase_only and two are all_conversions, so this ROAS counts every primary conversion action."
  },
  {
   "provider": "linkedin-ads",
   "currency": "USD",
   "campaign_count": 1,
   "delivered_campaign_count": 1,
   "spend": 1148.0,
   "impressions": 38210,
   "clicks": 241,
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
   "since": "2026-10-08",
   "until": "2026-11-06"
  },
  "days": 30,
  "note": "Each change is current minus previous in the metric's own unit; change_pct is relative to the previous value and null when that is zero or missing. Money is compared only within one currency, results only under one label, ROAS only on one basis.",
  "totals": [
   {
    "provider": "meta-ads",
    "currency": "USD",
    "spend": {
     "current": 7783.13,
     "previous": 6120.44,
     "change": 1662.69,
     "change_pct": 27.2
    },
    "impressions": {
     "current": 811900,
     "previous": 640100,
     "change": 171800,
     "change_pct": 26.8
    },
    "clicks": {
     "current": 9016,
     "previous": 7450,
     "change": 1566,
     "change_pct": 21.0
    },
    "conversions": {
     "current": 230,
     "previous": 214,
     "change": 16,
     "change_pct": 7.5
    },
    "conversion_value": {
     "current": 20981.6,
     "previous": 18402.1,
     "change": 2579.5,
     "change_pct": 14.0
    },
    "roas": {
     "current": 2.93,
     "previous": 3.28,
     "change": -0.35,
     "change_pct": -10.7
    },
    "note": null
   },
   {
    "provider": "google-ads",
    "currency": "CAD",
    "spend": {
     "current": 6802.85,
     "previous": 6955.2,
     "change": -152.35,
     "change_pct": -2.2
    },
    "impressions": {
     "current": 300050,
     "previous": 300930,
     "change": -880,
     "change_pct": -0.3
    },
    "clicks": {
     "current": 8645,
     "previous": 8731,
     "change": -86,
     "change_pct": -1.0
    },
    "conversions": {
     "current": 195,
     "previous": 201,
     "change": -6,
     "change_pct": -3.0
    },
    "conversion_value": {
     "current": 16440.0,
     "previous": 17010.4,
     "change": -570.4,
     "change_pct": -3.4
    },
    "roas": {
     "current": 2.42,
     "previous": 2.45,
     "change": -0.03,
     "change_pct": -1.2
    },
    "note": "Mixed bases: one campaign is purchase_only and two are all_conversions, so this ROAS counts every primary conversion action."
   },
   {
    "provider": "linkedin-ads",
    "currency": "USD",
    "spend": {
     "current": 1148.0,
     "previous": 980.0,
     "change": 168.0,
     "change_pct": 17.1
    },
    "impressions": {
     "current": 38210,
     "previous": 33400,
     "change": 4810,
     "change_pct": 14.4
    },
    "clicks": {
     "current": 241,
     "previous": 205,
     "change": 36,
     "change_pct": 17.6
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
     "current": 5240.18,
     "previous": 4105.3,
     "change": 1134.88,
     "change_pct": 27.6
    },
    "results": {
     "current": 142,
     "previous": 131,
     "change": 11,
     "change_pct": 8.4
    },
    "impressions": {
     "current": 412300,
     "previous": 330200,
     "change": 82100,
     "change_pct": 24.9
    },
    "clicks": {
     "current": 6104,
     "previous": 5010,
     "change": 1094,
     "change_pct": 21.8
    },
    "ctr": {
     "current": 1.48,
     "previous": 1.52,
     "change": -0.04,
     "change_pct": -2.6
    },
    "cpc": {
     "current": 0.86,
     "previous": 0.82,
     "change": 0.04,
     "change_pct": 4.9
    },
    "cpa": {
     "current": 36.9,
     "previous": 31.34,
     "change": 5.56,
     "change_pct": 17.7
    },
    "conversion_value": {
     "current": 13876.4,
     "previous": 12480.9,
     "change": 1395.5,
     "change_pct": 11.2
    },
    "roas": {
     "current": 2.65,
     "previous": 3.04,
     "change": -0.39,
     "change_pct": -12.8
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
     "current": 3486.9,
     "previous": 3590.25,
     "change": -103.35,
     "change_pct": -2.9
    },
    "results": {
     "current": 41,
     "previous": 44,
     "change": -3,
     "change_pct": -6.8
    },
    "impressions": {
     "current": 61200,
     "previous": 63010,
     "change": -1810,
     "change_pct": -2.9
    },
    "clicks": {
     "current": 2645,
     "previous": 2701,
     "change": -56,
     "change_pct": -2.1
    },
    "ctr": {
     "current": 4.32,
     "previous": 4.29,
     "change": 0.03,
     "change_pct": 0.7
    },
    "cpc": {
     "current": 1.32,
     "previous": 1.33,
     "change": -0.01,
     "change_pct": -0.8
    },
    "cpa": {
     "current": 85.05,
     "previous": 81.6,
     "change": 3.45,
     "change_pct": 4.2
    },
    "conversion_value": {
     "current": 4120.0,
     "previous": 4415.0,
     "change": -295.0,
     "change_pct": -6.7
    },
    "roas": {
     "current": 1.18,
     "previous": 1.23,
     "change": -0.05,
     "change_pct": -4.1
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
     "current": 2105.6,
     "previous": 2124.85,
     "change": -19.25,
     "change_pct": -0.9
    },
    "results": {
     "current": 58,
     "previous": 58,
     "change": 0,
     "change_pct": 0.0
    },
    "impressions": {
     "current": 220400,
     "previous": 218900,
     "change": 1500,
     "change_pct": 0.7
    },
    "clicks": {
     "current": 3110,
     "previous": 3080,
     "change": 30,
     "change_pct": 1.0
    },
    "ctr": {
     "current": 1.41,
     "previous": 1.41,
     "change": 0.0,
     "change_pct": 0.0
    },
    "cpc": {
     "current": 0.68,
     "previous": 0.69,
     "change": -0.01,
     "change_pct": -1.4
    },
    "cpa": {
     "current": 36.3,
     "previous": 36.64,
     "change": -0.34,
     "change_pct": -0.9
    },
    "conversion_value": {
     "current": 5380.0,
     "previous": 5490.0,
     "change": -110.0,
     "change_pct": -2.0
    },
    "roas": {
     "current": 2.56,
     "previous": 2.58,
     "change": -0.02,
     "change_pct": -0.8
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
     "current": 1930.55,
     "previous": 1510.04,
     "change": 420.51,
     "change_pct": 27.8
    },
    "results": {
     "current": 88,
     "previous": 83,
     "change": 5,
     "change_pct": 6.0
    },
    "impressions": {
     "current": 98400,
     "previous": 80100,
     "change": 18300,
     "change_pct": 22.8
    },
    "clicks": {
     "current": 2210,
     "previous": 1890,
     "change": 320,
     "change_pct": 16.9
    },
    "ctr": {
     "current": 2.25,
     "previous": 2.36,
     "change": -0.11,
     "change_pct": -4.7
    },
    "cpc": {
     "current": 0.87,
     "previous": 0.8,
     "change": 0.07,
     "change_pct": 8.8
    },
    "cpa": {
     "current": 21.94,
     "previous": 18.19,
     "change": 3.75,
     "change_pct": 20.6
    },
    "conversion_value": {
     "current": 7105.2,
     "previous": 5921.2,
     "change": 1184.0,
     "change_pct": 20.0
    },
    "roas": {
     "current": 3.68,
     "previous": 3.92,
     "change": -0.24,
     "change_pct": -6.1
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
     "current": 1210.35,
     "previous": 1240.1,
     "change": -29.75,
     "change_pct": -2.4
    },
    "results": {
     "current": 96,
     "previous": 99,
     "change": -3,
     "change_pct": -3.0
    },
    "impressions": {
     "current": 18450,
     "previous": 19020,
     "change": -570,
     "change_pct": -3.0
    },
    "clicks": {
     "current": 2890,
     "previous": 2950,
     "change": -60,
     "change_pct": -2.0
    },
    "ctr": {
     "current": 15.66,
     "previous": 15.51,
     "change": 0.15,
     "change_pct": 1.0
    },
    "cpc": {
     "current": 0.42,
     "previous": 0.42,
     "change": 0.0,
     "change_pct": 0.0
    },
    "cpa": {
     "current": 12.61,
     "previous": 12.53,
     "change": 0.08,
     "change_pct": 0.6
    },
    "conversion_value": {
     "current": 6940.0,
     "previous": 7105.4,
     "change": -165.4,
     "change_pct": -2.3
    },
    "roas": {
     "current": 5.73,
     "previous": 5.73,
     "change": 0.0,
     "change_pct": 0.0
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
     "current": 1148.0,
     "previous": 980.0,
     "change": 168.0,
     "change_pct": 17.1
    },
    "results": {
     "current": 17,
     "previous": 14,
     "change": 3,
     "change_pct": 21.4
    },
    "impressions": {
     "current": 38210,
     "previous": 33400,
     "change": 4810,
     "change_pct": 14.4
    },
    "clicks": {
     "current": 241,
     "previous": 205,
     "change": 36,
     "change_pct": 17.6
    },
    "ctr": {
     "current": 0.63,
     "previous": 0.61,
     "change": 0.02,
     "change_pct": 3.3
    },
    "cpc": {
     "current": 4.76,
     "previous": 4.78,
     "change": -0.02,
     "change_pct": -0.4
    },
    "cpa": {
     "current": 67.53,
     "previous": 70.0,
     "change": -2.47,
     "change_pct": -3.5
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
     "current": 612.4,
     "previous": 505.1,
     "change": 107.3,
     "change_pct": 21.2
    },
    "results": {
     "current": 301200,
     "previous": 229800,
     "change": 71400,
     "change_pct": 31.1
    },
    "impressions": {
     "current": 301200,
     "previous": 229800,
     "change": 71400,
     "change_pct": 31.1
    },
    "clicks": {
     "current": 702,
     "previous": 550,
     "change": 152,
     "change_pct": 27.6
    },
    "ctr": {
     "current": 0.23,
     "previous": 0.24,
     "change": -0.01,
     "change_pct": -4.2
    },
    "cpc": {
     "current": 0.87,
     "previous": 0.92,
     "change": -0.05,
     "change_pct": -5.4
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
   "spend": 8931.13,
   "conversion_value": 20981.6,
   "leads": 17
  },
  {
   "currency": "CAD",
   "spend": 6802.85,
   "conversion_value": 16440.0,
   "leads": null
  }
 ],
 "leads_total": 17,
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
