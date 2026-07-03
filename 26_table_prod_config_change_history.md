---
type: BigQuery Table
title: dw_silver.prod_config_change_history
description: Standalone audit log of configuration changes across four sources (ZooKeeper prod/DE, ML_PLATFORM, DATA_STUDIO). Source-dependent schema; no money/lobby/currency semantics. Track a config's history via config_identifier.
tags: [schema, dw_silver, config-audit]
timestamp: 2026-07-01T00:00:00Z
---

# `dw_silver.prod_config_change_history`

> **Standalone reference.** This table is a config-change **audit log** with a structure unlike the offer/gameplay/revenue table docs (`10`–`25`). It is not a gameplay/revenue/user table, has no lobby semantics, no money columns, and no currency conversion. Keep it documented separately — it is a platform-internal table, not part of the offer funnel.
>
> **Project:** `mpl-prod-data` (MPL). **Dataset:** `dw_silver`.
> **Always partition-filter on `dt`.** Query via the `offer-analyst-mcp` connector only.
 
> ### How to read the numbers in this doc
> This table **grows continuously and gains new sources over time** (it went from 2 sources to 4 between doc revisions). Every absolute count, row total, per-group/per-archetype count, distribution, and "N of M" ratio here is a **directional snapshot as of ~2026-06-30**, not a fixed value — treat them as *relative magnitudes and shape indicators*, and re-query for exact current figures. **The set of `source` values can itself grow** — if a new `source` appears that isn't described here, profile it before trusting source-scoped rules.
>
> **What is durable (future-proof) vs. what drifts:**
> - **Durable — structure & rules** (rely on these): column semantics & types; the source-dependent schema branching (§2); parsing strategy per column/source (JSON vs Java-map vs double-encoded); the `meta_data` archetypes and reusable shapes (§4e); the A/B group schemas and invariants (§4b-i, §4c-i); the `summary` and `change_comment` grammars (§4b-ii, §4b-iii); the `config_identifier` token grammar (§4f) and ZK znode-path structure (§4h); which columns are populated per source; the per-source logging-start boundaries.
> - **Drifts — counts & membership** (re-query before quoting): total rows; per-source/per-type/per-archetype counts; distinct-identifier and distinct-actor counts; coverage ratios; top-N lists (churn leaders, top actors); the specific set of test/throwaway identifiers.
>
> A genuinely-invariant rule (e.g. "percentages sum to 100 per change", "`change_id` is unique", "ML_PLATFORM `config_value` is the only non-JSON source", "`approved_by`/`changed_by_profile` are ZooKeeper-only") is stated as a **rule**, not a count, and should continue to hold as data grows. If a stated rule ever breaks against fresh data, treat that as a real data-quality signal worth investigating.
 
---
 
## 1. Overview
 
**Purpose:** Audit log of configuration changes across **four sources, spanning three config-system families**:
- **ZOOKEEPER_PROD** — ZooKeeper config nodes for **engineering-service** configuration (changes made by the engineering division). config_type `ZK_NODE`.
- **ZOOKEEPER_PROD_DE** — ZooKeeper config nodes for **data-engineering-service** configuration (changes made by the DE division). config_type `ZK_NODE`. Same structure as ZOOKEEPER_PROD; separated because the two divisions maintain their config independently.
- **ML_PLATFORM** — realtime config store; ML configs / experiments (skill-score configs, FTD bonus configs, crash hide/unhide, DCB/cashback offers, etc.). config_type `ML_CONFIG`.
- **DATA_STUDIO** — centralExperiment + liveSegment definitions (A/B experiment groups and realtime user segments).
> Scope note: an earlier version of this doc described only ML_PLATFORM + DATA_STUDIO ("two systems, not zookeeper"). That is now **out of date** — two ZooKeeper sources have since been added and together account for ~half the table. Treat the table as **four sources** as listed above.
 
**Cross-source tracking key:** `config_identifier` is the **common key to track the full change history of a single config across all sources**. To follow one config over time, filter/group by `config_identifier` (its meaning is source-specific — an experiment name for ML/DS, a znode path for ZK — but it is the join/track key in every source).
 
**Grain:** One row per config change event.
**Partition:** `dt` (DATE). **Clustering:** `source`, `config_type`, `config_identifier`.
**Candidate Keys:** `change_id` — **unique per row** (one row per change event; this is a structural rule, not a snapshot count).
**Timezone:** IST. **Date range:** 2024-09-11 → present. Logging start differs by source: ML_PLATFORM from 2024-09; both ZooKeeper sources from 2026-01; DATA_STUDIO from 2026-04 (see §4g).
**Size note:** the table is modest in rows but large in bytes (~113 MB as of the snapshot) — almost entirely from the `config_value` / `additional_source_attributes` payloads (the Bingo/Spades skill-score blobs and the large ZooKeeper znode JSON dominate). Bytes scanned scales with the blob columns, not row count.
 
---
 
## 2. Source-dependent schema (read this first)
 
`source`, `source_table_name`, and `config_type` are tightly coupled, and several columns are populated for only some sources. **Branch on `source` before anything else** — it deterministically decides column population *and* how to parse the blobs. (Row counts below are a directional snapshot; re-query for current.)
 
| source | rows | source_table_name | config_type | config_version | change_comment | approved_by / changed_by_profile | config_value format |
|--------|------|-------------------|-------------|----------------|----------------|----------------------------------|---------------------|
| ZOOKEEPER_PROD_DE | 1,817 | `mpl-prod-data.prod_config_raw.prod_de_zk_history` | ZK_NODE | populated | populated | **populated** | **valid JSON** (large znode payloads) |
| DATA_STUDIO | 1,100 | `mpl-prod-data.prod_config_raw.data_studio_entity_history` | centralExperiment / liveSegment | always NULL | populated | NULL | **valid JSON** |
| ML_PLATFORM | 840 | `mpl-prod-data.global_base.realtime_config_store` | ML_CONFIG | populated | always NULL | NULL | **Java map dump (NOT JSON)** |
| ZOOKEEPER_PROD | 282 | `mpl-prod-data.prod_config_raw.prod_zk_history` | ZK_NODE | populated | populated | **populated** | **valid JSON** (large znode payloads) |
 
Key structural rules from this table:
- **`source_table_name` values are lineage metadata, not tables to query.** The upstream raw tables named in that column (`prod_config_raw.*`, `global_base.realtime_config_store`) are already fully unified into this silver table — always query `dw_silver.prod_config_change_history`, never an upstream table. Likewise `ds_journey_ml.ml_config_store` appears in this doc only as a **string value** in `source_origin` / `changed_by` (the automated ML config service as an actor), not as a table to read.
- **config_value is valid JSON for every source EXCEPT ML_PLATFORM** (which is a Java map dump). ML_PLATFORM is the only non-JSON source.
- **`approved_by` and `changed_by_profile` are populated ONLY for the two ZooKeeper sources**; they are NULL for ML_PLATFORM and DATA_STUDIO. (This corrects an earlier claim that they were 100% NULL — that held before ZK was added.)
- **`change_comment`** is populated for DATA_STUDIO and both ZooKeeper sources; NULL only for ML_PLATFORM.
- **`config_version`** is populated for ML_PLATFORM and both ZooKeeper sources; NULL only for DATA_STUDIO.
- The two ZooKeeper sources are **structurally identical** to each other (same columns populated, same formats); they differ only by division/ownership (engineering vs data-engineering) and the `changed_by_profile.roles` values.
Other source-conditional nulls (ML_PLATFORM only): `changed_by` / `changed_at` NULL for a small number of historical-backfill rows; `source_record_id` occasionally NULL.
 
**change_operation distribution (snapshot):** DELETE 1,754 (ZK) · UPDATE ~1,900 · CREATE 225 · ARCHIVE 28. **DELETE is new and ZK-only** (see §3).
**audit_inserted_by:** `historical_load` (backfill) and `ml_platform_data_studio_silver_etl` (incremental); ZK rows carry their own ETL loader value — re-query for the current set.
 
---
 
## 3. Column dictionary
 
