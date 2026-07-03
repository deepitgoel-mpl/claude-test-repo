---
type: Metric Catalog
title: Offer metric catalog (ds_agg)
description: Metric expressions + required filters for offers_source_fat / offers_credit_fat / offers_util_fat (assignment, credit, redemption, funnel).
tags: [metrics, offers]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Offer Metric Catalog — `ds_agg` Fat Tables
Version 1 | Authoritative metric expressions for `offers_source_fat`, `offers_credit_fat`, `offers_util_fat`

This file is the only place offer metric definitions live. Use `09_platform_metric_catalog.md` for `dw_gold.*`/`dw_silver.*` metrics, and `08_wallet_metric_catalog.md` for `accounts_balance_user_balance_cdc` balance metrics.

Companion schema reference: `02_offer_fat_tables.md`.

---

## How to Use This Catalog

1. Match the user's request to a metric row by name or alias.
2. Use the **Expression** column as-is for the SELECT clause.
3. Apply ALL filters in the **Required WHERE Filters** column — no more, no less.
4. Pick the FROM table by lifecycle stage (assigned → `offers_source_fat`, credited → `offers_credit_fat`, redeemed → `offers_util_fat`).
5. Apply user overrides (country, date range, offer_name) on top.

**Global rules for every metric below:**
- Always filter on `dt`.
- Always filter `country_code IN ('US', 'BR')` (raw UPPERCASE; other countries exist). **Never** `LOWER(injected_country_code)` — that column doesn't exist here.
- Use `SAFE_DIVIDE` for every ratio.
- Round monetary outputs to 2 decimals.
- **Never `SAFE_CAST` offer money columns** — they are NUMERIC (credit/util) or FLOAT (source).
- Counts use `COUNT(DISTINCT ...)`, never `COUNT(*)` (see grain notes per table).
- If BR is in scope alongside US, convert BR money to USD (`* 0.17`, suffix `_usd`).

**Default analysis model = single table per question.** Do not join across the three tables unless the question is explicitly end-to-end conversion (see the final section).

---

## Table: `mpl-prod-data.ds_agg.offers_source_fat` — Assignment metrics

Grain: one row per offer instance, **no dedup**, possible duplicate `coupon_unique_id`. NULL `user_id`/`coupon_unique_id`/`country_code` exist for `Scratch Card` (current) and `Journeys` (historical) — those rows drop out of `DISTINCT`/country-filtered counts.

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| offers_assigned | assignments, offers shown, offers targeted | `COUNT(DISTINCT coupon_unique_id)` | *(none beyond global)* |
| users_assigned | users targeted, recipients | `COUNT(DISTINCT user_id)` | *(none)* |
| assignment_events | raw assignment rows | `COUNT(*)` | *(none — use only when dup rows are intended)* |
| avg_offers_per_user | offers per user | `SAFE_DIVIDE(COUNT(DISTINCT coupon_unique_id), COUNT(DISTINCT user_id))` | *(none)* |
| assignments_by_coupon_type | per-surface breakdown | `COUNT(DISTINCT coupon_unique_id) GROUP BY coupon_type` | *(none)* |
| assignments_by_trigger_source | per-channel breakdown | `COUNT(DISTINCT coupon_unique_id) GROUP BY trigger_source` | *(none)* |
| gold_offers_assigned | gold offers shown | `COUNT(DISTINCT coupon_unique_id)` | `gold_cashback_percentage > 0` |
| bonus_offers_assigned | bonus offers shown | `COUNT(DISTINCT coupon_unique_id)` | `bonus_cashback_percentage > 0` |
| dc_offers_assigned | deposit-cash offers shown | `COUNT(DISTINCT coupon_unique_id)` | `deposit_cashback_percentage > 0` |
| avg_min_deposit_assigned | avg min deposit offered | `AVG(min_deposit)` | *(none)* |

**`coupon_type` is available only on this table** — use it for assignment-surface breakdowns. Always add a caveat when counts look low that NULL-key types (Scratch Card, Journeys) are excluded by `DISTINCT`/country filters.

---

## Table: `mpl-prod-data.ds_agg.offers_credit_fat` — Credit (offer-terms) metrics

