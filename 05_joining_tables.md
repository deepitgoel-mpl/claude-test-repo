---
type: Guide
title: Joining Tables
description: How to join across the knowledge base — offer lifecycle stages, offers↔downstream behavior/wallet, and platform-internal joins (dims, level, marketing). Keys, windows, grains, and fan-out cautions.
tags: [joins, offers, platform]
timestamp: 2026-06-30T00:00:00Z
---

# Joining Tables

**Default is single-table.** Query the one table that answers the question; join only when it genuinely spans tables. Three situations: **A** offer lifecycle stages (within `ds_agg`), **B** offers ↔ downstream behavior / wallet, **C** platform-internal joins. The universal grain-crossing key is **`user_id`** (global, not country-scoped).

---

## A. Offer lifecycle-stage joins (the funnel)

Only for explicit assigned→credited→redeemed conversion. **LEFT JOIN down** from the upper stage. Full caveats in `02_offer_fat_tables.md` → "Cross-Table Join Model".

| Edge | Keys | Window | Reality |
|---|---|---|---|
| `offers_source_fat` → `offers_credit_fat` | `(user_id, coupon_unique_id)` | same / +1 day | **~72% match**; excludes NULL-key types (Scratch Card, Journeys) |
| `offers_credit_fat` → `offers_util_fat` | `(user_id, coupon_code)` | redemption ≤ **30 days** after credit | reliable (built into the util pipeline) |
| source → util | **no direct key** | — | bridge via credit (`coupon_unique_id` → then `coupon_code`) |

Only join stages for an explicit end-to-end funnel. **Route single-stage questions to the stage that matches the verb** (reach → `offers_source_fat`, issuance/terms → `offers_credit_fat`, redemption → `offers_util_fat`) — don't funnel everything into `offers_util_fat`. *Redemption*-side questions specifically need only `offers_util_fat` (it already carries the offer config and `offer_name`, so no stage join is required). Schemas: `02_offer_fat_tables.md`; metrics: `03_offer_fat_metric_catalog.md`.

---

## B. Joining offers to downstream behavior & wallet (the common cross-domain need)

Always offer-side `user_id` = behavior-side `user_id`, with a **time window relative to the offer event** (`credited_dt` / `redeemed_dt`). **Pre-aggregate the behavior table to one row per user (or per user+window) BEFORE joining** — these are per-event tables and will fan out the offer cohort otherwise.

| Goal | Behavior table | Join | Notes |
|---|---|---|---|
| Did recipients keep playing / what GMV/margin did they drive? | `10_table_fact_revenue_metrics_platform.md` | offer `user_id` = fact `user_id`; bound `fact.dt BETWEEN offer_dt AND DATE_ADD(offer_dt, INTERVAL N DAY)` | Per-battle grain → aggregate (`SUM(gmv)`, `COUNT(*)`) per user first. Gameplay scope `transaction_type='Gameplay- Battles'`; metrics in `09_platform_metric_catalog.md`. |
| Did the cashback hit the wallet? | `12_table_transactions_fat.md` | offer `user_id` = txn `user_id`, `txn.dt` ≈ `redeemed_dt`(±1d), `transaction_type='CREDIT'`, cashback `reference_type`/`transaction_category` (historically `COUPON_CASHBACK_REWARDS` / `REWARDS_C` — **verify the live value first**) | Country filter: match on **either** `country_code` **or** `injected_country_code`. Table starts 2025-12-02. |
| Wallet balance after redemption | `07_wallet_tables.md` (`accounts_balance_user_balance_cdc`) | offer `user_id` = balance `user_id`, on/after `redeemed_dt` | **EoD dedup** (`ROW_NUMBER() … ORDER BY ts DESC = 1`); country filter is `LOWER(country_code) IN ('us','br')` here (the exception). |
| Payer / FTD context of recipients | `17_table_dim_user.md` | offer `user_id` = `dim_user.user_id` | One row per user; `first_transaction_dt` (FTD), `first_login_dt` (acquisition cohort). No fan-out. |

---

## C. Platform-internal joins (when offer analysis extends into behavior)

| From → To | Keys | Use |
|---|---|---|
| `10_table_fact_revenue_metrics_platform.md` → `16_table_user_level_up_fat.md` | `(dt, battle_id, user_id)` | level / ZSH / HOF context per battle |
| fact / gameplays `game_id` → `19_table_dim_game_mapping.md` | `game_id` | game_name (some games have two ids, e.g. 163 & 1000163) |
| any `user_id` → `17_table_dim_user.md` | `user_id` | cohort dates, payer status |
| `(user_id, game_id)` → `18_table_dim_user_game.md` | `(user_id, game_id)` | first gameplay per game |
| `20_table_marketing_installs_fat.md` → user | `customer_user_id` = `user_id` | install attribution per user |
| installs ↔ `13_table_login_cohort_fat.md` / `11_table_fact_login_channels_revenue.md` | `appsflyer_generated_uid` (primary) / `clevertap_id` (fallback), 7-day window | attribution (already pre-joined in `fact_login_channels_revenue`) |
| `media_source` → `24_table_dim_marketing_media_source_channel_mappping.md` | `(media_source, country_code)` | standardized channel / channel_type |
| `campaign` → `25_table_dim_marketing_old_to_new_campaign_mapping.md` | `(old_campaign, country_code)` | normalized campaign name |
| spend → `23_table_marketing_spends_fat.md` | `(channel`/`campaign_name, dt)` | CPI / ROAS |

For cohort/lift questions, `fact_login_channels_revenue` already has marketing attribution + cumulative day-N/month-N revenue joined in — prefer it over re-deriving from raw marketing tables.

---

## Universal join cautions
- **`user_id` is global** — don't put `country_code` in the JOIN ON; filter country consistently on both sides instead.
- **Pre-aggregate per-event tables** (`fact_revenue_metrics_platform`, `transactions_fat`, gameplays) to one row per user (or user+window) before joining to an offer cohort, or fan-out inflates counts and sums.
- **Time-box behavior** relative to the offer event (`credited_dt` / `redeemed_dt`).
- **Currency:** convert BR money by `0.17` on both sides (see `instructions.md` → Currency Conversion) — but `fact_login_channels_revenue.dN_amount` is already converted at `1/5.43`; never re-convert pre-converted columns, and **never FX-convert gold**.
- **Type alignment:** `game_id` is STRING everywhere; `user_level_up_fat.gmv` is NUMERIC vs `fact_revenue_metrics_platform.gmv` FLOAT64 — cast when unioning.
- **Funnel joins are LEFT JOIN** (down from the upper stage); never INNER, never FULL OUTER.

See also: `02_offer_fat_tables.md` (offer schemas + stage join detail), `03_offer_fat_metric_catalog.md`, `09_platform_metric_catalog.md`, and `instructions.md` (SQL guardrails).
