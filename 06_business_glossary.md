---
type: Glossary
title: MPL business glossary
description: Wallet, platform-economics, user-lifecycle, lobby/battle, and marketing/attribution terminology mapped to schema concepts.
tags: [glossary, platform]
timestamp: 2026-06-30T00:00:00Z
---

# MPL Business Glossary
Version 2 | Domain terminology reference

This glossary defines MPL business terms and maps user language to schema concepts. It contains NO metric expressions or WHERE filters — those live exclusively in 09_platform_metric_catalog.md.

> **For offer-specific terminology** — offers, assigned vs credited vs redeemed, money components (gold/bonus/DC), `coupon_type` surfaces, audience attributes — see `01_offer_domain.md`. This file remains the source of truth for wallet, lifecycle, and lobby terms.

---

## Lobby & Battle Types

### Cash Lobby
**Aliases:** cash lobby, cash game
**Meaning:** Lobby funded from cash wallets (Deposit, Bonus, Winning Cash). Includes both free (ZSH) and paid.
**Column:** `lobby_type = 'CASH'`

### Gold Lobby
**Aliases:** gold lobby, gold game
**Meaning:** Lobby using gold virtual currency. Always paid, never ZSH.
**Column:** `lobby_type = 'GOLD'`

### Free Lobby (ZSH)
**Aliases:** free lobby, zsh lobby, zero entry lobby, free gp
**Meaning:** Promotional free lobby within CASH only. Identified strictly by flag, never by entry_fee.
**Column:** `is_zsh_lobby = 'true'`

### Gameplay Battle
**Aliases:** gameplay, battle, gp, gameplay battle
**Meaning:** A real user-vs-user gameplay event. Only these rows count for gameplay metrics.
**Column:** `transaction_type = 'Gameplay- Battles'`

### HOF Battle (Hall of Fame)
**Aliases:** hof battle, hof lobby, hall of fame
**Meaning:** Score-based competitive lobby with rank-target multipliers.
**Column:** `is_hof_battle = 'true'`

---

## Wallet — Entry Funding (what users spend to play)

| Term | Aliases | Column | Meaning |
|------|---------|--------|---------|
| Entry Fee | entry fee, lobby amount, fees | `entry_fee` | Amount collected by MPL to enter a battle |
| Deposit Cash | deposit cash, dc | `in_dc` | Non-withdrawable cash used for entry |
| Bonus Cash | bonus cash, bc utilised | `in_bc`, `bc_utilised` | Promotional credit used for entry |
| Winning Cash | winning cash, winnings used | `in_wc` | Withdrawable cash reused for entry |
| Ticket | ticket, entry ticket | `in_ticket` | Special entry credits |
| Gold (input) | gold used | `in_gold` | Virtual currency for gold lobbies |

## Wallet — Post-Battle Payouts (what users earn)

| Term | Aliases | Column | Meaning |
|------|---------|--------|---------|
| Winning Cash Earned | cash won, wc earned | `out_wc` | Withdrawable cash from winning |
| Bonus Cash Earned | bonus earned | `out_bc` | Promotional bonus from winning |
| Deposit Cash Earned | deposit earned | `out_dc` | Non-withdrawable cash from winning |
| Gold Earned | gold won | `out_gold` | Gold currency from gold lobby wins |
| Ticket Earned | ticket earned, out ticket | `out_ticket` | Ticket credits from winning |

---

## Platform Economics