| Column | Type | Tags | Description |
|--------|------|------|-------------|
| change_id | STRING | identifier | Unique change event ID (SHA-256 hash). Primary key. |
| source | STRING | dimension | Config system: `ZOOKEEPER_PROD`, `ZOOKEEPER_PROD_DE`, `ML_PLATFORM`, or `DATA_STUDIO`. |
| source_table_name | STRING | dimension | Fully-qualified upstream raw table. Determined by `source` (see §2). |
| source_record_id | STRING | identifier | Upstream record ID. Occasionally NULL for ML_PLATFORM; populated (numeric) for ZK. |
| config_type | STRING | dimension | `ZK_NODE` (both ZooKeeper sources), `ML_CONFIG` (ML_PLATFORM), or `centralExperiment` / `liveSegment` (DATA_STUDIO). |
| config_identifier | STRING | dimension | The config being changed, and the **cross-source tracking key** for a config's full history. Meaning is source-specific: experiment/segment name (ML_PLATFORM, DATA_STUDIO) or **ZooKeeper znode path** like `/mpl/service-.../...` (ZK). Distinct-count is large and driven mostly by unique ZK paths. |
| config_version | STRING | dimension | Version/sequence number. Populated for ML_PLATFORM (config version) and ZK (znode version). Always NULL for DATA_STUDIO. |
| change_operation | STRING | dimension | Normalized op: `UPDATE`, `CREATE`, `ARCHIVE`, `DELETE`. `DELETE` occurs only for ZK (znode deletion) and is the most common op there; `ARCHIVE` only for DATA_STUDIO. |
| change_operation_raw | STRING | dimension | Raw op as received from source. **DATA_STUDIO / ZK:** verb — DATA_STUDIO `CREATE`/`UPDATE`/`ARCHIVE`; ZK `CREATE`/`EDIT`(⇒UPDATE)/`DELETE`. **ML_PLATFORM:** a numeric string equal to `config_version` (NOT a verb) — version 1 ⇒ CREATE, later ⇒ UPDATE. |
| changed_by | STRING | dimension | User/service that made the change (email or service id). Occasionally NULL for ML_PLATFORM historical rows. |
| approved_by | STRING | dimension | **ZooKeeper only** — approver email for the change. NULL for ML_PLATFORM and DATA_STUDIO. (Was documented as 100% NULL before the ZK sources were added.) |
| changed_by_profile | STRING | semi_structured | **ZooKeeper only** — JSON identity profile of the actor: `{email, username, roles[]}`. `roles` reflect the ZK cluster/division (e.g. `ZooKeeper-Prod-DE-Write` vs `ZooKeeper-Prod-New-*`). NULL for ML_PLATFORM and DATA_STUDIO. |
| changed_at | STRING | time | Change timestamp, ISO with `+0530` (IST), ms precision. Occasionally NULL for ML_PLATFORM historical rows. |
| event_ts | STRING | time | Epoch **seconds** of the change (stored as STRING). Matches `changed_at`. |
| dt | DATE | time, partition | **Change date (IST).** Always filter on this. |
| config_value | STRING | semi_structured | Full config payload. Valid JSON for DATA_STUDIO, ZK (large znode JSON); Java map dump for ML_PLATFORM. See §4. |
| change_comment | STRING | semi_structured | Change note. For DATA_STUDIO it embeds structured field/percentage/payload diffs (§4b-iii); for ZK it is a human note (often `... Raised by X, Approved by Y`). Populated for DATA_STUDIO and both ZK sources; always NULL for ML_PLATFORM. |
| source_origin | STRING | dimension | Origin channel, e.g. `UI`, `Batch_Table`, `ds_journey_ml.ml_config_store`. ZK changes are `UI`. Re-query for the current distribution. |
| additional_source_attributes | STRING | semi_structured | Source-specific JSON envelope. Three shapes by source family (see §5). |
| ist_time | STRING | time | IST wall-clock of the change, whole seconds, no offset. Prefer `dt` / `changed_at`. |
| kafka_partition | STRING | audit | Kafka ingestion metadata. |
| kafka_offset | STRING | audit | Kafka ingestion metadata. |
| kafka_timestamp | STRING | audit | Epoch **milliseconds** at Kafka ingestion (stored as STRING). ~minutes after the event. |
| audit_inserted_at | STRING | audit | Silver ETL write timestamp (`+0530`). |
| audit_inserted_by | STRING | audit | ETL loader id (e.g. `historical_load`, `ml_platform_data_studio_silver_etl`, plus ZK loaders). Re-query for the current set. |
 
### Type gotchas
- `config_version`, `event_ts`, `kafka_timestamp`, `kafka_partition`, `kafka_offset` are all **STRING** despite holding numbers — `SAFE_CAST` before arithmetic.
- `event_ts` is epoch **seconds**; `kafka_timestamp` is epoch **milliseconds**.
- `approved_by` and `changed_by_profile` are populated **only for the ZooKeeper sources**; NULL for ML_PLATFORM and DATA_STUDIO. `changed_by_profile` is JSON (`{email, username, roles[]}`).
- `config_value` / `additional_source_attributes` are large — selecting across many rows scans ~113 MB (ZK znode payloads and ML skill blobs dominate).
### Lobby-related columns: NONE. Do not apply lobby/ZSH filters. No money columns; no BRL→USD conversion applies.
 
---
 
## 4. `config_value` — semi-structured guide
 
### 4a. Parsing decision
| source | Format | Validity | How to extract |
|--------|--------|----------|----------------|
| ZOOKEEPER_PROD / _DE | **Valid JSON** — a ZooKeeper znode payload; large (KB → hundreds of KB); top-level schema varies per service/node (see §4h) | parses as JSON (all rows) | `JSON_EXTRACT` / `PARSE_JSON` / `JSON_VALUE`; scope by `config_identifier` first (payloads are large) |
| DATA_STUDIO | **Valid JSON** | parses as JSON (all rows; snapshot 952/952) | `JSON_EXTRACT` / `PARSE_JSON` / `JSON_VALUE` |
| ML_PLATFORM | **NOT JSON** — Java map `toString()`: `{key=value, ...}`, unquoted keys, `=` separators | **never** valid JSON despite starting with `{` (snapshot 0/840) — the only non-JSON source | Regex for scalars; balanced-brace extraction for nested values |
 
### 4b. DATA_STUDIO `config_value` (valid JSON)
Top-level object; shared base keys present in 100% of rows: `id`, `name`, `status`, `entityType`, plus audit fields (`createdBy`, `createdDate`, `lastModifiedBy`, `lastModifiedDate`, `errorMessage`). The `status` field carries the lifecycle value (PENDING, ACTIVE, ARCHIVE).
 
Schema branches by `config_type`:
 
| config_type | rows | Distinguishing keys |
|-------------|------|---------------------|
| centralExperiment | 677 | `enableAB`, `algo`, `salt`, `segmentType`, `centralExperimentGroups[]` (A/B variant groups; see §4b-i) |
| liveSegment | 275 | `isEnabled`, `eventPartitions`, `segmentType`, `segmentationStartTime`/`segmentationEndTime` (epoch ms), `eventId` (235/275; null for non-event segments), `eventName`, `offsetName`, `archiveCategory`, `archiveReason`, `objective`, `summary` |
 
The `summary` field records a human-readable diff for UPDATE rows (e.g. `status: "PENDING" -> "ACTIVE"`) — populated & non-empty in **549/952** DATA_STUDIO rows.
 
#### 4b-i. `centralExperimentGroups[]` — the A/B allocation structure
The variant/group array on every centralExperiment row (snapshot: ~677 changes across ~68 experiments, ~4 groups/change). This is the DATA_STUDIO counterpart to ML_PLATFORM `ab_config`: it defines the experiment arms, their traffic split, and each arm's effect.
 
Element schema (fixed across all rows):
 
| Group field | Type | Notes |
|-------------|------|-------|
| `id` | int | Group ID (e.g. 1938). |
| `name` | str | Arm name (e.g. `ml_platform`, `platform`, `gold_with_new_ui`). |
| `experimentType` | str | `CONTROL_GROUP` or `TEST_GROUP`. |
| `percentage` | int | Traffic allocation %. |
| `metadata` | null | **Always null** (distinct from `payloadMetadata`). Structural: this field is unused. |
| `payload` | str (double-encoded JSON) | The arm's **effect**: array of `{evtName, evtData}` events (e.g. `"DS Featured Filter Event"` inserting gold-currency lobbies for a country). `PARSE_JSON` twice. |
| `payloadMetadata` | str (double-encoded JSON) | Companion metadata for `payload`. |
| `payloadMapping` | str (double-encoded JSON) | Field/type schema for the payload events (`dataType`, `mapType:STATIC`, `mapBy`). |
| `createdBy`/`createdDate`/`lastModifiedBy`/`lastModifiedDate` | str | Per-group audit. |
| `centralExperimentId` | int\|null | Parent experiment ID; null on CREATE-time snapshots, populated after. |
| `includedOrExcludedExperimentGroups` | array\|null | Cross-experiment include/exclude links; usually `[]`. |
 
