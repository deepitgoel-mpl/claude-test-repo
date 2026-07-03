---
type: Guide
title: MPL offer playbooks
description: Four PM workflows on the ds_agg fat tables: aggregate reporting, single-offer/user debugging, A/B comparison, cost forecasting.
tags: [guide, offers, playbooks]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Offer Playbooks
Version 2 | PM-workflow recipes for the Offer Analyst on MPL US + MPL BR

Four PM workflows, rewritten for the three unified `ds_agg` offer fat tables. References concepts from `01_offer_domain.md`, expressions from `03_offer_fat_metric_catalog.md`, and schemas from `02_offer_fat_tables.md`.

**Default analysis model = three independent fact tables.** Query the single table for the stage in question; join across stages only when the PM explicitly asks for end-to-end conversion.

**Workflow index:**
- **A — Aggregate offer performance reporting** (daily/weekly KPI tables)
- **B — Single-offer / single-user debugging** (trace an offer)
- **C — Offer A/B comparison** (offer-vs-offer)
- **D — Cost forecasting & budget tracking** (liability, cap-utilization)
- **E — Data sanity checks** (run FIRST — per-table day-on-day health, then the join flow)

Each follows: **PM question → Approach → SQL skeleton → Gotchas → How to summarize.**

---

## Playbook A — Aggregate Offer Performance Reporting

### PM question shapes
- "Weekly offer dashboard for last month."
- "How did our offers perform in BR last week vs prior week?"
- "Top 10 offers by redemption rate this month, US."
- "Cashback paid by money component (gold/bonus/DC) MTD."

### Approach
**First decide what "performance" means here — don't reflexively reach for `offers_util_fat`.** This playbook covers **redemption-side** performance (cashback paid, deposit lift, redemption rate); those live in `offers_util_fat` alone, which already carries offer config (`offer_name`, `min_deposit`, per-component percentages/caps) plus realized cashback and deposit. But if the PM's "performance" question is really about **reach** ("how many users were shown / targeted?") answer from `offers_source_fat`, and if it's about **issuance** ("how many got the offer / what were the terms?") answer from `offers_credit_fat`. Report redemption metrics from util, and pull credited counts from `offers_credit_fat` only when a credited→redeemed rate is requested.

Standard KPIs (all from `offers_util_fat`):
- `offers_redeemed` (`COUNT(DISTINCT coupon_code)`), `users_redeeming`
- `cash_cashback_paid` = `SUM(bonus_cashback_amount + deposit_cashback_amount)` (BC + DC, real money), plus the per-component splits
- `gold_cashback_paid` = `SUM(gold_cashback_amount)` — **gold units; report separately, never sum with cash, never FX-convert**
- `redemption_deposit_lift` = `SUM(deposit_amount)`
- `cashback_efficiency` = **cash** cashback / deposit lift (cash only; lower = more efficient)
- `fallback_redemptions` (`offer_name IS NULL`) — surface if material
- Group by `offer_name` × `country_code` (and money component via CASE)
- If BR is in scope alongside US, convert **cash** money to USD (`* 0.17`) — **not gold**.

### SQL skeleton (US + BR, weekly grain, from util)

