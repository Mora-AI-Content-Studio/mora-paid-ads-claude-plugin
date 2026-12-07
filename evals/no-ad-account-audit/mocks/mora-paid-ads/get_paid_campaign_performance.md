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
   "provider": "google-ads",
   "connected": false,
   "campaigns_synced": 0,
   "campaigns_with_delivery": 0,
   "connection_health": {
    "is_healthy": false,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": null,
    "reconnect_url": null
   },
   "delivery_status": []
  },
  {
   "provider": "meta-ads",
   "connected": false,
   "campaigns_synced": 0,
   "campaigns_with_delivery": 0,
   "connection_health": {
    "is_healthy": false,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": null,
    "reconnect_url": null
   },
   "delivery_status": []
  },
  {
   "provider": "linkedin-ads",
   "connected": false,
   "campaigns_synced": 0,
   "campaigns_with_delivery": 0,
   "connection_health": {
    "is_healthy": false,
    "auth_failure_count": 0,
    "last_error": null,
    "last_synced_at": null,
    "reconnect_url": null
   },
   "delivery_status": []
  }
 ],
 "campaigns": [],
 "provider_totals": [],
 "time_zone_notes": [],
 "totals_by_currency": [],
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
 "note": "No Google Ads, Meta Ads or LinkedIn Ads account is connected for the \"Fernhill Coffee\" workspace. Give the person these links to connect an account in Mora, with the \"Fernhill Coffee\" workspace chosen first: Google Ads: https://app.mora-marketer.com/settings/integrations?connect=google-ads; Meta Ads: https://app.mora-marketer.com/settings/integrations?connect=meta-ads; LinkedIn Ads: https://app.mora-marketer.com/settings/integrations?connect=linkedin-ads. Once it is connected and synced, call this tool again."
}
