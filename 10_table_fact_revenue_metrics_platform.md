---
type: BigQuery Table
title: dw_gold.fact_revenue_metrics_platform
description: Schema for dw_gold.fact_revenue_metrics_platform — Gameplay-level revenue metrics — battle economics, margin, wallet flows, user activity.
tags: [schema, dw_gold]
timestamp: 2026-06-30T00:00:00Z
---

## dw_gold.fact_revenue_metrics_platform

**Purpose:** Gameplay-level revenue metrics — battle economics, margin, wallet flows, user activity.
**Grain:** One row per user per gameplay/battle event.
**Partition:** `dt` (DATE). **Clustering:** None.
**Candidate Keys:** `dt`, `battle_id`, `user_id`, `transaction_type`
**Timezone:** IST. **Date range:** 2022-01-01 to present.

### Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Event date. **Always filter on this.** |
| ist_time | STRING | time | IST timestamp (mixed formats: epoch-ms or +0530 string). |
| user_id | STRING | identifier | Unique user identifier. |
| battle_id | STRING | identifier | Unique battle identifier. |
| app_type | STRING | dimension | App variant: CASH, IOS, NA. Map via `app_platform`. |
| app_version | STRING | dimension | App version code. |
| country_code | STRING | dimension, geo | Country code (US, BR). |
| game_id | STRING | dimension, game | Game identifier. Map via `game_name`. |
| transaction_type | STRING | dimension, scope | Row classifier. Gameplay = `'Gameplay- Battles'`. Other values: Gameplay- Leaderboard, Gameplay- NX Tournament, Non_Gameplay- CS Refund, Non_Gameplay- Clawback, Non_Gameplay- Feature/Mission Reward, Non_Gameplay- Other Rewards, Non_Gameplay- Promocash, Non_Gameplay- Referral Reward, Non_Gameplay- Refund. |
| battle_state | STRING | dimension | Battle state (CLOSED, CANCELLED). |
| lobby_type | STRING | dimension | Lobby currency: `'CASH'` or `'GOLD'`. |
| entry_fee | FLOAT64 | measure, money | Entry fee for the battle. |
| gmv | FLOAT64 | measure, money | Gross amount collected. |
| winnings | FLOAT64 | measure, money | Total payout to user. |
| rake_rate | NUMERIC | measure | Platform rake rate. |
| mpl_margin | FLOAT64 | measure, money | Platform margin. |
| te | FLOAT64 | measure, money | Tournament expense. |
| iae | FLOAT64 | measure, money | In-app expense. |
| in_bc | FLOAT64 | measure, money | Bonus cash used to enter. |
| in_wc | FLOAT64 | measure, money | Winning cash used to enter. |
| in_dc | FLOAT64 | measure, money | Deposit cash used to enter. |
| in_ticket | FLOAT64 | measure | Ticket credits used to enter. |
| in_gold | FLOAT64 | measure | Gold currency used to enter. |
| out_bc | FLOAT64 | measure, money | Bonus cash earned. |
| out_wc | FLOAT64 | measure, money | Winning cash earned (withdrawable). |
| out_dc | FLOAT64 | measure, money | Deposit cash earned. |
| out_ticket | FLOAT64 | measure | Ticket credits earned. |
| out_gold | FLOAT64 | measure | Gold currency earned. |
| in_bc_reroll / in_wc_reroll / in_dc_reroll / in_ticket_reroll / in_gold_reroll | FLOAT64 | measure | Currency consumed for re-rolls (by type). |
| out_bc_bumper / out_wc_bumper / out_dc_bumper / out_ticket_bumper / out_gold_bumper | FLOAT64 | measure | Currency paid as bumper bonuses (by type). |
| is_won | STRING | flag | `'true'`/`'false'` (STRING). |
| bc_utilised | FLOAT64 | measure, money | Net bonus cash consumed. |
| tickets_utilised | FLOAT64 | measure | Net tickets consumed. |
| tax | FLOAT64 | measure, money | Tax amount. |
| gm | FLOAT64 | measure, money | Gross margin. |
| cm1 | FLOAT64 | measure, money | Contribution margin. |
| hof_target_score_list | STRING | measure, hof | Comma-delimited rank target scores `"r1,r2,r3"` (largest→smallest, no brackets/spaces). **There are NO `rank1_target_score`/`rank2_target_score`/… columns** — parse the ranks out of this string: `SAFE_CAST(SPLIT(hof_target_score_list, ',')[SAFE_OFFSET(i)] AS FLOAT64)` (i=0→R1). Requires `is_hof_battle = 'true'`; values vary by skill/lobby (R1 is NOT fixed). |
| hof_multiplier_list | STRING | measure, hof | Comma-delimited rank multipliers `"m1,m2,m3"` (e.g. `"20,10,6"`). **There are NO `rankN_multiplier` columns** — parse the same way as `hof_target_score_list`. |
| rank | STRING | dimension, hof | User rank (STRING). |
| score | STRING | dimension, hof | User score (STRING, numeric-like). |
| is_zsh_lobby | STRING | flag | Free lobby: `'true'`/`'false'` (STRING). |
| is_hof_battle | STRING | flag | HOF battle: `'true'`/`'false'` (STRING). |
| skill_score | NUMERIC | measure | User skill score. |
| level | STRING | dimension | Game level identifier. |
| hof_default_data | STRING | dimension, hof | HOF system flag. |
| game_end_reason | STRING | dimension | Why game ended. |
| user_dropped | STRING | dimension | User disconnected flag. |
| bet_deduction | STRING | semi_structured | JSON bet deduction. Parse only if asked. |
| inserted_at | STRING | audit | ETL insert timestamp. |
| modified_at | STRING | audit | Last modified timestamp. |

### Type Gotchas
- `is_won`, `is_zsh_lobby`, `is_hof_battle` → STRING — compare as string, never boolean
- `score`, `rank` → STRING though values look numeric
- `ist_time` → mixed formats (epoch-ms OR +0530 string)
- Never PARTITION BY FLOAT64 — cast to STRING first

### Lobby-Related Columns Available
`lobby_type`, `is_zsh_lobby`, `is_hof_battle`

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