```sql
WITH r AS (
  SELECT
    DATE_TRUNC(dt, WEEK(MONDAY)) AS wk,
    offer_name,
    country_code,
    coupon_code,
    deposit_amount,
    (bonus_cashback_amount + deposit_cashback_amount) AS cash_cashback_amount,  -- BC + DC (real money)
    bonus_cashback_amount, deposit_cashback_amount,
    gold_cashback_amount,  -- gold units; kept separate, NEVER FX-converted
    IF(country_code = 'BR', 0.17, 1.0) AS fx
  FROM `mpl-prod-data.ds_agg.offers_util_fat`
  WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 28 DAY) AND CURRENT_DATE()
    AND country_code IN ('US', 'BR')
)
SELECT
  wk,
  country_code,
  COALESCE(offer_name, '(fallback/unmatched)') AS offer_name,
  COUNT(DISTINCT coupon_code) AS offers_redeemed,
  ROUND(SUM(cash_cashback_amount * fx), 2) AS cash_cashback_paid_usd,
  ROUND(SUM(bonus_cashback_amount * fx), 2) AS bonus_cashback_usd,
  ROUND(SUM(deposit_cashback_amount * fx), 2) AS dc_cashback_usd,
  ROUND(SUM(gold_cashback_amount), 2)       AS gold_cashback_units,  -- gold units, NO fx
  ROUND(SUM(deposit_amount * fx), 2) AS deposit_lift_usd,
  ROUND(SAFE_DIVIDE(SUM(cash_cashback_amount), SUM(deposit_amount)), 4) AS cashback_efficiency  -- cash only; fx cancels
FROM r
GROUP BY wk, country_code, offer_name
ORDER BY wk DESC, deposit_lift_usd DESC
```

### Gotchas
- One row per `(user_id, coupon_code, dt)` — wallet components are already columns, so `SUM(deposit_amount)` and the cashback sums are safe (no fan-out dedup needed).
- `offer_name IS NULL` = unmatched/fallback redemption — keep as its own line, don't silently merge.
- `cashback_efficiency` 0.10 = $0.10 cashback per $1 deposit (good); 0.50+ concerning.
- Convert BR to USD only when comparing markets; if reporting BR alone, keep native BRL and say so.

### How to summarize for the PM
Three plain-English bullets first:
1. "Top performer by redemption this period: **<offer_name>** — **<N>** redemptions, **$<X>** deposit lift."
2. "Largest cash cashback spend: **<offer_name>** at **$<Z>** (bonus $<…> / DC $<…>); gold paid separately = **<G> gold units** (not money)."
3. "Watchlist: **<offer_name>** cash efficiency **<W>** — $<W> of cash cashback per $1 deposit, above the 0.20 ceiling."

---

## Playbook B — Single-Offer / Single-User Debugging

### PM question shapes
- "Why didn't user `12345` get offer `X`?"
- "User `12345` got the offer but no cashback — what happened?"
- "Walk me through `coupon_code = 'UOIIG...'` end-to-end."
- "Did offer `X` redemption tank yesterday in BR? Drill in."

### Approach — trace one user/offer across the three tables
Run three small, single-user queries (one per stage) and read them together. The keys differ per edge: assignment↔credit on `(user_id, coupon_unique_id)`; credit↔redemption on `(user_id, coupon_code)`.

```sql
-- Stage 1: assigned
SELECT coupon_type, trigger_source, offer_name, coupon_unique_id, dt AS assigned_dt,
       min_deposit, gold_cashback_percentage, bonus_cashback_percentage, deposit_cashback_percentage
FROM `mpl-prod-data.ds_agg.offers_source_fat`
WHERE user_id = '<USER_ID>'
  AND dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND CURRENT_DATE()
ORDER BY assigned_dt DESC;

-- Stage 2: credited (offer terms in wallet)
SELECT coupon_code, coupon_unique_id, offer_name, dt AS credited_dt,
       min_deposit, expiry_minutes,
       gold_cashback_percentage, gold_max_cashback,
       bonus_cashback_percentage, bonus_max_cashback,
       deposit_cashback_percentage, deposit_max_cashback
FROM `mpl-prod-data.ds_agg.offers_credit_fat`
WHERE user_id = '<USER_ID>'
  AND dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND CURRENT_DATE()
ORDER BY credited_dt DESC;

-- Stage 3: redeemed (cashback paid; config already attached)
SELECT coupon_code, offer_name, dt AS redeemed_dt,
       deposit_amount,
       bonus_cashback_amount, deposit_cashback_amount, gold_cashback_amount,
       (bonus_cashback_amount + deposit_cashback_amount) AS cash_cashback  -- gold kept separate (gold units, not money)
FROM `mpl-prod-data.ds_agg.offers_util_fat`
WHERE user_id = '<USER_ID>'
  AND dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND CURRENT_DATE()
ORDER BY redeemed_dt DESC;
```

