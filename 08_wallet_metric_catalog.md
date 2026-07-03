---
type: Metric Catalog
title: Wallet balance metric catalog
description: Balance metrics on accounts_balance_user_balance_cdc (apply after the EoD ROW_NUMBER dedup).
tags: [metrics, wallet]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Metric Catalog — `global_base` (wallet balances)
Version 2 | Metric expressions for the `global_base` wallet-balance table

This file covers only `accounts_balance_user_balance_cdc` balance metrics. Offer metrics live in `03_offer_fat_metric_catalog.md` (for the `ds_agg.offers_*_fat` tables). Use `09_platform_metric_catalog.md` for `dw_gold.*` / `dw_silver.*`.

---

## How to Use This Catalog

1. Match the user's request to a metric row by name or alias.
2. Use the **Expression** column as-is for the SELECT clause.
3. Apply ALL filters in the **Required WHERE Filters** column — no more, no less.
4. Apply user overrides (country, date range) on top.

**Global rules:** always filter on `dt`; `LOWER(country_code) IN ('us', 'br')` for this table; `SAFE_DIVIDE` for ratios; round money to 2 decimals.

---

## Table: `mpl-prod-data.global_base.accounts_balance_user_balance_cdc`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).
Country filter column: `country_code` (raw — `LOWER(country_code) IN ('us', 'br')`).

**Grain caveat — balances are snapshots, not flows:** This table has multiple rows per user per day (one per balance change). **Balance metrics are NOT computed with `SUM(balance)` across rows.** Always deduplicate to the latest snapshot per user per day first, then aggregate across users.

### End-of-Day Snapshot Pattern (use for every balance metric)

```sql
WITH eod_balance AS (
  SELECT user_id, dt, country_code,
         winning_balance, deposit_balance, bonus_balance,
         gold_balance, token_balance, gems_balance,
         heart_balance, opinio_balance, transit_balance
  FROM `mpl-prod-data.global_base.accounts_balance_user_balance_cdc`
  WHERE dt BETWEEN <start> AND <end>
    AND LOWER(country_code) IN ('us', 'br')
  QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id, dt ORDER BY ts DESC) = 1
)
SELECT dt, SUM(winning_balance) AS winning_balance_total FROM eod_balance GROUP BY dt
```

All balance metrics below assume the caller either wraps the query with this EoD CTE, or applies the same `QUALIFY ROW_NUMBER ... = 1` deduplication. **Do NOT apply the metrics below directly against the raw table.**

### Balance Metrics (apply AFTER EoD deduplication)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| winning_balance | wc balance, winning cash balance | `SUM(winning_balance)` (across users) or `winning_balance` (per user) | *(none — implicit: ROW_NUMBER dedup done)* |
| deposit_balance | dc balance, deposit cash balance | `SUM(deposit_balance)` | *(none)* |
| bonus_balance | bc balance, bonus cash balance | `SUM(bonus_balance)` | *(none)* |
| gold_balance | gold wallet balance | `SUM(gold_balance)` | *(none)* |
| total_wallet | total wallet balance, cashable wallet, wallet balance | `SUM(ROUND(COALESCE(winning_balance,0) + COALESCE(deposit_balance,0) + COALESCE(bonus_balance,0), 2))` | *(none)* |
| token_balance | token wallet, tokens held | `SUM(token_balance)` | *(none)* |
| gems_balance | gems wallet, gems held | `SUM(gems_balance)` | *(none)* |
| heart_balance | hearts, hearts balance | `SUM(heart_balance)` | *(none)* |
| opinio_balance | opinio balance | `SUM(opinio_balance)` | *(none)* |
| transit_balance | transit wallet, pending settlement | `SUM(transit_balance)` | *(none)* |
| users_with_wallet | users with balance, users holding cash | `COUNT(DISTINCT user_id) WHERE total_wallet > 0` | *(none)* |
| avg_winning_balance_per_user | avg wc balance | `SAFE_DIVIDE(SUM(winning_balance), COUNT(DISTINCT user_id))` | *(none)* |
| avg_deposit_balance_per_user | avg dc balance | `SAFE_DIVIDE(SUM(deposit_balance), COUNT(DISTINCT user_id))` | *(none)* |
| avg_bonus_balance_per_user | avg bc balance | `SAFE_DIVIDE(SUM(bonus_balance), COUNT(DISTINCT user_id))` | *(none)* |
| avg_total_wallet_per_user | avg wallet per user | `SAFE_DIVIDE(SUM(COALESCE(winning_balance,0)+COALESCE(deposit_balance,0)+COALESCE(bonus_balance,0)), COUNT(DISTINCT user_id))` | *(none)* |

### "Current" balance (latest snapshot per user, ignoring any specific date)

When a user asks for "current balance" or "balance as of today", anchor on `CURRENT_DATE()` (or the user-specified date) and take the latest snapshot on or before that date:

```sql
QUALIFY ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY dt DESC, ts DESC) = 1
```

### Soft-Delete Note
If a row has `__deleted = 'true'`, the user balance record has been logically deleted. For current/active balance analysis, optionally filter `__deleted = 'false'` (STRING compare). Legacy pipelines generally do NOT apply this filter.

---

*Document: 08_wallet_metric_catalog.md*
*Scope: `accounts_balance_user_balance_cdc` balance metrics. Offers → `03_offer_fat_metric_catalog.md`. dw_gold/silver → `09_platform_metric_catalog.md`.*
*Companion schema reference: 07_wallet_tables.md*
