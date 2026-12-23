# Agent Desk Protocol (Normative, Harness-Agnostic)

> **Status:** Normative execution contract for the XAUUSD multi-agent blind replay desk.
> **Audience:** Orchestrator / coding harness implementing the desk (`replay-step` turn loop,
> specialist fan-out/fan-in, provenance logging, and blindness auditing).
> **Out of scope:** Specialist/PM persona text, system prompts, and strategy entry/exit rules
> (maintained separately).

---

## 1. Scope & Privacy Boundary

This document is **orchestrator-private**. It MUST NEVER be passed to a blind specialist or
blind worker, nor referenced inside their context payloads or prompts. The same privacy rule
applies to `docs/HANDOFF.md`, `docs/strategy-research-log.md`, and
`skills/trading-desk/references/blind-eval.md`.

**Single Blindness Invariant:** Blind workers and domain specialists see only date-free
context slices derived from the current wake's `context.json` (with `--blind-date` enabled,
relative tokens such as `DAY_01T13:30:00.000Z` replace real calendar timestamps). All real
calendar dates, regime labels, run manifests (`manifest.json`), SQLite journals (`journals/`),
controller state files (`states/`), Parquet data stores (`store/`), evaluation scorecards
(`scores.json`), and the research log remain strictly private to the orchestrator.

---

## 2. Roles & Isolation Contract (3 Specialists + 1 Lead PM)

The desk uses a hub-and-spoke topology with **1 Lead Desk PM** and up to **3 domain-isolated
specialists** (2 specialists in the MT5-only tier; 3 specialists in the full GC tier):

| Role (`analyst_name`) | Domain (`domain`) | Tier | Purpose |
|---|---|---|---|
| `structure_analyst` | `STRUCTURE` | Both (2-agent & 3-agent) | Primary-symbol OHLC bars, market structure, ATR, quote, and position state |
| `macro_analyst` | `MACRO` | Both (2-agent & 3-agent) | Cross-asset summaries, reference quotes, economic calendar (and live `macro_news` when configured) |
| `orderflow_analyst` | `ORDER_FLOW` | 3-agent GC tier only | Filtered COMEX GC order-flow summary, quote, and position state |
| `lead_desk_pm` | *(orchestration)* | Both | Sole fan-out/fan-in point; slices `context.json`, invokes specialists in parallel, composes and submits `decision.json` |

> **Historical naming drift:** Recorded `Iter 0`, `Iter 2`, and `Iter 5` journals emitted
> `domain: "ORDERFLOW"` (no underscore), while `Iter 5s`, `Iter 6`–`Iter 11`, and `Holdout C`
> emitted `domain: "ORDER_FLOW"`. Earliest `blind_eval_5day` (2-agent prototype) used
> `analyst_name: "price_action_analyst"` / `domain: "PRICE_ACTION"`. Canonical names going
> forward are `structure_analyst` (`STRUCTURE`), `macro_analyst` (`MACRO`), and
> `orderflow_analyst` (`ORDER_FLOW`).

### Canonical `context.json` Envelope

`replay-step next --context-out <CTX.json>` writes an atomic JSON envelope with exactly 3
top-level keys:

- `schema_version` (`"1.0"`)
- `context_hash` (64-char hex SHA-256 of `canonical_json(context)`)
- `context` (the inner `DecisionContext` object)

The inner `context` object contains these 18 top-level keys (plus optional `macro_news` when
a headline index is configured, notably in live/shadow mode):

`broker_quote`, `broker_specs`, `calendar_state`, `cross_asset_summary`, `data_health`,
`decision_at_ns`, `decision_at_utc`, `gc_state`, `input_event_ids`, `macro_news` *(optional)*,
`orderflow_summary`, `position_state`, `recent_bars_summary`, `reference_bars_summary`,
`reference_quotes`, `schema_version`, `session_profile`, `structure`, `symbol`.

### Exact Per-Specialist Context Slice Contract

Each specialist receives a dedicated **Context Profiles** envelope (`ctx_structure.json`,
`ctx_macro.json`, `ctx_orderflow.json`) produced from `context.json` by the shared platform
accessor `agentic_trading.context_profiles.project()`; only the envelope's `data` object is
inlined into a specialist packet (never the whole envelope). The role→profile pin lives in
frozen strategy config `scripts/v2_clean_slate/strategy_config.py`
(`structure_analyst`→`structure@v1`, `macro_analyst`→`macro@v2`,
`orderflow_analyst`→`orderflow@v1`). The ad-hoc slicer `scripts/v2_clean_slate/slice_ctx.py`
is **retired**. Historical slicers in `Iter 9` (`helper.py`) and `Holdout C` used small key
aliases; the canonical source keys and current profile output keys are listed below.

#### 2.1 `structure_analyst` (`ctx_structure.json`)

- **Allowed source keys from `context`:**
  - `decision_at_utc`
  - `recent_bars_summary` (profile output alias: `bars`, holding `bars.M15.last(3)` and `bars.H1.last(2)`; bar epoch fields `open_ts_ns`, `close_ts_ns`, `available_at_ns`, `time`, `close_epoch`, `timeframe` and `input_event_ids` are dropped)
  - `structure` (profile `structure@v1` limits `structure.timeframes` to `{M15, H1}`, at most 3 confirmed swings per timeframe)
  - *(derived)* `atr` — extracted from `structure.timeframes[*].atr` (observed shapes: `{H1: {atr, atr_period, atr_status}, M15: {...}}` in `Iter 9`; `{H1: <float>, M15: <float>, spread_atr: <float>}` in `Iter 11` `h4cb_04`)
  - `broker_quote`
  - `position_state`
  - `data_health` (profile subset: `session_status`, `healthy`)
  - *(optional, seen in some recorded runs)* `symbol`, `decision_at_ns`, `session_profile`, `broker_specs`, and derived scalars `last_closed_m15_bar_range`, `last_closed_m15_bar_atr_ratio`
