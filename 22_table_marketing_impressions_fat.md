---
type: BigQuery Table
title: dw_silver.marketing_impressions_fat
description: Schema for dw_silver.marketing_impressions_fat — Ad impression events from AppsFlyer. View-through attribution and reach/frequency analysis.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.marketing_impressions_fat

**Purpose:** Ad impression events from AppsFlyer. View-through attribution and reach/frequency analysis.
**Grain:** One row per impression event.
**Partition:** `dt` (DATE). **Clustering:** None.
**Row count:** ~218.5M.

**Schema:** Shares the core AppsFlyer column structure with `marketing_installs_fat`. Also includes extended columns: `utm_source/medium/term/content/campaign/id`, `media_type`, `pid`, `media_channel`, `deeplink_url`, `ad_unit`, `segment`, `placement`, `mediation_network`, `monetization_network`, `conversion_type`, `campaign_type`, `device_model`, `custom_dimension`, `is_lat`, `app_type`, `keyword_id`, `is_organic`, `detection_date`, `store_product_page`, `device_id_type`, `ad_placement`. `event_name` = `'impression'`.

Note: `LANGUAGE` column (uppercase) instead of `language`.

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
