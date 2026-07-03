---
type: BigQuery Table
title: dw_silver.marketing_spends_fat
description: Schema for dw_silver.marketing_spends_fat — Daily marketing spend by campaign and channel. Cost-side data for CPI/ROAS calculation.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.marketing_spends_fat

**Purpose:** Daily marketing spend by campaign and channel. Cost-side data for CPI/ROAS calculation.
**Grain:** One row per campaign per channel per day.
**Partition:** `dt` (DATE). **Clustering:** `campaign_name`, `channel`.
**Row count:** ~23.7K. **Date range:** 2023-09-01 to present.

| Column | Type | Description |
|--------|------|-------------|
| dt | DATE | Spend date. |
| campaign_id | STRING | Campaign ID (can be empty). |
| campaign_name | STRING | Standardized campaign name. |
| spends | FLOAT | Spend amount in USD. |
| os | STRING | OS target: ADR, IOS, CTV, SAMSUNG. |
| platform | STRING | Platform: Android, iOS. |
| channel | STRING | Marketing channel name. |
| inserted_at | DATETIME | ETL insertion timestamp. |
| modified_at | DATETIME | Last modified timestamp. |

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
