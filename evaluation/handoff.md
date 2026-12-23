# Agentic Trading — Live Handoff (V2 Clean Slate baseline)

> **Single entry point for a fresh agent.** The repository's active strategy is
> **V2 Clean Slate `v2.5.0`** (frozen). The pre-V2 (v1) handoff is archived at
> [`docs/archive/HANDOFF-v1-legacy.md`](archive/HANDOFF-v1-legacy.md) — read it only for
> historical context; its playbook, prompts and run artifacts are no longer the baseline.

**Last updated:** 2026-12-23 — v2.3.0 Stage 1+2 PASS; Option 2 control COMPLETE (+$121.05
stressed, 4 trades); retrospective done; v2.4.0 day-1 diagnostic (2026-11-02) = 0 trades on a
70pt/7.2×ATR move due to §2 stop-geometry defect; **v2.5.0 geometry fix + TP 1.0R frozen;
1-day pilot authorized (further days/iterations need user approval)**; Holdout D untouched.

## Read order for a fresh agent

1. `docs/HANDOFF.md` (this file) — where things stand.
2. `docs/v2_clean_slate/STATUS.md` — live resume state (run dirs, per-case results).
3. `docs/v2_clean_slate/playbook.md` — FROZEN v2.5.0 PM playbook.
4. `docs/v2_clean_slate/pre_registration.md` — pass/fail criteria + version history.
5. `docs/agent-desk-protocol.md` — hub-and-spoke topology, subagent spawn/decision contract.
6. `docs/roadmap.md` — deferred work (incl. live Massive macro-news wiring).

Never pass items 3–5 to blind specialists.

## Strategy baseline (frozen)

| Item | Value |
|---|---|
| Strategy | V2 Clean Slate **`v2.5.0`** |
| Playbook | `docs/v2_clean_slate/playbook.md` (FROZEN v2.5.0) |
| Prompts | `docs/v2_clean_slate/prompts/{lead_desk_pm,structure_analyst,macro_analyst,orderflow_analyst}.md` (v2.5.0) |
| Role→profile pin | `scripts/v2_clean_slate/strategy_config.py` (`STRATEGY_VERSION="v2.5.0"`, `structure@v1`, `macro@v2`, `orderflow@v1`) |
| Version history | `docs/v2_clean_slate/CHANGELOG.md` |
| Session window | `us_morning` = **13:00–16:00Z** (= 17:00–20:00 Dubai); M15 wakes; new-entry cutoff **14:30Z**, forced WAIT from **14:45Z**, flatten at session end |
| Entry style | **`MARKET` only** (v2.3.0 — pullback limit entries removed) |
| Macro news | mandatory: `macro@v2` carries scrubbed `macro_news` headlines (7 pruned fields, `HL_####` ids); `--allow-macro-text-in-blind` is a mandatory blind-eval flag (harness fails closed without it) |
| Entry gate / rails / geometry | E1–E5 gate, R1–R3 rails, stop 1.5–2.5×M15 ATR (v2.5.0 anchor precedence + 1.5×ATR floor fallback), TP fixed 1.0R (v2.4.0), M1/M2 management (§3 of playbook) |

### What changed per version (short)

- **v2.0.0** — initial frozen V2 (Option 1: 3-agent + GC orderflow).
- **v2.1.0** — objective arithmetic conviction rubrics for all 3 specialists (no hedging);
  orderflow `key_levels` pinned to CFD-projected XAUUSD prices.
- **v2.2.0** — `macro_analyst` consumes scrubbed `macro_news`; `macro@v2` `keep_fields` prunes
  headlines to `{headline_id, impact, title, summary, currencies, tags, age_seconds}`.
- **v2.3.0** — `MARKET`-only entries: playbook §2 drops pullback `BUY_LIMIT`/`SELL_LIMIT`
  entries and the `<1.8×ATR` + `≤0.5×ATR from reference` MARKET guard; §4 pending-order
  rules kept for legacy orders only; PM prompt requires `order_type: MARKET` with
  `ttl_minutes: null`, `expires_at_ns: null`. Prompt/playbook-only change.
- **v2.4.0** — iteration 1 (exit calibration): fixed take-profit **1.0R** (`entry ± 1.0 ×
  stop_dist`); playbook §2 TP 1.3–1.5R band and structural-target clause removed; PM prompt
  R-math/TP constraint updated. Prompt/playbook-only change.
- **v2.5.0** — stop-geometry fix: playbook §2 primary anchor = buffered
  `structure.metadata.invalidation_sl` (1.5–2.5×ATR); if >2.5×ATR/null use nearest
  losing-side fallback anchors; if none fits use `STOP_FLOOR_FALLBACK` 1.5×ATR floor.
  `structure_analyst` nearest side-filtered `invalidation_sl`/`target_tp`; PM prompt
  stop-building arithmetic. TP stays fixed 1.0R. Prompt/playbook-only change.
- **Harness (no version bump)** — platform-owned **Context Profiles** (slice 7,
  `src/agentic_trading/context_profiles.py`: `project(source, name)` / `get_profile`);
  ad-hoc `scripts/v2_clean_slate/slice_ctx.py` retired; `eval prepare
  --allow-macro-text-in-blind` plumbed to every started blind session and recorded in the
  manifest.

