---
type: BigQuery Table
title: dw_silver.dim_marketing_media_source_channel_mappping
description: Schema for dw_silver.dim_marketing_media_source_channel_mappping — Maps AppsFlyer media_source to standardized channel name and channel type.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.dim_marketing_media_source_channel_mappping

**Purpose:** Maps AppsFlyer media_source to standardized channel name and channel type.
**Grain:** One row per media_source + country_code.
**Clustering:** `country_code`. **Row count:** 458.

| Column | Type | Description |
|--------|------|-------------|
| media_source | STRING | AppsFlyer media source identifier. |
| channel | STRING | Standardized channel name. |
| channel_type | STRING | Classification: Search & Social, DSP, Affiliate, Incent, Organic, Referral, Retargeting. NULL if unmapped. |
| country_code | STRING | Market (US, BR). |

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
