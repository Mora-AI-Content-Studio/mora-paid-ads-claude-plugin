{
 "workspace": {
  "id": "7c1e4a52-3b9d-4f0e-9a61-2d8f5b7c9e10",
  "name": "Fernhill Coffee",
  "isActive": true,
  "isDefault": true
 },
 "provider": "meta-ads",
 "campaign_id": "120214455660001",
 "campaign_name": "Holiday Gift Subscriptions - Prospecting",
 "status": "reviewed",
 "readout_date": "2026-12-06",
 "thresholds_validated": false,
 "thresholds": {
  "frequency_7d": {
   "prospecting": {
    "warning": 3.0,
    "urgent": 4.0
   },
   "retargeting": {
    "warning": 4.5,
    "urgent": 6.0
   }
  },
  "click_rate_drop_vs_prior_7d_warning": 0.2,
  "click_rate_drop_from_peak_urgent": 0.3,
  "cost_per_thousand_rise_14d_warning": 0.3,
  "depleted_after_urgent_days": 7,
  "min_impressions_per_window": 500,
  "source": "Borrowed from the ads-skills creative-fatigue-detection skill; not validated on Mora data."
 },
 "ads": [
  {
   "ad_id": "120214455670011",
   "band": "warning",
   "audience": "prospecting",
   "frequency_7d": 3.4,
   "latest_synced_frequency_7d": 3.6,
   "latest_synced_frequency_window_end": "2026-12-06",
   "review_sentence": "Frequency 3.4 over seven days is above the 3.0 prospecting warning line, and click rate fell to 1.21% from 1.58% the week before (down 23%)."
  },
  {
   "ad_id": "120214455670012",
   "band": "healthy",
   "audience": "prospecting",
   "frequency_7d": 2.1,
   "latest_synced_frequency_7d": 2.2,
   "latest_synced_frequency_window_end": "2026-12-06",
   "review_sentence": "Frequency 2.1 over seven days, under the 3.0 prospecting warning line; click rate 1.49% against 1.52% the week before."
  },
  {
   "ad_id": "120214455670013",
   "band": "depleted",
   "audience": "prospecting",
   "frequency_7d": 1.2,
   "latest_synced_frequency_7d": 1.3,
   "latest_synced_frequency_window_end": "2026-12-06",
   "review_sentence": "Urgent for seven days with no improvement: click rate down 34% from its peak."
  }
 ],
 "note": "Bands from Mora's daily review of 2026-12-06. too_early means a window had fewer than 500 impressions or the figures were not returned; it is not a band. A null frequency was not stored or not returned, never zero. These bands use thresholds borrowed from an outside ads skill that Mora has not yet checked against its own data. Treat a band as a reason to look at the ad, not as a verdict that it is worn out; quote the figures behind it, and say the thresholds are unvalidated if you pass a band on."
}
