{
 "state": "ok",
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-11-07",
  "until": "2026-12-06",
  "days": 30
 },
 "accounts": [
  {
   "provider": "google-ads",
   "connected": true,
   "lastSuccessfulSyncAt": "2026-12-07T04:05:00.000Z",
   "coverage": 1
  },
  {
   "provider": "meta-ads",
   "connected": true,
   "lastSuccessfulSyncAt": "2026-12-07T04:12:00.000Z",
   "coverage": 1
  },
  {
   "provider": "linkedin-ads",
   "connected": true,
   "lastSuccessfulSyncAt": "2026-12-07T03:40:00.000Z",
   "coverage": 0.97
  }
 ],
 "areas": [
  {
   "area": "Data",
   "status": "warning",
   "checks": [
    {
     "id": "data.sync_freshness",
     "status": "warning",
     "finding": "LinkedIn Ads has no stored day for 2026-12-06; its last stored delivery day is 2026-12-05.",
     "evidence": "linkedin-ads last_delivery_day 2026-12-05 against 2026-12-06 for Meta Ads and Google Ads; coverage 0.97 of the window.",
     "whatWouldChangeIt": "The next LinkedIn sync storing 2026-12-06."
    }
   ]
  },
  {
   "area": "Delivery",
   "status": "healthy",
   "checks": [
    {
     "id": "delivery.currency_concentration",
     "status": "healthy",
     "finding": "Spend is spread across campaigns in each currency; no campaign holds more than 70% of its currency's spend.",
     "evidence": "USD: largest campaign 5,240.18 of 8,931.13 (58.7%). CAD: largest campaign 3,486.90 of 6,802.85 (51.3%).",
     "whatWouldChangeIt": null
    }
   ]
  },
  {
   "area": "Conversion signal",
   "status": "critical",
   "checks": [
    {
     "id": "conversion.google_non_purchase_primary",
     "status": "critical",
     "finding": "Google Ads counts Add to cart as a primary conversion, so Search - Generic Coffee Subscription reports 41 conversions of which 22 are purchases, and its bidding learns from add-to-carts.",
     "evidence": "Search - Generic Coffee Subscription: 3,486.90 CAD spend, 41 conversions (all_conversions), 22 purchase conversions worth 2,310.00 CAD; primary actions: Purchase (Shopify), Add to cart.",
     "whatWouldChangeIt": "Add to cart set to secondary in Google Ads (Goals > Conversions), leaving Purchase as the only primary action."
    },
    {
     "id": "conversion.linkedin_rule_coverage",
     "status": "warning",
     "finding": "The enabled LinkedIn conversion rule Office trial request names no campaign that delivered in the window, so website conversions from Fernhill for Offices - Lead Gen cannot be counted.",
     "evidence": "Fernhill for Offices - Lead Gen: 1,148.00 USD spend, conversions not reported; rule Office trial request covers campaign 618820011 only.",
     "whatWouldChangeIt": "The rule attached to campaign 618820044 in LinkedIn Campaign Manager."
    },
    {
     "id": "conversion.non_conversion_objective",
     "status": "warning",
     "finding": "612.40 USD (7.9% of Meta Ads spend) ran under an awareness objective that counts no conversion.",
     "evidence": "Cold Brew Kit - Video Views: objective OUTCOME_AWARENESS, 612.40 USD, 301,200 impressions.",
     "whatWouldChangeIt": "A sales objective, or a deliberate decision to keep it as awareness."
    }
   ]
  },
  {
   "area": "Google Auction",
   "status": "warning",
   "checks": [
    {
     "id": "auction.lost_to_budget",
     "status": "warning",
     "finding": "Search - Brand lost 29% of search impression share to budget while returning 5.73 in purchase value per CAD spent.",
     "evidence": "Search - Brand: impression share won 64%, lost to budget 29%, lost to rank 7%; ROAS 5.73 (purchase_only); 1,210.35 CAD spend.",
     "whatWouldChangeIt": "Impression share lost to budget under 10%."
    },
    {
     "id": "auction.lost_to_rank",
     "status": "warning",
     "finding": "Search - Generic Coffee Subscription lost 47% of search impression share to rank.",
     "evidence": "Search - Generic Coffee Subscription: won 41%, lost to budget 12%, lost to rank 47%; 3,486.90 CAD spend.",
     "whatWouldChangeIt": "Higher ad rank: ad relevance, landing page experience or bids."
    }
   ]
  },
  {
   "area": "Structure",
   "status": "warning",
   "checks": [
    {
     "id": "structure.drafts_never_started",
     "status": "warning",
     "finding": "Two Meta Ads campaigns are drafts that never delivered.",
     "evidence": "Spring Blend Preorder (draft since 2026-10-14), Gift Card Retargeting (draft since 2026-11-02): 0 impressions.",
     "whatWouldChangeIt": "Each draft deleted or started."
    }
   ]
  }
 ],
 "manual": [
  {
   "id": "manual.landing_page",
   "label": "Landing page speed and match with each ad's offer",
   "whereToCheck": "Open each ad's landing page on a phone; Meta Ads Manager > Ad preview, Google Ads > Ads > Final URL."
  },
  {
   "id": "manual.capi",
   "label": "Meta Conversions API event match quality",
   "whereToCheck": "Meta Events Manager > Fernhill Pixel > Overview."
  }
 ],
 "nextTests": [
  {
   "templateId": "budget_to_lost_share",
   "hypothesis": "Moving daily budget into Search - Brand recovers impression share lost to budget at a similar ROAS.",
   "basis": "auction.lost_to_budget: 29% lost to budget at ROAS 5.73 (purchase_only)."
  }
 ]
}
