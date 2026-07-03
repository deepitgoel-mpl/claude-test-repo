---
type: BigQuery Table
title: dw_silver.gameplays_lobby_level_fat
description: Schema for dw_silver.gameplays_lobby_level_fat — Raw lobby battle data — score, rank, entry fee, rewards per user per battle. Source for battle-level analysis.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.gameplays_lobby_level_fat

**Purpose:** Raw lobby battle data — score, rank, entry fee, rewards per user per battle. Source for battle-level analysis.
**Grain:** One row per user per battle.
**Partition:** `dt` (DATE). **Clustering:** `game_id`, `user_id`.
**Date range:** 2025-12-02 to present.

### Key Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Gameplay date. |
| user_id | STRING | identifier | User identifier. |
| game_id | STRING | dimension, game | Game identifier. |
| battle_id | STRING | identifier | Battle identifier. |
| lobby_id | STRING | identifier | Lobby configuration ID. |
| gameplay_state | STRING | dimension | Final state: REWARDED, REFUNDED. |
| battle_state | STRING | dimension | Battle state: CLOSED, CANCELLED. |
| entry_fee | STRING | measure | Entry fee (**STRING — SAFE_CAST to FLOAT64**). |
| rewards | STRING | measure | Winnings (**STRING — SAFE_CAST**). |
| rank | STRING | dimension | User rank (**STRING**). |
| score | STRING | dimension | User score (**STRING**). |
| currency_code | STRING | dimension | Currency: USD, BRL, INR. |
| is_won | STRING | flag | `'true'`/`'false'` (STRING). |
| is_zsh_lobby | STRING | flag | Free lobby: `'true'`/`'false'` (STRING). |
| is_hof_battle | STRING | flag | HOF battle: `'true'`/`'false'` (STRING). |
| rake_rate | NUMERIC | measure | Platform rake rate. |
| skill_score | NUMERIC | measure | User skill score. |
| boot_amount | NUMERIC | measure | Boot/bonus amount. |
| rake_back_amount | STRING | measure | Rakeback amount (**STRING**). |
| app_type | STRING | dimension | App variant. |
| country_code | STRING | dimension, geo | Market code. |
| game_end_reason | STRING | dimension | Values: WON, LOST, TIMEOUT, DISCONNECTED, DROP, USER_LEFT_TABLE, FULL_HOUSE. |
| user_dropped | STRING | dimension | Disconnect flag. |
| mission_completed | STRING | dimension | Mission completion flag. |
| variant | STRING | dimension | A/B test variant. |
| is_cross_lobby | STRING | dimension | Cross-lobby flag. |
| is_async_battle | STRING | dimension | Async battle flag. |
| unity_session_id | STRING | identifier | Unity session. |

Also includes CDC metadata: `kafka_timestamp`, `kafka_offset`, `audit_inserted_at`, `audit_inserted_by`, `ts_epoch_seconds`, `ist_year/month/day_of_year/hour/minute/second`, `ist_time`, `ts`, and Debezium fields (`version`, `connector`, `name`, `ts_ms`, `snapshot`, `db`, `sequence`, `schema`, `table`, `txId`, `lsn`, `xmin`).

### Type Gotchas
- `entry_fee`, `rewards`, `score`, `rank`, `rake_back_amount` → all **STRING** — always SAFE_CAST before arithmetic
- `is_won`, `is_zsh_lobby`, `is_hof_battle` → STRING, not BOOLEAN

### Lobby-Related Columns Available
`is_zsh_lobby`, `is_hof_battle` (but NO `lobby_type` column)

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
