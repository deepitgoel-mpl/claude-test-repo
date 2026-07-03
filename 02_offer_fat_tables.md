---
type: BigQuery Tables
title: MPL offer fat tables (ds_agg)
description: Schemas for the three ds_agg offer fat tables (source/credit/util): columns, grain, conventions, join model, taxonomy.
tags: [schema, offers, ds-agg]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Offer Fat Tables — `ds_agg` Schemas
Version 1 | Column-level reference for the three unified offer tables in `mpl-prod-data.ds_agg`

This file is the authoritative schema reference for MPL offer analysis. All offer queries use the three `ds_agg` fat tables below — never any other offer table.

For wallet balances use `global_base.accounts_balance_user_balance_cdc` (see `07_wallet_tables.md`). For downstream behavior (gameplay, GMV, margin, retention) use `dw_gold.*` / `dw_silver.*` (see the per-table `table_<name>.md` docs).

---

## The Three Tables = The Three Lifecycle Stages

```
ASSIGNED                 CREDITED                  REDEEMED / UTILIZED
ds_agg.offers_source_fat ─► ds_agg.offers_credit_fat ─► ds_agg.offers_util_fat
(offer shown/eligible)   (offer terms in wallet)   (cashback actually paid)
```

Each table is a **fully flattened, pre-unified** silver-layer table built by a daily pipeline (`offers_*_silver_layer`, delete-insert over a 2-day rolling window). All multi-source unioning, JSON parsing, ID unification, STRING→NUMERIC casting, and wallet-component fan-out has already been done inside these pipelines. You query flat, typed columns.

**Default analysis model = three independent fact tables.** Query the single table for the stage the question implies:
- "assigned / targeted / shown / eligible" → `offers_source_fat`
- "credited / issued / given / offer terms" → `offers_credit_fat`
- "redeemed / utilized / used / cashback paid / deposit lift" → `offers_util_fat`

Only join across tables when the question is explicitly **end-to-end conversion** (assigned→credited→redeemed). See "Cross-Table Join Model" below — the joins are lossy and asymmetric, so don't join by default.

---

## Conventions (all three tables)

- **Partition key:** `dt` (DATE) on every table. **Always filter on `dt`.**
- **Country filter column:** `country_code` — **raw, UPPERCASE** (`'US'` / `'BR'`). There is **no `injected_country_code`** column and **no case normalization** in the pipelines. Other countries exist in the data (e.g. `'NG'`, `'IN'`), so always filter: `country_code IN ('US', 'BR')`.
  - **Exception — `offers_source_fat` has NULL `country_code` for some `coupon_type`s** (notably `Journeys`). A `country_code IN ('US','BR')` filter silently drops those rows. See the source-table caveats.
- **Money / economics columns:** **NUMERIC** in `offers_credit_fat` and `offers_util_fat`; **FLOAT** in `offers_source_fat`. **Never `SAFE_CAST` offer money columns** — they are already typed. (The old "bundle money is STRING, SAFE_CAST everything" rule is gone.)
- **Currency:** native — USD for `US`, **BRL for `BR`** (the pipeline does no FX conversion). When BR is in scope alongside US, convert BR money to USD in the query (1 BRL = 0.17 USD; suffix `_usd`; round 2 dp). See `instructions.md` → Currency Conversion.
- **Timestamps:** `ts` (UTC string), `ist_time` (IST string), `ts_epoch_seconds` (INT64, parseable), plus `ist_year/month/day_of_year/hour/minute/second` (INT64) and `kafka_timestamp/partition/offset`.
- **The nine-column economics grid** appears on all three tables — `{deposit, bonus, gold} × {cashback_percentage, max_cashback, flat_cashback}` — plus `min_deposit`. This is the offer's *terms* (what was promised). On `offers_util_fat` these config columns are joined-in from the credit side, and three additional `*_cashback_amount` columns hold the *realized* cashback paid.

---

## `mpl-prod-data.ds_agg.offers_source_fat` — Assignment / Eligibility

**Purpose:** Every offer shown to / made eligible for a user, normalized from **nine** product-offer event streams in `global_base`. This is the "the user was offered this" surface — upstream of credit.

**Grain:** one row per offer instance per source event. **No dedup is applied** — duplicate `coupon_unique_id` values are possible (the 2-day reload window and per-reward fan-out can repeat keys). Use `COUNT(DISTINCT coupon_unique_id)` / `COUNT(DISTINCT user_id)`, never `COUNT(*)`, for counts.
**Partition:** `dt` (DATE). **Clustering:** `country_code`, `offer_name`, `coupon_type`, `trigger_source`.
**Row volume:** ~122.7M rows, ~32.5 GB.

### `coupon_type` — the source discriminator (this column exists ONLY here)

