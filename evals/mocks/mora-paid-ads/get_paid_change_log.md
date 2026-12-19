{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "window": {
  "since": "2026-11-07",
  "until": "2026-12-07",
  "days": 30
 },
 "accounts": [
  {
   "provider": "meta-ads",
   "account_id": "1029384756",
   "account_name": "Fernhill Coffee US",
   "watched_since": "2026-10-02T06:00:00.000Z",
   "history_complete_since": null,
   "history_status": "not_read",
   "history_last_read_at": null
  },
  {
   "provider": "google-ads",
   "account_id": "4829137720",
   "account_name": "Fernhill Coffee Canada",
   "watched_since": "2026-10-02T06:00:00.000Z",
   "history_complete_since": null,
   "history_status": "not_read",
   "history_last_read_at": null
  }
 ],
 "changes": [
  {
   "provider": "meta-ads",
   "account_id": "1029384756",
   "object_kind": "campaign",
   "object_id": "120214455660001",
   "object_name": "Holiday Gift Subscriptions - Prospecting",
   "field": "daily_budget",
   "before_value": "15000",
   "after_value": "25000",
   "budget_unit": "minor",
   "currency": "USD",
   "made_by": "outside_mora",
   "seen_after": "2026-12-05T10:05:00.000Z",
   "seen_by": "2026-12-05T16:05:00.000Z",
   "sentence": "The daily budget of \"Holiday Gift Subscriptions - Prospecting\" changed from $150.00 to $250.00, outside Mora.",
   "who": null
  },
  {
   "provider": "google-ads",
   "account_id": "4829137720",
   "object_kind": "campaign",
   "object_id": "2093344502",
   "object_name": "Search - Generic Coffee Subscription",
   "field": "status",
   "before_value": "PAUSED",
   "after_value": "ENABLED",
   "budget_unit": null,
   "currency": "CAD",
   "made_by": "outside_mora",
   "seen_after": "2026-11-30T04:00:00.000Z",
   "seen_by": "2026-11-30T10:00:00.000Z",
   "sentence": "\"Search - Generic Coffee Subscription\" went from PAUSED to ENABLED, outside Mora.",
   "who": null
  },
  {
   "provider": "google-ads",
   "account_id": "4829137720",
   "object_kind": "campaign",
   "object_id": "2093344502",
   "object_name": "Search - Generic Coffee Subscription",
   "field": "status",
   "before_value": "ENABLED",
   "after_value": "PAUSED",
   "budget_unit": null,
   "currency": "CAD",
   "made_by": "mora",
   "seen_after": "2026-11-28T16:00:00.000Z",
   "seen_by": "2026-11-28T22:00:00.000Z",
   "sentence": "\"Search - Generic Coffee Subscription\" went from ENABLED to PAUSED, by Mora.",
   "who": null
  },
  {
   "provider": "google-ads",
   "account_id": "4829137720",
   "object_kind": "campaign_budget",
   "object_id": "11873301",
   "object_name": "Search - Brand",
   "field": "daily_budget",
   "before_value": "40000000",
   "after_value": "55000000",
   "budget_unit": "micros",
   "currency": "CAD",
   "made_by": "outside_mora",
   "seen_after": "2026-11-18T04:00:00.000Z",
   "seen_by": "2026-11-18T10:00:00.000Z",
   "sentence": "The daily budget of \"Search - Brand\" changed from 40.00 CAD to 55.00 CAD, outside Mora.",
   "who": null
  }
 ],
 "truncated": false,
 "events": [],
 "events_truncated": false,
 "not_covered": [
  "LinkedIn Ads: the watch does not read LinkedIn budgets or statuses.",
  "Who made an outside change in the ad tool: Meta activities and Google change history are not read yet.",
  "Changes other than daily budget and on/off status (bids, targeting, ads, lifetime budgets).",
  "Ad accounts this workspace has not connected and selected."
 ],
 "note": "Each change was seen between two syncs (seen_after to seen_by), so its time is a range. Budgets are in each account's own currency and unit and are never added together."
}
