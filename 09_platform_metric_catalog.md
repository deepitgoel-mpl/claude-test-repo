---
type: Metric Catalog
title: Platform metric catalog (dw_gold / dw_silver)
description: Metric expressions + required filters for gameplay, margin, cohort, and marketing metrics on dw_gold/dw_silver.
tags: [metrics, platform]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Metric Catalog
Version 2 | Authoritative source for metric expressions and required filters

This file is the ONLY place metric definitions live. Do not use expressions or filters from any other file.

---

## How to Use This Catalog

1. Match the user's request to a metric row by name or alias
2. Use the **Expression** column as-is for the SELECT clause
3. Apply ALL filters in the **Required WHERE Filters** column — no more, no less
4. Use the **Table** column for the FROM clause (fully-qualified)
5. User overrides (lobby type, ZSH) are applied on top — see instructions.md

---

## Table: `mpl-prod-data.dw_gold.fact_revenue_metrics_platform`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

**This table contains both gameplay and non-gameplay rows.** It is the default table for all gameplay-related metrics. The silver gameplay tables (`gameplays_lobby_level_fat`, `gameplays_tournament_level_fat`) contain the same gameplay data and should NOT be used unless specifically needed (e.g., cancelled battles).

### Gameplay Scope — Transaction Type Filtering

The `transaction_type` column has three gameplay sub-types:
- `'Gameplay- Battles'` — standard 1v1 battles (default, most common)
- `'Gameplay- NX Tournament'` — NX tournaments
- `'Gameplay- Leaderboard'` — leaderboard competitions

**Default behavior:** All gameplay metrics below filter on `transaction_type = 'Gameplay- Battles'` only (battles).

**Prompt rule:** When the user asks for any gameplay metric (gameplays, GMV, users, RTP, win rate, etc.), **ask the user:** *"This currently includes Battles only. Do you want to include NX Tournaments and Leaderboards as well?"* If yes, replace the filter with `transaction_type LIKE 'Gameplay%'` to include all three sub-types.

### lobby_type as Gameplay vs Non-Gameplay Flag

`lobby_type` reliably distinguishes gameplay from non-gameplay rows:
- **Gameplay rows:** `lobby_type IS NOT NULL` — values are `'CASH'` or `'GOLD'`. Exception: some NX Tournament rows have NULL lobby_type.
- **Non-gameplay rows:** `lobby_type IS NULL` — the concept of a lobby does not apply to non-gameplay activity (refunds, clawbacks, coupons, etc.).

This can be used as an alternative filter to separate gameplay from non-gameplay numbers. However, `transaction_type LIKE 'Gameplay%'` remains the primary recommended filter for gameplay scope.

### Metrics