Grain: ≈ one row per `(user_id, coupon_code)`. Money is NUMERIC. No `coupon_type` — categorize by money component. This table holds offer **terms**, not realized cashback.

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| offers_credited | coupons issued, offers given, offers credited | `COUNT(DISTINCT coupon_code)` | *(none beyond global)* |
| users_credited | users issued offers | `COUNT(DISTINCT user_id)` | *(none)* |
| offers_per_user | avg offers per user | `SAFE_DIVIDE(COUNT(DISTINCT coupon_code), COUNT(DISTINCT user_id))` | *(none)* |
| gold_offers_credited | gold offers issued | `COUNT(DISTINCT coupon_code)` | `gold_cashback_percentage > 0` |
| bonus_offers_credited | bonus offers issued | `COUNT(DISTINCT coupon_code)` | `bonus_cashback_percentage > 0` |
| dc_offers_credited | deposit-cash offers issued | `COUNT(DISTINCT coupon_code)` | `deposit_cashback_percentage > 0` |
| avg_min_deposit | avg deposit asked | `AVG(min_deposit)` | *(none)* |
| avg_gold_cashback_pct | avg gold cashback % | `AVG(gold_cashback_percentage)` | `gold_cashback_percentage > 0` |
| avg_bonus_cashback_pct | avg bonus cashback % | `AVG(bonus_cashback_percentage)` | `bonus_cashback_percentage > 0` |
| avg_deposit_cashback_pct | avg DC cashback % | `AVG(deposit_cashback_percentage)` | `deposit_cashback_percentage > 0` |
| total_potential_gold_cashback | gold liability ceiling | `SUM(LEAST(ROUND(min_deposit * gold_cashback_percentage / 100, 2), gold_max_cashback))` | `gold_cashback_percentage > 0` |
| total_potential_bonus_cashback | bonus liability ceiling | `SUM(LEAST(ROUND(min_deposit * bonus_cashback_percentage / 100, 2), bonus_max_cashback))` | `bonus_cashback_percentage > 0` |