| Term | Aliases | Column | Formula / Definition |
|------|---------|--------|---------------------|
| MPL Margin | mpl margin, platform margin | `mpl_margin` | Revenue after payouts, before expenses |
| Tournament Expense (TE) | te, tournament expense, cross-geo expense | `te` | Cost incurred by the platform to facilitate cross-geo or cross-lobby battles. **Applicable only to PVP (Player vs Player) / non-HOF games.** Does not apply to HOF or other game types. |
| In-App Expense (IAE) | iae, incentive award expense | `iae` | Has two sub-components: (1) **Leaderboard Expense** — cost/prize distributed to users as leaderboard rewards. (2) **ZSH Expense** — money disbursed to users in ZSH (free) games (platform-funded payouts). In `transactions_fat` DC wallet context: specifically refers to DC credited for winning leaderboards. |
| Gross Margin | gm, gross margin | `gm` | `mpl_margin - te - iae - bc_utilised - tickets_utilised` where `tickets_utilised = in_ticket - out_ticket` |
| Contribution Margin | cm1, contribution margin | `cm1` | `gm - tax` |
| Tax | tax | `tax` | Tax on platform margin |
| Tickets Utilised | tickets used, ticket utilisation | `tickets_utilised` | Net ticket consumption: `in_ticket - out_ticket`. Deducted in the Gross Margin formula. |

**Critical:** GM and CM1 must never have a `transaction_type` filter applied.

---

## Wallet Source Categories (transactions_fat)

> These source categories classify the business reason for each wallet transaction. Used for inflow/outflow analysis. In all metrics: inflows use `transaction_type = 'CREDIT'`, outflows use `transaction_type = 'DEBIT'`.

### Deposit Cash Sources
**Inflow sources:** Deposit (real money top-up), Battle Winnings (DC won from battles), IAE (DC credited for leaderboard wins), Promo DC (promotional deposit cash), Refund, Offers (coupon cashback), Task Rewards.
**Outflow sources:** Battle Debit (DC used as entry fee), Promo DC Expiry (promotional DC expired).

### Winning Cash Sources
**Inflow sources:** Battle Winnings (cash won), Bumper Battle Reward (multiplier bonus), Refund.
**Outflow sources:** Withdrawal (cash out to bank), Battle Entry (WC used as entry fee).

### Bonus Cash Sources
**Inflow sources:** Battle Winnings (BC won), Offers (coupon cashback), Loyalty (milestone rewards), Scratch Card, Promo Reward, Referral Rewards, Task Rewards, Welcome Bonus.
**Outflow sources:** Battle Sink (BC used as entry fee), Bonus Expiry (BC expired/forfeited).

### Gold Sources
**Inflow sources:** Sign Up (signup gold credit), Battle Winnings (gold won), Scratch Card, Promo Reward, Refund, Task Rewards.
**Outflow sources:** Battle Debit (gold used as entry fee).

---

## Wallet Cashflow (deposits & withdrawals into/from MPL)

> These are money-in / money-out events on the platform. NOT the same as gameplay wallet columns (`in_dc`, `in_wc`, `in_bc`). Measured from `transactions_fat`.
> Inflows = `transaction_type = 'CREDIT'`, Outflows = `transaction_type = 'DEBIT'` (uppercase values).

### Deposit (Wallet Top-up)
**Aliases:** deposit, deposits, top up, wallet top-up, add cash, recharge
**Meaning:** Real money added to the user's wallet.

### Withdrawal (Cash-out)
**Aliases:** withdrawal, withdrawals, cashout, cash-out, withdraw
**Meaning:** Money withdrawn from the user's wallet (from Winning Cash balance).

### W/D Ratio
**Aliases:** withdrawal/deposit, w/d, wd ratio
**Meaning:** Withdrawal amount ÷ Deposit amount. Cashflow health indicator.

### Wallet Types (money_type)

| Wallet | `money_type` | Meaning |
|--------|-------------|---------|
| Deposit Cash (DC) | `Deposit` | Non-withdrawable cash from real deposits, promos, and platform credits |
| Winning Cash (WC) | `Winning` | Withdrawable cash earned from battles — the only wallet users can cash out from |
| Bonus Cash (BC) | `Bonus` | Promotional credits (offers, referrals, loyalty, welcome bonus) — not withdrawable |
| Gold | `Gold` | Virtual currency for gold lobbies only |

### Key Source Categories (from reference_type)

