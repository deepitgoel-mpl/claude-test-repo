---
type: BigQuery Table
title: dw_silver.marketing_installs_fat
description: Schema for dw_silver.marketing_installs_fat — App install/reinstall events from AppsFlyer. Primary table for user acquisition funnel and install attribution.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.marketing_installs_fat

**Purpose:** App install/reinstall events from AppsFlyer. Primary table for user acquisition funnel and install attribution.
**Grain:** One row per install/reinstall event.
**Partition:** `dt` (DATE). **Clustering:** `data_source`, `event_name`.
**Row count:** ~44.2M. **Date range:** Historical to present.

### Key Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Install date. |
| event_name | STRING | dimension | Event type: install, reinstall, retargeting. |
| event_time | STRING | time | Event timestamp. |
| install_time | STRING | time | Install timestamp. |
| data_source | STRING | dimension | Source: appsflyer_installs, appsflyer_organic_reinstalls, appsflyer_reinstalls, appsflyer_retargeting_conversion. |
| customer_user_id | STRING | identifier | Maps to MPL user_id. |
| appsflyer_id | STRING | identifier | AppsFlyer device ID. |
| country_code | STRING | dimension, geo | Country. |
| platform | STRING | dimension | Device platform. |

### Attribution Columns
`media_source`, `campaign`, `af_c_id`, `af_adset`, `af_adset_id`, `af_ad`, `af_ad_id`, `af_ad_type`, `af_channel`, `af_keywords`, `af_sub1` through `af_sub5`, `af_siteid`, `af_sub_siteid`, `af_prt`.

### Multi-touch Attribution
`contributor_1_touch_type`, `contributor_1_touch_time`, `contributor_1_af_prt`, `contributor_1_match_type`, `contributor_1_media_source`, `contributor_1_campaign` (same pattern for contributor_2 and contributor_3).

### Device & Geo Columns
`device_type`, `device_category`, `device_model`, `os_version`, `app_version`, `advertising_id`, `android_id`, `idfa`, `idfv`, `region`, `state`, `city`, `postal_code`, `dma`, `ip`, `language`, `user_agent`.

### Fraud & Blocking Columns
`blocked_reason`, `blocked_reason_value`, `blocked_reason_rule`, `blocked_sub_reason`, `fraud_reason`, `fraud_sub_reason`, `rejected_reason`, `validation_reason_value`.

### Other Columns
`event_value`, `event_revenue`, `event_revenue_usd`, `event_revenue_currency`, `event_source`, `af_cost_model`, `af_cost_value`, `af_cost_currency`, `is_receipt_validated`, `is_retargeting`, `retargeting_conversion_type`, `is_primary_attribution`, `match_type`, `af_attribution_lookback`, `af_reengagement_window`, `http_referrer`, `original_url`, `gp_referrer`, `gp_click_time`, `gp_install_begin`, `custom_data`, `network_account_id`, `keyword_match_type`, `af_web_id`, `web_event_type`, `att`, `is_organic`, `conversion_type`, `campaign_type`, `store_product_page`, `deeplink_url`, `app_id`, `app_name`, `bundle_id`, `sdk_version`, `install_app_store`.

Also: `utm_source`, `utm_medium`, `utm_term`, `utm_content`, `utm_campaign`, `utm_id`, `media_type`, `pid`, `media_channel`, `segment`, `placement`, `ad_unit`, `ad_placement`, `mediation_network`, `monetization_network`, `impressions`, `custom_dimension`, `is_lat`, `device_id_type`, `detection_date`, `oaid`.

Audit: `ts_epoch_seconds`, `ist_year/month/day_of_year/hour/minute/second`, `audit_inserted_at`, `audit_inserted_by`.

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