**Verified invariants & distribution:**
**Invariants (structural rules — should hold as data grows; snapshot evidence in parens):**
- **Exactly one `CONTROL_GROUP` per change**; the remaining groups are `TEST_GROUP` (snapshot: ~4 groups/change).
- **`percentage` sums to exactly 100 per change** — the allocation-integrity rule. (Snapshot: held for 100% of changes.)
- `payload`/`payloadMetadata`/`payloadMapping` carry real content on TEST arms; they are empty (`"[]"`/`"{}"`) on CONTROL and `ml_platform`-named no-op arms.
- `metadata` (the standalone field, not `payloadMetadata`) is unused/null — do not use.
> A break in either invariant against fresh data is a real data-quality signal, not expected drift.
 
**Extraction pattern:** `UNNEST(JSON_EXTRACT_ARRAY(config_value, '$.centralExperimentGroups'))` then `JSON_VALUE(g, '$.experimentType')`, `SAFE_CAST(JSON_VALUE(g,'$.percentage') AS FLOAT64)`, etc. To read an arm's effect, `PARSE_JSON` the `payload` string a second time (double-encoded).
 
#### 4b-ii. `summary` — the status-transition diff field
Human-readable change diff on DATA_STUDIO rows. Populated & non-empty in **549/952** rows (412 centralExperiment + 137 liveSegment); empty on CREATE rows and updates that didn't change status.
 
**Grammar is tight and fully enumerable** — every non-empty summary is a **single `status` transition**, no multi-field diffs, always with an arrow:
```
<label>: "<FROM_STATE>" -> "<TO_STATE>"
```
- `<label>` is either `status` or `status toggled` — cosmetic phrasing only; **both labels appear on centralExperiment**, so do not use the label to infer config_type. The real signal is the from→to pair.
- Parse with: `from = REGEXP_EXTRACT(summary, r'"([A-Z_]+)"\s*->')`, `to = REGEXP_EXTRACT(summary, r'->\s*"([A-Z_]+)"')`. (Trim trailing whitespace first.)
**Complete observed transition matrix** (the lifecycle state machine):
 
| config_type | FROM → TO | n |
|-------------|-----------|---|
| centralExperiment | INPROGRESS → ACTIVE | 179 |
| centralExperiment | PENDING → INPROGRESS | 160 |
| centralExperiment | ACTIVE → INACTIVE | 43 |
| centralExperiment | INACTIVE → INPROGRESS | 15 |
| centralExperiment | PENDING → ACTIVE | 14 |
| centralExperiment | ACTIVE → INPROGRESS | 1 |
| liveSegment | PENDING → ACTIVE | 125 |
| liveSegment | ARCHIVE → ARCHIVE | 12 |
 
**Lifecycle graph:** centralExperiment follows `PENDING → INPROGRESS → ACTIVE`, with `ACTIVE ↔ INACTIVE` / `INACTIVE → INPROGRESS` cycling and occasional direct `PENDING → ACTIVE`. liveSegment uses the short path `PENDING → ACTIVE`. `ARCHIVE → ARCHIVE` is an idempotent re-archive (no-op). All transitions carry `change_operation = UPDATE`.
 
**Use:** this is the cleanest source for a config **lifecycle / state-transition history** — join `summary`-derived from/to with `changed_by` + `dt` to build a who-activated-what-when view. It does **not** capture content changes (percentage edits, payload edits) — only status. For content changes, use `change_comment` (§4b-iii).
 
#### 4b-iii. `change_comment` — the content-change diff log
A flat STRING column (not inside `config_value`), but **semi-structured** and the richest change-audit field in the table. Despite the "comment" name it is not just free-text. Populated on **all DATA_STUDIO rows** (and, separately, on all ZooKeeper rows — see §4h for the ZK note format); always NULL for ML_PLATFORM.
 
**Two-part shape:** a human note plus an auto-generated diff, often combined as `<free-text note> | status: "X" -> "Y"`. Coverage of the 952 rows: 700 contain `->` diffs, 161 are pure free-text, only the structured tokens below appear on subsets.
 
**Embedded diff grammar** (primarily centralExperiment):
 
| Pattern | Meaning | Rows |
|---------|---------|------|
| `status: "X" -> "Y"` | status transition (same vocabulary as `summary`, §4b-ii) | ~700 (has arrow) |
| `AB Group[<name>].percentage: <old> -> <new>` | per-arm traffic-split change | 69 |
| `AB Group[<name>].payload[<evtName>] changed\|added\|removed` | per-arm effect (event) edit | 106 |
| `AB Group[<name>]` (any) | references a specific experiment arm | 173 |
| bullet notes (`- ...`, `-- ...`) | free-text human rationale (e.g. "FTD disabled", "Gold amount reduced: ... 200 to 10") | 8 start-bullet + others inline |
 
**Why it matters:** this is the **only field that captures content-level changes** — percentage reallocations and payload/effect edits per arm — which `summary` (status-only) and the point-in-time `centralExperimentGroups` snapshot do not express as diffs. To reconstruct what actually changed between two versions of a centralExperiment, parse `change_comment`, not `summary`.
 
**Parsing:** the `AB Group[...]` / `payload[...]` / `percentage: a -> b` patterns are regex-extractable; the `evtName` vocabulary matches the A/B event names in §4b-i / §4c-i (`DS Featured Filter Event`, `Personalized Mission Hub`, `signup-credit`, `DS Scratch Card Offers`, `Realtime User Journey Incentive`, etc.). The remainder is unstructured human prose — do not assume full parseability.
 
 
### 4c. ML_PLATFORM `config_value` (Java map dump)
Top-level map keys and frequency (out of 832):
 
| Map key | Present | Notes |
|---------|---------|-------|
| experiment_name | 832 | Always. Mirrors `config_identifier`. |
| a_version | 832 | Always. Mirrors `config_version` (as float, e.g. `182.0`). |
| updated_by | 783 | Mirrors `changed_by`. |
| updated_at | 783 | UTC ISO timestamp. |
| meta_data | 797 | **The large payload.** See §4d. |
| field_value | 682 | Usually equals `experiment_name`. |
| ab_config | 697 | Usually `{}`; real A/B structure in ~31 rows / 9 identifiers (see §4c-i). |
| whitelist | 645 | e.g. `["hof_IN","hof_US","hof_BR"]`. |
 
Scalar extraction example: `REGEXP_EXTRACT(config_value, r'a_version=([^,}]+)')`.
 
#### 4c-i. `ab_config` — the ML_PLATFORM A/B allocation structure
The ML_PLATFORM counterpart to DATA_STUDIO `centralExperimentGroups` (§4b-i). Present as `{}` on most rows; **real content in ~31 rows across 9 identifiers** (snapshot) — and these are the "Empty `meta_data`" identifiers from §4e (ZSH-segmentation / AB-test experiments carry their logic here instead of in `meta_data`). Split by wrapper variant: **wrapped** form (23 rows / 8 idents) — `Opinio_ZSH_Segmentation_TEST`, `us_clj_2025_03_06`, `cb_in_game_quest`, `deals_rummy_zsh_segmentation`, `Ludo_ZSH_TEST`, `Test_ZSH_Segment_Experiment_2`, `Test_ZSH_Segment_Experiment_4`, `deals_rummy_lobby_locking`; **unwrapped `ml_` form** (8 rows / 1 ident) — `IOS_Ludo_Hiding`.
 
