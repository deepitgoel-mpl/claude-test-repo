---
type: BigQuery Table
title: dw_silver.transactions_fat
description: Schema for dw_silver.transactions_fat — Wallet transaction ledger — deposits, withdrawals, cashflow metrics.
tags: [schema, dw_silver]
timestamp: 2026-06-30T00:00:00Z
---

## dw_silver.transactions_fat

**Purpose:** Wallet transaction ledger — deposits, withdrawals, cashflow metrics.
**Grain:** One row per wallet transaction event (credit/debit).
**Partition:** `dt` (DATE). **Clustering:** `user_id`, `country_code`.
**Candidate Keys:** `dt`, `id`, `user_id`, `reference_id`
**Timezone:** IST. **Date range:** 2025-12-02 to present.

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Transaction date. **Always filter on this.** |
| id | INT64 | identifier | Unique transaction ID. |
| user_id | STRING | identifier | Unique user identifier. |
| amount | FLOAT64 | measure, money | Transaction amount in base currency. |
| country_code | STRING | dimension, geo | Country code. For country filtering, filter on **either** `country_code` **or** `injected_country_code`. |
| created_at | NUMERIC | time | Epoch milliseconds (stored as NUMERIC). |
| description | STRING | dimension | Transaction description. |
| money_type | STRING | dimension, wallet | Wallet bucket: Deposit, Winning, Bonus, Transit, Ticket, Gold. |
| local_currency | STRING | dimension | Currency code (USD, BRL, NGN). |
| local_currency_value | FLOAT64 | measure, money | Amount in local currency. |
| reference_id | STRING | identifier | Links to source event. |
| reference_type | STRING | dimension | Source type (BATTLE_DEBIT, BANK_TRANSFER, etc.). |
| transaction_category | STRING | dimension | Category: DEPOSIT, WITHDRAWAL, COLLECTION_C, WINNING_C, REWARDS_C, BONUS_FORFEIT, etc. |
| transaction_tag | STRING | dimension | Tag: PAYMENTS_T, BATTLE_T, REFERRAL_T, SIGNUP_T, SPINWHEEL_T, etc. |
| transaction_type | STRING | dimension | Direction: `'CREDIT'` or `'DEBIT'` (uppercase). |
| extra_info | STRING | semi_structured | JSON metadata. Parse only if asked. |
| idempotency_key | STRING | identifier | Deduplication key. |
| peg_rate | STRING | dimension | Conversion rate (usually '1'). |
| request_id | STRING | identifier | Service request ID. |
| t1_id / t2_id / t3_id | STRING | dimension | Tier identifiers (context-dependent). |
| ist_time | STRING | time | IST timestamp (+0530). Prefer `dt`. |
| __deleted | STRING | flag | Soft-delete: `'true'`/`'false'` (STRING). |
| audit_inserted_by | STRING | audit | Ingestion source. |
| audit_inserted_at | STRING | audit | Audit timestamp. |
| ts_epoch_seconds | INT64 | time | Epoch seconds (UTC). |
| ts | STRING | time | UTC timestamp (+0000). |
| injected_app_type | STRING | dimension | Enriched app type: CASH, IOS, PLAY_STORE, GLOBAL_F2P. |
| injected_country_code | STRING | dimension, geo | Enriched country code. For country filtering, filter on **either** `country_code` **or** `injected_country_code`. |
| injected_profile_tier | STRING | dimension | Profile tier. **Deprecated for analytics — do not segment or filter on this column.** |
| injected_language_code | STRING | dimension | Language code. |
| injected_is_pro | STRING | dimension | Pro user flag. |
| injected_loyalty_tier | STRING | dimension | Loyalty tier: Fresher, Advanced, etc. |
| injected_app_version | STRING | dimension | App version. |
| injected_app_react_version | STRING | dimension | React version. |
| injected_app_os_type | STRING | dimension | OS type. |
| injected_app_os_version | STRING | dimension | OS version. |
| injected_device_id / injected_adv_id / injected_device / injected_model / injected_manufacturer | STRING | dimension | Device metadata. |
| kafka_timestamp / kafka_partition / kafka_offset | INTEGER | audit | Kafka ingestion metadata. |
| ist_year / ist_month / ist_day_of_year / ist_hour / ist_minute / ist_second | INT64 | time | IST time components. |

### Type Gotchas
- `transaction_type` → uppercase values: `CREDIT`, `DEBIT`
- `created_at` → epoch milliseconds as NUMERIC
- `__deleted` → STRING, not BOOLEAN

### Country Filtering Rule
When filtering by country, apply the filter on **either** `country_code` **or** `injected_country_code` (e.g. `country_code = 'BR' OR injected_country_code = 'BR'`). Do not rely on a single column.

### Lobby-Related Columns: NONE. Do not apply lobby filters.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