**Reading the trace (drop-off diagnosis):**
- In assigned but not credited → assignment didn't convert to a wallet credit (eligibility/cap/dedup at credit time), OR it was a NULL-key source type (Scratch Card/Journeys) that can't be matched.
- In credited but not redeemed → user didn't deposit before `expiry_minutes` elapsed, deposited below `min_deposit`, uninstalled, or redeemed a different offer.
- Redeemed with `offer_name` populated → complete. Redeemed with `offer_name IS NULL` → fallback/unmatched redemption (no credit row within 30 days).

### Aggregate drill-down — "why did offer X redemption drop yesterday in BR?"

```sql
SELECT
  dt AS redeemed_dt,
  COUNT(DISTINCT coupon_code) AS offers_redeemed,
  COUNT(DISTINCT user_id) AS users_redeeming,
  ROUND(AVG(deposit_amount), 2) AS avg_deposit,
  ROUND(AVG(bonus_cashback_amount + deposit_cashback_amount), 2) AS avg_cash_cashback,
  ROUND(AVG(gold_cashback_amount), 2) AS avg_gold_units,
  ROUND(SUM(deposit_amount), 2) AS deposit_lift
FROM `mpl-prod-data.ds_agg.offers_util_fat`
WHERE offer_name = '<OFFER_NAME>'
  AND dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 14 DAY) AND DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
  AND country_code = 'BR'
GROUP BY redeemed_dt
ORDER BY redeemed_dt DESC
```

### Gotchas
- Always include the `dt` partition filter even for single-user/single-coupon queries (cost + avoids full scans), especially on `offers_credit_fat` (1.4B rows).
- Categorize the offer by money component (`gold/bonus/deposit_cashback_percentage > 0`) — there's no system label.
- Assignment may show NULL `coupon_unique_id`/`user_id` for Scratch Card/Journeys — note it rather than treating it as "no offer."

### How to summarize for the PM
Lead with the drop-off state: "User reached **<stage>** but stopped because **<reason from columns>**," then show the trace.

---

## Playbook C — Offer A/B Comparison

### PM question shapes
- "Compare offer `A` vs offer `B` in US over the last 14 days."
- "Did the higher cashback % drive enough extra deposits to be worth it?"
- "Are these two offers cannibalizing the same audience?"

### Approach
Two parallel reads of `offers_util_fat` for the two `offer_name`s, same country and window. Compare redemption volume, cashback per redemption, deposit lift, and efficiency. **Directional only** — without randomized assignment this isn't an incrementality test; flag it. Check audience overlap as a confound.

```sql
WITH r AS (
  SELECT offer_name, coupon_code, user_id, deposit_amount,
         (bonus_cashback_amount + deposit_cashback_amount) AS cash_cashback,  -- money (BC+DC)
         gold_cashback_amount  -- gold units, kept separate
  FROM `mpl-prod-data.ds_agg.offers_util_fat`
  WHERE offer_name IN ('OFFER_A', 'OFFER_B')
    AND dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 14 DAY) AND DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND country_code = 'US'
),
overlap AS (
  SELECT COUNT(DISTINCT user_id) AS users_in_both
  FROM (SELECT user_id FROM r WHERE offer_name = 'OFFER_A')
  INNER JOIN (SELECT user_id FROM r WHERE offer_name = 'OFFER_B') USING (user_id)
)
SELECT
  offer_name,
  COUNT(DISTINCT coupon_code) AS offers_redeemed,
  COUNT(DISTINCT user_id) AS users_redeeming,
  ROUND(SUM(cash_cashback), 2) AS cash_cashback_paid,
  ROUND(SUM(gold_cashback_amount), 2) AS gold_cashback_units,
  ROUND(SUM(deposit_amount), 2) AS total_deposit_lift,
  ROUND(AVG(cash_cashback), 2) AS avg_cash_cashback_per_redemption,
  ROUND(AVG(deposit_amount), 2) AS avg_deposit_per_redemption,
  ROUND(SAFE_DIVIDE(SUM(cash_cashback), SUM(deposit_amount)), 4) AS cashback_efficiency,
  (SELECT users_in_both FROM overlap) AS audience_overlap_users
FROM r
GROUP BY offer_name
ORDER BY offer_name
```