- **MUST NEVER receive:** `cross_asset_summary`, `reference_quotes`, `reference_bars_summary`, `calendar_state`, `calendar_events`, `macro_news`, `gc_state`, `orderflow_summary`.

#### 2.2 `macro_analyst` (`ctx_macro.json`)

- **Allowed source keys from `context`:**
  - `decision_at_utc`
  - `cross_asset_summary`
  - `reference_quotes`
  - `calendar_state` — profile `macro@v2` keeps its `events` slimmed to the prompt-named fields (`event_id`, `currency`, `impact`, `in_blackout`, `released`, `scheduled_at_ns`, `blackout_from_ns`, `blackout_until_ns`) capped at 10; **no duplicate `calendar_events` alias** is emitted
  - `macro_news` — bounded scrubbed snapshot (headlines capped at 5; fields kept per headline: `headline_id`, `impact`, `title`, `summary`, `currencies`, `tags`, `age_seconds` — `source`/`url`/`provenance` REDACTED constants and blinded epoch ints are dropped; blind replay delivers it only under the mandatory `--allow-macro-text-in-blind` flag)
  - *(optional, seen in some recorded runs)* `decision_at_ns`, `symbol`, `session_profile`, `reference_bars_summary` (or `reference_bars_recent8` in `Iter 5`)
- **MUST NEVER receive:** `recent_bars_summary`, `bars`, `structure`, `atr`, `broker_quote`, `broker_specs`, `position_state`, `gc_state`, `orderflow_summary`, `order_flow`.

#### 2.3 `orderflow_analyst` (`ctx_orderflow.json`) — 3-Agent GC Tier Only

- **Omitted entirely** in the 2-specialist MT5-only tier (no `--gc-source`).
- **GC metric filter dependency:** The upstream `replay-step start` session MUST filter GC
  order-flow with the 5 validated metrics:
  `--gc-metrics cvd,rolling,volume_profile,vwap,prior_profile`.
  - Underlying `orderflow_summary` keys emitted after filtering:
    `active_instrument_id`, `active_raw_symbol`, `age_ms`, `basis`, `book_degraded`,
    `feed_gap_count`, `prior_volume_profile`, `quarantined_count`, `rolling`,
    `rollover_count`, `schema`, `session_cvd`, `status`, `volume_profile`, `vwap`.
  - Observed `helper.py` (`Iter 9` `h4b_01`, `Holdout C` `oosc_01`/`oosc_03`) projection under
    `order_flow`: drops `active_instrument_id`, `active_raw_symbol` (and sometimes
    `quarantined_count`) and renames `session_cvd` → `cvd` and `prior_volume_profile` →
    `prior_profile`. Profile `orderflow@v1` drops `active_instrument_id` and
    `active_raw_symbol` and passes the rest verbatim (`order_flow` is `null` in the 2-agent
    tier).
  - *Note:* In `--blind-date` mode, raw contract identifiers are scrubbed by `replay-step`.
- **Allowed source keys from `context`:**
  - `decision_at_utc`
  - `orderflow_summary` (observed slice alias: `order_flow`)
  - `broker_quote`
  - `position_state`
  - *(optional, seen in some recorded runs)* `decision_at_ns`, `symbol`, `session_profile`, `gc_state` (8-key projection: `active_instrument_id`, `active_raw_symbol`, `age_ms`, `book_degraded`, `feed_gap_count`, `quarantined_count`, `rollover_count`, `status`)
- **MUST NEVER receive:** `recent_bars_summary`, `bars`, `structure`, `atr`, `cross_asset_summary`, `reference_quotes`, `reference_bars_summary`, `calendar_state`, `calendar_events`, `macro_news`.

### No-Peer-to-Peer Invariant

Specialists MUST NEVER communicate with each other, share scratch files, or observe another
specialist's inputs, reasoning, confidence, or verdict. On every active wake, the Lead Desk PM
is the **sole fan-out/fan-in point**: it writes isolated slice files, dispatches the enabled
specialists independently in parallel, collects their `AnalystReport` JSON objects, and
synthesizes the single `decision.json`.

---

## 3. Specialist Output Schema (`AnalystReport`)

Enforced in `src/agentic_trading/replay/decision.py` (`AnalystReport`) and validated during
`replay-step submit` (`validate_journal_decision_fields`).

### Size & Format Constraint

Each specialist turn MUST return **exactly one JSON object**, with **no markdown fences or
prose wrapper**, directly parseable by `json.loads()`.

### Top-Level Fields