## Delivered code (platform)

| Area | Path |
|---|---|
| Context Profiles catalog + projection + CLI | `src/agentic_trading/context_profiles.py` |
| Massive (Benzinga News) headline adapter + channel-first macro filter | `src/agentic_trading/macro/massive_headlines.py` |
| CLI capture: `trader capture macro-news --source massive` | `src/agentic_trading/cli.py` |
| Massive API key (out-of-band, never in repo) | `~/.config/agentic-trading/massive_api_key` (0600, dir 0700); resolution order: explicit arg → `MASSIVE_API_KEY` env → that file |
| Blindness auditor (optional tool) | `scripts/audit_blind_transcript.py` |

Harness scripts (repo): `scripts/v2_clean_slate/{strategy_config,wake,prep_wake,mk_pm_packet}.py`
(`wake.py`: `advance` / `submit` / `status`; `prep_wake.py`: advance + build 3 packets;
`mk_pm_packet.py`: PM packet with staleness guard).

## Evaluation state (scratch, orchestrator-private)

Scratch root:
`/home/lenin/.gemini/antigravity-cli/brain/609d077f-1266-4803-90c9-301009d0b13e/scratch/`

| Run dir | Strategy | Cases (case→date) | Status |
|---|---|---|---|
| `run_v210_wkb` | v2.1.0 | `v2b_01`–`v2b_05` (12-18, 12-14, 12-16, 12-17, 12-15) | 4/5 done (`v2b_05` incomplete) |
| `run_v210_hc` | v2.1.0 | `v2c_01`–`v2c_04` (12-08, 12-10, 12-01, 12-04) | 4/4 done |
| `run_v220_wkb` | v2.1.0 re-run | 5 Week-B cases | only `v2b_01` done (+$125.52, 2 TP trades); paused 1/9 |
| `run_v220_hc` | v2.1.0 re-run | 4 Holdout-C cases | prepared, 0 run |
| `run_v221_pilot` | **v2.2.0** | `v2b_01` (12-18), 13/13 wakes | **pilot complete** — see below |
| `run_v230_wka` | **v2.3.0** | `v2a_01`–`v2a_05` (11-05, 11-04, 11-02, 11-06, 11-03) | **COMPLETED** — Week A, +$21.30 stressed (3 trades) |
| `run_v230_wkb` | **v2.3.0** | `v2b_01`–`v2b_05` (12-18, 12-14, 12-16, 12-17, 12-15) | **COMPLETED** — Week B, +$72.97 stressed (6 trades) |
| `run_v230_hc` | **v2.3.0** | `v2c_01`–`v2c_04` (12-08, 12-10, 12-01, 12-04) | **COMPLETED** — Holdout C, +$14.85 stressed (2 trades) |
| `run_wkbc_wkb` | v2.0.0 diagnostic | 1 case (`v2b_02`) | superseded, kept for record |

Data stores (reusable, **never `--cleanup-store`**): `../week_b_oos/store` (Week B) and
`../holdout_c_oos/store` (Holdout C). Both carry `store/macro_news/massive/date=YYYY-MM-DD/`
for all 9 eval dates. Broker specs:
`../iter0_baseline_gc/specs.json` (3-digit XAUUSD).

### Completed result — v2.1.0 reference cohort (8/9 cases)

6 trades, 4 TP / 2 SL, **baseline +$230.96** (stress score never computed). `v2b_05`
crashed at step 5 (LLM timeout) and was never resumed.

### Completed result — v2.3.0 Stage 1 + Stage 2 (14 days, `spark-q4-35b2`) — **PASS / PASS**

- **Stage 1 (Weeks B+C, 9 days, stressed):** net **+$87.82**, PF **1.74**, avg R **+0.221**,
  trades **8** (5W/3L), worst DD **$42.53**, 4 positive sessions → **PASS**.
- **Stage 2 (Weeks A+B+C, 14 days, stressed):** net **+$109.12**, PF **1.709**, avg R
  **+0.178**, trades **11**, worst DD **$42.53**, per-week nets Week A +$21.30 / Week B
  +$72.97 / Holdout C +$14.85 (all ≥ −$50) → **PASS**.
- 14/14 cases `COMPLETED` (182 wakes), 11 orders all FILLED, 0 INVALID/BLOCKED.
- Losses: 4 full stop-outs (all −1.0R) + 1 M1-breakeven (v2a_04, 0.00R). Full autopsy in
  the morning report (scratch `MORNING_REPORT.md`) — suggested v2.4.0 directions: macro-vote
  quality (silver-only votes), pre-event proximity gate, bar-ratio entry cap, stop geometry.
- Blindness spot-scan: 368 sweep transcripts, 0 date leaks, 0 forbidden-path mentions.

### Earlier result — v2.2.0 one-day pilot (`run_v221_pilot`, case `v2b_01`)