**Mixed-component query:** to count each money component in one query, use CASE-based conditional aggregation (don't force a single WHERE):

```sql
SELECT
  COUNT(DISTINCT IF(gold_cashback_percentage  > 0, coupon_code, NULL)) AS gold_offers_credited,
  COUNT(DISTINCT IF(bonus_cashback_percentage > 0, coupon_code, NULL)) AS bonus_offers_credited,
  COUNT(DISTINCT IF(deposit_cashback_percentage > 0, coupon_code, NULL)) AS dc_offers_credited
FROM `mpl-prod-data.ds_agg.offers_credit_fat`
WHERE dt BETWEEN <start> AND <end> AND country_code IN ('US','BR')
```

---

## Table: `mpl-prod-data.ds_agg.offers_util_fat` — Redemption metrics

Grain: **one row per `(user_id, coupon_code, dt)`** — no wallet-component fan-out. Realized cashback is split across three columns; offer config is pre-joined. `offer_name IS NULL` ⇒ unmatched/fallback redemption.

**⚠️ Gold is a virtual currency, not money.** `gold_cashback_amount` is denominated in **gold units**, not USD/BRL — it is typically several times larger than the deposit. **Never sum it with `bonus_cashback_amount` / `deposit_cashback_amount`, and never FX-convert it.** Define **cash cashback** = `bonus_cashback_amount + deposit_cashback_amount` (BC + DC, both real money) and report **gold cashback** (`gold_cashback_amount`) as a separate gold-unit line.

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| offers_redeemed | redemptions, coupons used | `COUNT(DISTINCT coupon_code)` | *(none beyond global)* |
| redemption_events | redemption rows | `COUNT(*)` | *(none — grain is 1/event, so == events)* |
| users_redeeming | users who redeemed | `COUNT(DISTINCT user_id)` | *(none)* |
| cash_cashback_paid | cashback granted (real money) | `SUM(bonus_cashback_amount + deposit_cashback_amount)` | *(none)* |
| bonus_cashback_paid | bonus cashback paid | `SUM(bonus_cashback_amount)` | *(none)* |
| dc_cashback_paid | deposit-cash cashback paid | `SUM(deposit_cashback_amount)` | *(none)* |
| gold_cashback_paid | gold cashback paid (**gold units — keep separate, no FX**) | `SUM(gold_cashback_amount)` | *(none)* |
| redemption_deposit_lift | deposits from redemption | `SUM(deposit_amount)` | *(none)* |
| avg_cash_cashback_per_redemption | avg cash cashback | `SAFE_DIVIDE(SUM(bonus_cashback_amount + deposit_cashback_amount), COUNT(*))` | *(none)* |
| avg_deposit_per_redemption | avg deposit at redemption | `AVG(deposit_amount)` | *(none)* |
| cashback_efficiency | cash cashback per $ deposit | `SAFE_DIVIDE(SUM(bonus_cashback_amount + deposit_cashback_amount), SUM(deposit_amount))` | *(none — cash only; lower = more efficient)* |
| gold_redemptions | redemptions paying gold | `COUNT(DISTINCT coupon_code)` | `gold_cashback_amount > 0` |
| bonus_redemptions | redemptions paying bonus | `COUNT(DISTINCT coupon_code)` | `bonus_cashback_amount > 0` |
| dc_redemptions | redemptions paying DC | `COUNT(DISTINCT coupon_code)` | `deposit_cashback_amount > 0` |
| fallback_redemptions | unmatched / orphan redemptions | `COUNT(DISTINCT coupon_code)` | `offer_name IS NULL` |
| cap_binding_gold_rate | gold cap-binding rate | `SAFE_DIVIDE(COUNT(DISTINCT IF(gold_cashback_amount = gold_max_cashback, coupon_code, NULL)), COUNT(DISTINCT IF(gold_cashback_amount > 0, coupon_code, NULL)))` | *(none)* |

`cashback_efficiency` interpretation: 0.10 = $0.10 cashback per $1 deposit (good); 0.50+ is concerning.

**Orphan / fallback redemptions** (`offer_name IS NULL`, `fallback_redemptions` above) are ~6.8% of redemption rows (US+BR, trailing 14 days). Keep them in total redemption/cashback/deposit metrics; report the count as a sidebar; exclude them only from credit-matched funnels. Note two causes — genuine pipeline-bypass redemptions, and long-lag redemptions whose credit predates the util pipeline's 30-day join window. See `02_offer_fat_tables.md` → `offers_util_fat` notes.

---

## Credit-to-Redemption Rate (the common "conversion" question, no wide join)

Because `offers_util_fat` already carries `offer_name` and config, the credited→redeemed rate is computed by comparing distinct redeemed `coupon_code`s (from util) against distinct credited `coupon_code`s (from credit) over the same window — not a row-level join. Use two CTEs:

`coupon_code` is **not** unique per user (the same code can be issued to multiple users), so join on `(user_id, coupon_code)` — never `coupon_code` alone.

```sql
WITH credited AS (
  SELECT DISTINCT user_id, coupon_code, offer_name, country_code
  FROM `mpl-prod-data.ds_agg.offers_credit_fat`
  WHERE dt BETWEEN <start> AND <end> AND country_code IN ('US','BR')
),
redeemed AS (
  SELECT DISTINCT user_id, coupon_code
  FROM `mpl-prod-data.ds_agg.offers_util_fat`
  WHERE dt BETWEEN <start> AND DATE_ADD(<end>, INTERVAL 30 DAY)  -- redemption lags credit
    AND country_code IN ('US','BR')
)
SELECT
  c.offer_name,
  COUNT(DISTINCT CONCAT(c.user_id,'|',c.coupon_code)) AS offers_credited,
  COUNT(DISTINCT CONCAT(r.user_id,'|',r.coupon_code)) AS offers_redeemed,
  SAFE_DIVIDE(
    COUNT(DISTINCT CONCAT(r.user_id,'|',r.coupon_code)),
    COUNT(DISTINCT CONCAT(c.user_id,'|',c.coupon_code))
  ) AS credit_to_redemption_rate
FROM credited c
LEFT JOIN redeemed r USING (user_id, coupon_code)
GROUP BY c.offer_name
ORDER BY offers_credited DESC
```

| Metric | Expression |
|--------|------------|
| credit_to_redemption_rate | `SAFE_DIVIDE(COUNT(DISTINCT redeemed (user_id,coupon_code)), COUNT(DISTINCT credited (user_id,coupon_code)))` |
| user_redemption_rate | `SAFE_DIVIDE(COUNT(DISTINCT redeemed user_id), COUNT(DISTINCT credited user_id))` |

The **+30-day** window on the redeemed side captures redemptions that lag credit. State this window in the result summary.

---

## End-to-End Funnel (only when explicitly requested)

Default is single-table. Build the full assigned→credited→redeemed funnel **only** when the PM explicitly asks for end-to-end conversion. Use **LEFT JOIN** down from assignment, and warn about the structural limits.

```sql
WITH assigned AS (
  SELECT DISTINCT user_id, coupon_unique_id, coupon_type, offer_name, country_code
  FROM `mpl-prod-data.ds_agg.offers_source_fat`
  WHERE dt BETWEEN <start> AND <end>
    AND country_code IN ('US','BR')
    AND coupon_unique_id IS NOT NULL AND user_id IS NOT NULL  -- drops NULL-key types
),
credited AS (
  SELECT DISTINCT user_id, coupon_unique_id, coupon_code
  FROM `mpl-prod-data.ds_agg.offers_credit_fat`
  WHERE dt BETWEEN <start> AND DATE_ADD(<end>, INTERVAL 1 DAY)
    AND country_code IN ('US','BR')
),
redeemed AS (
  SELECT DISTINCT user_id, coupon_code
  FROM `mpl-prod-data.ds_agg.offers_util_fat`
  WHERE dt BETWEEN <start> AND DATE_ADD(<end>, INTERVAL 30 DAY)
    AND country_code IN ('US','BR')
)
SELECT
  a.coupon_type,
  COUNT(DISTINCT a.user_id) AS users_assigned,
  COUNT(DISTINCT c.user_id) AS users_credited,
  COUNT(DISTINCT r.user_id) AS users_redeemed,
  SAFE_DIVIDE(COUNT(DISTINCT c.user_id), COUNT(DISTINCT a.user_id)) AS assign_to_credit_rate,
  SAFE_DIVIDE(COUNT(DISTINCT r.user_id), COUNT(DISTINCT c.user_id)) AS credit_to_redeem_rate
FROM assigned a
LEFT JOIN credited c USING (user_id, coupon_unique_id)
LEFT JOIN redeemed r ON r.user_id = c.user_id AND r.coupon_code = c.coupon_code
GROUP BY a.coupon_type
ORDER BY users_assigned DESC
```

**Mandatory caveats when reporting this funnel:**
- The assigned→credited join (`user_id`, `coupon_unique_id`) matches only **~72%** structurally — present `assign_to_credit_rate` as a floor, not a clean conversion.
- NULL-key source types (`Scratch Card`, `Journeys`) are **excluded** from the funnel (no join key) — note them separately.
- `offers_source_fat → offers_util_fat` has no direct key; redemption is reached only via the credit bridge.

---

## Pre-flight Checklist (offer metrics)

- [ ] Correct table for the stage (assigned/credited/redeemed)
- [ ] `country_code IN ('US','BR')` (raw UPPERCASE) — NOT `LOWER(injected_country_code)`
- [ ] `dt` partition filter present
- [ ] `COUNT(DISTINCT coupon_unique_id / coupon_code)` — not `COUNT(*)` — for offer counts
- [ ] No `SAFE_CAST` on offer money columns (already NUMERIC/FLOAT)
- [ ] Money component lens applied via CASE when multiple components in one query
- [ ] `SAFE_DIVIDE` for ratios; round money to 2 dp
- [ ] BR money converted to USD (`* 0.17`) when US+BR in scope
- [ ] Cross-table funnel used ONLY when end-to-end explicitly requested, with the ~72% + NULL-key caveats stated

---

*Document: 03_offer_fat_metric_catalog.md*
*Companion schema reference: 02_offer_fat_tables.md*