To compare **credited→redeemed rates** (not just redemption volume), add credited counts per `offer_name` from `offers_credit_fat` and divide (see `03_offer_fat_metric_catalog.md` → Credit-to-Redemption Rate).

### Gotchas
- Audience composition can drift between cohorts (country, app_type, surface) — confirm apples-to-apples.
- Large `audience_overlap_users` ⇒ cannibalization; deltas unreliable — flag and suggest an "exposed-to-only-A vs only-B" cut.
- Don't compute statistical significance — this is descriptive.

### How to summarize for the PM
1. **Headline:** "<A> redeemed by <N_A> users vs <B> <N_B>."
2. **Economics:** "<A> drove $<…> deposit per $1 cashback vs <B>'s $<…>."
3. **Caveat:** "Directional only — audiences overlap by <N> users; treat as comparison, not experiment."

---

## Playbook D — Cost Forecasting & Budget Tracking

### PM question shapes
- "If we extend offer `X` to all eligible users in BR, what's the cashback liability?"
- "How much have we spent on offers vs plan this month?"
- "Which offers are cap-binding most — are we under-pricing?"
- "Cashback spend by money component MTD."

### Approach — forecast (planned offer)

```
liability ≈ users_targeted
          × expected_redemption_rate
          × Σ_component MIN(min_deposit × component_pct / 100, component_max_cashback)
```

Inputs: `users_targeted` (audience size), `expected_redemption_rate` (historical prior, query below), and the offer's per-component terms.

### SQL — historical redemption-rate prior (credit vs util, by offer)

```sql
WITH credited AS (
  SELECT DISTINCT user_id, coupon_code, offer_name
  FROM `mpl-prod-data.ds_agg.offers_credit_fat`
  WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND CURRENT_DATE()
    AND offer_name = '<OFFER_NAME>' AND country_code = '<COUNTRY>'
),
redeemed AS (
  SELECT DISTINCT user_id, coupon_code
  FROM `mpl-prod-data.ds_agg.offers_util_fat`
  WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY) AND DATE_ADD(CURRENT_DATE(), INTERVAL 30 DAY)
    AND country_code = '<COUNTRY>'
)
SELECT
  c.offer_name,
  COUNT(DISTINCT CONCAT(c.user_id,'|',c.coupon_code)) AS offers_credited,
  COUNT(DISTINCT CONCAT(r.user_id,'|',r.coupon_code)) AS offers_redeemed,
  SAFE_DIVIDE(
    COUNT(DISTINCT CONCAT(r.user_id,'|',r.coupon_code)),
    COUNT(DISTINCT CONCAT(c.user_id,'|',c.coupon_code))
  ) AS hist_redemption_rate
FROM credited c
LEFT JOIN redeemed r USING (user_id, coupon_code)
GROUP BY c.offer_name
```

### SQL — actual spend + cap-binding (this period, from util)

```sql
SELECT
  offer_name,
  country_code,
  ROUND(SUM((bonus_cashback_amount + deposit_cashback_amount)
            * IF(country_code = 'BR', 0.17, 1.0)), 2) AS cash_cashback_paid_usd,
  ROUND(SUM(gold_cashback_amount), 2) AS gold_cashback_units,  -- gold units, NO fx
  COUNT(DISTINCT coupon_code) AS redemptions,
  COUNT(DISTINCT IF(gold_cashback_amount = gold_max_cashback AND gold_cashback_amount > 0, coupon_code, NULL)) AS gold_cap_binding,
  SAFE_DIVIDE(
    COUNT(DISTINCT IF(gold_cashback_amount = gold_max_cashback AND gold_cashback_amount > 0, coupon_code, NULL)),
    COUNT(DISTINCT IF(gold_cashback_amount > 0, coupon_code, NULL))
  ) AS gold_cap_binding_rate
FROM `mpl-prod-data.ds_agg.offers_util_fat`
WHERE dt BETWEEN DATE_TRUNC(CURRENT_DATE(), MONTH) AND CURRENT_DATE()
  AND country_code IN ('US', 'BR')
GROUP BY offer_name, country_code
ORDER BY cashback_paid_usd DESC
```

