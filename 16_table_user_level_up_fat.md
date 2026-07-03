---
type: BigQuery Table
title: dw_silver.user_level_up_fat
description: Schema for dw_silver.user_level_up_fat — User level progression ledger — tracks a user's current level at the moment of each battle and flags the battle in which the user levels up. Primary source for level-based segmentation, cohort analysis by level, and progression funnel studies.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.user_level_up_fat

**Purpose:** User level progression ledger — tracks a user's current level at the moment of each battle and flags the battle in which the user levels up. Primary source for level-based segmentation, cohort analysis by level, and progression funnel studies.
**Grain:** One row per user per battle (`user_id` × `battle_id`). Logged at every battle the user plays on the platform.
**Partition:** `dt` (DATE). **Clustering:** `country_code`, `user_id`.
**Candidate Keys:** `dt`, `user_id`, `battle_id`
**Timezone:** IST. **Row volume:** ~313M rows, ~84 GB.

### Level System — Business Context

Level is a GMV-based progression system applied to **non-GOLD gameplays**. As a user accumulates GMV from `lobby_type != 'GOLD'` battles, they cross GMV thresholds that promote them to higher levels. New users start at level **1**; the ceiling is level **150**. Progression is monotonic — levels only go up.

`level` on a given row is the user's level **at that battle**. `level_up = 'true'` flags the battle in which the user crossed the threshold into a new level.

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Battle date. **Always filter on this.** |
| user_id | STRING | identifier | Unique user identifier. |
| battle_id | STRING | identifier | Battle identifier. Joins to `fact_revenue_metrics_platform.battle_id`. |
| level | STRING | dimension | User's level at this battle. Numeric string, range `'1'` to `'150'`. **STRING — SAFE_CAST to INT64 for range/arithmetic ops.** |
| level_up | STRING | flag | `'true'` if this battle triggered a level-up, `'false'` otherwise (STRING, not boolean). |
| gmv | NUMERIC | measure, money | GMV contributed by this battle (non-GOLD scope; drives progression). |
| cash_entry_fee | NUMERIC | measure, money | Entry fee for this battle. |
| country_code | STRING | dimension, geo | Country code (US, BR). BRL→USD conversion applies for BR. |
| injected_app_type | STRING | dimension | App variant (CASH, IOS, etc.). |
| game_id | STRING | dimension, game | Game identifier. Frequently NULL — do not rely on for game-level slicing. |
| game_name | STRING | dimension, game | Game name. Frequently NULL — same caveat as `game_id`. |
| ist_time | STRING | time | IST timestamp of the battle event (+0530). |
| ts | STRING | time | UTC timestamp of the battle event (+0000). |
| source_audit_inserted_at | STRING | audit | Upstream source ingestion timestamp. |
| audit_inserted_at | STRING | audit | Audit timestamp. |
| audit_inserted_by | STRING | audit | Pipeline identifier (`MPL Level-Up Fat Pipeline`). |
| inserted_at | STRING | audit | ETL insert timestamp. |
| modified_at | STRING | audit | Last modified timestamp. |

### Type Gotchas
- `level` → STRING despite numeric values. Use `SAFE_CAST(level AS INT64)` for ranges, ordering, bucketing.
- `level_up` → STRING `'true'`/`'false'`. Compare as string, never as boolean.
- `gmv`, `cash_entry_fee` → NUMERIC (not FLOAT64 like `fact_revenue_metrics_platform.gmv`). Casts may be needed when joining/unioning with other tables.
- `game_id` and `game_name` are frequently NULL — do not assume populated.

### End-of-Day Level — Analyst Convention

When a user asks for "the level" of a user (or users), **default to end-of-day level**: the `level` on that user's latest battle of the day (ordered by `ist_time` desc). Use per-battle `level` directly **only** when the user explicitly asks for "level at time of battle" or "level per battle". Users who did not play on a given day have no row for that day — carry forward from their last active day if needed. See `09_platform_metric_catalog.md` → Dimension Mappings → `level` for the resolution pattern.

### Lobby-Related Columns: NONE
This table does not carry `lobby_type`, `is_zsh_lobby`, or `is_hof_battle`. The level system itself excludes GOLD gameplays upstream (progression is built on non-GOLD GMV). For lobby/ZSH/HOF context, join to `fact_revenue_metrics_platform` on (`dt`, `battle_id`, `user_id`).

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
