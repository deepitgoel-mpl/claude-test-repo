---
type: BigQuery Table
title: dw_gold.dim_user
description: Schema for dw_gold.dim_user — Canonical user dimension — cohort dates and monetization milestones.
tags: [schema, dw_gold]
timestamp: 2026-06-30T00:00:00Z
---

## dw_gold.dim_user

**Purpose:** Canonical user dimension — cohort dates and monetization milestones.
**Grain:** One row per user_id.
**Partition:** `first_login_dt` (DATE). **Clustering:** `user_id`, `country_code`.
**Row count:** ~5.8M. **Date range:** 2021-02-15 to present.

| Column | Type | Description |
|--------|------|-------------|
| user_id | STRING | Unique user identifier. Primary key. |
| country_code | STRING | Market (US, BR, NG). |
| first_login_dt | DATE | First-ever login date. Defines acquisition cohort. |
| first_transaction_dt | DATE | First financial transaction date. NULL if never transacted. |

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