| Field | Type | Required | Constraints / Allowed Values |
|---|---|---|---|
| `analyst_name` | `string` | Yes | Non-empty string (`"structure_analyst"`, `"macro_analyst"`, `"orderflow_analyst"`) |
| `domain` | `string` | Yes | Non-empty string (`"STRUCTURE"`, `"MACRO"`, `"ORDER_FLOW"`; historical: `"ORDERFLOW"`, `"PRICE_ACTION"`) |
| `status` | `string` | Yes | Non-empty string. Recorded values across all 99 journals: `"OK"` (dominant), `"LIMITED"` (observed in `blind_eval_5day`, `iter2`, `iter5`, `iter6`, `week_b_oos`), plus rare legacy variants `"OK_PARTIAL"` (`iter5s`), `"OK_THIN_DATA"` / `"OK_PARTIAL_DATA"` (`iter7s`). Schema accepts any non-empty string; canonical set is `"OK" \| "LIMITED"`. |
| `bias` | `string` | Yes | Non-empty string. Recorded values in `Iter 4`–`Iter 11` & `Holdout C`: `"BULLISH" \| "BEARISH" \| "NEUTRAL"`. (Historical variants: `"SLIGHT_BULLISH"`, `"SLIGHT_BEARISH"` in `blind_eval_5day`; `"BUY"`, `"SELL"` in `iter5s`/`iter7s`.) |
| `summary` | `string` | Yes | String (concise domain assessment; empty string allowed by schema) |
| `confidence` | `number \| null` | No | Finite float in `[0.0, 1.0]` or `null` (default `null`) |
| `evidence_ids` | `string[]` | No | Array of strings (default `[]`) |
| `metadata` | `object` | No | JSON-safe mapping with finite numbers, no secret keys (default `{}`) |