Nine values, one per upstream source stream:

| `coupon_type` | Upstream source table (`global_base.*`) |
|---|---|
| `Journeys` | `realtime_user_journey_incentive` |
| `Scratch Card` | `ds_scratch_card_offers` |
| `Bundle` | `ds_bundle_offer` |
| `FTD` | `ds_ftd_personalisation` |
| `Starter Pack` | `ds_starter_pack` |
| `Payments Realtime` | `ds_payments_realtime` |
| `Store` | `ds_deposit_offer_suggestions_v2` |
| `Bundle V2` | `ds_bundle_offer_v2` |
| `Daily Loot` | `ds_user_daily_loot_offer` |

`Bundle` and `Store` dominate volume; `Journeys`, `Bundle V2`, `Daily Loot` can be intermittent. Slice assignment by `coupon_type` for "which offer surface drove volume?".

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| user_id | STRING | identifier | User the offer was shown to. **NULL for `Scratch Card` (current) and `Journeys` (historical)** — those rows are unattributable. |
| country_code | STRING | dimension, geo | **Raw UPPERCASE `'US'`/`'BR'`. NULL for `Journeys`.** Filter `country_code IN ('US','BR')`. |
| coupon_type | STRING | dimension | Source-stream discriminator (nine values above). |
| trigger_source | STRING | dimension | Event trigger source (campaign/channel that fired the offer). |
| ts | STRING | time | UTC timestamp. |
| ts_epoch_seconds | INTEGER | time | Epoch seconds (UTC). |
| ist_time | STRING | time | IST timestamp. |
| kafka_timestamp | INTEGER | audit | Kafka message timestamp. |
| dt | DATE | time, partition | **Always filter.** |
| treatment_id | STRING | identifier | Experiment/treatment assignment id. **NULL for `Scratch Card`/`Journeys`.** |
| ist_year / ist_month / ist_day_of_year / ist_hour / ist_minute / ist_second | INTEGER | time | IST components. |
| kafka_partition / kafka_offset | INTEGER | audit | Kafka CDC metadata. |
| coupon_unique_id | STRING | identifier | Offer identifier and join key to `offers_credit_fat`. Built per source (some = `treatment_id`; some = `CONCAT(offer_id\|coupon_code\|day, '-', treatment_id)`). **NULL when `treatment_id` is NULL (Scratch Card / Journeys).** |
| deposit_cashback_percentage | FLOAT | measure | Deposit-component cashback %. |
| deposit_max_cashback | FLOAT | measure, money | Deposit-component cap. |
| deposit_flat_cashback | FLOAT | measure, money | Deposit-component flat cashback. |
| bonus_cashback_percentage | FLOAT | measure | Bonus-component cashback %. |
| bonus_max_cashback | FLOAT | measure, money | Bonus-component cap. |
| bonus_flat_cashback | FLOAT | measure, money | Bonus-component flat cashback. |
| gold_cashback_percentage | FLOAT | measure | Gold-component cashback %. |
| gold_max_cashback | FLOAT | measure, money | Gold-component cap. |
| gold_flat_cashback | FLOAT | measure, money | Gold-component flat cashback. |
| min_deposit | FLOAT | measure, money | Minimum deposit required to qualify. |
| offer_name | STRING | dimension | Offer / campaign name. |
| expiry_minutes | FLOAT | measure | Offer validity window in minutes (can be NULL). |

### Caveats
- **NULL-key rows can't be attributed or joined.** `Scratch Card` (currently) and `Journeys` (historically, now mostly inactive) emit rows with NULL `user_id`, `treatment_id`, and `coupon_unique_id`. They survive `COUNT(*)` but are dropped by any `user_id`/`coupon_unique_id` join and by `country_code IN ('US','BR')` (Journeys). Call this out when assignment counts look off.
- **No dedup** — pre-aggregate to `DISTINCT coupon_unique_id` (or `(user_id, coupon_unique_id)`) before counting offers.

---

## `mpl-prod-data.ds_agg.offers_credit_fat` — Credit / Issuance (offer TERMS)

**Purpose:** The offer as credited into the user's wallet — i.e. the offer **terms** (min deposit, cashback %, caps, expiry) that are now live and redeemable. Unifies all upstream credit sources via a priority anti-join on `(user_id, coupon_code)`. **This table holds offer parameters, not the cashback actually paid** — realized amounts live in `offers_util_fat`.