**Terminology:** Users refer to transactions as "game plays" or "gameplays". The metric `gameplays` maps to `COUNT(*)` with the gameplay scope filter.

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| gameplays | game plays, gp, battles, battle_count, txns, transactions | `COUNT(*)` | `transaction_type = 'Gameplay- Battles'` |
| users | active users, au, unique users, DAU, PDAU | `COUNT(DISTINCT user_id)` | `transaction_type = 'Gameplay- Battles'` |
| gmv | gross merchandise value, collection, amount collected | `SUM(gmv)` | `transaction_type = 'Gameplay- Battles'`, `lobby_type = 'CASH'` |
| winnings | payout, payouts | `SUM(winnings)` | `transaction_type = 'Gameplay- Battles'`, `COALESCE(lobby_type,'0') != 'GOLD'` |
| mpl_margin | margin | `SUM(mpl_margin)` | `transaction_type = 'Gameplay- Battles'`, `COALESCE(lobby_type,'0') != 'GOLD'` |
| te | tournament expense, tournament burn, cross-geo expense | `SUM(te)` | `transaction_type = 'Gameplay- Battles'`, `COALESCE(lobby_type,'0') != 'GOLD'` |
| iae | in app expense, incentive award expense, leaderboard expense, zsh expense | `SUM(iae)` | `transaction_type = 'Gameplay- Battles'`, `COALESCE(lobby_type,'0') != 'GOLD'` |
| tax | taxes | `SUM(tax)` | *(none)* |
| gm | gross margin | `SUM(gm)` | `COALESCE(lobby_type,'0') != 'GOLD'` |
| cm1 | contribution margin | `SUM(cm1)` | `COALESCE(lobby_type,'0') != 'GOLD'` |
| bc_utilised | bonus utilised, bonus burn, bonus cash utilised | `SUM(bc_utilised)` | `transaction_type = 'Gameplay- Battles'` |
| bc_utilised_pct | bc utilised %, bonus utilised %, bc % of gmv | `SAFE_DIVIDE(SUM(bc_utilised), SUM(CASE WHEN lobby_type = 'CASH' THEN gmv ELSE 0 END))` | `transaction_type = 'Gameplay- Battles'` |
| tickets_utilised | tickets used, ticket utilisation | `SUM(tickets_utilised)` or equivalently `SUM(in_ticket - out_ticket)` | `transaction_type = 'Gameplay- Battles'` |
| dc_utilised | deposit utilised, deposit cash utilised | `SUM(in_dc)` | `transaction_type = 'Gameplay- Battles'` |
| wc_utilised | winning utilised, winning cash utilised | `SUM(in_wc)` | `transaction_type = 'Gameplay- Battles'` |
| bonus_cash_earned | bonus earned, bonus payout, out bc | `SUM(out_bc)` | `transaction_type = 'Gameplay- Battles'` |
| winning_cash_earned | real cash earned, out wc | `SUM(out_wc)` | `transaction_type = 'Gameplay- Battles'` |
| deposit_cash_earned | deposit earned, out dc | `SUM(out_dc)` | `transaction_type = 'Gameplay- Battles'` |
| gold_earned | out gold | `SUM(out_gold)` | `transaction_type = 'Gameplay- Battles'` |
| ticket_earned | out ticket | `SUM(out_ticket)` | `transaction_type = 'Gameplay- Battles'` |
| win_rate | wr | `SAFE_DIVIDE(COUNTIF(is_won = 'true'), COUNT(*))` | `transaction_type = 'Gameplay- Battles'` |
| rtp | return to player | `SAFE_DIVIDE(SUM(winnings), SUM(gmv))` | `transaction_type = 'Gameplay- Battles'`, `lobby_type = 'CASH'` |
| gmvpu | gmv per user | `SAFE_DIVIDE(SUM(gmv), COUNT(DISTINCT user_id))` | `transaction_type = 'Gameplay- Battles'`, `lobby_type = 'CASH'` |
| marginpu | margin per user, mpu | `SAFE_DIVIDE(SUM(mpl_margin), COUNT(DISTINCT user_id))` | `transaction_type = 'Gameplay- Battles'`, `COALESCE(lobby_type,'0') != 'GOLD'` |
| cm1pu | cm1 per user | `SAFE_DIVIDE(SUM(cm1), COUNT(DISTINCT user_id))` | `COALESCE(lobby_type,'0') != 'GOLD'` |
| gpu | gameplay per user, gp per user, battles per user | `SAFE_DIVIDE(COUNT(*), COUNT(DISTINCT user_id))` | `transaction_type = 'Gameplay- Battles'` |
| rank1_target_score | rank1 target, r1 target | `SUM/AVG/MIN/MAX(SAFE_CAST(SPLIT(hof_target_score_list, ',')[SAFE_OFFSET(0)] AS FLOAT64))` — aggregation depends on use case; ask user if unclear | `is_hof_battle = 'true'` |
| rank2_target_score | rank2 target, r2 target | `SUM/AVG/MIN/MAX(SAFE_CAST(SPLIT(hof_target_score_list, ',')[SAFE_OFFSET(1)] AS FLOAT64))` — aggregation depends on use case; ask user if unclear | `is_hof_battle = 'true'` |
| rank3_target_score | rank3 target, r3 target | `SUM/AVG/MIN/MAX(SAFE_CAST(SPLIT(hof_target_score_list, ',')[SAFE_OFFSET(2)] AS FLOAT64))` — aggregation depends on use case; ask user if unclear | `is_hof_battle = 'true'` |
| rank1_multiplier / rank2_multiplier / rank3_multiplier | rank multipliers, r1/r2/r3 multiplier | `SUM/AVG/MIN/MAX(SAFE_CAST(SPLIT(hof_multiplier_list, ',')[SAFE_OFFSET(0/1/2)] AS FLOAT64))` | `is_hof_battle = 'true'` |

---

## Table: `mpl-prod-data.dw_silver.transactions_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