### Gotchas
- Cap-binding diagnoses under-priced ceilings; check it per component (gold/bonus/DC) — each has its own `*_max_cashback`.
- For BR liability, pick BRL-native or USD-converted upfront and stick with it.
- The simple `min_deposit × pct` form under-forecasts for high-deposit users (they hit the cap) — add a cap-binding-weighted correction for high-tier audiences.

### How to summarize for the PM
1. **Forecast:** "Liability ≈ $<X> USD (P50); range ($<low>, $<high>) at ±20% redemption rate."
2. **Cap pressure:** "<Y>% of gold redemptions hit the cap — `gold_max_cashback` may be tight if you scale."
3. **Period-to-date:** "MTD spend on this offer = $<Z>, tracking <W>% of plan."

---

## Playbook E — Data Sanity Checks (run this FIRST)

**Run these before trusting any offer number** — especially before a dashboard, an exec-facing figure, or when a metric looks surprising. The fat tables are rebuilt daily by independent pipelines; a surface can launch, a source column can start arriving NULL, or a partition can land late — and the *aggregate* number will still look plausible while a specific country/day/surface is broken. Sanity-check in two passes: **(1) each table on its own, day-on-day; (2) the join flow between stages.** Always slice by `country_code` — breaks are almost always country-specific (US and BR run different offer surfaces).

### PM question shapes
- "The redemption number looks off — can you check the data first?"
- "Before I put this in the deck, is the pipeline healthy?"
- "Why did BR offers spike / drop this week?"

### Step 1 — Per-table day-on-day health (one query per table)

Run each over a trailing ~14-day window, grouped by `dt, country_code`. Read the columns top-to-bottom looking for **step changes, cliffs, spikes, and NULL-rate drift** vs the prior day.

**1a. `offers_source_fat` (assignment):**
```sql
SELECT dt, country_code,
  COUNT(*) AS n_rows,
  COUNT(DISTINCT coupon_unique_id) AS distinct_offers,
  COUNT(DISTINCT user_id) AS distinct_users,
  ROUND(SAFE_DIVIDE(COUNTIF(user_id IS NULL), COUNT(*)), 3) AS user_id_null_rate,
  ROUND(SAFE_DIVIDE(COUNTIF(coupon_unique_id IS NULL), COUNT(*)), 3) AS cuid_null_rate
FROM `mpl-prod-data.ds_agg.offers_source_fat`
WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 13 DAY) AND CURRENT_DATE()
  AND country_code IN ('US','BR')
GROUP BY dt, country_code
ORDER BY dt, country_code
```
> **Note on NULL rates:** the `country_code IN ('US','BR')` filter already drops the known NULL-key surfaces (`Scratch Card`, `Journeys` — see `02_offer_fat_tables.md`), so under this filter `user_id_null_rate`/`cuid_null_rate` should be ≈ 0. To *audit* the NULL-key issue itself, re-run WITHOUT the country filter and group by `coupon_type`.

**1b. `offers_credit_fat` (credit / terms):** same shape, keyed on `coupon_code`:
```sql
SELECT dt, country_code,
  COUNT(*) AS n_rows,
  COUNT(DISTINCT coupon_code) AS distinct_coupons,
  COUNT(DISTINCT CONCAT(user_id,'|',coupon_code)) AS distinct_user_coupons,
  COUNT(DISTINCT user_id) AS distinct_users,
  ROUND(SAFE_DIVIDE(COUNTIF(coupon_unique_id IS NULL), COUNT(*)), 3) AS cuid_null_rate
FROM `mpl-prod-data.ds_agg.offers_credit_fat`
WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 13 DAY) AND CURRENT_DATE()
  AND country_code IN ('US','BR')
GROUP BY dt, country_code
ORDER BY dt, country_code
```
> `cuid_null_rate` matters because `coupon_unique_id` is the **only** key back to `offers_source_fat`. If it drifts up, the source→credit funnel silently loses rows.