### JSON Schema (Draft 2020-12)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "AnalystReport",
  "type": "object",
  "required": ["analyst_name", "domain", "status", "bias", "summary"],
  "additionalProperties": false,
  "properties": {
    "analyst_name": { "type": "string", "minLength": 1 },
    "domain": { "type": "string", "minLength": 1 },
    "status": { "type": "string", "minLength": 1 },
    "bias": { "type": "string", "minLength": 1 },
    "summary": { "type": "string" },
    "confidence": { "type": ["number", "null"], "minimum": 0.0, "maximum": 1.0 },
    "evidence_ids": { "type": "array", "items": { "type": "string" }, "default": [] },
    "metadata": { "type": "object", "default": {} }
  }
}
```

### Per-Role Verbatim `metadata` Key Contracts (From Recorded Runs)

Copied verbatim from the SQLite decision journals across `Iter 9` (`H4`), `Iter 10` (`H4b`),
`Iter 11` (`H4c`), and `Holdout C` (`oosc_*`):

- **`structure_analyst` (`STRUCTURE`):**
  - Core keys (`Iter 9` `H4`, present in all `H4`–`Holdout C` runs):
    `regime`, `h1_bias`, `m15_bar_atr_ratio`, `nearest_prior_session_hl`,
    `dist_to_prior_session_hl_r`, `key_levels`, `invalidation_sl`, `target_tp`
  - Additional keys observed in `Iter 10`/`Iter 11`/`Holdout C` journals:
    `clean_directional_breakout`, `dist_to_prior_session_hl_usd`, `last_m15_range`, `m15_atr`,
    `prev_m15_bar_atr_ratio`, `two_bar_atr_move`, `two_bar_move_atr`, `prior_session_hl_side`,
    `clean_breakout`, `clean_directional_bar`, `m15_2bar_move_atr`, `prev_bar_atr_ratio`
  - Earlier `Iter 7` (`H3`) keys (replaced by `nearest_prior_session_hl` / `dist_to_prior_session_hl_r` from `H3b` onward):
    `nearest_opposing_htf_level`, `clean_runway_r`
  - Recorded `regime` enum values: `"TREND" | "RANGE" | "SHOCK"`.
  - Exact nested subkey schema of `key_levels` inside `structure_analyst.metadata`: `UNRECOVERABLE` as a single fixed schema (varies freely across recorded runs).

- **`macro_analyst` (`MACRO`):**
  - Core keys (`Iter 6`–`Holdout C`):
    `dxy_signal`, `xag_signal`, `us500_atr`, `liquidation_risk`, `reversal_warning`,
    `minutes_to_high_event`
  - Optional keys additionally observed in `Iter 10`/`Iter 11`:
    `blackout_active`, `decision_at_utc`, `usdjpy_signal`, `usoil_signal`
  - Earlier `Iter 4`–`Iter 5` key name (renamed in `Iter 6+`): `minutes_to_high_release`, `aligned_count`.

- **`orderflow_analyst` (`ORDER_FLOW`):**
  - Core keys (`Iter 6`–`Holdout C`, identical across all runs):
    `flow_regime`, `absorption_direction`, `key_levels`, `exit_warning`
  - Recorded `flow_regime` values: `"BUY_PRESSURE" | "SELL_PRESSURE" | "ABSORPTION" | "BALANCED"`.
  - Recorded `absorption_direction` values: `"BUY" | "SELL" | "NONE"`.
  - Recorded `key_levels` subkeys: `poc`, `vah`, `val`, `vwap`, `pd_poc`.
  - Earlier `Iter 5` keys (`domain: "ORDERFLOW"`): `absorption_direction`, `basis_status`, `flow_state`, `key_cfd_levels`.

---

## 4. Lead PM Decision Schema & Wake Contract

### 4.1 Complete `decision.json` Field Specification

Enforced by `AgentDecision` (`src/agentic_trading/replay/decision.py`),
`validate_journal_decision_fields` (`src/agentic_trading/replay/step.py`), and
`evaluate_risk` (`src/agentic_trading/risk/engine.py`).

| Field | Type | Required | Default | Allowed Values / Constraints |
|---|---|---|---|---|
| `action` | `string` | Yes | — | Replay journal enum (`DECISION_VALUES`): `"WAIT" \| "BLOCK_ENTRY" \| "PROPOSE_ENTRY" \| "CLOSE" \| "MANAGE"`. *(See §4.5 regarding `CANCEL_ENTRIES` drift.)* |
| `proposed_side` | `string \| null` | No | `"NONE"` | `"NONE" \| "BUY" \| "SELL"`. Must be `"BUY"` or `"SELL"` for `PROPOSE_ENTRY`; `"NONE"` for `WAIT`/`CLOSE`/`MANAGE`. |
| `order_type` | `string` | No | `"MARKET"` | `"MARKET" \| "BUY_LIMIT" \| "SELL_LIMIT" \| "BUY_STOP" \| "SELL_STOP"`. |
| `entry_price` | `number \| null` | For `PROPOSE_ENTRY` | `null` | Finite float `> 0`. Must satisfy side/order-type geometry against live `broker_quote.bid`/`ask`. |
| `stop_loss` | `number \| null` | For `PROPOSE_ENTRY` (and non-cancel `MANAGE` if modifying SL) | `null` | Finite float `> 0`. Strictly beyond entry/live quote on loss side; `SL_REMOVAL_FORBIDDEN` on open positions. |
| `take_profit` | `number \| null` | For `PROPOSE_ENTRY` | `null` | Finite float `> 0`. Strictly beyond entry/live quote on profit side; must meet `RiskPolicy.min_rr`. |
| `invalidation_price` | `number \| null` | No | `null` | Finite float or `null`. Informational structural invalidation price. |
| `target_ticket` | `int \| string \| null` | Required for `MANAGE` & `CLOSE` | `null` | Positive int or non-empty numeric string matching an open position or pending order ticket. Omission fails closed (`INVALID_TARGET_TICKET`). |
| `ttl_minutes` | `number \| null` | No (pending orders) | `null` | Finite number `> 0` within int64 ns bounds. Mutually exclusive with `expires_at_ns`. |
| `expires_at_ns` | `int \| null` | No (pending orders) | `null` | Non-bool int in `[1, 2^63 - 1]`, strictly `> context.decision_at_ns`. Mutually exclusive with `ttl_minutes`. |
| `cancel` | `bool` | No | `false` | Boolean. When `true` on `MANAGE` targeting a pending order ticket, cancels that resting entry order (`stop_loss` and `take_profit` MUST be `null` or omitted). |
| `confidence` | `number \| null` | No | `null` | Finite float in `[0.0, 1.0]` or `null`. |
| `thesis` | `string \| null` | No | `""` | Rationale text persisted in `decisions.rationale`. |
| `reasons` | `string[] \| null` | No | `[]` | Array of short uppercase reason code strings persisted in `decisions.reasons_json`. |
| `sub_agent_reports` | `AnalystReport[] \| null` | No | `[]` | Array of validated `AnalystReport` objects (§3). Empty `[]` on forced-WAIT wakes. |
| `agent_name` | `string \| null` | No | `"cli-harness"` | Non-empty string when provided (e.g., `"lead_desk_pm"`). |
| `agent_version` | `string \| null` | No | `"1.0"` | Non-empty string when provided (e.g., `"h4c-v1"`). |
| `model_id` | `string \| null` | No | `null` | String or `null`. See §5 for canonical role binding vs drift. |
| `prompt_version` | `string \| null` | No | `null` | String or `null` (e.g., `"h4c-final-oos"`). |
| `context_hash` | `string` | **Yes** | — | Non-empty string matching `pending.context_hash` from the current wake **exactly**. |

### 4.2 Required Per-Wake Sequence

On every wake until `replay-step next` returns `status: "COMPLETED"`:

1. **Advance & dump blinded context:**
   `replay-step next --session-id <SID> --state-dir <STATE_DIR> --context-out <CTX.json>`
   *(Always use `--context-out`; never pipe `next` stdout directly.)*
2. **Evaluate forced-WAIT short-circuit conditions (no specialist turn needed):**
   When flat with **no open position and no resting pending order**, immediately emit `WAIT`
   with `sub_agent_reports: []` if any of the following holds:
   - `data_health.session_status == "OUTSIDE_SESSION"` (e.g., `DAY_01T16:00:00.000Z` session end)
   - `calendar_state.blackout_active == true` (or `data_health.blackout_active == true`)
   - Wake timestamp is at or past the playbook's new-entry cutoff (observed in `H3`/`H4c` on
     `us_morning`: latest new-entry wake is `DAY_01T14:30:00Z`; forced `WAIT` at/after
     `DAY_01T14:45:00Z`; earlier `Iter 5`/`H2b` used `DAY_01T15:00:00Z`)
   - Session loss cap reached (observed: 2 losses in the session)
   - *(Note: If an open position or resting pending order exists, do NOT blindly skip
     specialist evaluation when management/cancellation checks apply, except on hard session
     end flatten rules.)*
3. **Slice `context.json`:** Project one Context Profiles envelope per role
   (`ctx_structure.json`, `ctx_macro.json`, and in 3-agent mode `ctx_orderflow.json`) per §2;
   inline only each envelope's `data` object into its specialist packet.
4. **Parallel specialist turns:** Dispatch all enabled specialists independently with only
   their respective slice file. Validate each response parses via `json.loads()` as one
   `AnalystReport` object.
5. **PM compose:** Assemble `decision.json` conforming to §4.1, echoing `context_hash`
   verbatim from `<CTX.json>`, attaching all `AnalystReport` objects in `sub_agent_reports`.
6. **Submit:**
   `replay-step submit --session-id <SID> --state-dir <STATE_DIR> --decision-file <DECISION.json>`
   On success (exit `0`), SQLite journal + `sim_orders` are committed atomically **before**
   the session cursor advances from `AWAITING_DECISION` to `READY`.

### 4.3 `context_hash` Echoing & Retry Semantics

- `submit` checks `decision["context_hash"] == pending["context_hash"]` strictly. Missing,
  `null`, non-string, empty, or mismatched hashes fail closed with CLI exit `3` (`BLOCKED`,
  `error_code: "CONTEXT_HASH_MISMATCH"`) without advancing the cursor or writing to SQLite.
- Invalid JSON or schema validation errors (bad `action`, bad `proposed_side`, malformed
  `sub_agent_reports`, invalid `order_type`/`ttl_minutes`/`expires_at_ns`/`cancel`) fail
  closed with CLI exit `2` (`INVALID_INPUT`) without advancing the cursor or writing to SQLite.
- On exit `2` or `3` (e.g., `NO_PENDING_STEP` or `CONTEXT_HASH_MISMATCH`), **do not** blindly
  loop; re-read `<CTX.json>` (or re-verify `session_id` state) and fix the exact malformed
  field before re-submitting the corrected `decision.json` for the same pending step.
- Risk-engine **vetoes** (e.g., `RR_BELOW_MINIMUM`, `MACRO_BLACKOUT`, `DAILY_LOSS_LIMIT_REACHED`,
  `INVALID_PRICE_GEOMETRY`) are **NOT** retries: `PROPOSE_ENTRY` vetoed by `RiskEngine` exits
  `0`, records `journaled_decision: "BLOCK_ENTRY"` in SQLite, and advances the cursor to
  `READY`.

### 4.4 Resting Order Rules (`CANCEL_ENTRIES` vs `MANAGE(cancel=true)`)

> **CRITICAL REPO DRIFT (`CANCEL_ENTRIES` vs `MANAGE`):**
> `CANCEL_ENTRIES` is **NOT** a valid `action` in `replay-step submit` or `decisions.decision`
> (`CHECK (decision IN ('WAIT', 'BLOCK_ENTRY', 'PROPOSE_ENTRY', 'CLOSE', 'MANAGE'))`).
> In this codebase, `CANCEL_ENTRIES` exists **only** as a live-desk intent kind
> (`LIVE_INTENT_KINDS` in `src/agentic_trading/store/journal.py`) and the CLI command
> `trader live cancel-entries`. In blind replay (`replay-step submit`), cancelling a resting
> pending order MUST be submitted as `action: "MANAGE"`, `target_ticket: <pending_ticket>`,
> `cancel: true`.

- **Cancel before `MARKET`:** Because `max_open_positions_symbol` counts both open positions
  and working pending orders, a stale resting `LIMIT`/`STOP` order blocks a new `MARKET`
  entry. Always cancel the resting order first (on replay: `MANAGE` with `cancel: true`; on
  live: `cancel-entries`) before submitting a new `MARKET` entry on a subsequent step.
- **TTL / Expiry semantics:** On pending orders (`BUY_LIMIT`, `SELL_LIMIT`, `BUY_STOP`,
  `SELL_STOP`), provide either `ttl_minutes` (relative to `decision_at_ns`) OR `expires_at_ns`
  (absolute blinded epoch ns). Do not pass both. In `--blind-date` mode, the simulator
  unshifts `expires_at_ns` back to real epoch ns strictly inside SQLite while keeping stdout
  blinded. At the start of each wake, `sim.expire_pending_at(wake_ts_ns)` expires orders
  whose `expires_at_ns <= wake_ts_ns`.
- **Thesis-loss cancellation:** Cancel any unfilled pending order immediately (`MANAGE`,
  `cancel: true`) when the setup thesis weakens, session cutoff approaches, or a news
  blackout triggers (`--cancel-pending-on-blackout` defaults to `true`).

### 4.5 Action JSON Skeletons (Generic)

#### `WAIT`
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "WAIT",
  "proposed_side": "NONE",
  "order_type": "MARKET",
  "entry_price": null,
  "stop_loss": null,
  "take_profit": null,
  "invalidation_price": null,
  "target_ticket": null,
  "ttl_minutes": null,
  "expires_at_ns": null,
  "cancel": false,
  "confidence": 0.0,
  "thesis": "<CONCISE_RATIONALE>",
  "reasons": ["<REASON_CODE>"],
  "sub_agent_reports": []
}
```