**Grain:** ≈ one row per `(user_id, coupon_code)` per `dt` (verified ~0.3% duplication). Use `COUNT(DISTINCT coupon_code)` or `COUNT(DISTINCT CONCAT(user_id,'|',coupon_code))` for counts.
**Partition:** `dt` (DATE). **Clustering:** `country_code`, `offer_name`.
**Row volume:** ~1.42B rows, ~499.8 GB. **Largest of the three — always tight-filter `dt` and `country_code`.**

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| user_id | STRING | identifier | User credited. |
| coupon_code | STRING | identifier | **Primary offer identifier.** Join key to `offers_util_fat`. |
| coupon_unique_id | STRING | identifier | Join key back to `offers_source_fat`. ~1% NULL. |
| treatment_id | STRING | identifier | Experiment/treatment id. |
| trigger_source | STRING | dimension | Trigger source. |
| offer_name | STRING | dimension | Offer / campaign name. Primary grouping dimension. |
| country_code | STRING | dimension, geo | Raw UPPERCASE `'US'`/`'BR'` (other countries exist). Filter `country_code IN ('US','BR')`. |
| injected_app_type | STRING | dimension | App surface/type. |
| min_deposit | NUMERIC | measure, money | Minimum deposit to qualify. |
| deposit_cashback_percentage | NUMERIC | measure | Deposit-component cashback %. |
| deposit_flat_cashback | NUMERIC | measure, money | Deposit-component flat cashback. |
| deposit_max_cashback | NUMERIC | measure, money | Deposit-component cap. |
| bonus_cashback_percentage | NUMERIC | measure | Bonus-component cashback %. |
| bonus_flat_cashback | NUMERIC | measure, money | Bonus-component flat cashback. |
| bonus_max_cashback | NUMERIC | measure, money | Bonus-component cap. |
| gold_cashback_percentage | NUMERIC | measure | Gold-component cashback %. **`> 0` identifies a "gold offer".** |
| gold_flat_cashback | NUMERIC | measure, money | Gold-component flat cashback. |
| gold_max_cashback | NUMERIC | measure, money | Gold-component cap. |
| expiry_minutes | NUMERIC | measure | Offer validity in minutes (NULL for one upstream credit source). |
| dt | DATE | time, partition | Credit date. **Always filter.** |
| ts / ts_epoch_seconds / ist_time / ist_year … ist_second / kafka_* | (various) | time, audit | Event timestamps + Kafka metadata. |

### Notes
- **No `coupon_type` column** here — the source-stream discriminator exists only in `offers_source_fat`. Categorize credited offers by **money component** instead (see taxonomy below).
- **Money is NUMERIC** — never SAFE_CAST.
- **NULL economics are meaningful:** bundle-sourced rows leave `deposit_*` NULL; one upstream source leaves `expiry_minutes` NULL. These are indirect signals of the originating source.

---

## `mpl-prod-data.ds_agg.offers_util_fat` — Redemption / Utilization (realized)

**Purpose:** Offer redemptions — the user made a qualifying deposit and cashback was paid. Upstream redemption sources are unified and deduped on `(user_id, coupon_code)` inside the pipeline. Each row is **already enriched** with the offer's config (min deposit, cashback %, caps, `offer_name`) via a LEFT JOIN to the credit side over a 0–30 day lookback — so most redemption analysis needs only this one table.

**Grain:** **one row per `(user_id, coupon_code, dt)` redemption event.** The old ~47% per-wallet-component fan-out is **gone** — Bonus / Deposit-cash / Gold are now three separate amount columns on a single row. `SUM(deposit_amount)` and `SUM(*_cashback_amount)` are safe without dedup (within a day; the same coupon redeemed on multiple `dt`s yields multiple rows, which is legitimate).
**Partition:** `dt` (DATE) = redemption date. **Clustering:** `country_code`, `offer_name`.
**Row volume:** ~5.64M rows, ~2.0 GB. (Small — safe to scan a wider window.)

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| user_id | STRING | identifier | User who redeemed. |
| coupon_code | STRING | identifier | Offer identifier. Join key to `offers_credit_fat`. **No `coupon_unique_id` / `treatment_id` here.** |
| dt | DATE | time, partition | Redemption date. **Always filter.** |
| deposit_amount | NUMERIC | measure, money | Actual deposit the user made to redeem. |
| bonus_cashback_amount | NUMERIC | measure, money | **Realized** Bonus-wallet (BC) cashback paid — real money. |
| deposit_cashback_amount | NUMERIC | measure, money | **Realized** Deposit-cash (DC) cashback paid — real money. |
| gold_cashback_amount | NUMERIC | measure, **gold-units** | **Realized** Gold cashback paid, in **gold virtual-currency units, NOT money**. Do not sum with bonus/DC; do not FX-convert. |
| country_code | STRING | dimension, geo | Raw UPPERCASE `'US'`/`'BR'` (from `injected_country_code` upstream). Filter `country_code IN ('US','BR')`. |
| injected_app_type | STRING | dimension | App surface/type. |
| offer_name | STRING | dimension | Offer name (joined from credit; **NULL = no matching credit row within 30 days**, i.e. an unmatched/fallback redemption). |
| min_deposit | NUMERIC | measure, money | Offer min-deposit threshold (joined from credit). |
| deposit_cashback_percentage / deposit_flat_cashback / deposit_max_cashback | NUMERIC | measure | Offer deposit-component config (joined from credit). |
| bonus_cashback_percentage / bonus_flat_cashback / bonus_max_cashback | NUMERIC | measure | Offer bonus-component config (joined from credit). |
| gold_cashback_percentage / gold_flat_cashback / gold_max_cashback | NUMERIC | measure | Offer gold-component config (joined from credit). |
| ts / ts_epoch_seconds / ist_time / ist_year … ist_second / kafka_* | (various) | time, audit | Event timestamps + Kafka metadata. |