**1c. `offers_util_fat` (redemption):** add the money sums and the fallback rate:
```sql
SELECT dt, country_code,
  COUNT(*) AS n_rows,
  COUNT(DISTINCT coupon_code) AS distinct_coupons,
  COUNT(DISTINCT user_id) AS distinct_users,
  ROUND(SUM(deposit_amount), 0) AS deposit_lift,
  ROUND(SUM(bonus_cashback_amount + deposit_cashback_amount), 0) AS cash_cashback,
  ROUND(SUM(gold_cashback_amount), 0) AS gold_units,
  ROUND(SAFE_DIVIDE(COUNTIF(offer_name IS NULL), COUNT(*)), 3) AS fallback_rate
FROM `mpl-prod-data.ds_agg.offers_util_fat`
WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 13 DAY) AND CURRENT_DATE()
  AND country_code IN ('US','BR')
GROUP BY dt, country_code
ORDER BY dt, country_code
```
> `cash_cashback` = BC + DC only; `gold_units` is virtual currency (runs ~10× cash — do NOT sum or FX-convert it). `fallback_rate` = share of redemptions with no credit match in 30 days (`offer_name IS NULL`).

**What to look for (red flags) — observed baselines, US + BR, as of 2026-07-01:**

| Signal | Healthy baseline | Red flag |
|---|---|---|
| `n_rows` / `distinct_users` day-on-day | US assignment ≈ 310–325K rows/day; US redemption ≈ 1.8–2.5K rows/day; BR moves in steps as surfaces launch | A cliff to ~0, a partition missing, or a >2–3× jump not explained by a known launch. (Real example: BR assignment stepped 130K→410K on 2026-06-24 = new surface; US assignment spiked to 599K on 06-27.) |
| `user_id_null_rate` / `cuid_null_rate` (source) | ≈ 0 under the country filter | Any sustained rise → a source started emitting into the wrong column (see the `Scratch Card`/`Journeys` `userid`-vs-`user_id` bug in `02_offer_fat_tables.md`). |
| `cuid_null_rate` (credit) | ≈ 0.01 (US), ≈ 0 (BR) *currently* | Was ~0.05 (US) / ~0.07–0.12 (BR) **before 2026-06-23**, then dropped — treat a *rise* back up as a source→credit join risk. |
| `fallback_rate` (util) | US ≈ 0.000–0.004 (near zero) | BR is volatile (≈ 0.09–0.27, one-day spike to **0.51** on 06-25). A sustained BR rise, or **any** US rise above ~0.01, means credit isn't landing before redemption. |
| `cash_cashback` / `deposit_lift` | Move together day-on-day | One moving without the other, or either going negative/zero on an active day. |

### Step 2 — Join-flow sanity (source → credit → util match rates)

After each table looks healthy on its own, confirm the stages still **connect**. The headline is the **source→credit match rate** (documented structural ceiling ≈ 72% overall — but that average hides country/day breaks). One key match, no fan-out (credit pre-deduped to one row per key):