- 13/13 wakes, 13 decisions (11 WAIT, 2 PROPOSE_ENTRY), **1 trade**, 0 losses, max DD $0.00.
- **Baseline +$2.726 / stressed +$2.386** (2s latency, 100 pts slippage, $7/lot), avg_r +0.079.
- Wake 3 `SELL_LIMIT` 0.05 @ 3651.647 (GC POC) **never filled → expired 14:00Z**;
  wake 5 `SELL_LIMIT` 0.02 @ 3639.644 filled 14:06:36, closed by `EXIT_SESSION_END`
  15:59:59 @ 3638.281 (+0.079R).
- Same-day v2.1.0 `v2b_01` comparison: **+$125.52** (13:30 `MARKET` → TP +1.35R at 13:34:52;
  13:45 `SELL_LIMIT` → TP +1.40R at 14:41:21). The difference was the PM choosing a
  pullback limit at POC in v2.2.0 vs a `MARKET` entry in v2.1.0 (identical specialist
  convictions at every comparable wake; headlines cited `HL_0001`–`HL_0005`).
- Root cause → **v2.3.0 MARKET-only** (validated: all 11 sweep entries filled at the wake quote).

## Next steps (in order)

1. ~~Model switch (user).~~ **DONE 2026-12-22:** endpoint now serves **`spark-q4-35b2`**
   (also the parent/harness model; subagents inherit it). Binding recorded:
   `V2_MODEL=spark-q4-35b2` on every `wake.py` / `mk_pm_packet.py --model-id spark-q4-35b2`
   call; `pre_registration.md` harness line updated. Endpoint config:
   `~/.pi/agent/settings.json` (`litellm.providers.litellm`).
2. ~~Prepare + run the 9-day Stage 1 sweep on v2.3.0~~ **DONE (2026-12-23): Stage 1 PASS**
   (`run_v230_wkb` + `run_v230_hc`). ~~Stage 2 (Week A)~~ **DONE: Stage 2 PASS**
   (`run_v230_wka`; Week A macro news captured for 11-02..06 into
   `iter0_baseline_gc/store/macro_news/massive/`).
3. ~~Option 2 control~~ **DONE (2026-12-23):** `run_o2_wka`/`run_o2_wkb`/`run_o2_hc`,
   +$121.05 stressed, 4 trades (2 TP, 1 M1-positive, 1 small loss), misses trades ≥ 10.
4. **Iteration 1 (v2.4.0, fixed TP 1.0R) day-1 diagnostic (2026-11-02):** 0 trades on a
   70pt/7.2×ATR move — §2 stop geometry blocked valid E1–E5 at 14:00/14:15 (full review:
   `scratch/v2_clean_slate/retro/DAY1_MISS_REVIEW.md`). **Iteration 2 (v2.5.0 geometry
   fix, TP stays 1.0R)** pre-registered; **1-day pilot on 2026-11-02 authorized**. Further
   days / iterations require explicit user approval.
5. **Iteration 2+ queued** (entry-quality fixes, one hypothesis per version): E4
   orderflow-only removal, anti-extension MARKET guard, silver-only macro confirmation,
   stop geometry/anchor precedence, pre-event proximity, M2 cleanup.
6. **Live desk (deferred, `docs/roadmap.md`)**: wire Massive macro news (`news_source:
   massive`) into `live/desk.py` `_build_default_news_fetcher` before live use; new live
   logic requires independent review.

## Hard rules & gotchas

- **Topology:** orchestrator does NOT decide and does NOT record trades. 3 specialist
  subagents (max 3 concurrent) write reports; a **separate PM subagent** decides and submits.
  The platform's `replay-step submit` → `validate_journal_decision_fields` is the only schema
  gate — do not hand-validate reports.
- **Blindness:** never expose real dates, `states/`, `journals/`, `store/`, `manifest.json`,
  `blind-eval.md`, `strategy-research-log.md`, `agent-desk-protocol.md` to specialists/PM.
  A specialist sees only its `packet_<profile>.txt`.
- **Harness defect:** the `read` tool is intercepted (returns `ctx_search` summaries) — read
  packets with bash `sed -n 'A,Bp'` chunks (≈40 lines). Reject reports built from indexed
  chunks rather than the packet.
- **Model ids:** never hard-code — use `V2_MODEL` env / packet PROVENANCE. Subagents inherit
  the harness model.
- **Git:** never `git push` without explicit user approval. Code/logic changes need
  independent subagent review before use/commit; doc-only edits do not.
- **Scoring:** flags as above; never `--cleanup-store` on reusable stores; stale
  `.staging-*.parquet` in a store breaks session start (remove before re-preparing).
- **`eval prepare`** takes ~6–8 min per store (`--skip-mt5-capture`, GC ingest from `.dbn.zst`
  cache, `$0`).
- **Secrets:** never echo the Massive key; it lives at
  `~/.config/agentic-trading/massive_api_key` (0600) via `resolve_api_key()`.
- **Reports/summaries for the PM** must carry all three `AnalystReport` objects verbatim;
  WAIT decisions use `order_type: "MARKET"` (schema default) with null prices/tickets.
- **`wake.py status`** prints `{case, status, step, decisions_recorded, losses}`; session
  status `READY` = awaiting a decision, `COMPLETED` = all wakes done (flatten at session end).
