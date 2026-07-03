---
type: BigQuery Table
title: dw_gold.fact_login_channels_revenue
description: Schema for dw_gold.fact_login_channels_revenue — Login events enriched with marketing attribution and cumulative day-N/month-N revenue metrics. Primary table for cohort analysis, PDAU, FTD, and channel ROI.
tags: [schema, dw_gold]
timestamp: 2026-06-30T00:00:00Z
---

## dw_gold.fact_login_channels_revenue

**Purpose:** Login events enriched with marketing attribution and cumulative day-N/month-N revenue metrics. Primary table for cohort analysis, PDAU, FTD, and channel ROI.
**Grain:** One row per user per login date.
**Partition:** `dt` (DATE). **Clustering:** None.
**Timezone:** IST. **Date range:** 2021-01-01 to present.
**Source pipeline:** `login_cohort_fat` → joined with `marketing_installs_fat` (7-day window) → enriched with PDAU/FTD funnels → cumulative revenue metrics appended.

### Identity & Attribution Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| dt | DATE | time, partition | Login date. **Always filter on this.** |
| user_id | STRING | identifier | Unique user identifier. |
| is_new_user | STRING | flag | First-ever login: `'true'`/`'false'` (STRING). Sourced from `login_cohort_fat`. |
| is_new_device | STRING | flag | New device: `'true'`/`'false'` (STRING). |
| country_code | STRING | dimension, geo | Market code (US, BR). |
| platform | STRING | dimension | Device: android, ios. |
| app_type | STRING | dimension | App variant: CASH, IOS, MPL Jogos, etc. From matched install, not login. |
| media_source | STRING | dimension | AppsFlyer media source from the matched install. NULL if unmapped. |
| campaign | STRING | dimension | Campaign name from matched install. Normalized via `dim_marketing_old_to_new_campaign_mapping`. |
| af_ad | STRING | dimension | Ad creative from matched install. |
| channel | STRING | dimension | Lowercased standardized channel. Derived from media_source via `dim_marketing_media_source_channel_mappping`. Special overrides: `uponly` campaigns → 'uponly', `clm` media sources → 'clm'. Default: 'other'. |
| channel_type | STRING | dimension | Channel classification: Search & Social, DSP, Affiliate, Incent, Organic, Other, Referral, Retargeting. `uponly` campaigns → 'Affiliate'. |
| install_type | STRING | dimension, derived | Install classification. Values: `install` (first-ever with paid attribution), `reinstall` (had prior install OR organic return), `unmapped` (no install matched). See metric catalog for full derivation logic. |
| odnl_flag | STRING | dimension, derived | Old Device New Login. `ODNL` when `is_new_user='true' AND is_new_device='false'` (new user on a previously seen device — organic/reinstall path). `Non ODNL` otherwise (new device, likely paid install). |
| prev_login_time | TIMESTAMP | time | Previous login timestamp. NULL for first-time. |
| clevertap_id | STRING | identifier | CleverTap ID (used as fallback match key to installs). |
| appsflyer_generated_uid | STRING | identifier | AppsFlyer UID (primary match key to installs). |
| appsflyer_id | STRING | identifier | AppsFlyer device ID from matched install. |
| advertising_id | STRING | identifier | Device advertising ID from matched install. |
| state | STRING | dimension, geo | Geographic state from matched install. |
| postal_code | STRING | dimension, geo | Postal code from matched install. |

### Funnel Milestone Columns