**Column casing in this table:** `transaction_type` = uppercase (`CREDIT`, `DEBIT`). `money_type` = title case (`Deposit`, `Winning`, `Bonus`, `Gold`, `Ticket`, `Transit`). `transaction_category` = uppercase (`DEPOSIT`, `WITHDRAW`, `COLLECTION_C`, `WINNING_C`, `REWARDS_C`, `BONUS_FORFEIT`).

### Cashflow Metrics (Deposits & Withdrawals)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| deposit_amount | deposits, wallet top-up, wallet recharge, add cash, recharge, top up | `SUM(amount)` | `transaction_category = 'DEPOSIT'`, `transaction_type = 'CREDIT'`, `money_type = 'Deposit'` |
| withdrawal_amount | withdrawals, wallet withdrawal, cashout, cash-out, withdraw | `SUM(amount)` | `transaction_category = 'WITHDRAW'`, `transaction_type = 'DEBIT'`, `money_type = 'Winning'` |
| withdrawal_to_deposit_ratio | w/d, wd ratio, withdrawal by deposits, withdrawal/deposit | `SAFE_DIVIDE(SUM(CASE WHEN transaction_category='WITHDRAW' AND transaction_type='DEBIT' AND money_type='Winning' THEN amount ELSE 0 END), SUM(CASE WHEN transaction_category='DEPOSIT' AND transaction_type='CREDIT' AND money_type='Deposit' THEN amount ELSE 0 END))` | *(none — uses CASE internally)* |

### Deposit Cash Wallet (`money_type = 'Deposit'`)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| dc_inflow | dc credits, deposit cash inflow | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'` |
| dc_outflow | dc debits, deposit cash outflow | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Deposit'` |
| dc_net | dc net, deposit cash net | `SUM(CASE WHEN transaction_type='CREDIT' THEN amount ELSE -amount END)` | `money_type = 'Deposit'` |
| dc_battle_winnings | dc won from battles | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `(transaction_category = 'COLLECTION_C' AND reference_type != 'PROMO_DEPOSIT_CASH' AND LOWER(reference_type) NOT LIKE '%refund%') OR (transaction_category = 'WINNING_C' AND reference_type IN ('CRASH_SKILL_WINNINGS','FOOTBALL_100_WINNINGS'))` |
| dc_iae | dc iae, dc leaderboard winnings | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `transaction_category = 'WINNING_C'`, `reference_type NOT IN ('CRASH_SKILL_WINNINGS','FOOTBALL_100_WINNINGS')` |
| dc_promo | promo dc, promotional deposit cash | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `transaction_category = 'COLLECTION_C'`, `reference_type = 'PROMO_DEPOSIT_CASH'` |
| dc_refund | dc refund | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `LOWER(reference_type) LIKE '%refund%'` |
| dc_offers | dc coupon rewards, dc cashback | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `reference_type = 'COUPON_CASHBACK_REWARDS'` |
| dc_task_rewards | dc task rewards | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Deposit'`, `reference_type = 'Task Rewards'` |
| dc_battle_entry | dc battle debit, dc entry fee | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Deposit'`, `transaction_category = 'COLLECTION_C'` |
| dc_promo_expiry | promo dc expiry | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Deposit'`, `reference_type = 'PROMO_DEPOSIT_CASH_EXPIRY'` |

### Winning Cash Wallet (`money_type = 'Winning'`)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| wc_inflow | wc credits, winning cash inflow | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Winning'` |
| wc_outflow | wc debits, winning cash outflow | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Winning'` |
| wc_net | wc net, winning cash net | `SUM(CASE WHEN transaction_type='CREDIT' THEN amount ELSE -amount END)` | `money_type = 'Winning'` |
| wc_battle_winnings | wc won from battles | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Winning'`, `(transaction_category IN ('COLLECTION_C','WINNING_C'))`, `LOWER(reference_type) NOT LIKE '%refund%'`, `reference_type != 'BUMPER_BATTLE_REWARD'` |
| wc_bumper_reward | bumper battle reward | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Winning'`, `transaction_category = 'COLLECTION_C'`, `reference_type = 'BUMPER_BATTLE_REWARD'` |
| wc_refund | wc refund | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Winning'`, `LOWER(reference_type) LIKE '%refund%'` |
| wc_withdrawal | wc withdrawn, cash-out amount | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Winning'`, `transaction_category = 'WITHDRAW'` |
| wc_battle_entry | wc battle debit, wc entry fee | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Winning'`, `transaction_category = 'COLLECTION_C'` |