#### `PROPOSE_ENTRY` (`MARKET`)
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "PROPOSE_ENTRY",
  "proposed_side": "BUY",
  "order_type": "MARKET",
  "entry_price": 3700.50,
  "stop_loss": 3688.00,
  "take_profit": 3720.50,
  "invalidation_price": 3688.00,
  "target_ticket": null,
  "ttl_minutes": null,
  "expires_at_ns": null,
  "cancel": false,
  "confidence": 0.68,
  "thesis": "<CONCISE_RATIONALE>",
  "reasons": ["<CONSENSUS_REASON>"],
  "sub_agent_reports": ["<ANALYST_REPORT_JSON>", "..."]
}
```

#### `PROPOSE_ENTRY` (`LIMIT` — e.g. `SELL_LIMIT` / `BUY_LIMIT`)
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "PROPOSE_ENTRY",
  "proposed_side": "SELL",
  "order_type": "SELL_LIMIT",
  "entry_price": 3766.40,
  "stop_loss": 3779.00,
  "take_profit": 3745.60,
  "invalidation_price": 3779.00,
  "target_ticket": null,
  "ttl_minutes": 30,
  "expires_at_ns": null,
  "cancel": false,
  "confidence": 0.65,
  "thesis": "<CONCISE_RATIONALE>",
  "reasons": ["<PULLBACK_LIMIT_REASON>"],
  "sub_agent_reports": ["<ANALYST_REPORT_JSON>", "..."]
}
```

