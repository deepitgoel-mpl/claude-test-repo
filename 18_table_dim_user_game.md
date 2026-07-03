---
type: BigQuery Table
title: dw_gold.dim_user_game
description: Schema for dw_gold.dim_user_game — User × game first gameplay tracking.
tags: [schema, dw_gold]
timestamp: 2026-06-30T00:00:00Z
---

## dw_gold.dim_user_game

**Purpose:** User × game first gameplay tracking.
**Grain:** One row per user_id + game_id.
**Partition:** `first_gameplay_dt` (DATE). **Clustering:** `user_id`, `country_code`.
**Row count:** ~15.5M.

| Column | Type | Description |
|--------|------|-------------|
| game_id | STRING | Game identifier. |
| user_id | STRING | User identifier. |
| country_code | STRING | Market (US, BR). |
| first_gameplay_dt | DATE | First time user played this game. |

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