### Bonus Cash Wallet (`money_type = 'Bonus'`)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| bc_inflow | bc credits, bonus cash inflow | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'` |
| bc_outflow | bc debits, bonus cash outflow | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Bonus'` |
| bc_net | bc net, bonus cash net | `SUM(CASE WHEN transaction_type='CREDIT' THEN amount ELSE -amount END)` | `money_type = 'Bonus'` |
| bc_battle_winnings | bc won from battles | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `transaction_category = 'COLLECTION_C'`, `LOWER(reference_type) NOT LIKE '%refund%'` |
| bc_offers | bc coupon rewards, bc cashback | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'COUPON_CASHBACK_REWARDS'` |
| bc_loyalty | loyalty rewards, milestone rewards | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type IN ('LOYALTY_REWARD_ON_MILESTONE_COMPLETION', 'Loyalty Rewards on Milestone Completion')` |
| bc_scratch_card | scratch card bonus | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'SCRATCH_CARD'` |
| bc_promo_reward | promo reward bonus | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'Promo Reward'` |
| bc_referral | referral rewards, referral bonus | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'REFERRAL_REWARDS'` |
| bc_task_rewards | bc task rewards | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'Task Rewards'` |
| bc_welcome_bonus | welcome bonus, signup bonus | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Bonus'`, `reference_type = 'WELCOME_BONUS'` |
| bc_battle_sink | bc battle debit, bc entry fee | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Bonus'`, `transaction_category = 'COLLECTION_C'` |
| bc_expiry | bonus expiry, bonus forfeit | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Bonus'`, `reference_type IN ('BONUS_FORFEIT', 'EXPIRED_COINS')` |

### Gold Wallet (`money_type = 'Gold'`)

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| gold_inflow | gold credits, gold earned (wallet) | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Gold'` |
| gold_outflow | gold debits, gold spent (wallet) | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Gold'` |
| gold_net | gold net, gold balance change | `SUM(CASE WHEN transaction_type='CREDIT' THEN amount ELSE -amount END)` | `money_type = 'Gold'` |
| gold_signup | gold sign up credit | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Gold'`, `LOWER(reference_type) LIKE '%gold%sign%up' OR LOWER(reference_type) = 'gold_credit_signup'` |
| gold_battle_winnings | gold won from battles | `SUM(amount)` | `transaction_type = 'CREDIT'`, `money_type = 'Gold'`, `LOWER(reference_type) LIKE '%winnings%' OR LOWER(reference_type) IN ('gin_credit','battle_credit')` |
| gold_battle_debit | gold battle entry, gold entry fee | `SUM(amount)` | `transaction_type = 'DEBIT'`, `money_type = 'Gold'`, `LOWER(reference_type) LIKE '%debit' OR LOWER(reference_type) = 'battle_entry_fee'` |

**Notes:**
- Inflows use `transaction_type = 'CREDIT'`, outflows use `transaction_type = 'DEBIT'` (values are uppercase in this table).
- For net metrics, credits are positive, debits are negative: `CASE WHEN transaction_type='CREDIT' THEN amount ELSE -amount END`.
- `dc_iae` specifically refers to Deposit Cash credited for winning leaderboards (not generic in-app expense).
- `reference_type` is the primary classifier for source-level metrics — it contains business-specific labels.
- Crash/Football special case: `CRASH_SKILL_WINNINGS` and `FOOTBALL_100_WINNINGS` under `WINNING_C` category are classified as battle winnings in the DC wallet, not as IAE.

---

## Table: `mpl-prod-data.dw_gold.fact_login_channels_revenue`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

### Pipeline Lineage (how this table is built)

This table is built in 3 stages:
1. **Login-Install Mapping** (`fact_login_channel_mapped`): Each login from `login_cohort_fat` is matched to its closest install from `marketing_installs_fat` within a 7-day (168-hour) window. Matching is done via AppsFlyer ID first, falling back to CleverTap ID. Channel and campaign are enriched via `dim_marketing_media_source_channel_mappping` and `dim_marketing_old_to_new_campaign_mapping`.
2. **Funnel Enrichment** (`fact_login_channels`): Adds PDAU (played within 7 days, sourced from `fact_revenue_metrics_platform` excluding non_gameplay rows), FTD (deposited within 7 days, sourced from `transactions_fat`), user_type classification, install_type derivation, and next_login tracking.
3. **Revenue Metrics** (`fact_login_channels_revenue`): Joins cumulative day-N/month-N financial metrics from an intermediate CM1 table and deposit amounts from `transactions_fat`. Revenue is attributed to the login session window: from login date up to (but not including) the next login date.