| Source | Wallet(s) | Meaning |
|--------|-----------|---------|
| Battle Winnings | DC, WC, BC, Gold | Cash/credits earned from winning battles |
| IAE (DC) | DC only | Deposit Cash credited for winning leaderboards — NOT generic in-app expense |
| Promo DC | DC only | Promotional deposit cash credited by platform |
| Bumper Battle Reward | WC only | Bumper bonus multiplier winnings |
| Offers / Cashback | DC, BC | Coupon and cashback rewards (`COUPON_CASHBACK_REWARDS`) |
| Referral Rewards | BC only | Referral program bonus credits |
| Welcome Bonus | BC only | New user signup bonus |
| Loyalty Rewards | BC only | Loyalty milestone completion rewards |
| Scratch Card | BC, Gold | Scratch card promotional rewards |
| Task Rewards | DC, BC, Gold | Task completion rewards |
| Battle Entry / Debit | DC, WC, BC, Gold | Wallet balance consumed as battle entry fee |
| Bonus Expiry | BC only | Bonus cash expired or forfeited |
| Promo DC Expiry | DC only | Promotional deposit cash expired |

---

## User Lifecycle & Cohorts

### Player
**Aliases:** player, gaming user
**Meaning:** A person who has played any game on the platform (has at least one gameplay transaction). Player status can be defined at two levels:
- **Game level:** A user becomes a player on a specific game from the date of their first gameplay on that game. Reference: `dim_user_game.first_gameplay_dt` per game_id.
- **Platform level:** A user becomes a player on the platform the moment they play any game. Reference: earliest `first_gameplay_dt` across all game_ids in `dim_user_game`.

### Payer
**Aliases:** payer, depositor, paying user
**Meaning:** A person who has made at least one deposit on the platform. **Payer is a platform-level definition only** — it is NOT applicable at the game level.
**Reference:** `dim_user.first_transaction_dt` — this is the user's first deposit date. A user becomes a payer from this date onward. NULL means the user has never deposited.

### New User
**Aliases:** new user, first login
**Meaning:** A user logging in for the first time ever. Identified by `is_new_user = 'true'` in login tables.
**Cohort assignment:** `first_login_dt` in `dim_user` defines the user's acquisition cohort.

### Install vs Reinstall (in fact_login_channels_revenue)
**Meaning:** The `install_type` column in `fact_login_channels_revenue` classifies each login's install status by mapping it against the marketing install table and checking prior install history.
**Values:** `install` (first-ever install), `reinstall` (had prior install), `unmapped` (no attribution match).
**Important:** This is different from raw install events in `marketing_installs_fat` — it's a derived classification on the login table.

### PDAU (Playing DAU)
**Aliases:** pdau, playing dau, pdau conversion
**Meaning:** A user who converted from a logged-in user to a playing user (played at least one game) within 7 days of login. This is a conversion metric specific to `fact_login_channels_revenue`. The `pdau` column contains the user_id when the user converted, NULL otherwise (not true/false).

### FTD (First Time Deposit)
**Aliases:** ftd, first time deposit, first depositor, ftd conversion
**Meaning:** The date on which a user made their very first deposit on the platform, thereby becoming a Payer.
**Source table:** `dim_user` — the `first_transaction_dt` column represents each user's first deposit date. Use this to determine when a user converted to a payer. NULL means the user has never deposited.
**In `fact_login_channels_revenue`:** The `dep` column is a conversion metric specific to that table — it contains the user_id if the user made a deposit within 7 days of login, NULL otherwise.

### User Type Classification
**Meaning:** Classifies each user based on whether they became a player, payer, or both.
**Values:** `Payer/Player` (deposited + played), `Player` (played but no deposit), `Payer` (deposited but no gameplay), `Rest` (did not play or pay).
**Column:** `user_type` in `fact_login_channels_revenue`.

### ODNL (Old Device New Login)
**Aliases:** odnl
**Meaning:** A new user logging in on a device that has been seen before — indicates an organic or reinstall path rather than a fresh paid acquisition. Derived from `is_new_user = 'true' AND is_new_device = 'false'`.
**Values:** `ODNL` = old device new login (organic/reinstall signal), `Non ODNL` = new device (likely paid acquisition).

