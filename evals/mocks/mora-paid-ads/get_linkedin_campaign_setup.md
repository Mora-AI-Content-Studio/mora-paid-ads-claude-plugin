{
 "state": "ok",
 "campaignId": "618820044",
 "campaignName": "Fernhill for Offices - Lead Gen",
 "campaignGroupId": "712004410",
 "campaignGroupName": "Offices 2026",
 "status": "ACTIVE",
 "servingStatuses": [
  "RUNNABLE"
 ],
 "type": "SPONSORED_UPDATES",
 "objectiveType": "LEAD_GENERATION",
 "format": "SINGLE_IMAGE",
 "costType": "CPM",
 "schedule": {
  "start": "2026-09-15T00:00:00.000Z",
  "end": null
 },
 "locale": {
  "country": "US",
  "language": "en"
 },
 "budgets": {
  "campaignDailyAmount": 40,
  "campaignDailyCurrency": "USD",
  "campaignTotalAmount": null,
  "campaignTotalCurrency": null,
  "groupDailyAmount": null,
  "groupDailyCurrency": null,
  "groupTotalAmount": 6000,
  "groupTotalCurrency": "USD",
  "unitCostAmount": 28.5,
  "unitCostCurrency": "USD"
 },
 "targeting": {
  "facets": [
   {
    "operator": "OR",
    "facet": "urn:li:adTargetingFacet:locations",
    "values": [
     "urn:li:geo:103644278"
    ]
   },
   {
    "operator": "OR",
    "facet": "urn:li:adTargetingFacet:titles",
    "values": [
     "urn:li:title:1586",
     "urn:li:title:2109"
    ]
   },
   {
    "operator": "OR",
    "facet": "urn:li:adTargetingFacet:staffCountRanges",
    "values": [
     "urn:li:staffCountRange:(51,200)",
     "urn:li:staffCountRange:(201,500)"
    ]
   }
  ],
  "raw": null,
  "note": "Values are raw LinkedIn URNs (urn:li:adTargetingFacet:*) — this sync never resolves a URN to a human-readable name. Read the URN's last segment as an opaque id, never guess a label for it."
 },
 "delivery": {
  "audienceExpansionEnabled": true,
  "offsiteDeliveryEnabled": false,
  "creativeSelection": "OPTIMIZED",
  "politicalIntent": "NOT_POLITICAL",
  "connectedTelevisionOnly": false,
  "associatedEntity": "urn:li:organization:80455123"
 },
 "creatives": [
  {
   "creativeId": "618830101",
   "name": "Fresh beans for the office - trial",
   "intendedStatus": "ACTIVE",
   "servingStatus": "RUNNABLE",
   "commentary": "Your team's coffee, roasted this week and delivered every two weeks. Start a free two-week office trial.",
   "headline": "Office coffee, roasted this week",
   "ctaLabel": "SIGN_UP",
   "landingUrl": "https://fernhillcoffee.com/offices",
   "mediaType": "IMAGE",
   "mediaUrn": "urn:li:digitalmediaAsset:D4E10AQH7x",
   "contentHydrationStatus": "hydrated",
   "contentHydrationDetail": null,
   "contentHydratedAt": "2026-12-07T03:41:00.000Z"
  }
 ],
 "creativesWithheldCount": 0,
 "syncNote": null,
 "cannotSee": [
  "Delivery/performance (spend, impressions, clicks, results) — use get_campaign_performance or get_linkedin_campaign_health.",
  "Human-readable names for targeting URNs — LinkedIn sync stores URNs only, never a resolved facet name."
 ]
}