### Metrics

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| login_dau | logins, login DAU, daily logins | `COUNT(DISTINCT user_id)` | *(none)* |
| installs | new installs, install users | `COUNT(DISTINCT user_id)` | `install_type = 'install'` |
| reinstalls | reinstall users | `COUNT(DISTINCT user_id)` | `install_type = 'reinstall'` |
| unmapped_users | unmapped logins | `COUNT(DISTINCT user_id)` | `install_type = 'unmapped'` |
| pdau_users | pdau, pdau conversion, playing users, playing dau | `COUNT(DISTINCT CASE WHEN pdau IS NOT NULL THEN user_id END)` | *(none)* |
| pdau_conversion_rate | pdau rate, pdau % | `SAFE_DIVIDE(COUNT(DISTINCT CASE WHEN pdau IS NOT NULL THEN user_id END), COUNT(DISTINCT user_id))` | *(none)* |
| ftd_users | ftd, first time depositors, first deposit users, ftd conversion | `COUNT(DISTINCT CASE WHEN dep IS NOT NULL THEN user_id END)` | *(none)* |
| ftd_conversion_rate | ftd rate, ftd % | `SAFE_DIVIDE(COUNT(DISTINCT CASE WHEN dep IS NOT NULL THEN user_id END), COUNT(DISTINCT user_id))` | *(none)* |
| payer_player_users | payer/player, engaged payers | `COUNT(DISTINCT CASE WHEN user_type = 'Payer/Player' THEN user_id END)` | *(none)* |
| player_users | players, playing users (type) | `COUNT(DISTINCT CASE WHEN user_type = 'Player' THEN user_id END)` | *(none)* |
| payer_users | payers, paying users (type) | `COUNT(DISTINCT CASE WHEN user_type = 'Payer' THEN user_id END)` | *(none)* |
| rest_users | rest, inactive users | `COUNT(DISTINCT CASE WHEN user_type = 'Rest' THEN user_id END)` | *(none)* |
| dN_gmv_sum | d7 gmv, d30 gmv, d90 gmv, cohort gmv | `SUM(dN_gmv)` — replace N with day number | *(none)* |
| dN_cm1_sum | d7 cm1, d30 cm1, d90 cm1, cohort cm1 | `SUM(dN_cm1)` — replace N with day number | *(none)* |
| dN_margin_sum | d7 margin, d30 margin, cohort margin | `SUM(dN_margin)` — replace N with day number | *(none)* |
| dN_gp_sum | d7 gameplays, d30 gameplays, cohort gp | `SUM(dN_gp)` — replace N with day number | *(none)* |
| dN_amount_sum | d7 deposits, d30 deposits, cohort deposits | `SUM(dN_amount)` — replace N with day number | *(none)* |
| dN_cw_sum | d7 cash winnings, d30 cash winnings, cohort cw, cohort winnings | `SUM(dN_cw)` — replace N with day number | *(none)* |
| mN_cm1_sum | m0 cm1, m1 cm1, m3 cm1, m6 cm1, monthly cm1 | `SUM(mN_cm1)` — replace N with month number | *(none)* |

**Day-N intervals available:** D0, D1, D2, D3, D4, D5, D6, D7, D15, D30, D60, D90, D120, D150, D180, D210, D240, D270, D300, D330, D360, D390, D420, D450, D480, D510, D540, D570, D600, D630, D660, D690, D720.
**Month-N intervals (CM1 only):** M0 (login month) through M12. Each mN value represents CM1 **in that specific month**, not cumulative across months. M0 = CM1 in the month of login, M1 = CM1 in the next month, M2 = CM1 two months after login, etc.

### Column Derivation Rules (critical for correct interpretation)