| Column | Type | Tags | Description |
|--------|------|------|-------------|
| login_date | DATE | time | Same as dt. |
| last_install_date | DATE | time, derived | Date of most recent matched install. |
| second_last_install_date | DATE | time, derived | Date of second most recent install (for reinstall gap analysis). |
| next_login_date | DATE | time, derived | Next login by same user+country+app_type. NULL if no return. Defines revenue attribution boundary. |
| pdau | STRING | flag, derived | Contains user_id if user played a non-gameplay-excluded battle (from `fact_revenue_metrics_platform`) within 7 days of login. NULL otherwise. **NOT a boolean — stores user_id.** |
| pdau_date | DATE | time | Date of the first qualifying gameplay after login. |
| first_played | STRING | dimension, derived | `'Platform'` if pdau is non-NULL, else NULL. |
| dep | STRING | flag, derived | Contains user_id if user made a deposit (from `transactions_fat` deposit scope) within 7 days of login. NULL otherwise. **NOT a boolean — stores user_id.** |
| dep_date | DATE | time | Date of the first qualifying deposit after login. |
| user_type | STRING | dimension, derived | Derived from pdau + dep: both non-NULL → `Payer/Player`, only pdau → `Player`, only dep → `Payer`, both NULL → `Rest`. |

### Cumulative Day-N Revenue Metric Columns (pattern-based)

These columns follow the pattern `d{N}_{metric}`. Each stores the **cumulative value** from login date through day N, bounded by the next login date (revenue attributed to the session that generated it).

**Day intervals available:** D0, D1, D2, D3, D4, D5, D6, D7, D15, D30, D60, D90, D120, D150, D180, D210, D240, D270, D300, D330, D360, D390, D420, D450, D480, D510, D540, D570, D600, D630, D660, D690, D720.

| Pattern | Type | Source filter | Description |
|---------|------|---------------|-------------|
| `dN_gmv` | FLOAT | cm1_type='PDAU' | Cumulative GMV through day N (gameplay only). |
| `dN_margin` | FLOAT | cm1_type='PDAU' | Cumulative margin through day N (gameplay only). |
| `dN_cm1` | FLOAT | cm1_type IN ('PDAU','Non PDAU') | Cumulative CM1 through day N (gameplay + non-gameplay platform costs). |
| `dN_cm1_ex_te` | FLOAT | cm1_type IN ('PDAU','Non PDAU') | Cumulative CM1 excluding TE through day N. |
| `dN_cw` | FLOAT | cm1_type='PDAU' | Cumulative cash winnings through day N. |
| `dN_gm` | FLOAT | cm1_type='PDAU' | Cumulative gross margin through day N. |
| `dN_gp` | INTEGER | cm1_type='PDAU' | Cumulative gameplays count through day N. |
| `dN_cash_entry_fee` | FLOAT | cm1_type='PDAU' | Cumulative cash entry fees through day N. |
| `dN_amount` | FLOAT | separate deposit CTE | Cumulative deposit amount through day N. BR converted at 1/5.43 rate. |

### Monthly CM1 Columns

| Pattern | Type | Source filter | Description |
|---------|------|---------------|-------------|
| `mN_cm1` | FLOAT | cm1_type IN ('PDAU','Non PDAU') | CM1 **in calendar month N** from login (not cumulative). M0 = CM1 in the login month, M1 = CM1 in the next month, M2 = two months after, up to M12. |

### Short-horizon Metrics (D7, D15, D30 only)

| Pattern | Type | Source filter | Description |
|---------|------|---------------|-------------|
| `dN_te` | FLOAT | cm1_type='PDAU' | Cumulative token expenses (N = 7, 15, 30 only). |
| `dN_iae` | FLOAT | cm1_type='PDAU' | Cumulative in-app expenses (N = 7, 15, 30 only). |
| `dN_bc` | FLOAT | cm1_type='PDAU' | Cumulative bonus cash utilised (N = 7, 15, 30 only). |

### Type Gotchas
- `is_new_user`, `is_new_device` → STRING, not BOOLEAN
- `pdau`, `dep` → contain user_id or NULL — NOT true/false booleans
- `channel` → always lowercased in this table
- Day-N columns are NULL when `DATE_DIFF(CURRENT_DATE, dt, DAY) <= N` (insufficient elapsed time)
- `dN_amount` uses a different BRL conversion rate (1/5.43 ≈ 0.184) than the standard 0.17 rate

### Lobby-Related Columns: NONE. Do not apply lobby filters.

---
*Metrics: see `09_platform_metric_catalog.md`. Joins: see `05_joining_tables.md`.*
