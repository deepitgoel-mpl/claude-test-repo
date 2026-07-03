---
type: BigQuery Table
title: dw_silver.gameplays_tournament_level_fat
description: Schema for dw_silver.gameplays_tournament_level_fat — Tournament gameplay data — user entries and results in tournament competitions.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.gameplays_tournament_level_fat

**Purpose:** Tournament gameplay data — user entries and results in tournament competitions.
**Grain:** One row per user per tournament level.
**Partition:** `dt` (DATE). **Clustering:** `game_id`, `user_id`.
**Row count:** ~218K (low volume). **Date range:** 2026-01-21 to present.

### Key Columns

| Column | Type | Description |
|--------|------|-------------|
| dt | DATE | Tournament date. |
| tournament_id | STRING | Tournament instance ID. |
| user_id | STRING | User identifier. |
| game_id | STRING | Game identifier. |
| level_id | STRING | Tournament level/round. |
| player_status | STRING | Outcome: REWARDED. |
| score / rank | STRING | User score/rank (STRING). |
| participation_fee | STRING | Entry fee (STRING — SAFE_CAST). |
| deductions | STRING | Fee deductions. |
| rewards | STRING | Prize received (STRING — SAFE_CAST). |
| tournament_data | STRING | JSON tournament config. |
| zsh_tournament | STRING | Free tournament flag. |
| country_code | STRING | Market code. |
| app_type / app_version | STRING | App metadata. |
| skill_score | STRING | User skill (STRING in this table). |

Also includes CDC metadata columns (same pattern as gameplays_lobby_level_fat).

### Lobby-Related Columns: NONE.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