**`install_type`** — Derived in 2 passes:
- Pass 1: Count distinct installs matched to this login. 0 matched → `unmapped`, 1 matched → `install`, >1 matched → `reinstall`.
- Pass 2 overrides: If `is_new_user = 'false'` → force `reinstall`. If `odnl_flag = 'ODNL'` → force `reinstall`. If `odnl_flag = 'Non ODNL'` and pass 1 was NULL → `install`.
- **Key insight:** `install` means this is the user's first-ever install with a valid paid attribution match. `reinstall` means there was a prior install, or the user returned organically. `unmapped` means no install event could be matched to this login.

**`odnl_flag`** — Stands for "Old Device New Login". `ODNL` when `is_new_user = 'true' AND is_new_device = 'false'` (new user logging in on a device that was seen before — suggests an organic/reinstall path rather than a fresh paid acquisition). `Non ODNL` otherwise (genuinely new device, likely a paid install).

**`channel`** — Lowercased in final output. Special overrides: campaigns containing `uponly` → channel = `uponly`; media sources containing `clm` → channel = `CLM`. Otherwise mapped via `dim_marketing_media_source_channel_mappping`, defaulting to `Other` when unmapped.

**`channel_type`** — Inherited from the channel mapping dimension. `uponly` campaigns are overridden to `Affiliate`.

**`pdau`** — User played a non-gameplay-excluded battle (from `fact_revenue_metrics_platform` where `transaction_type NOT LIKE '%non_gameplay%'`) within 7 days of login. Contains user_id when true, NULL otherwise. **This is NOT a boolean — it holds the user_id.**

**`dep` (FTD)** — User made a deposit (from the `transactions_fat` deposit scope, plus a legacy deposit source unioned in upstream) within 7 days of login. Contains user_id when true, NULL otherwise.

**`user_type`** — Derived from `pdau` and `dep`: both non-NULL → `Payer/Player`, only pdau → `Player`, only dep → `Payer`, both NULL → `Rest`.

**`next_login_date`** — Next login by same user+country+app_type. NULL if no subsequent login. Used as the boundary for revenue attribution windows.

### Day-N Revenue Metric Derivation Rules

**Revenue attribution window:** Each dN metric is computed as the cumulative value from login date through day N, but ONLY for activity occurring between this login and the next login. Revenue after the next login is attributed to that next login session instead. Formula: `b.dt BETWEEN a.dt AND COALESCE(next_login_date, CURRENT_DATE()) - 1`.

**cm1_type filtering:**
- `dN_gmv`, `dN_margin`, `dN_cw`, `dN_gm`, `dN_gp`, `dN_cash_entry_fee`, `dN_te`, `dN_iae`, `dN_bc` → sourced from `cm1_type = 'PDAU'` rows only (gameplay-related activity).
- `dN_cm1`, `dN_cm1_ex_te`, `mN_cm1` → sourced from `cm1_type IN ('PDAU', 'Non PDAU')` (includes both gameplay and non-gameplay platform costs like rewards, promos).

**Maturity guard:** Day-N values are NULL when insufficient calendar time has elapsed. `dN_gmv` is only populated when `DATE_DIFF(CURRENT_DATE, login_dt, DAY) > N`. This prevents partial-window metrics from appearing as complete.

**`dN_amount` (deposits):** Sourced separately from `transactions_fat` (deposit scope) with BR amounts converted at 1 BRL = 1/5.43 USD (~0.184 USD). Note: this conversion rate differs from the standard 0.17 rate used elsewhere — this is specific to this pipeline's deposit calculation.

---

## Table: `mpl-prod-data.dw_silver.login_cohort_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| login_users | logins, login count, dau (login) | `COUNT(DISTINCT user_id)` | *(none)* |
| new_logins | new users, new user logins, first logins | `COUNT(DISTINCT user_id)` | `is_new_user = 'true'` |

---

## Table: `mpl-prod-data.dw_silver.gameplays_lobby_level_fat`

**⚠️ RESTRICTED TABLE:** Use this table ONLY when the user explicitly asks about cancelled battles or refunded gameplays. For all other gameplay queries, use `dw_gold.fact_revenue_metrics_platform`.

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| cancelled_battles | cancelled battle count | `COUNT(*)` | `battle_state = 'CANCELLED'` |
| refunded_gameplays | refunded gp count | `COUNT(*)` | `gameplay_state = 'REFUNDED'` |
| refund_rate | refund rate, cancellation rate | `SAFE_DIVIDE(COUNTIF(gameplay_state = 'REFUNDED'), COUNT(*))` | *(none — counts both states)* |

