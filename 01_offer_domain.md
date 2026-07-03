---
type: Glossary
title: MPL offer domain glossary
description: Offer lifecycle (assigned/credited/redeemed), money-component taxonomy, economics columns, and US/BR specifics.
tags: [glossary, offers]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Offer Domain Glossary
Version 2 | PM-language reference for offers on MPL US + MPL BR

This file is the source of truth for **offer concepts** — the language Platform PMs use, and how it maps to the three unified offer fat tables. It contains NO metric expressions or SQL — those live in `03_offer_fat_metric_catalog.md`. Column types and schemas live in `02_offer_fat_tables.md`.

For wallet, lifecycle (Player / Payer / FTD), and lobby terms, see `06_business_glossary.md`.

Offers live in three flat, pre-unified tables in `mpl-prod-data.ds_agg`, and offers are categorized by **money component**, not by system.

---

## One Unified Model, Three Lifecycle Tables

```
Audience-targeting          Wallet placement            User action
       ↓                          ↓                          ↓
   ASSIGNED   ───────────►    CREDITED   ───────────►   REDEEMED / UTILIZED
   offers_source_fat          offers_credit_fat          offers_util_fat
   (offer shown/eligible)     (offer terms in wallet)    (cashback paid)
```

**Assigned ≠ Credited ≠ Redeemed.** Each stage is one table. **Default analysis = query the single table for the stage the question is about** — do not join across stages unless the PM explicitly asks for end-to-end conversion (the cross-stage joins are lossy; see `02_offer_fat_tables.md` → Cross-Table Join Model).

### Stage 1 — Assigned (`offers_source_fat`)
**Aliases:** assigned, allocated, targeted, shown, offered, eligible, distributed.
**Meaning:** an offer was shown to / made eligible for a user. Normalized from **nine** product-offer surfaces, identified by the `coupon_type` column (the only place this discriminator exists): `Journeys`, `Scratch Card`, `Bundle`, `FTD`, `Starter Pack`, `Payments Realtime`, `Store`, `Bundle V2`, `Daily Loot`.
**Key:** `coupon_unique_id`. **Caveat:** `Scratch Card` (current) and `Journeys` (historical, mostly inactive) rows have NULL `user_id` / `coupon_unique_id` / `country_code` — unattributable and unjoinable. Counts use `COUNT(DISTINCT coupon_unique_id)` (no dedup in the table).

### Stage 2 — Credited / Issued (`offers_credit_fat`)
**Aliases:** credited, issued, given, generated, in wallet.
**Meaning:** the offer now exists in the user's wallet and is redeemable subject to its terms (`min_deposit`, the cashback %/cap per component, `expiry_minutes`). This table holds **offer terms, not cashback paid**. Issuance does NOT mean cashback was paid — the user must still make a qualifying deposit.
**Key:** `coupon_code` (the unified offer identifier). Grain ≈ one row per `(user_id, coupon_code)`.

### Stage 3 — Redeemed / Utilized (`offers_util_fat`)
**Aliases:** redeemed, utilized, used, consumed, cashback paid.
**Meaning:** the user made a qualifying deposit and cashback was paid. One row per `(user_id, coupon_code, dt)` redemption event. Realized cashback is split into three columns: `bonus_cashback_amount` (BC) and `deposit_cashback_amount` (DC) are **real money** — their sum is the **cash cashback**; `gold_cashback_amount` is **gold virtual-currency units (NOT money)** — keep it separate, never add it to the cash total, never FX-convert it. The offer's config (`min_deposit`, percentages, caps, `offer_name`) is **already joined in**, so most redemption questions need only this table.
**Unmatched ("fallback") redemptions:** rows with `offer_name IS NULL` had no matching credit row within 30 days. They are legitimate redemptions — there is no orphan flag; detect via `offer_name IS NULL` and report as a sidebar if material.

### Wallet Impact (downstream of Stage 3)
After redemption, cashback hits the wallet. Track in `dw_silver.transactions_fat` (`reference_type = 'COUPON_CASHBACK_REWARDS'`) and wallet snapshots in `global_base.accounts_balance_user_balance_cdc`.

---

## Offer Taxonomy — categorize by MONEY COMPONENT (primary)

There is no "regular vs gold bundle" system split. Every offer's economics are expressed in a nine-column grid present on all three tables — `{deposit, bonus, gold} × {cashback_percentage, max_cashback, flat_cashback}` — so categorize offers by which **money component** they pay:

| Category | PM language | Definition |
|---|---|---|
| **Gold offer** | gold offer, gold cashback | `gold_cashback_percentage > 0` (or `gold_flat_cashback > 0`) |
| **Bonus offer** | bonus offer, bonus cashback (BC) | `bonus_cashback_percentage > 0` (or `bonus_flat_cashback > 0`) |
| **Deposit-cash offer** | DC offer, deposit cashback | `deposit_cashback_percentage > 0` (or `deposit_flat_cashback > 0`) |

An offer can pay **multiple components** (e.g. bonus + gold). Count each independently with CASE-based conditional aggregation — never a single forced WHERE.

### `coupon_type` — secondary dimension (source-stage only)
`coupon_type` (Bundle, FTD, Store, Starter Pack, Payments Realtime, Scratch Card, Journeys, Bundle V2, Daily Loot) describes **which product surface** showed the offer. It exists **only on `offers_source_fat`**. Use it for assignment-surface breakdowns. It is NOT available on credit/util tables; to attribute a credited/redeemed offer to a surface you must bridge back to source (lossy — avoid unless asked).