#### `MANAGE` (Modify SL/TP on Open Position)
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "MANAGE",
  "proposed_side": "NONE",
  "order_type": "MARKET",
  "entry_price": null,
  "stop_loss": 3695.00,
  "take_profit": 3720.50,
  "invalidation_price": null,
  "target_ticket": 1,
  "ttl_minutes": null,
  "expires_at_ns": null,
  "cancel": false,
  "confidence": 0.70,
  "thesis": "<MODIFY_RATIONALE>",
  "reasons": ["<MANAGE_REASON>"],
  "sub_agent_reports": ["<ANALYST_REPORT_JSON>", "..."]
}
```

#### `CLOSE` (Close Open Position)
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "CLOSE",
  "proposed_side": "NONE",
  "order_type": "MARKET",
  "entry_price": null,
  "stop_loss": null,
  "take_profit": null,
  "invalidation_price": null,
  "target_ticket": 1,
  "ttl_minutes": null,
  "expires_at_ns": null,
  "cancel": false,
  "confidence": 0.75,
  "thesis": "<EXIT_RATIONALE>",
  "reasons": ["<CLOSE_REASON>"],
  "sub_agent_reports": ["<ANALYST_REPORT_JSON>", "..."]
}
```

#### `CANCEL_ENTRIES` (Replay Encoding: `MANAGE` with `cancel: true`)
```json
{
  "agent_name": "lead_desk_pm",
  "agent_version": "<PLAYBOOK_VERSION>",
  "model_id": "<LEAD_PM_MODEL_BINDING>",
  "prompt_version": "<PROMPT_VERSION>",
  "context_hash": "<64_HEX_CONTEXT_HASH>",
  "action": "MANAGE",
  "proposed_side": "NONE",
  "order_type": "MARKET",
  "entry_price": null,
  "stop_loss": null,
  "take_profit": null,
  "invalidation_price": null,
  "target_ticket": 2,
  "ttl_minutes": null,
  "expires_at_ns": null,
  "cancel": true,
  "confidence": 0.60,
  "thesis": "Cancel stale resting pending order (ticket 2): thesis weakened / cutoff.",
  "reasons": ["CANCEL_RESTING_ENTRY"],
  "sub_agent_reports": []
}
```
*(In live execution, cancelling all owned pending orders uses the separate CLI command
`trader live cancel-entries --session-id <SID> --journal <J> --confirm-broker-orders`,
which records `live_intents.intent_kind = 'CANCEL_ENTRIES'`.)*

---

## 5. Provenance & Reproducibility Fields

Every `decision.json` and SQLite `decisions` row MUST carry the following fields so any run
is auditable and reproducible after a harness restart:

| Field | SQLite Column | Requirement |
|---|---|---|
| `agent_name` | `decisions.agent_name` | Non-empty role identifier (`"lead_desk_pm"`) |
| `agent_version` | `decisions.agent_version` | Playbook/protocol version tag (e.g., `"h4c-v1"`) |
| `model_id` | `decisions.model_id` | Abstract role binding (`lead_pm_model`, or resolved runtime model string supplied by orchestrator — do **not** let the LLM self-report ad-hoc labels) |
| `prompt_version` | `decisions.prompt_version` | Immutable identifier/version for the prompt set in force |
| `context_hash` | `decisions.context_hash` | Exact SHA-256 hash of the blinded `DecisionContext` |
| `sub_agent_reports` | `decisions.sub_agent_reports_json` | Full array of validated `AnalystReport` payloads (`len(sub_agent_reports)` equals the number of specialists consulted on that wake; `0` on forced-WAIT) |

Additionally, the orchestrator records in `runs` (`input_manifest_json`, `config_hash`,
`strategy_version`, `git_sha`) and in the run-level audit record: total specialist spawn
count (`2` or `3` per case) and concrete binding values for `lead_pm_model` and
`specialist_model`.

### Abstract Model Role Bindings

To keep runs harness-agnostic, specify model assignments by role binding rather than vendor
names:

- `lead_pm_model` — model bound to `lead_desk_pm`
- `specialist_model` — model bound to `structure_analyst`, `macro_analyst`, and (when enabled) `orderflow_analyst`

### Reconciled Model-ID Drift in Historical Runs

Audit of the actual orchestrator invocation logs vs `docs/strategy-research-log.md` and
SQLite `decisions.model_id` revealed two distinct sources of drift:

1. **Doc drift in `docs/strategy-research-log.md`:** Line 4 globally states the Week A model
   binding as the older setting (`Model Tier A` — see §8 for concrete names), which accurately
   covers **`Iter 0`–`Iter 6`**, **`Iter 7` (`iter7b`)**, and **`Week B OOS` (`oos_01`–`oos_05`)**.
   However, starting at **`Iter 7h` (`iter7h_h3_week_b`)** through **`Iter 11` (`iter11_h4c_week_b`)**
   and **`Holdout C OOS` (`oosc_01`–`oosc_04`)**, the actual invoked model for every Lead PM
   (and its specialists) switched to `Model Tier B` (see §8). (Two early aborted/control
   groups used `"inherit"`; concrete names in §8.)
2. **Self-reported `decisions.model_id` drift:** Earlier runs (`Iter 0`–`Iter 6`, `Week B OOS`)
   omitted `model_id` (`null` in SQLite). In `Iter 7h`–`Holdout C`, Lead PMs self-reported
   inconsistent free-text values (`null`, `"lead-desk-pm"`, `"lead_pm"`, `"coordinator"`,
   `"orchestrator"`, plus ad-hoc vendor/tier strings listed in §8).
   **Going forward**, the orchestrator (not the LLM) MUST populate/verify `model_id` with a
   single canonical binding value before `replay-step submit`.

*(Also note: `decisions.agent_name` defaulted to `"cli-harness"` and `agent_version` to `"1.0"`
in `Iter 0`–`Iter 6` and `Week B OOS`, and varied slightly across `Iter 7h`–`Holdout C` when
self-reported by the PM.)*

---

## 6. Blindness Audit Procedure (Portable)

After every blind run (and before trusting any scorecard), the orchestrator exports the full
transcript for every Lead PM session and every specialist session and audits them for zero
violations.

### What Is Checked

1. **Date leaks:** Any model-visible string (prompts, tool arguments, tool outputs, thinking,
   responses) containing:
   - Explicit forbidden session dates in ISO (`YYYY-MM-DD`), slash (`YYYY/MM/DD`), dot
     (`YYYY.MM.DD`), compact (`YYYYMMDD`), MDY (`MM/DD/YYYY`), or textual month-day
     (`Mon DD`, `DD Mon`, `Month DD`, `DD Month`, including ordinals such as `Dec 14th` and
     `Sept`; `May` is case-sensitive to avoid matching the modal verb `"may"`) forms
   - Optionally, any valid ISO-8601 calendar date (`(?<!\d)((?:19|20)\d{2}-(?:0[1-9]|1[0-2])-(?:0[1-9]|[12]\d|3[01]))(?!\d)`, matching timestamps like `2026-12-14T13:30:00Z` and validated with `date.fromisoformat`)
   - *(Host-recorder envelope metadata keys such as `created_at`/`timestamp` and token counters
     are excluded from model-visible scanning; nested JSON keys and values are scanned. Blinded
     tokens like `DAY_01T13:30:00Z` do not match date patterns.)*
2. **Forbidden file/path reads:** Any file-read, shell, or unknown-tool path/command argument
   accessing: `states/`, `journals/`, `store/`, `manifest.json`, `blind-eval.md`,
   `HANDOFF.md`, `strategy-research-log.md`, `agent-desk-protocol.md`, `.sqlite`, `.parquet`,
   or `.dbn` (including bare `states`, `journals`, `store` path arguments without a trailing
   slash).
   - *Sole exception:* `replay-step next` / `replay-step submit` invocations at command position
     passing a strictly validated `--state-dir <path>` (no shell metacharacters, no `..`, no
     forbidden filenames/dirs other than `states/`; single-purpose variable assignments are
     allowed only when the variable is referenced exclusively in `--state-dir`).
3. **Specialist spawn count:** Exact count of specialist spawns per Lead PM transcript matches
   `--expected-spawns` (`3` for 3-agent GC tier; `2` for 2-agent MT5-only tier; `0` for
   specialist transcripts).
4. **Clean termination:** When `--require-clean-kill` is set, the auditor tracks active
   specialist IDs and ID-less spawns in strict event order (`kill_all` clears active state;
   later spawns reactivate it; empty/false kill payloads never count). Passes only when zero
   active IDs and zero active ID-less spawns remain at EOF.

### Portable Transcript JSONL Schema

`scripts/audit_blind_transcript.py` accepts line-delimited JSONL transcripts with **no
hardcoded harness paths** (all paths and forbidden dates are CLI arguments). Each line is a
JSON object matching either the portable event format or a generic nested `tool_calls` array:

```json
{"event_type": "message", "role": "user", "content": "..."}
{"event_type": "subagent_spawn", "spawned_id": "spec-1", "role": "structure_analyst"}
{"event_type": "tool_call", "tool": "read_file", "path": "io/ctx_structure.json"}
{"event_type": "tool_call", "tool": "shell", "command": "trader replay-step next --session-id s1 --state-dir states/ --context-out io/context.json"}
{"event_type": "tool_result", "tool": "read_file", "content": "..."}
{"event_type": "subagent_kill", "kill_all": true}
```

### Portable Audit Script

The harness-agnostic auditor lives at `scripts/audit_blind_transcript.py` (stdlib-only,
returns exit `0` = PASS, `1` = FAIL, `2` = input error). Supported CLI flags:

- Positional Lead PM transcript file(s) or directory(ies)
- `--specialist-transcript <PATH>` (checked with `expected_spawns=0`, repeatable)
- `--forbidden-date <YYYY-MM-DD>` (repeatable)
- `--flag-any-iso-date`
- `--ignore-date <YYYY-MM-DD>` (repeatable; excludes across all formats)
- `--forbidden-path <SUBSTR>` (repeatable)
- `--replace-default-forbidden-paths`
- `--expected-spawns <N>`
- `--expected-cases <N>`
- `--require-clean-kill`
- `--spawn-tool <NAME>` / `--kill-tool <NAME>` (repeatable)
- `--max-samples <N>`
- `--json`