**Note:** `entry_fee`, `rewards`, `score`, `rank` are STRING — always SAFE_CAST before arithmetic.

---

## Table: `mpl-prod-data.dw_silver.gameplays_tournament_level_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| tournament_entries | tournament gp, tournament count | `COUNT(*)` | *(none)* |
| tournament_users | tournament players | `COUNT(DISTINCT user_id)` | *(none)* |
| tournament_fees | tournament entry fee | `SUM(SAFE_CAST(participation_fee AS FLOAT64))` | *(none)* |

---

## Table: `mpl-prod-data.dw_silver.user_level_up_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

**Grain:** One row per user per battle (`user_id` × `battle_id`), logged at every battle played. Use for level-based segmentation and progression metrics.

**Scope note:** This table has no `lobby_type`, `is_zsh_lobby`, or `is_hof_battle` columns — the level system itself excludes GOLD gameplays upstream. Do not apply lobby/ZSH filters here. If lobby-scoped level analysis is needed, join to `fact_revenue_metrics_platform` on (`dt`, `battle_id`, `user_id`).

### Metrics

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| level_up_events | level ups, level-up count, progressions | `COUNTIF(level_up = 'true')` | *(none)* |
| users_leveled_up | users who leveled up, progressing users | `COUNT(DISTINCT CASE WHEN level_up = 'true' THEN user_id END)` | *(none)* |
| max_level_reached | highest level, max level | `MAX(SAFE_CAST(level AS INT64))` | *(none)* |

**For user-level slicing (level as a dimension):** See Dimension Mappings → `level` for the end-of-day resolution pattern. Do not use raw `level` per row as a user's "current level" — that's the battle-time level.

---

## Table: `mpl-prod-data.dw_silver.marketing_installs_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| total_installs | installs, install count, all installs, new installs, reinstalls | `COUNT(*)` | *(none)* |

---

## Table: `mpl-prod-data.dw_silver.marketing_clicks_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| clicks | click count, ad clicks | `COUNT(*)` | *(none)* |

---

## Table: `mpl-prod-data.dw_silver.marketing_impressions_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| impressions | impression count, ad impressions | `COUNT(*)` | *(none)* |

---

## Table: `mpl-prod-data.dw_silver.marketing_spends_fat`

Default date column: `dt` (DATE, partition key). Timezone: Asia/Kolkata (IST).

| Metric | Aliases | Expression | Required WHERE Filters |
|--------|---------|------------|----------------------|
| spend | spends, marketing spend, ad spend, cost | `SUM(spends)` | *(none)* |
| cpi | cost per install | `SAFE_DIVIDE(SUM(spends), COUNT(*))` — requires joining `marketing_spends_fat` (spend) with `marketing_installs_fat` (installs) on campaign + dt | Join on `campaign_name = campaign` and `dt` |

---

## Tables with no metrics (dimension/lookup only)

The following tables are used for joins/lookups only. No aggregation metrics are defined. Use the per-table `table_<name>.md` docs for their column schemas.

- `dw_gold.dim_game_mapping` — game_id → game_name lookup
- `dw_gold.dim_user` — user cohort and first transaction dates. **Defines Payer status:** `first_transaction_dt` is the user's first deposit date. A user becomes a **Payer** (platform-level only) from this date onward. Payer is NOT a game-level concept.
- `dw_gold.dim_user_game` — user × game first gameplay dates. **Defines Player status:** `first_gameplay_dt` is the date the user first played a specific game. A user becomes a **Player** on that game from this date onward (cohort logic applies). Player can be defined at both game level (per game_id) and platform level (first gameplay on any game).
- `dw_silver.dim_marketing_media_source_channel_mappping` — media_source → channel mapping
- `dw_silver.dim_marketing_old_to_new_campaign_mapping` — legacy → current campaign name mapping

---

## Dimension Mappings

Apply these derived columns when the user groups by platform or game name. These are the ONLY correct mappings.

### app_platform (from `app_type`)

```sql
CASE
  WHEN LOWER(app_type) = 'cash' THEN 'Android'
  WHEN LOWER(app_type) = 'ios' THEN 'iOS'
  ELSE app_type
END AS app_platform
```

### game_name (from `game_id`)