```sql
WITH assigned AS (
  SELECT DISTINCT dt, country_code, user_id, coupon_unique_id
  FROM `mpl-prod-data.ds_agg.offers_source_fat`
  WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 10 DAY) AND DATE_SUB(CURRENT_DATE(), INTERVAL 1 DAY)
    AND country_code IN ('US','BR')
    AND user_id IS NOT NULL AND coupon_unique_id IS NOT NULL
),
credited AS (
  SELECT user_id, coupon_unique_id, MIN(dt) AS credit_dt
  FROM `mpl-prod-data.ds_agg.offers_credit_fat`
  WHERE dt BETWEEN DATE_SUB(CURRENT_DATE(), INTERVAL 11 DAY) AND CURRENT_DATE()
    AND country_code IN ('US','BR')
    AND coupon_unique_id IS NOT NULL
  GROUP BY user_id, coupon_unique_id
)
SELECT a.dt, a.country_code,
  COUNT(*) AS assigned_keys,
  COUNTIF(c.credit_dt BETWEEN a.dt AND DATE_ADD(a.dt, INTERVAL 1 DAY)) AS matched_in_credit,
  ROUND(SAFE_DIVIDE(COUNTIF(c.credit_dt BETWEEN a.dt AND DATE_ADD(a.dt, INTERVAL 1 DAY)), COUNT(*)), 3) AS source_to_credit_rate
FROM assigned a
LEFT JOIN credited c USING (user_id, coupon_unique_id)
GROUP BY a.dt, a.country_code
ORDER BY a.dt, a.country_code
```

**What to look for:**
- **US `source_to_credit_rate` ≈ 0.93–0.98** (healthy). **BR ≈ 0.75** historically.
- **Real break to teach from:** BR dropped from ~0.76 to ~0.48 on **2026-06-24** and settled at ~0.54 — the *same day* BR assignment tripled. Read together, that's a **new BR surface writing to `offers_source_fat` but not matching into `offers_credit_fat`** (either it doesn't credit, or it credits under a different `coupon_unique_id`). A per-table view alone would have missed it — assignment "went up" (looks good), but the funnel quietly halved.
- Never present the aggregate ~72% as clean conversion — always break it down by `country_code` × `dt` first, and remember NULL-key source types are excluded entirely.

**credit → util** is validated inside Playbook A's credit-to-redemption query (`03_offer_fat_metric_catalog.md`). Two cautions when sanity-checking it day-on-day: (a) redemption **lags credit up to 30 days**, so recent credit days are right-censored and will show an artificially low rate — only trust days ≥ 30 days old for a clean baseline; (b) match on `(user_id, coupon_code)`, never `coupon_code` alone.

### How to summarize for the PM
1. **Verdict first:** "Data looks healthy for US; BR has an issue." or "All clear — safe to report."
2. **Point to the exact break:** "BR assignment→credit match dropped from 76% to 54% on Jun 24, coinciding with a 3× jump in BR assignments — looks like a new BR surface that isn't crediting. I'd hold BR funnel numbers until that's confirmed."
3. **Say what's still safe:** "US numbers are unaffected; redemption-only metrics (which don't use the source→credit join) are fine for both."

### Gotchas
- **Slice by country — always.** An aggregate US+BR number hides country-specific breaks (US clean, BR broken is the common shape).
- **Today's partition may be partial** if the pipeline hasn't finished — a low "today" is often lag, not a break. Compare same-weekday where volume is weekly-seasonal.
- **A NULL-rate that *drops* isn't automatically good** — it can mean a whole category stopped arriving. Check `n_rows` alongside it.
- These are cost-cheap: each Step-1 query scanned ~0.5 GB (util ~7 MB); the join scanned ~0.8 GB (partition + `country_code` clustering prune hard).

---

## Cross-cutting reminders
- Confirm market scope (US, BR, both) at conversation start. Default = both; convert BR→USD when both.
- **Default to the single stage table.** Join across the three only for explicit end-to-end funnel questions, and state the ~72% assign→credit ceiling + NULL-key exclusions.
- Categorize offers by **money component** (gold/bonus/DC); `coupon_type` is a source-only secondary dimension.
- **Never SAFE_CAST** offer money columns; **always** filter `country_code IN ('US','BR')` and `dt`.
- Lead every answer with plain-English bullets before SQL — this is a PM persona.

---

*Document: 04_offer_playbooks.md*
*Companion: 01_offer_domain.md (concepts), 03_offer_fat_metric_catalog.md (metrics), 02_offer_fat_tables.md (schemas)*
