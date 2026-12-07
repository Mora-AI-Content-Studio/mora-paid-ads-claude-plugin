{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": null,
 "accounts": [],
 "coverage": {
  "includes": "For each provider (Google Ads, Meta Ads, LinkedIn Ads) with a connected, SELECTED ad account in this workspace: the account id/name, its billing currency, the first and last calendar day it has ANY stored daily-metrics row for, its own last successful sync time, and whether that connection is currently healthy.",
  "excludes": [
   "This is sync/import status, never spend or performance — call get_paid_campaign_performance for the actual numbers.",
   "A stored day only means a metrics row was written for it; a $0 day still writes a row, so this cannot distinguish \"no spend\" from \"not much spend\".",
   "Covers paid ad accounts only — no Shopify, GA4, or organic platform coverage."
  ]
 },
 "note": "No connected, selected ad account in the \"Fernhill Coffee\" workspace. Give the person these links to connect an account in Mora, with the \"Fernhill Coffee\" workspace chosen first: Google Ads: https://app.mora-marketer.com/settings/integrations?connect=google-ads; Meta Ads: https://app.mora-marketer.com/settings/integrations?connect=meta-ads; LinkedIn Ads: https://app.mora-marketer.com/settings/integrations?connect=linkedin-ads. Once it is connected and synced, call this tool again."
}