Always resolve game names by joining to `dw_gold.dim_game_mapping`. Do NOT use hardcoded CASE statements — the dimension table is the source of truth and stays current as games are added.

```sql
-- Join pattern: add to any query that needs game_name
SELECT
  g.game_name,
  ...
FROM `mpl-prod-data.dw_gold.fact_revenue_metrics_platform` f
LEFT JOIN `mpl-prod-data.dw_gold.dim_game_mapping` g ON f.game_id = g.game_id
WHERE ...
GROUP BY g.game_name
```

**Note:** When joining `dim_game_mapping` for game names, use `game_id` as the join key.

### level / eod_level (from `dw_silver.user_level_up_fat`)

**Rule:** When a user asks for "the level" of a user, default to **end-of-day (EoD) level** — the level on the user's latest battle of the day. Use the per-battle `level` value directly **only** when the user explicitly asks for battle-grain ("level at the battle", "level per battle").

**EoD resolution pattern:**

```sql
SELECT
  dt,
  user_id,
  SAFE_CAST(level AS INT64) AS eod_level
FROM (
  SELECT
    dt,
    user_id,
    level,
    ROW_NUMBER() OVER (PARTITION BY dt, user_id ORDER BY ist_time DESC) AS rn
  FROM `mpl-prod-data.dw_silver.user_level_up_fat`
  WHERE dt = CURRENT_DATE()
)
WHERE rn = 1
```

**Notes:**
- `level` is STRING — always `SAFE_CAST(... AS INT64)` before any range filter, ordering, or bucketing.
- Users who did not play on a given day have no row — their EoD level carries forward from the most recent prior day they played (use `MAX(dt)` ≤ target date when this matters).

---

## Table Routing

**Priority: Gold tables first, Silver as fallback.** The gold table (`fact_revenue_metrics_platform`) contains both gameplay and non-gameplay data, including all gameplay sub-types (battles, NX tournaments, leaderboards). Use this as the default for all gameplay-related metrics. The silver gameplay tables contain the same gameplay data and should NOT be used unless specifically needed.

### Gold Layer (prefer these)

| User asks about... | Use table |
|---|---|
| Battles, gameplays, GMV, margin, GM, CM1, winnings, entry fees, lobbies, games, win rate, RTP, wallet flows per battle | `dw_gold.fact_revenue_metrics_platform` |
| Login DAU, new users, cohort retention, PDAU, FTD, user type, channel attribution, cumulative dN/mN revenue metrics | `dw_gold.fact_login_channels_revenue` |
| Game ID → game name lookup | `dw_gold.dim_game_mapping` |
| User cohort date, first transaction date | `dw_gold.dim_user` |
| User × game first gameplay date | `dw_gold.dim_user_game` |

### Silver Layer (use when Gold doesn't have the data)

| User asks about... | Use table |
|---|---|
| Deposits, withdrawals, wallet top-up, cashout, W/D ratio, wallet inflow/outflow, bonus expiry, referral rewards, welcome bonus, promo DC, battle entry/debit by wallet type, gold balance | `dw_silver.transactions_fat` |
| Raw login events, login-level new user flag, previous login time | `dw_silver.login_cohort_fat` |
| **Cancelled battles or refunded gameplays ONLY** | `dw_silver.gameplays_lobby_level_fat` ⚠️ |
| Tournament gameplay details | `dw_silver.gameplays_tournament_level_fat` |
| User level, end-of-day level, level-up events, progression, users at level N | `dw_silver.user_level_up_fat` |
| Install/reinstall counts, install attribution, AppsFlyer install data | `dw_silver.marketing_installs_fat` |
| Ad click data, click attribution | `dw_silver.marketing_clicks_fat` |
| Ad impression data, view-through attribution | `dw_silver.marketing_impressions_fat` |
| Marketing spend, ad spend by campaign/channel | `dw_silver.marketing_spends_fat` |
| Media source → channel name mapping | `dw_silver.dim_marketing_media_source_channel_mappping` |
| Campaign name normalization (old → new) | `dw_silver.dim_marketing_old_to_new_campaign_mapping` |

⚠️ **`gameplays_lobby_level_fat` is restricted.** Use ONLY when the user explicitly asks about cancelled battles (`battle_state = 'CANCELLED'`) or refunded gameplays (`gameplay_state = 'REFUNDED'`). For all other gameplay queries, use `dw_gold.fact_revenue_metrics_platform`.