**Available in two places, with a coverage caveat:** `ab_config` appears inside the `config_value` Java map (`ab_config=...`, present on **all** real-ab_config rows) and *sometimes* also as a clean-JSON field in `additional_source_attributes.ab_config`. The clean-JSON copy is **partial** — snapshot shows it populated on only ~14 of the ~31 rows (the rest carry ab_config only in `config_value`), and coverage varies by identifier (e.g. `us_clj_2025_03_06` 5/5, but `Opinio_ZSH_Segmentation_TEST` 2/11). So: use `JSON_VALUE(additional_source_attributes, '$.ab_config')` when present (avoids balanced-brace extraction), but **fall back to balanced-brace extraction from `config_value`** for full coverage — do not treat the ASA copy as complete.
 
**Two wrapper variants:**
- **Wrapped** (most rows): `{ "abConfig": { <groupName>: {...}, ... }, "algo": "MODULUS"|"MURMURHASH" }`. `percentage` is a **STRING** here.
- **Unwrapped** (IOS_Ludo_Hiding): group keys at top level (`ml_control`, `ml_test`) with no `abConfig`/`algo` envelope; `percentage` is an **INT**.
**Group object schema** (each named group):
 
| Field | Type | Notes |
|-------|------|-------|
| `skip` | bool | `true` for the control arm (no effect applied), `false` for active test arms. Sibling of `groupDetails`. |
| `groupDetails.groupType` | str | `CONTROL_GROUP` or `TEST_GROUP`. |
| `groupDetails.percentage` | str (wrapped) / int (unwrapped) | Traffic split. `SAFE_CAST` to FLOAT64. |
| `groupDetails.index` | int | Arm order (1 = control). Absent in unwrapped form. |
| `groupDetails.payload[]` | array | The arm's **effect**: `{evtName, evtData}` events. |
 
**Event vocabulary** (`evtName` → effect), shared conceptually with DATA_STUDIO payloads:
- `control_payload` / `control_group` — no-op marker for control arms (`evtData` just `{identifier: user_id}`).
- `DS Game Hiding` — `{ttl, game_hide_list[], game_unhide_list[]}` (game IDs).
- `DS Featured Event` — featured-lobby insert/remove ops (`{data:{type:TOURNAMENT_CONFIG, configId, gameId, entryFee, ...}, operation, index}`).
- `DS Opinio Free Trade Personalisation` — `{no_free_trades:int}`.
- `DS Ingame Quest Segment` — `{game_id}`.
- `Realtime User Journey Incentive` — the richest: `{reward_config:{flow, downstream[], action id/name/type, action value:{bonus_cash_amount, game_id, game_name, entry_fee, Personalised_bonus_sync[]{inc_bonus_cap, discounting_end_time}, use_zsh, Start_Time, End_Time, ...}}}`.
**`evtData.identifier`** declares the bucketing/keying unit — almost always `"user_id"` / `"user id"` (one event keys by `"key"`). This is the A/B unit, not an enumerated user list (see §5b).
 
**Verified invariants:** percentages sum to 100 and exactly one CONTROL_GROUP per config (all sampled rows); `algo` ∈ {MODULUS, MURMURHASH} on wrapped form.
 
### 4d. `meta_data` (inside ML_PLATFORM config_value) — the densest element
**Critical parsing fact:** the outer `config_value` is a Java map dump (not JSON), but the inner `meta_data={...}` value **is valid JSON** (quoted keys, JSON scalars/objects/arrays). To use it:
1. Balanced-brace-extract the substring after `meta_data=` (tracking `{`/`}` depth, ignoring braces inside quoted strings — a naive `meta_data=\{.*\}` regex over-captures trailing map keys like `, a_version=2.0}`).
2. Parse the extracted string as JSON.
Present in 797/832 rows; empty `{}` in only 26. **`meta_data` has no universal key set** — shape is determined by the experiment (`config_identifier`). It generalizes into recurring **archetypes**:
 
| Archetype | Typical `config_identifier`(s) | Representative keys |
|-----------|-------------------------------|---------------------|
| **Empty** | AB-segmentation experiments (Ludo_ZSH_TEST, deals_rummy_*, cb_in_game_quest, us_clj_*) | `{}` — logic carried in `ab_config` |
| **Skill-score (simple)** | *SkillScore* family (Solitaire, WPS, CallBreak, EightBallPool, BlockPuzzle, GinRummy, DealsRummy, BrickBlast) | `DEFAULT_SKILL_SCORE`, `NEW_USER_GAMEPLAY_THRESHOLD`, `NEW_USER_DYNAMIC_SKILL`, `INCREASE_SKILL_VALUE`, `high_skill_users_list[]` |
| **Skill-score (ML model)** | DS_Spades_Skill_Score, Bingo_1002099_Skill_Score | `batch_features[]`, `realtime_features[]`, `combined_features{}`, `calculations{mean,std,coefficient}`, `intercept`; OR per-country `hof_IN/US/BR` skill-bucket + percentile grids (P10…P999) — **the multi-MB blob** |
| **Crash hide/unhide** | Crash_Hiding_US, Crash_Unhiding*, IOS_Ludo_Hiding, Crash_hiding_BR | `threshold_crash_android`, `rummy_threshold`, `action_name`, `resurface_freq`, `config_map{game:id}`, `game_hiding{}`, `campaign_mapping{}`, `ab_split_ratio` |
| **DCB / cashback offers** | New_User_Dcb_D0, Repeat_DCB_Realtime, Login_to_NCPDAU, Opinio_Churn_Offer, COUPON_CASHBACK_PERCENTAGE | `metric_group`, `resurface_freq`, `sinks_percentage`, `min/max_*_deposit/cashback`, `multiplier_dict{bucketN:{1..4}}`, `ltv_percentiles{bucketN}`, `deposit_percentiles{bucketN}`, `threshold_churn` |
| **FTD offer config** | Crash_Unhiding*, nested in Crash_Hiding_US | `ftd_min_deposit`, `ftd_bonus_percentage`, `ftd_bonus_max_amount`, `ftd_to_balance` — each `{bucketN:{ml_test:A/B/C:{1,2,3}}}` |
| **Mission / task sets** | Crash_Unhiding_US, New_User_TFR_GB_Personalisation | `triggerDict{cat:{type:[{name,id}]}}`, `segment_taskset{set:{task_set:{tasks[],set_params{rewards,taskExpiry,giftBoxInfo}}}}` |
| **Lobby / matchmaking maps** | ind_repeat_bc_discounting, points_mm_table_limiting, deals_rummy_lobby_locking | `point_rummy_lobbies{}`, `deals_rummy_lobbies{}`, `pool_rummy_lobbies{}`, `bc_credit_limit`, `*_games_threshold` |
| **Action-flag template** | Game_Initiated_Action, Repeat_DCB_Realtime | `generate_loss_payload`, `loss_action_type`, `won_waiver_enabled`, `s1_trigger_*`, `s2_coupon_*` (template skeletons, values often `""`) |
| **Misc / small** | bingo_loss_refund_us, us_scratch_card, Test_Experiment, Ind_Comp_Data | `games_map{}`, `country_code[]`, `flatCashBackAmount{}`, `expiry_hrs{}` |
 
**Archetype distribution (directional snapshot, by key presence across ML_PLATFORM rows):** skill-score 397 · percentile grids (Bingo/Spades) 306 · bucket dicts 257 · crash hide/unhide 171 · mission/task sets 116 · FTD offer matrices 58 · A/B/C variant dicts 58 · empty 26. *(Relative magnitudes matter more than the exact numbers; re-query for current.)*
 
**Recurring building blocks (cross-archetype):**
- **Bucket dicts:** `{"bucket1":…,…,"bucket10":…}` — user LTV/deposit segments, 1–10.
- **Variant dicts:** `{"ml_test:A":…,"ml_test:B":…,"ml_test:C":…}` — A/B/C test arms.
- **Offer tuples:** arrays like `[1,100,1,"BONUS"]` = [deposit, percentage, max_amount, balance_type].
- **Percentile grids:** `P10…P65`, `P88…P995` mapping skill-bucket index → score threshold.
- **Game IDs:** numeric strings (`1002099`=Bingo Skill, `1000220`=Gin Rummy, `1000295`=Solitaire, `1000235`=Spades, `1000240`=Brick Blast) used as keys in `config_map`, `game_hiding`, `game_name_mapping`.
---
 
---
 
## 4e. `meta_data` Full Schema Reference (compressed)
 