---

## Offer Economics — Column Reference

PM-language definitions. SQL types in `02_offer_fat_tables.md`. All money columns are NUMERIC on credit/util (FLOAT on source) — **never SAFE_CAST**.

| Concept | Aliases | Columns | Meaning |
|---|---|---|---|
| Required deposit | min deposit, deposit asked, threshold | `min_deposit` | Minimum deposit for the offer to trigger. |
| Cashback percentage (per component) | cashback %, offer % | `deposit_cashback_percentage`, `bonus_cashback_percentage`, `gold_cashback_percentage` | Percent of qualifying deposit returned, per wallet component. |
| Cashback cap (per component) | max cashback, ceiling | `deposit_max_cashback`, `bonus_max_cashback`, `gold_max_cashback` | Max cashback regardless of deposit size. Cap-binding = users over-depositing vs the design. |
| Flat cashback (per component) | flat amount, fixed cashback | `deposit_flat_cashback`, `bonus_flat_cashback`, `gold_flat_cashback` | Flat (non-percentage) cashback amount. |
| Potential cashback | offer value, headline | derived: `LEAST(min_deposit × pct / 100, max_cashback)` per component | What the user *would* get depositing exactly `min_deposit` without exceeding the cap. |
| Realized cash cashback | cashback paid, paid out | `bonus_cashback_amount + deposit_cashback_amount` (in `offers_util_fat`) | Actual **money** cashback paid at redemption (BC + DC). |
| Realized gold cashback | gold paid | `gold_cashback_amount` (in `offers_util_fat`) | Gold paid at redemption, in **gold units — not money**; report separately, never sum with cash, never FX-convert. |
| Realized deposit | deposit at redemption | `deposit_amount` (in `offers_util_fat`) | Actual deposit made when redeeming. |
| Expiry window | expiry, validity | `expiry_minutes` | Minutes until the offer becomes unredeemable (can be NULL). |

**Cap-binding rule of thumb:** if a component's realized cashback equals its `*_max_cashback`, the user over-deposited relative to the offer design and was paid the cap. A high cap-binding rate signals margin leakage or a too-low `min_deposit`.

---

## Audience & Eligibility Dimensions

| Dimension | Column | Tables | PM use |
|---|---|---|---|
| Country / market | `country_code` (raw UPPERCASE `'US'`/`'BR'`) | all 3 | Always slice. **Filter `country_code IN ('US','BR')`** — other countries (NG, IN) exist; NULL on source `Journeys`. |
| Offer name | `offer_name` | all 3 | Primary grouping dimension for performance reports. |
| Coupon type | `coupon_type` | **source only** | Which offer surface (Bundle/FTD/Store/…). Assignment-stage breakdowns. |
| Trigger source | `trigger_source` | source, credit | Campaign/channel that fired the offer. |
| App type | `injected_app_type` | credit, util | Product surface the user is on. |
| Treatment id | `treatment_id` | source, credit | Experiment/treatment assignment id. |

There is **no `injected_country_code`, no `business_domain`, no `injected_profile_tier`, no `ct_source`** on the new tables — those columns are gone with the old model.

---

## US vs BR Specifics

| Aspect | MPL US | MPL BR |
|---|---|---|
| `country_code` value | `'US'` (uppercase) | `'BR'` (uppercase) |
| Currency | USD | BRL — convert to USD when comparing across markets (1 BRL = 0.17 USD) |
| Payment rails | US channels | BR channels (PIX, etc.) |

**Default scope:** both US and BR unless the PM names one. When BR is in scope alongside US, convert all monetary columns to USD (suffix `_usd`, round 2 dp). The fat tables store BR money in native BRL — no conversion is done upstream.

---

## Offer Concept ↔ Table Map (one-page reference)

| When PM says… | Stage | Table | Key columns |
|---|---|---|---|
| "We showed/targeted the offer to N users" | Assigned | `offers_source_fat` | `COUNT(DISTINCT user_id)`, slice by `coupon_type` |
| "Users got the coupon / offer credited / in wallet" | Credited | `offers_credit_fat` | `COUNT(DISTINCT coupon_code)` |
| "Users redeemed it / cashback was paid" | Redeemed | `offers_util_fat` | cash: `SUM(bonus_cashback_amount + deposit_cashback_amount)`; gold separate: `SUM(gold_cashback_amount)` |
| "Did this offer drive deposits?" | Lift | `offers_util_fat` | `SUM(deposit_amount)` (config already attached) |
| "What's the credited→redeemed rate?" | Conversion | credit + util | compare distinct `coupon_code` across the two (see catalog) |
| "Full funnel, assigned→redeemed" | End-to-end | all 3 (LEFT JOIN) | only on explicit request; ~72% assign→credit ceiling, NULL-key types excluded |
| "Cashback hit the wallet" | Wallet impact | `transactions_fat` (`reference_type='COUPON_CASHBACK_REWARDS'`) | — |
| "Did recipients keep playing?" | Cohort retention | `dw_gold.fact_revenue_metrics_platform` cohort-joined on `user_id` | — |

---

*Document: 01_offer_domain.md*
*Companion: 06_business_glossary.md (wallet/lifecycle), 04_offer_playbooks.md (PM workflows), 02_offer_fat_tables.md (schemas), 03_offer_fat_metric_catalog.md (metric expressions)*