---

## User Progression

### Level
**Aliases:** level, user level, progression level, tier
**Meaning:** A user's progression rank on the platform, driven by cumulative GMV from non-GOLD gameplays across all games. Levels range from **1** (new user default) to **150** (ceiling). Progression is monotonic — levels only go up. ZSH/free GMV contributes the same as paid non-GOLD GMV for progression purposes.
**Column:** `level` in `dw_silver.user_level_up_fat` (STRING, numeric values).

### Level-Up Event
**Aliases:** level up, level-up, progression event
**Meaning:** The specific battle in which a user crossed a GMV threshold and was promoted to the next level. Logged on the battle that triggered the promotion — the `level` on that row is the **new** level the user has just reached.
**Column:** `level_up = 'true'` in `dw_silver.user_level_up_fat`.

### End-of-Day Level (EoD Level)
**Aliases:** eod level, current level, user's level (default interpretation)
**Meaning:** Analyst convention for "the level of a user" on a given date — the level on the user's **latest battle of that day** (by `ist_time`). This is the default interpretation whenever someone asks about a user's level without specifying grain. Use the per-battle `level` directly only when the prompt explicitly asks for battle-grained level (e.g., "level at the battle", "level per gameplay").
**Column derivation:** `ROW_NUMBER() OVER (PARTITION BY dt, user_id ORDER BY ist_time DESC) = 1` against `dw_silver.user_level_up_fat`. See `09_platform_metric_catalog.md` → Dimension Mappings → `level` for the SQL pattern.

---

## Marketing & Attribution

### Install (raw event)
**Aliases:** install, app install
**Meaning:** App download and open event tracked by AppsFlyer. Source: `marketing_installs_fat`. Note: for install/reinstall classification on login-level data, use `install_type` in `fact_login_channels_revenue` instead.

### Reinstall (raw event)
**Aliases:** reinstall, re-install
**Meaning:** App re-download after previous uninstall. Source: `marketing_installs_fat`.

### Media Source
**Aliases:** media source, traffic source
**Meaning:** AppsFlyer identifier for the ad network or channel that drove the install (e.g., `googleadwords_int`, `Facebook Ads`). Mapped to standardized channel via `dim_marketing_media_source_channel_mappping`.

### Channel
**Aliases:** channel, marketing channel, acquisition channel
**Meaning:** Standardized internal channel name (e.g., google, facebook, organic, moloco, unity). Derived from media_source via the channel mapping dimension.

### Channel Type
**Aliases:** channel type, channel category
**Meaning:** High-level classification of marketing channels.
**Values:** Search & Social, DSP, Affiliate, Incent, Organic, Other, Referral, Retargeting.

### CPI (Cost Per Install)
**Aliases:** cpi, cost per install
**Meaning:** Marketing spend ÷ install count. Requires data from both `marketing_spends_fat` (cost) and `marketing_installs_fat` (installs) — cross-table metric.

### ROAS (Return on Ad Spend)
**Aliases:** roas, return on ad spend
**Meaning:** Revenue (typically CM1 or margin) ÷ marketing spend. Cross-table metric requiring attribution joins.

---

## Scoring & Ranking (HOF only)

| Term | Column | Note |
|------|--------|------|
| Score | `score` | Stored as STRING |
| Rank | `rank` | Stored as STRING |

---

## Day-N / Month-N Cohort Metrics

These cumulative metrics in `fact_login_channels_revenue` measure user value over time from their login date.

| Prefix | Meaning | Example |
|--------|---------|---------|
| `dN_` | Cumulative through day N since login | `d30_gmv` = total GMV in first 30 days |
| `mN_` | CM1 in the Nth month from login (not cumulative) | `m0_cm1` = CM1 in login month, `m3_cm1` = CM1 in the 3rd month after login |

**Common day intervals:** D0 (same day), D7 (first week), D30 (first month), D90 (first quarter), D180 (half year), D360 (full year), D720 (two years).