> Resolves the deep `meta_data` enumeration. Method: balanced-brace-extracted the inner `meta_data` from one smallest+largest `config_value` per `config_identifier` (45 distinct), JSON-parsed (0 failures), recursively enumerated key paths with types, then compressed by factoring repeated sub-structures into named shapes. **Representative, not exhaustive** across all 832 rows — rare keys in un-sampled versions may be absent.
 
### Placeholder legend
| Placeholder | Means |
|-------------|-------|
| `{bucketN}` | `bucket1`…`bucket10` — user LTV/deposit segments |
| `{ml_test:X}` | `ml_test:A` / `:B` / `:C` — A/B/C test arms |
| `{numeric_id}` | numeric game or lobby ID used as a key (e.g. `1002099`) |
| `{Pxx}` | percentile keys `P10`…`P999` (skill grids) |
| `{hof_XX}` | `hof_IN` / `hof_US` / `hof_BR` |
| `<a..k>` | quality bands `100+,90-100,80-90,70-80,60-70,50-60,40-50,30-40,20-30,10-20,0-10` (descending) |
 
### Reusable shapes (defined once, referenced as `::ShapeName`)
| Shape | Structure | Notes |
|-------|-----------|-------|
| `BucketDict` | `{ bucket1..bucket10 : <num> }` (value sometimes sub-map `{"1".."4":<num>}`) | LTV/deposit segments |
| `IdMap` | `{ <numeric game/lobby id> : <str> }` | e.g. `{"1002099":"Bingo Skill"}` |
| `QualityBandDict` | `{ <a..k> : <num> }`; often wrapped `{leftovers|variant1|variant2}.<a..k>` | descending quality/percentile bands |
| `QuadrantDict` | `{ non_quad, q1_high, q1_low, q3, q4 : <num> }` | sometimes nested under `<a..k>` |
| `FtdBucketVariantMatrix` | `{ bucketN : { ml_test:A/B/C : { "1","2","3" : <num\|str> } } }` | FTD offer matrices |
| `EntryFeeRewardGrid` | `{ entry_fee:{ <fee>:{ target_config[], reward_multipliers[], min_target_config[] } }, score_offset, skill_config }` | the hof_* skill grid |
| `TaskSet` | `{ <segment>:{ task_setN:{ tasks:[{cat,type,qualification,lobby}], set_params:{ rewards:[{amount,type}], taskExpiry, claimExpiry, hasNextMissionSet, nextMissionSetGiftBoxCount, giftBoxInfo:{upper/lowerLimit,count} } } } }` | mission ladders |
| `VariableTaskSet` | `TaskSet` + per-set `{ min_qualification, complete_multiplier, expiry_multiplier, extra_info{}, rewards[].{percent_reward,max_reward} }` | repeat-mission variant |
| `CalibrationBias` | `{ <game>_bias \| <game>_positive_bias \| <game>_negative_bias : <num> }` | games: rummy/poker/cb/wps/ludo/crash/bingo/draw4/ginrummy/spades/snl/opinio |
| `JourneyConfig` | `{ available_surfacing_lobbies::IdMap, journey_size, offers_journey_size, journeyV2_size, scratch_card_group_size, is_wtm_enabled, wtm_cug_testing_enabled, campaign_mapping{id:[]}, exclusion_campaigns[], exclusion_categories[], dep_buckets{id:BucketDict[]}, gold_cb_per_map{<a..k>:IdMap}, gold_min_dep_threshold_map{id:{cb_per,max_gold}}, game_name_mapping::IdMap, new_ui_map{displayOrder,showPopUp,theme.<weekday>.{...}}, fe_config_mapping{odd/even_configs.<id\|platform>.{insert,remove}.{id:[]}}, game_hiding{id\|platform:[]}, zsh_limiter_mapping{id.{daily,lifetime}_games_mapping}, sweet_coupon_configs{...} }` | US/BR share skeleton; subsets per identifier |
 
**Common scalar/threshold keys** (across DCB/FTD/Mission): `metric_group, action_name, resurface_freq, sinks_percentage, dc_amount, signup_code_dc_amount`; tuners `minimum_min_deposit_amount, maximum_max_cashback_amount, minimum_max_cashback_amount, max_cashback_percentage, min_total_wallet_balance, base_offer_*`; thresholds `threshold_crash[_android], threshold_android_50, rummy_threshold, threshold_churn[_max], gp_lag_threshold[_us]`; percentiles `ltv_percentiles / ltv_percentiles_cash / deposit_percentiles ::BucketDict`; multipliers `multiplier_dict / upsold/downsold_offer_*_dict ::BucketDict`.
 
