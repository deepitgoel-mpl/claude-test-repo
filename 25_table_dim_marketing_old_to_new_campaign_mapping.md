---
type: BigQuery Table
title: dw_silver.dim_marketing_old_to_new_campaign_mapping
description: Schema for dw_silver.dim_marketing_old_to_new_campaign_mapping — Maps legacy/numeric campaign IDs to current standardized campaign names.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.dim_marketing_old_to_new_campaign_mapping

**Purpose:** Maps legacy/numeric campaign IDs to current standardized campaign names.
**Grain:** One row per old_campaign + country_code.
**Clustering:** `country_code`. **Row count:** 97.

| Column | Type | Description |
|--------|------|-------------|
| old_campaign | STRING | Legacy campaign name or numeric ID. |
| new_campaign | STRING | Standardized campaign name. |
| country_code | STRING | Market (US, BR). |

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
