{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "provider": "meta-ads",
 "status": "ok",
 "evidence_class": "provider_reported_with_mora_reading",
 "window": {
  "since": "2026-09-08",
  "until": "2026-12-06",
  "days": 90
 },
 "reading_version": 3,
 "ads": [
  {
   "ad_id": "120214455670011",
   "name": "Gift card unboxing - 9x16",
   "campaign_id": "120214455660001",
   "ad_set_id": "120214455661001",
   "read_status": "read",
   "opening": "Give a year of fresh coffee.",
   "offer": {
    "state": "no",
    "line": null
   },
   "other_lines": [
    "Fresh-roasted beans at their door every month."
   ],
   "result_label": "Purchases",
   "currency": "USD",
   "spend": 4310.7,
   "results": 121
  },
  {
   "ad_id": "120214455670012",
   "name": "Roaster video - 1x1",
   "campaign_id": "120214455660001",
   "ad_set_id": "120214455661001",
   "read_status": "read",
   "opening": "Meet the people who roast your beans.",
   "offer": {
    "state": "no",
    "line": null
   },
   "other_lines": [
    "Shipped within 48 hours of roasting."
   ],
   "result_label": "Purchases",
   "currency": "USD",
   "spend": 2410.85,
   "results": 63
  },
  {
   "ad_id": "120214455670013",
   "name": "Holiday 20% off - carousel",
   "campaign_id": "120214455660001",
   "ad_set_id": "120214455661001",
   "read_status": "read",
   "opening": "20% off every holiday gift subscription.",
   "offer": {
    "state": "yes",
    "line": "This week only: 20% off any 3, 6 or 12 month gift subscription."
   },
   "other_lines": [],
   "result_label": "Purchases",
   "currency": "USD",
   "spend": 619.53,
   "results": 13
  },
  {
   "ad_id": "120214455670021",
   "name": "Cart reminder - static",
   "campaign_id": "120214455660002",
   "ad_set_id": "120214455662001",
   "read_status": "read",
   "opening": "Your beans are still in the cart.",
   "offer": {
    "state": "yes",
    "line": "Free shipping on your first bag."
   },
   "other_lines": [],
   "result_label": "Purchases",
   "currency": "USD",
   "spend": 4405.2,
   "results": 201
  },
  {
   "ad_id": "120214455670031",
   "name": "Cold brew pour - 9x16",
   "campaign_id": "120214455660003",
   "ad_set_id": "120214455663001",
   "read_status": "not_read_yet",
   "opening": null,
   "offer": {
    "state": null,
    "line": null
   },
   "other_lines": [],
   "result_label": null,
   "currency": "USD",
   "spend": 1802.3,
   "results": null
  }
 ],
 "comparisons": [
  {
   "feature": "states_an_offer",
   "result_label": "Purchases",
   "currency": "USD",
   "ad_sets": [
    {
     "campaign_id": "120214455660001",
     "ad_set_id": "120214455661001",
     "state": "too_early",
     "reasons": [
      "The side that states an offer has 13 purchases on the days both sides ran; each side needs at least 20."
     ],
     "result_label": "Purchases",
     "currency": "USD",
     "with_offer": {
      "ads": 1,
      "results": 13,
      "spend": 619.53,
      "impressions": 62400,
      "cost_per_result": 47.66,
      "click_rate": 0.0124,
      "cost_per_thousand_impressions": 9.93
     },
     "without_offer": {
      "ads": 2,
      "results": 41,
      "spend": 1472.1,
      "impressions": 118300,
      "cost_per_result": 35.9,
      "click_rate": 0.0141,
      "cost_per_thousand_impressions": 12.44
     },
     "shared_days": 5,
     "sentence": "Too early to say whether the ad that states an offer costs less per purchase in this ad set: it has 13 purchases on the 5 days both sides ran, and each side needs at least 20.",
     "figures_sentence": "On the 5 shared days: with an offer, 619.53 USD for 13 purchases (47.66 USD each); without, 1,472.10 USD for 41 purchases (35.90 USD each).",
     "ads_left_out": []
    }
   ],
   "roll_up": "too_early",
   "sentence": "Too early: in the one ad set with ads on both sides, the ad that states an offer does not yet have enough purchases to compare."
  }
 ],
 "other_ad_sets": [
  {
   "campaign_id": "120214455660002",
   "ad_set_id": "120214455662001",
   "state": "not_compared",
   "reasons": [
    "Every read ad in this ad set states an offer, so there is nothing to compare it with."
   ],
   "result_label": "Purchases",
   "currency": "USD",
   "with_offer": null,
   "without_offer": null,
   "shared_days": 0,
   "sentence": "Not compared: every read ad in this ad set states an offer.",
   "figures_sentence": null,
   "ads_left_out": []
  }
 ],
 "labels_compared": [
  "offer"
 ],
 "labels_not_compared": [
  "hook",
  "angle",
  "format"
 ],
 "nothing_to_compare_sentence": null,
 "suggestion": "Read this again once the offer ad has 20 purchases on shared days; at its current rate that is about 4 more days.",
 "not_read_count": 1,
 "next_read": "Mora reads new ads once a day; the next read is 2026-12-08.",
 "assumptions": [
  "Meta decides how much each ad is shown, so the figures describe what happened and are not a test."
 ],
 "truncated": false,
 "note": "Only the offer is compared; no other label has passed its accuracy check. Figures are never added across ad sets, campaigns, result labels or currencies."
}
