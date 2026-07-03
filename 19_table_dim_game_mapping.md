---
type: BigQuery Table
title: dw_gold.dim_game_mapping
description: Schema for dw_gold.dim_game_mapping — Game ID → game name lookup.
tags: [schema, dw_gold]
timestamp: 2026-06-30T00:00:00Z
---

## dw_gold.dim_game_mapping

**Purpose:** Game ID → game name lookup.
**Grain:** One row per game_id. **Row count:** 211.

| Column | Type | Description |
|--------|------|-------------|
| game_id | STRING | Numeric game identifier. Some games have two IDs (e.g., 163 and 1000163). |
| game_name | STRING | Human-readable game name. |

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