### Notes
- **Cash cashback** (real money) for a redemption = `bonus_cashback_amount + deposit_cashback_amount` (BC + DC). **Gold cashback** (`gold_cashback_amount`) is a separate **virtual-currency** quantity in gold units — report it on its own line; **never add it to the cash total and never FX-convert it.** (Verified: gold amounts run ~4–5× the deposit, so summing them produces a nonsensical "efficiency" > 1.)
- **Unmatched ("orphan" / "fallback") redemptions** have NULL config columns (`offer_name`, `min_deposit`, percentages). There is **no orphan flag** — detect them via `offer_name IS NULL`. They are legitimate redemptions with real `deposit_amount` and `*_cashback_amount` — keep them in total redemption/cashback metrics; report as a sidebar; never mix them into a credit-matched funnel.
  - **Measured ~6.8% of redemption rows** (US+BR, trailing 14 days, 2026-06-30) — non-trivial; surface it when reporting redemption totals.
  - **Two causes:** (a) genuine fallback redemptions that bypassed the credit pipeline; (b) **long-lag redemptions** — the util pipeline only joins credit within a **0–30 day** lookback, so a redemption whose credit occurred >30 days earlier appears orphan even though a credit row exists. Don't read every orphan as a true pipeline bypass.
- **No `coupon_unique_id`** — `offers_util_fat` cannot join directly to `offers_source_fat`. Bridge through `offers_credit_fat`.

---

## Cross-Table Join Model (only for explicit end-to-end questions)

Default to single-table analysis. Join only when the PM explicitly asks for end-to-end conversion. The joins are **lossy and asymmetric**:

| Edge | Join keys | Window | Reality |
|---|---|---|---|
| source → credit | `(user_id, coupon_unique_id)` | same/+1 day | **~72% match** (verified). Excludes NULL-key source types (Scratch Card, Journeys). |
| credit → util | `(user_id, coupon_code)` | redemption up to **30 days** after credit | Built into the util pipeline; reliable. |
| source → util | **no direct key** | — | Must bridge via credit (`source.coupon_unique_id → credit.coupon_unique_id`, `credit.coupon_code → util.coupon_code`). |

**Rules:**
- Funnels use **LEFT JOIN** from the upper stage down. Never INNER (drops the non-converting rows you need) and never FULL OUTER.
- When reporting an assignment→credit rate, state the **~72% structural ceiling** and that NULL-key source types are excluded — don't present it as a clean funnel.
- For credited→redeemed analysis, prefer querying `offers_util_fat` alone (config is already attached) and comparing against `offers_credit_fat` counts, rather than a wide join.

---

## Offer Taxonomy — how to categorize offers (money-component primary)

There is **no "regular coupon vs gold bundle" system split** anymore. Categorize offers by **money component**, which is available on all three tables via the nine-column grid:

| Category | Definition | Works on |
|---|---|---|
| **Gold offer** | `gold_cashback_percentage > 0` (or `gold_flat_cashback > 0`) | all 3 |
| **Bonus offer** | `bonus_cashback_percentage > 0` (or `bonus_flat_cashback > 0`) | all 3 |
| **Deposit-cash (DC) offer** | `deposit_cashback_percentage > 0` (or `deposit_flat_cashback > 0`) | all 3 |

An offer can carry more than one component (e.g. bonus + gold). Use CASE-based conditional aggregation to count each component independently — see `03_offer_fat_metric_catalog.md`.

**Secondary dimension — `coupon_type`** (Bundle, FTD, Store, …): available **only on `offers_source_fat`**. Use it for assignment-stage "which offer surface?" breakdowns. It is **not** available on credit/util without bridging back to source.

---

*Document: 02_offer_fat_tables.md*
*Companion metric catalog: 03_offer_fat_metric_catalog.md*
*Schemas verified against BigQuery + the offers_*_silver_layer.py generators on 2026-06-30*
