{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee"
 },
 "window_days": 365,
 "providers": [
  {
   "provider": "linkedin-ads",
   "connected": true,
   "synced": true,
   "rules": [
    {
     "id": "18822001",
     "name": "Office trial request",
     "type": "LEAD",
     "category": "LEAD",
     "enabled": true,
     "attribution_windows": {
      "post_click_days": 30,
      "view_through_days": 7
     },
     "value": null,
     "covers_campaign_ids": [
      "618820011"
     ],
     "covers_delivering_campaigns": false
    }
   ],
   "insight_tag": {
    "status": "detected",
    "detail": "Insight Tag active on fernhillcoffee.com",
    "first_party_tracking_enabled": true
   },
   "note": "Office trial request is enabled but names only campaign 618820011, which has not delivered in 365 days; Fernhill for Offices - Lead Gen (618820044) is not covered by any rule."
  },
  {
   "provider": "meta-ads",
   "connected": true,
   "synced": true,
   "rules": [
    {
     "id": "771203345",
     "name": "Subscription started",
     "type": "CUSTOM",
     "category": "PURCHASE",
     "enabled": true,
     "attribution_windows": null,
     "value": null,
     "covers_campaign_ids": null,
     "covers_delivering_campaigns": null
    }
   ],
   "insight_tag": null,
   "datasets": [
    {
     "id": "498812230145567",
     "name": "Fernhill Pixel",
     "available": true,
     "last_event_at": "2026-12-07T03:58:00.000Z",
     "activity_state": "receiving",
     "event_status": "Receiving: last fired 2026-12-07.",
     "activity_checked_at": "2026-12-07T04:12:00.000Z",
     "signal": null
    }
   ],
   "note": "Custom conversions carry name, type and status only; no campaign association, attribution window or value is stored. Conversions API health and event match quality are not tracked."
  },
  {
   "provider": "google-ads",
   "connected": true,
   "synced": true,
   "rules": [
    {
     "id": "6610001",
     "name": "Purchase (Shopify)",
     "type": "WEBPAGE",
     "category": "PURCHASE",
     "enabled": true,
     "attribution_windows": null,
     "value": null,
     "covers_campaign_ids": null,
     "covers_delivering_campaigns": null,
     "primary_for_goal": true
    },
    {
     "id": "6610002",
     "name": "Add to cart",
     "type": "WEBPAGE",
     "category": "ADD_TO_CART",
     "enabled": true,
     "attribution_windows": null,
     "value": null,
     "covers_campaign_ids": null,
     "covers_delivering_campaigns": null,
     "primary_for_goal": true
    },
    {
     "id": "6610003",
     "name": "Pricing page view",
     "type": "WEBPAGE",
     "category": "PAGE_VIEW",
     "enabled": true,
     "attribution_windows": null,
     "value": null,
     "covers_campaign_ids": null,
     "covers_delivering_campaigns": null,
     "primary_for_goal": false
    }
   ],
   "insight_tag": null,
   "note": "A primary action feeds bidding and the Conversions column; a secondary one is reported only. Nothing here says whether an action is receiving events."
  }
 ],
 "delivering_campaigns_365d": [
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660001",
   "campaign_name": "Holiday Gift Subscriptions - Prospecting",
   "objective": "OUTCOME_SALES",
   "spend_365d": 31840.2
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660002",
   "campaign_name": "Retargeting - Cart Viewers",
   "objective": "OUTCOME_SALES",
   "spend_365d": 12205.7
  },
  {
   "provider": "meta-ads",
   "campaign_id": "120214455660003",
   "campaign_name": "Cold Brew Kit - Video Views",
   "objective": "OUTCOME_AWARENESS",
   "spend_365d": 3410.0
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344501",
   "campaign_name": "Search - Brand",
   "objective": "SEARCH",
   "spend_365d": 13020.4
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344502",
   "campaign_name": "Search - Generic Coffee Subscription",
   "objective": "SEARCH",
   "spend_365d": 38110.9
  },
  {
   "provider": "google-ads",
   "campaign_id": "2093344503",
   "campaign_name": "PMax - Whole Bean",
   "objective": "PERFORMANCE_MAX",
   "spend_365d": 22980.1
  },
  {
   "provider": "linkedin-ads",
   "campaign_id": "618820044",
   "campaign_name": "Fernhill for Offices - Lead Gen",
   "objective": "LEAD_GENERATION",
   "spend_365d": 4210.0
  }
 ],
 "coverage": {
  "excludes": [
   "Google: whether a conversion action is receiving events, its attribution window, value and campaign association.",
   "Meta: Conversions API health and event match quality; per-rule campaign association.",
   "How many conversions happened: get_paid_campaign_performance."
  ]
 }
}
