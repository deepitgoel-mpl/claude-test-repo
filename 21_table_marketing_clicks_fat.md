---
type: BigQuery Table
title: dw_silver.marketing_clicks_fat
description: Schema for dw_silver.marketing_clicks_fat — Ad click events from AppsFlyer. Click-level touchpoints for attribution path analysis.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.marketing_clicks_fat

**Purpose:** Ad click events from AppsFlyer. Click-level touchpoints for attribution path analysis.
**Grain:** One row per click event.
**Partition:** `dt` (DATE). **Clustering:** `country_code`.
**Row count:** ~1.29B. **⚠️ Largest Silver table — always use tight date filters.**

**Schema:** Shares the core AppsFlyer column structure with `marketing_installs_fat` (attribution, device, geo, fraud columns). `event_name` = `'click'`. Does NOT include the extended columns (`utm_*`, `media_type`, `pid`, etc.) that impressions/installs have.

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
