{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-08-01",
  "until": "2026-08-31"
 },
 "accounts": [
  {
   "provider": "meta-ads",
   "account_id": "1029384756",
   "account_name": "Fernhill Coffee US",
   "currency": "USD",
   "first_stored_day": "2026-03-02",
   "last_delivery_day": "2026-12-06",
   "last_synced_at": "2026-12-07T04:12:00.000Z",
   "sync_healthy": true,
   "window_coverage": "measured"
  },
  {
   "provider": "google-ads",
   "account_id": "4829137720",
   "account_name": "Fernhill Coffee Canada",
   "currency": "CAD",
   "first_stored_day": "2026-03-02",
   "last_delivery_day": "2026-12-06",
   "last_synced_at": "2026-12-07T04:05:00.000Z",
   "sync_healthy": true,
   "window_coverage": "measured"
  },
  {
   "provider": "linkedin-ads",
   "account_id": "508812345",
   "account_name": "Fernhill for Offices",
   "currency": "USD",
   "first_stored_day": "2026-09-14",
   "last_delivery_day": "2026-12-05",
   "last_synced_at": "2026-12-07T03:40:00.000Z",
   "sync_healthy": true,
   "window_coverage": "unknown"
  }
 ],
 "coverage": {
  "includes": "For each provider (Google Ads, Meta Ads, LinkedIn Ads) with a connected, SELECTED ad account in this workspace: the account id/name, its billing currency, the first and last calendar day it has ANY stored daily-metrics row for, its own last successful sync time, and whether that connection is currently healthy.",
  "excludes": [
   "This is sync/import status, never spend or performance — call get_paid_campaign_performance for the actual numbers.",
   "A stored day only means a metrics row was written for it; a $0 day still writes a row, so this cannot distinguish \"no spend\" from \"not much spend\".",
   "Covers paid ad accounts only — no Shopify, GA4, or organic platform coverage."
  ]
 }
}