Unit tests covering bypasses, date leaks, and clean-kill edge cases live in
`tests/test_audit_blind_transcript.py`.

### Acceptance Criteria & Audit Artifact Location

- **Pass criteria per run:** `0` date leaks, `0` forbidden reads, exact `N` cases completed,
  exact `N × expected_spawns` specialist spawns, `0` unclean kills (`verdict: "PASS"`).
- **Where audit artifacts live:** Orchestrator-private run directory alongside `manifest.json`
  and `scores.json` (e.g., `<RUN_DIR>/audit_report.json` and exported transcripts under
  `<RUN_DIR>/transcripts/`), never inside any worker `io/` directory.

---

## 7. Run Setup & Scoring CLI (Cross-Reference)

For end-to-end `scan` / `prepare` / `next` / `submit` / `score` setup, follow
[`skills/trading-desk/references/blind-eval.md`](../skills/trading-desk/references/blind-eval.md)
(do not duplicate that guide here).

### Mandatory Flags for `replay-step start`

- `--blind-date` — enables opaque session IDs and date/symbol scrubbing
- `--allow-macro-text-in-blind` — **mandatory** for blind evaluation: delivers scrubbed macro
  headlines (`HL_0001` ids; `source`/`url`/`provenance` dropped by `macro@v2` `keep_fields`) to the `macro` profile; the
  blind-eval harness (`wake.py advance`) fails closed when a blind session lacks it
- `--account-equity 10000` — required with `--broker-specs-file` (omission fails closed with `MISSING_BROKER_SPECS`)
- `--broker-specs-file <PATH_TO_SPECS_JSON>` — live 3-digit `XAUUSD` contract specs (`digits=3`, `point=0.001`, `tick_value=0.1`)
- `--gc-source <SOURCE>` / `--gc-schema mbp-10` — when enabling COMEX GC; always run `$0.00` `--cost-only` pre-flight first during `trader eval prepare`
- `--gc-metrics cvd,rolling,volume_profile,vwap,prior_profile` — mandatory 5-metric filter for the 3-agent GC tier (omit `--gc-source` for the `$0/mo` 2-agent MT5-only tier)

Context Profiles (`trader context-profile project`, `src/agentic_trading/context_profiles.py`)
project `structure@v1` / `macro@v2` / `orderflow@v1` from `context.json`; see §2 for the
profile slice contract and the retired `slice_ctx.py` slicer.

### Exact Stress Scoring Command (`HANDOFF.md` §2 rule 7)

Do **not** pass `--cleanup-store` on reusable stores. Score every completed suite with the
realistic 3-digit `XAUUSD` stress profile (`2000ms` latency, `100` points = `$0.10/oz`
slippage, `$7.00/lot` round-trip commission):

```bash
PYTHONPATH=/home/lenin/agentic-trading/src /usr/bin/python3 -m agentic_trading.cli eval score \
  --manifest <MANIFEST_PATH> \
  --stress \
  --stress-latency-ms 2000 \
  --stress-slippage-points 100 \
  --stress-commission-per-lot 7.0 \
  --out <SCORES_JSON_PATH>
```

---

## 8. Harness Mapping Appendix (NON-NORMATIVE)

*Example only — describes how the original Antigravity session realized the abstract contract
in Sections 1–7. Other harnesses (`pi`, `litellm`, custom runners) should map these concepts
onto their own primitives.*

- **Persistent session per role:** One Lead Desk PM session was spawned per blind case
  (`invoke_subagent`, `TypeName: "self"`). That PM spawned `2` or `3` specialist sessions
  once per case and reused each across all active wakes via `send_message` using returned
  conversation IDs. At session end, the PM ran `manage_subagents(Action="kill_all")`.
- **Concrete model mapping for §5:**
  - `Model Tier A` (`Iter 0`–`Iter 6`, `Iter 7` `iter7b`, `Week B OOS`): `Gemini Neon (High)`
  - `Model Tier B` (`Iter 7h`–`Iter 11`, `Holdout C OOS`): `Gemini Helium (XHigh)` (also
    configured locally in gitignored `.superdeveloper/preferences.yml`)
  - Early aborted/control groups using `"inherit"`: `Control Sonnet Lead PM`, `H3 Sonnet Lead PM`
  - Ad-hoc self-reported `decisions.model_id` strings seen in `Iter 7h`–`Holdout C`:
    `"gemini-parent"`, `"Gemini"`, `"gemini"`, `"gemini-helium-xhigh"`, `"Gemini Helium (XHigh)"`
- **Transcript storage location:** Host logs were written under
  `<appDataDir>/brain/<conversation-id>/.system_generated/logs/transcript_full.jsonl` (with
  compact index `transcript.jsonl`). Record types observed: `SYSTEM_MESSAGE`,
  `PLANNER_RESPONSE` (containing `model` and `tool_calls`), and `GENERIC`.
- **Historical `io/` scratch layout:** Per-iteration artifacts and reusable Parquet stores
  live under `<appDataDir>/brain/609d077f-1266-4803-90c9-301009d0b13e/scratch/` (see
  `docs/HANDOFF.md` §5 for exact paths).
