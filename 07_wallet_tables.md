---
type: BigQuery Table
title: global_base wallet table
description: Schema for accounts_balance_user_balance_cdc (the one global_base table still used).
tags: [schema, wallet, global-base]
timestamp: 2026-06-30T00:00:00Z
---

# MPL BigQuery — global_base Table Schemas
Version 2 | Column-level reference for the `global_base.*` table(s) used by the Offer Analyst

The only `global_base` table this project uses is the wallet-balance CDC table below. Offers live in the three unified fat tables in `mpl-prod-data.ds_agg` — see `02_offer_fat_tables.md`. Use the per-table `table_<name>.md` docs for `dw_gold.*` / `dw_silver.*` tables.

---

## global_base.accounts_balance_user_balance_cdc

**Purpose:** Change-data-capture snapshots of user wallet balances (Winning, Deposit, Bonus, Gold, Token, Gems, etc.). Point-in-time wallet state — one row per user per wallet change event, with end-of-day snapshot obtained via `ROW_NUMBER() OVER (PARTITION BY user_id, dt ORDER BY ts DESC) = 1`.

**Grain:** One row per user per balance-change event (`user_id`, `dt`, `ts`).
**Partition:** `dt` (DATE). **Clustering:** `user_id`, `country_code`.
**Country filter column:** `country_code` (this table uses raw `country_code`). Filter `LOWER(country_code) IN ('us', 'br')`.
**Row volume:** ~2.05B rows, ~709 GB.

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| id | STRING | identifier | Unique balance-change record ID. |
| user_id | STRING | identifier | User identifier. |
| winning_balance | NUMERIC | measure, wallet, money | Winning Cash (WC) balance snapshot. Withdrawable. |
| deposit_balance | NUMERIC | measure, wallet, money | Deposit Cash (DC) balance snapshot. Non-withdrawable. |
| bonus_balance | NUMERIC | measure, wallet, money | Bonus Cash (BC) balance snapshot. Non-withdrawable. |
| token_balance | NUMERIC | measure, wallet | Token credits balance. |
| transit_balance | NUMERIC | measure, wallet, money | In-transit wallet balance (pending settlement). |
| gold_balance | NUMERIC | measure, wallet | Gold virtual currency balance. |
| heart_balance | NUMERIC | measure, wallet | Hearts balance (lives/retry currency). |
| opinio_balance | NUMERIC | measure, wallet | Opinio-specific balance. |
| gems_balance | NUMERIC | measure, wallet | Gems virtual currency balance. |
| created_at | STRING | time | Balance record creation timestamp. |
| updated_at | STRING | time | Balance record last-update timestamp. |
| country_code | STRING | dimension, geo | Country code. Prefer `LOWER(country_code) IN ('us', 'br')`. |
| dt | DATE | time, partition | Snapshot date. **Always filter.** |
| ts | STRING | time | UTC timestamp string. |
| ts_epoch_seconds | INTEGER | time | Epoch seconds (UTC) — parseable. |
| ist_time | STRING | time | IST timestamp (+0530). |
| ist_year / ist_month / ist_day_of_year / ist_hour / ist_minute / ist_second | INTEGER | time | IST time components. |
| __deleted | STRING | flag | Soft-delete: `'true'`/`'false'` (STRING). |
| audit_inserted_by | STRING | audit | Ingestion source. |
| audit_inserted_at | STRING | audit | Audit timestamp. |
| kafka_offset / kafka_partition / kafka_timestamp | INTEGER / TIMESTAMP | audit | Kafka CDC metadata. |
| original_event_timestamp | STRING | audit | Upstream event timestamp. |

### Type Gotchas
- `__deleted` → STRING `'true'`/`'false'`, not BOOLEAN.
- All `*_balance` columns are NUMERIC (decimal precision), not FLOAT64.
- Multiple rows per user per day — always deduplicate to latest `ts` when computing end-of-day state.

### Analyst Patterns
- **End-of-day wallet:** `ROW_NUMBER() OVER (PARTITION BY user_id, dt ORDER BY ts DESC) = 1` → take the latest balance per user per day.
- **Total wallet (cashable):** `winning_balance + deposit_balance + bonus_balance`.
- **Prior-day snapshot:** For "point-in-time wallet before action X on date D", filter `dt < D` then take latest ts per user.

---

*Document: 07_wallet_tables.md*
*Scope: the single `global_base` wallet table still used. Offers → `02_offer_fat_tables.md`. dw_gold/silver → the per-table `table_<name>.md` docs.*
*Companion metric catalog: 08_wallet_metric_catalog.md (balance metrics)*
