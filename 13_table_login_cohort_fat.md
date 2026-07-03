---
type: BigQuery Table
title: dw_silver.login_cohort_fat
description: Schema for dw_silver.login_cohort_fat — Raw login events — one row per user per login date. Source for DAU and login-based analysis.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.login_cohort_fat

**Purpose:** Raw login events — one row per user per login date. Source for DAU and login-based analysis.
**Grain:** One row per user per login date.
**Partition:** `dt` (DATE). **Clustering:** `user_id`, `country_code`.
**Date range:** 2021-01-01 to present.

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Login date. |
| user_id | STRING | identifier | User identifier. |
| is_new_user | STRING | flag | First-ever login: `'true'`/`'false'` (STRING). |
| is_new_device | STRING | flag | New device: `'true'`/`'false'` (STRING). |
| country_code | STRING | dimension, geo | Market (US, BR, NG). |
| app_type | STRING | dimension | App variant. |
| platform | STRING | dimension | Device: android, ios. |
| state | STRING | dimension, geo | Geographic state. |
| ist_time | TIMESTAMP | time | Login timestamp (IST). |
| prev_login_time | TIMESTAMP | time | Previous login timestamp. NULL for first login. |
| clevertap_id | STRING | identifier | CleverTap ID. |
| appsflyer_generated_uid | STRING | identifier | AppsFlyer UID. |

### Type Gotchas
- `is_new_user`, `is_new_device` → STRING, not BOOLEAN

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