### Archetypes as compositions
- **Empty** (9 ids) — `meta_data={}`; logic in `ab_config` (open pointer #2).
- **Skill-score (simple)** (12 ids) — flat scalars: `DEFAULT_SKILL_SCORE, NEW_USER_GAMEPLAY_THRESHOLD, NEW_USER_DYNAMIC_SKILL, INCREASE_SKILL_VALUE, DECREASE_SKILL_PERCENT, SKILL_THRESHOLD, ENABLE_USER_LEVEL_CONFIG, Test_FRACTION, high_skill_users_list[]`.
- **Skill-score (ML model)** (DS_Spades_Skill_Score) — `batch_features[], realtime_features[], combined_features{feature:[]}, calculations.<feature>.{mean,std,coefficient}, intercept, NEW_USER_GAMEPLAY_THRESHOLD`.
- **Skill-score (percentile grid)** (Bingo_1002099_Skill_Score, the multi-MB blob) — simple-skill scalars + `{hof_IN|US|BR} ::EntryFeeRewardGrid` + `fraud_enabled_country_codes`. ⚠ `skill_config` is **double-encoded JSON** (JSON string inside the JSON — parse twice to reach the P10–P999 bands).
- **Crash hide/unhide** (3 small ids) — `ab_split_ratio, game_hide_list[], game_name_mapping::IdMap, ludo_fe_data::IdMap, signup_code_dc_amount, br_new_user_journey_configs ::JourneyConfig(subset)`.
- **DCB / cashback offers** (3 ids) — common scalar/threshold keys + `multiplier_dict/ltv_percentiles/ltv_percentiles_cash/upsold/downsold ::BucketDict` + `threshold_churn[_max]`. `COUPON_CASHBACK_PERCENTAGE` adds flat `V1_/V2_{Enable,Percentage,Cashback_Percentage}`.
- **FTD offer config** (2 ids; densest non-skill) — `ftd_min_deposit / ftd_bonus_percentage / ftd_bonus_max_amount / ftd_to_balance ::FtdBucketVariantMatrix`; `ftd_amount_reco{<arm>:[]}`; `ftd_offer_distribution{<arm>:{id:[offer tuples]}}` (arms: ml_test_control/1/2_*, FTD_*_CONTROL/TEST, Game/Platform_Journey_*); `config_map{game:action_id}` (+`config_map_fe_us/_lobby_us::IdMap`); `calibration_bias[_cash|_overall|_overall_us|_reco] ::CalibrationBias`; `opinio_zsh_reward::BucketDict`; common scalars/thresholds; `lowcac_*, hypercasual_*, loss_refund_*, start_churn_dc_credit_config_flag`; `us_new_user_journey_configs ::JourneyConfig`. **Offer tuple** = `[deposit, percentage, max_amount, balance_type]`.
- **Mission / task sets** (4 ids: Crash_Hiding_US, Crash_Unhiding[_US], New_User_TFR_GB_Personalisation) — crash/FTD scalars **+** `segment_taskset / fixed_segment_taskset ::TaskSet`; `variable_segment_taskset ::VariableTaskSet`; `triggerDict.<cat>.<type>[].{name,id}` (cat: rummy/bingo/wps/cb/referral/solitaire; type: gp/gp50/gp100/gmv/us_gp/...); `us_ftd_configs.{positive_signals{},negative_signals{},bucket_mapping.{bucketN}.{base,multiplier[],score_threshold},coupons_map{id:[]},*_channels[] (ios/cash/samsung × high/mid/low),*_channel_value,control_size,max_coupons}`; `us_new_user_journey_configs ::JourneyConfig`; `calibration_bias[_ludo|_ludo_crash] ::CalibrationBias`; `opinio_login_offers[].{cashback,free_trade,max_cashback,bias,bias_v2}`; `login_cash/depositor_model_version`; `tfr_personalisation_{task_allocate_flag, apk_list[]}`; `widget_name/order`; FTD matrices also appear here.
- **Lobby / matchmaking maps** (3 ids) — `<game>_lobbies ::IdMap` (point_rummy/deals_rummy/pool_rummy/bingo/ginrummy/spades/draw4/solitaire/callbreak), `bc_credit_limit, lobby_dividing_factor, gameid_gp_map/games_map/lobby_limit/inc_bonus_cap ::IdMap, gamePlay_limit[_map.{Test_50,Test_100}], sinks_percentage_map.{Test_50,Test_100}, allowed_groups[], offername, expiry_time, points_mm_table_limiting[_v2]_games_threshold`.
- **Action-flag / coupon template** (2 ids: Game_Initiated_Action, Repeat_DCB_Realtime) — win/loss flags (often blank `""`): `generate_loss/win_payload, loss_*/won_*{action_type,sinks_flag,sinks_percentage_inc,waiver_enabled,waiver_percentage}, multiple_credit_flag, cug_user_list[]`. Coupon engine: `{base|replenish|s1|s2}_coupon_cb_per_group / _max_cb_multiplier_group ::QualityBandDict`; `replenish_coupon_multiplier_list / minimum_mdv_list.<a..k>.BucketDict`; `s1_trigger_wb_dict / s1_trigger_wb_pref_lobby_multiplier_dict ::QualityBandDict`; `s2_trigger_wb_dict / s2_*_pref_lobby_multiplier_dict / s2_coupon_pref_lobby_dict_to_mdv_multiplier ::QuadrantDict`; `gold_cb_per_map.<a..k>::IdMap, gold_min_dep_threshold_map{id:{cb_per,max_gold}}, new_ui_map{displayOrder,showPopUp,theme.<weekday>.{base,replenish,s1,s2}}, s1s2_exclude_groups[], use_new_construct, base_coupon_description_list[]`. **`Repeat_DCB_Realtime` wraps the entire coupon engine inside `US_configs{}` and `BR_configs{}`.**
- **Misc / small** (5 ids) — `us_scratch_card`: `country_code[], segmentid[], rewardType.{US,BR}, flatCashBackAmount.{US,BR}, expiry_hrs.{US,BR}, coupon_details.{min_dep_amount,actual_amount,max_cashback_amount,cashback_percentage,action_type,money_type,expiry,starter_pack_size,control_size,coupon_expiry}`. Others: `experiment_name, name, ads.ve, buffer_time, journey_buffer_time, min_bc_amount, loss_streak_config::IdMap, pref_cat_game_id_mapping.cb[], valid_game_ids[]`.
### `meta_data` parsing notes
- **Double-encoded JSON:** `{hof_XX}.skill_config` is a JSON string inside the JSON — `PARSE_JSON` twice.
- **Type instability:** leaves flip `int`↔`float` across versions/markets — always `SAFE_CAST` to FLOAT64.
- **Market nesting varies:** wrapper (`US_configs`/`BR_configs`), leaf-keyed (`.US`/`.BR`), or single-market — check per identifier.
- **Extraction:** single scalar → `REGEXP_EXTRACT` on the raw map; nested → balanced-brace-extract `meta_data` then `PARSE_JSON` (in a sandbox/UDF; MCP blocks `CREATE TEMP FUNCTION`).
## 4f. `config_identifier` — experiment taxonomy (ML_PLATFORM & DATA_STUDIO)
 
> Scope: this taxonomy covers **ML_PLATFORM and DATA_STUDIO** identifiers (experiment/segment names). **ZooKeeper identifiers are znode paths** with a different structure — see §4h. Also recall `config_identifier` is the cross-source tracking key (§1): to follow one config's history, filter by it regardless of source.
 
The ML/DS identifiers are **free-form but tokenized** (`_`/case-separated) and encode, in no fixed order, some of: **game · market · purpose · owner · date · arm**. There is no enforced schema, so classify by token matching, not position.
 
### Naming-convention tokens
| Facet | Tokens seen | Notes |
|-------|-------------|-------|
| **Game** | `bingo`, `solitaire`, `ginrummy`/`gin`, `dealsrummy`/`deals_rummy`, `callbreak`/`cb`, `wps`, `eightballpool`/`8ball`, `blockpuzzle`, `brickblast`, `candymarch`, `ultraludo`/`ultra_ludo`/`ul`, `ludo`, `spades`, `snl` (snakes&ladders), `pool`, `draw4`, `opinio`, `crash`, `master`, `3cf` | ~83/184 name a game; rest are platform-wide. Game IDs also appear numerically (e.g. `1002099`=Bingo, `1000220`=GinRummy, `1000295`=Solitaire, `1000243`=UltraLudo). |
| **Market** | `us`, `br`, `ind`/`in` (as standalone tokens) | 30 US, 32 BR, 5 IN, 1 US/BR; **116 have no market token** (default-India / platform). Match on token boundaries — substring `br`/`us` inside words causes false positives. |
| **Owner** | `sakshi`, `dhana`, `suryanshu`, `romal`, `sourabh`, `nitesh` | Personal-name tokens mark dev/QA throwaway or CUG experiments. |
| **Date** | `12032026`, `20260219`, `03032026`, `24Feb`, `18_May`, `12jun`, `19th_feb` | Mixed formats (DDMMYYYY, YYYYMMDD, DD-Mon). Encodes launch/version date. |
| **Arm** | `control`/`control_group`/`Control`, `test`/`test_group`/`Test_1`/`Test_2`, `not_in_experiment`/`not_in_exp`, `_cug` | Some experiments split one logical test across multiple identifiers (one per arm) rather than using internal groups. |
| **Lifecycle/build** | `live_api`, `relaunch`, `scale`, `_exp`/`_experiment`, `_v2`, `nx`, `L1to20` | `L1to20` / `level_40plus` = level-cohort targeting; `nx` = next-version. |
 
### Purpose distribution (directional snapshot; n_ids / n_rows — re-query for current)
| Purpose | ids | rows | Typical identifiers |
|---------|-----|------|---------------------|
| New-user / Signup journey | 28 | 495 | `us_ginrummy_new_user_signup_*`, `US_Master_Gold_new_user_*`, `*_new_user_cug`, `us_clj_*` |
| Flash offer | 27 | 165 | `Flash_offer_*`, `BR_FLASH_OFFER_*`, `flash_offer_not_in_exp*` (heavy arm-splitting) |
| FE / UI experiment | 23 | 86 | `*_FE_Exp_*`, `*_FE_Reorder_*`, `new_ui_*`, `new_offer_ui_*`, `store_offer_new_UI` |
| Skill-score | 16 | 410 | `*SkillScore*`, `Bingo_1002099_Skill_Score`, `DS_*_Skill_Score` (ML_PLATFORM) |
| Campaign / Journey segment | 11 | 53 | `Solitaire_campaign_*`, `*_L1to20_*`, `campaign_ex_*` |
| Test / Trial / Misc | 11 | 34 | `Test_Experiment`, `ckhgh`, `Ind_Comp_Data`, `Trial_*` |
| Leagues enablement | 10 | 61 | `leagues_enable_{us,br,cash,ios,android}*` (June 2026 rollout) |
| Reinstall journey | 9 | 38 | `Reinstall_Segment_*`, `*_reinstalling_journey_*`, `*reinstall_users` |
| Offer / DCB / Cashback | 7 | 131 | `New_User_Dcb_D0`, `Repeat_DCB_Realtime`, `Opinio_Churn_Offer`, `us_scratch_card`, `bingo_loss_refund_us` |
| Crash / Game hide-unhide | 7 | 148 | `Crash_Hiding_US`, `Crash_Unhiding*`, `IOS_Ludo_Hiding`, `Crash_hiding_BR` |
| CUG test | 6 | 38 | `CUG_Testing_Dhana*`, `*_cug`, `bingo_0_BC_CUG` |
| ZSH segmentation | 6 | 21 | `*_ZSH_*`, `Test_ZSH_Segment_Experiment_*` (the `ab_config` carriers, §4c-i) |
| TFR tickets | 6 | 19 | `TFR_Tickets_Exp*` |
| Store / Shop offer | 4 | 13 | `store_offer_*`, `*_shop_*`, `popup_offers_*` |
| Lobby / Matchmaking | 4 | 11 | `deals_rummy_lobby_locking`, `points_mm_table_limiting`, `ind_repeat_bc_discounting` |
| Daily loot | 2 | 21 | `Daily_loot_level_40plus_*` |
| Level / Balance-based offer | 2 | 11 | `realtime_wal_bal_based_level8_offer`, `level8_offer_realtime` |
| Seasonal / Sale | 1 | 20 | `Thanksgiving_sale_*` |
| In-game quest | 1 | 3 | `cb_in_game_quest` |
| Incent segment | 1 | 2 | `inboxdollars_incent_solitaire_IOS_FTD5_segment` |
 
### Data-quality flags for analysts
- **~48 identifiers (~298 rows) are test/throwaway** — names containing `test`, `trial`, `cug`, owner-names (`sakshi`/`dhana`/`suryanshu`/…), or junk (`ckhgh`). **Exclude these for production experiment analysis.**
- **Arm-splitting:** Flash-offer and some journey experiments use *separate identifiers per arm* (`*_control`, `*_test_group`, `*_not_in_exp`) instead of internal CONTROL/TEST groups — don't treat each as an independent experiment; group by the experiment stem + date.
- **Versioning vs. churn:** high row counts are version churn, not many experiments — `Bingo_1002099_Skill_Score` alone = 348 rows (skill-score retuning), the heaviest. Skill-score (16 ids) and New-user journeys (28 ids) dominate row volume.
- **Active vs. archived:** use `MAX(dt)` per identifier as the recency signal (the table has no explicit active flag; lifecycle state lives in DATA_STUDIO `summary`, §4b-ii).
## 4g. Change-frequency & actor analysis
 
> Figures below are scoped to **dt ≥ 2025-10-01** and were computed **before the ZooKeeper sources were profiled** — the actor lists and churn leaders here reflect **ML_PLATFORM + DATA_STUDIO only**. For ZooKeeper actors/churn see §4h (ZK actors are `changed_by`/`approved_by` emails; ZK churn is dominated by the ephemeral `service-data-integration` namespace). Structural facts hold for all data.
 
### Who/when columns (structural)
- **Actor:** `changed_by` (flat column) — the person or service making the change; for ML_PLATFORM also mirrored in the `config_value` map key `updated_by`. This is the author, not the target audience (see §5b).
- **When:** `dt` (change date, IST) for cadence; `changed_at` for precise timing.
- **Version churn:** count rows per `config_identifier`; for ML_PLATFORM, `config_version` (map `a_version`) is the monotonic counter.
### Instrumentation boundary (critical)
**DATA_STUDIO change logging only begins April 2026** — there are no DATA_STUDIO rows before then. ML_PLATFORM logging runs continuously from 2024 and tapers as DATA_STUDIO ramps. Consequently, in the post-Oct-2025 window, ML_PLATFORM is a thin tail and **DATA_STUDIO dominates from April 2026 on**. A month-over-month "spike" in DATA_STUDIO volume (e.g. the large May–June 2026 counts) reflects this onboarding, **not** a real surge in config activity — do not read it as a behavioural change.
 
### Actors (dt ≥ 2025-10-01)
DATA_STUDIO is driven by an automated `system` actor plus a handful of human owners; ML_PLATFORM by a small set of engineers and one automated service.
 
| Source | Top actors (by changes) | Type |
|--------|-------------------------|------|
| DATA_STUDIO | `system` (≈330) | automated pipeline actor |
| DATA_STUDIO | `sahiljain`, `suryanshu`, `dhanashekhar`, `sakshipathak`, `rafe`, `rameezshaikh@`, `niteshsingh`, `vaibhav` | human owners |
| ML_PLATFORM | `pankajwagh`, `deepitgoel`, `lakhan`, `niteshsingh` | human engineers |
| ML_PLATFORM | `ds_journey_ml.ml_config_store` | automated ML config service |
 
Notes: `system` is the single largest actor and touches the most configs (broad automated updates). Human-owner names also appear as tokens inside `config_identifier` (§4f), linking authorship to experiment ownership. Actor identifiers are inconsistent — some are bare usernames (`sahiljain`), some are emails (`rameezshaikh@mplgaming.com`); the same person may appear both ways, so normalise before aggregating.
 
### Version-churn leaders (dt ≥ 2025-10-01)
High row counts are repeated retuning of one config, not many experiments:
 
| config_identifier | source | versions | span | note |
|-------------------|--------|----------|------|------|
| `Repeat_DCB_Realtime` | ML_PLATFORM | 75 | ~5.5 mo | continuous DCB offer retuning |
| `us_ginrummy_new_user_signup_12032026` | DATA_STUDIO | 66 | ~7 wk | new-user journey iteration |
| `US_Bingo_Gold_NewUser_20260219` | DATA_STUDIO | 60 | ~6 wk | |
| `US_Master_Gold_new_user_20260310` | DATA_STUDIO | 56 | ~7 wk | |
| `solitaire_new_user_cug` | DATA_STUDIO | 48 | ~1 wk | rapid CUG iteration |
| `Gold_Solitaire_US_New_User_Journey_20260119_Exp` | DATA_STUDIO | 42 | ~6 wk | |
| `Ultra_Ludo_New_User_Journey_03032026_live_api` | DATA_STUDIO | 42 | ~3.5 wk | |
 
The churn concentrates in **new-user/signup journeys** (DATA_STUDIO) and **realtime DCB/offer configs** (ML_PLATFORM) — the actively-A/B-tested surfaces. Churn rate varies widely: some configs see dozens of edits in a week (rapid CUG/journey iteration), others a slow trickle over months.
 
### Practical guidance
- For an audit/ops view, aggregate `changed_by` × month off `dt`, normalising username/email duplicates and separating automated (`system`, `ds_journey_ml.ml_config_store`) from human actors.
- Use per-identifier row counts (or `MAX(config_version)` for ML_PLATFORM) as the churn metric; pair with §4b-ii `summary` transitions for the lifecycle dimension.
- Never compare DATA_STUDIO volume across the April-2026 boundary — pre-boundary absence is missing instrumentation, not low activity.
## 4h. ZooKeeper sources (`ZOOKEEPER_PROD`, `ZOOKEEPER_PROD_DE`)
 
The two ZooKeeper sources are **structurally identical** to each other; they differ only by owning division:
- **ZOOKEEPER_PROD** — engineering-service configuration (engineering division).
- **ZOOKEEPER_PROD_DE** — data-engineering-service configuration (DE division).
The division is also visible in `changed_by_profile.roles` (`ZooKeeper-Prod-New-*` vs `ZooKeeper-Prod-DE-*`).
### `config_identifier` = znode path
For ZK, `config_identifier` is a **ZooKeeper znode path**: `/mpl/<service-name>/<...>` (e.g. `/mpl/service-api-gateway/client-config-v2/post-login/US/IOS`, `/mpl/service-data-python/configs/mm/hof-config/1003014/hof-config-ab`). The `/mpl/<service-name>` prefix is the effective **namespace**; the rest is service-defined. Because nearly every path is distinct, ZK drives most of the table's `config_identifier` cardinality. To analyze by service, extract the namespace: `REGEXP_EXTRACT(config_identifier, r'^/(mpl/[^/]+)')`.
 
### `config_value` = znode JSON payload
Valid JSON, but the **top-level schema is per-service** (no shared envelope) — e.g. api-gateway nodes are `{"config":{...}}` client-config trees; data-python/feature-store nodes hold HOF/skill/RTP configs (`hof_configs`, `entry_fee`, percentile grids similar in spirit to the ML skill blobs); fraud-monitoring nodes hold rule maps. Payloads range from ~100 bytes to **~400 KB**. There is no single key inventory; **scope by `config_identifier` (or namespace) before parsing**, then `JSON_EXTRACT`/`PARSE_JSON` the specific node's structure.
 
### Operations & churn (behavioural, snapshot)
- `change_operation` for ZK ∈ {`CREATE`, `UPDATE` (raw `EDIT`), `DELETE`}. **`DELETE` is ZK-only** and dominates the row count — but it is highly concentrated: ~1,740 of the ~1,750 DELETEs are in **`ZOOKEEPER_PROD_DE` / `mpl/service-data-integration`**, an ephemeral/high-churn namespace (near one row per path, ~120-byte payloads — looks like transient job/pipeline markers being created and deleted). Exclude or segregate that namespace when analyzing meaningful config edits.
- The engineering-side `ZOOKEEPER_PROD` is almost entirely `UPDATE`/`CREATE` on persistent config nodes (api-gateway, offers, home-management, data-python, etc.).
### Governance columns (ZK only)
- `changed_by` = actor email; `approved_by` = approver email; `changed_by_profile` = `{email, username, roles[]}`.
- `change_comment` frequently encodes the raise/approve trail in prose, e.g. `... Raised by <x>@mplgaming.com , Approved by <y>@mplgaming.com`.
- Note: on some ZK rows `approved_by` equals `changed_by` (self-approved); on others they differ (separate approver). This doc does not assert a governance rule about when each occurs — treat `approved_by` simply as the approver email as recorded.
### `additional_source_attributes` (ZK envelope)
`{ "jira", "team", "description", "created_on_date" }` — free-text ticket/team metadata; often blank strings with `created_on_date` populated. See §5.
 
 
## 5. `additional_source_attributes` — semi-structured guide
 
Valid JSON for **all rows**, but the key envelope is source-specific — **three shapes**:
 
| source | Keys | Always present? | Notes |
|--------|------|-----------------|-------|
| ZOOKEEPER_PROD / _DE | `jira`, `team`, `description`, `created_on_date` | yes | Ticket/ownership metadata; `jira`/`team`/`description` often empty strings, `created_on_date` populated (UTC date). |
| DATA_STUDIO | `entity_id`, `created_by`, `created_date` | yes (snapshot 952/952) | `entity_id` = `source_record_id`; `created_by`/`created_date` = `changed_by`/`changed_at` in UTC. |
| ML_PLATFORM | `ab_config`, `whitelist`, `meta_data`, `dis_received_timestamp`, `dis_unique_uuid`, `dex_message_id`, `dex_message_key` | no — present when non-null | `dis_*` = DIS ingestion metadata; `dex_*` rare; `ab_config`/`whitelist`/`meta_data` mirror the config. |
 
Extraction: `JSON_VALUE(additional_source_attributes, '$.entity_id')` (DS), `'$.dis_unique_uuid'` (ML), `'$.created_on_date'` (ZK).
 
---
 
## 5b. User-ID availability (which users a config was made live for)
 
**This table does NOT carry a target user ID for whom a config was activated.** The grain is one row per config *change event*; configs are defined at the experiment / segment / country / game level, and the user→config assignment is resolved downstream by the experiment engine — it is not stored here.
 
What user-related data does exist, and what it actually means:
 
| Field | What it is | Coverage | Caveat |
|-------|-----------|----------|--------|
| `changed_by` / map `updated_by` | **Author** of the change (person e.g. `x@mplgaming.com`, or service e.g. `ds_journey_ml.ml_config_store`) | most rows | This is the actor, **not** the target audience. |
| `approved_by`, `changed_by_profile` (ZK only) | Change **approver** email, and actor identity profile `{email,username,roles[]}` | all ZooKeeper rows | Operators/approvers of the change — not end-user audience. |
| `cug_user_list` (in `meta_data`) | Closed-user-group allowlist of numeric user IDs (e.g. `226379241`) the config was scoped to | few ML_PLATFORM rows (`Game_Initiated_Action`) | Closest thing to "users it went live for," but a manual CUG test list — not general targeting. |
| `high_skill_users_list` (in `meta_data`) | Numeric user IDs flagged high-skill for matchmaking | some ML_PLATFORM rows | Mostly empty `[]`; a skill flag, not the activation audience. |
| `whitelist` | Config field names (`V1_Enable`…) or HOF/country segment labels (`hof_IN/US/BR`) | some ML_PLATFORM rows | **Not user IDs.** |
| `additional_source_attributes.dis_unique_uuid` | Ingestion/event UUID | many ML_PLATFORM rows | Event id, not a user. |
| DATA_STUDIO `ab_config` payload `"identifier":"user_id"` | Declares the A/B **bucketing unit** is the user | some rows | Says bucketing is per-user; does **not** enumerate which users landed in which arm. |
 
**Bottom line:** to answer "which users got this config," you need a downstream assignment/exposure table — not this one. The only embedded user IDs here are the `cug_user_list` / `high_skill_users_list` arrays (extractable per config version if CUG/high-skill membership is specifically needed).
 
---
 
## 6. Generalizable rules
 
1. **Branch on `source` first** — it deterministically picks parsing strategy and column population. Four sources: `ZOOKEEPER_PROD`, `ZOOKEEPER_PROD_DE`, `ML_PLATFORM`, `DATA_STUDIO`.
2. **`config_value` is valid JSON for every source except ML_PLATFORM** (which is a Java map dump — use regex / balanced-brace extraction, never `JSON_EXTRACT` on the outer string). ZK JSON is large and per-service; scope by `config_identifier`/namespace before parsing (§4h).
3. **`additional_source_attributes` is always JSON**, but the key envelope is source-specific (three shapes — §5).
4. **Inner `meta_data` is JSON** even though its ML_PLATFORM wrapper is not — extract, then parse.
5. **Several fields duplicate flat columns** (entity_id↔source_record_id, created_by↔changed_by, experiment_name↔config_identifier, a_version↔config_version). Prefer flat columns for filtering/grouping; crack the blob only for fields with no flat equivalent.
6. **`meta_data` schema drifts across `a_version`s** for the same experiment — anchor structural analysis to a specific version or date.
7. **`config_identifier` is the cross-source tracking key** — use it (regardless of source) to assemble a single config's change history; combine with `dt`/`config_version` for ordering.
8. **`approved_by` / `changed_by_profile` are ZooKeeper-only**; do not expect them for ML_PLATFORM or DATA_STUDIO.
9. **Cost:** always filter `source` / `config_type` / `config_identifier` / `dt` before touching a blob; the Bingo/Spades skill blobs and large ZK znode payloads are 100K+ chars each.
---
 
## 7. Resolved deep-dives (formerly open pointers)
 
All items below have been profiled and documented in §4. Retained here as an index with caveats:
 
1. ~~DATA_STUDIO `centralExperimentGroups[]` (677 rows).~~ **RESOLVED** — see §4b-i. Full element schema documented; verified one CONTROL_GROUP per change, percentages sum to exactly 100 (677/677), ~4 groups/change across 68 experiments, and `payload`/`payloadMapping` are double-encoded event-effect definitions (populated in 2,119/2,742 groups).
2. ~~ML_PLATFORM `ab_config` real structure (~31 rows / 9 idents).~~ **RESOLVED** — see §4c-i. Full group schema, two wrapper variants, event vocabulary, and invariants documented; also available as clean JSON in `additional_source_attributes.ab_config`.
3. ~~DATA_STUDIO `summary` diff field (549 rows).~~ **RESOLVED** — see §4b-ii. Grammar is a single `status: "FROM" -> "TO"` transition (no multi-field diffs); full transition matrix and lifecycle graph documented. Status-only — does not capture content edits.
4. ~~`config_identifier` ↔ experiment taxonomy.~~ **RESOLVED** — see §4f. All 184 identifiers classified by game/market/purpose with the naming-convention token grammar; ~48 flagged as test/throwaway, arm-splitting and version-churn patterns documented.
5. ~~Change-frequency / actor analysis.~~ **RESOLVED** — see §4g. Actors, cadence, version-churn leaders documented (scoped to dt ≥ 2025-10-01); flagged the April-2026 DATA_STUDIO instrumentation boundary as a volume artifact, not a behaviour change.
6. ~~Nested `meta_data` sub-structures at scale.~~ **RESOLVED** — see §4e for the full compressed schema (shapes + per-archetype compositions). Caveat: enumeration is representative (45 identifiers × smallest+largest version), not exhaustive across all 832 rows.
> **Tooling note for follow-ups:** the MCP is read-only and rejects `CREATE TEMP FUNCTION`, so JS-UDF balanced-brace parsing must be done by pulling representative rows (one smallest `config_value` per `config_identifier` keeps payloads tiny) into a Python sandbox and parsing there.

---
*Standalone platform-internal reference — not part of the offer funnel; no offer metric or join applies. All counts/distributions here are directional snapshots (~2026-06-30) — re-query for exact current figures.*