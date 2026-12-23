# V2 Clean Slate — Live Resume Status (orchestrator-private)

> Fresh-context resume note. If you are a new orchestrator agent reading only the repo:
> read `docs/HANDOFF.md` → this file → `docs/v2_clean_slate/playbook.md` (FROZEN v2.5.0) →
> `docs/v2_clean_slate/pre_registration.md` → `docs/agent-desk-protocol.md`.
> Never pass any of these to blind specialists.

**Last updated:** 2026-12-23 — v2.3.0 Stage 1+2 PASS; Option 2 COMPLETE (+$121.05 stressed,
4 trades); v2.4.0 day-1 diagnostic = 0 trades on a 70pt/7.2×ATR move (§2 stop-geometry
defect); **v2.5.0 geometry fix + TP 1.0R; 1-day pilot authorized** (further days/iterations
need user approval); Holdout D untouched.

## Current state in one paragraph

Frozen strategy is **`v2.5.0`** (playbook + prompts in `docs/v2_clean_slate/`; pin in
`scripts/v2_clean_slate/strategy_config.py`: `STRATEGY_VERSION="v2.5.0"`, role→profile
`structure@v1`, `macro@v2`, `orderflow@v1`). Context Profiles (slice 7) are platform-owned and
live in `src/agentic_trading/context_profiles.py`; the ad-hoc `slice_ctx.py` slicer is
retired. The macro-news mandate is satisfied for evaluation: Massive (Benzinga News) capture
(`src/agentic_trading/macro/massive_headlines.py`, `trader capture macro-news --source
massive`) into the `macro_news` Parquet store, 9 eval-date partitions backfilled in both stores, `macro_analyst` v2.2.0+ consumes
scrubbed headlines, `--allow-macro-text-in-blind` is mandatory on blind sessions; the macro
profile keeps the prompt-named calendar-event fields under `calendar_state` and emits no duplicate `calendar_events` alias. The live
desk is **not** yet wired to Massive (`news_source: massive` deferred in `docs/roadmap.md`).

**Topology (user-directed, harness-native).** The orchestrating agent does NOT decide and
does NOT record trades. Per active wake:

1. `prep_wake.py --run-dir RD --case CID` — advance (`wake.py advance` loops forced-WAIT
   wakes and stops at the next ACTIVE wake), project the 3 Context Profile slices, write
   `packet_<profile>.txt` per specialist.
2. Dispatch **3 specialist subagents** (max 3 concurrent); each reads only its packet and
   writes `rep_<profile>.json`.
3. `mk_pm_packet.py --run-dir RD --case CID --model-id <MODEL>` — build the PM packet from
   the *fresh* reports (staleness guard).
4. Dispatch a **separate PM subagent** that decides, writes `pm_decision.json` (provenance +
   all three `AnalystReport` objects), and runs the packet's `wake.py submit` itself.
5. Orchestrator does read-only verification only (`wake.py status`).

The platform's `replay-step submit` → `validate_journal_decision_fields` →
`AnalystReport.from_dict` is the **only** schema gate. Do not hand-validate reports.

**Known harness defect:** context-mode intercepts large tool output and returns `ctx_search`
summaries instead of file content, so specialists must read packets with bash `sed -n 'A,Bp'`
chunks (~40 lines), never the `read` tool. Reject and re-dispatch a report built from indexed
chunks instead of the packet.

## Frozen artifacts (do not edit without a version bump)

| Artifact | Path |
|---|---|
| Playbook v2.5.0 | `docs/v2_clean_slate/playbook.md` |
| Pre-registration + criteria + version history | `docs/v2_clean_slate/pre_registration.md` |
| Specialist + PM prompts (v2.5.0) | `docs/v2_clean_slate/prompts/*.md` |
| Version history (CHANGELOG) | `docs/v2_clean_slate/CHANGELOG.md` |
| Harness-agnostic desk protocol | `docs/agent-desk-protocol.md` |
| Strategy pin (role→profile) | `scripts/v2_clean_slate/strategy_config.py` |

## Harness scripts (repo)

| Script | Purpose |
|---|---|
| `scripts/v2_clean_slate/strategy_config.py` | `STRATEGY_VERSION="v2.5.0"` + role→Context-Profile pin |
| `scripts/v2_clean_slate/wake.py` | `advance` (next + forced-WAIT + Context Profiles projection + brief) / `submit` / `status`; fails closed without `--allow-macro-text-in-blind` on blind sessions |
| `scripts/v2_clean_slate/prep_wake.py` | advance one case to its next ACTIVE wake + build the 3 specialist packets from each profile envelope's `data` |
| `scripts/v2_clean_slate/mk_pm_packet.py` | build the PM packet (prompt + playbook + brief + fresh reports + provenance + submit command); staleness guard |
| `scripts/audit_blind_transcript.py` | optional portable blindness auditor (PASS/FAIL, spawns, clean-kill) |

## Run data (scratch, orchestrator-private)

Root: `/home/lenin/.gemini/antigravity-cli/brain/609d077f-1266-4803-90c9-301009d0b13e/scratch/v2_clean_slate/`
Stores: `../week_b_oos/store`, `../holdout_c_oos/store`; broker specs `../iter0_baseline_gc/specs.json`.

| Run dir | Strategy | Cases → dates | Status |
|---|---|---|---|
| `run_v210_wkb` | v2.1.0 | `v2b_01`=12-18, `v2b_02`=12-14, `v2b_03`=12-16, `v2b_04`=12-17, `v2b_05`=12-15 | 4/5 done (`v2b_05` incomplete) |
| `run_v210_hc` | v2.1.0 | `v2c_01`=12-08, `v2c_02`=12-10, `v2c_03`=12-01, `v2c_04`=12-04 | 4/4 done |
| `run_v220_wkb` | v2.1.0 re-run | 5 Week-B cases | only `v2b_01` done (+$125.52, 2 TP); paused 1/9 |
| `run_v220_hc` | v2.1.0 re-run | 4 Holdout-C cases | prepared, 0 run |
| `run_v221_pilot` | **v2.2.0** | `v2b_01` (12-18) | pilot complete |
| `run_v230_wka` | **v2.3.0** | `v2a_01`–`v2a_05` (11-05, 11-04, 11-02, 11-06, 11-03) | **COMPLETED** — +$21.30 stressed, 3 trades |
| `run_v230_wkb` | **v2.3.0** | `v2b_01`–`v2b_05` (12-18, 12-14, 12-16, 12-17, 12-15) | **COMPLETED** — +$72.97 stressed, 6 trades |
| `run_v230_hc` | **v2.3.0** | `v2c_01`–`v2c_04` (12-08, 12-10, 12-01, 12-04) | **COMPLETED** — +$14.85 stressed, 2 trades |
| `run_wkbc_wkb` | v2.0.0 diagnostic | `v2b_02` only | superseded |

### Results

| Cohort | Trades | Stressed net | PF | avg R |
|---|---|---|---|---|
| v2.3.0 Stage 1 (Weeks B+C) | 8 | **+$87.82** | 1.74 | +0.221 |
| v2.3.0 Week A (Stage 2 add-on) | 3 | **+$21.30** | 1.59 | +0.064 |
| **v2.3.0 14-day (A+B+C) — Stage 2** | **11** | **+$109.12** | **1.709** | **+0.178** |

Worst session DD $42.53; per-week nets Week A +$21.30 / Week B +$72.97 / Holdout C +$14.85 (all ≥ −$50).
Losses: 4 full stop-outs (−1.0R each) + 1 M1-breakeven (v2a_04, 0.00R). Full autopsy: scratch `MORNING_REPORT.md`.

## Exact next steps

1. ~~Option 2 control~~ **DONE (2026-12-23):** `run_o2_wka`/`wkb`/`hc`, +$121.05 stressed,
   4 trades (2 TP, 1 M1-positive, 1 small loss), misses trades ≥ 10.
2. **v2.4.0 day-1 diagnostic (2026-11-02):** 0 trades on 70pt/7.2×ATR move — §2 geometry
   defect; full review `scratch/v2_clean_slate/retro/DAY1_MISS_REVIEW.md`.
   **Iteration 2 = v2.5.0 geometry fix (TP stays 1.0R)** pre-registered; **1-day pilot on
   2026-11-02 authorized**. Further days/iterations require user approval.
3. **Champion selection** (higher 14-day stressed net; tie → 3-Agent+GC) → **Holdout D**
   single untouched shot (still unspent).
4. **Iteration 2+ queued** (one hypothesis per version): E4 orderflow-only removal,
   anti-extension MARKET guard, silver-only macro confirmation, stop geometry/anchor
   precedence, pre-event proximity, M2 cleanup.
5. Before live: wire Massive macro news into `live/desk.py`
   (`_build_default_news_fetcher` → `news_source: massive`) — deferred, `docs/roadmap.md`;
   new live logic needs independent review.

## Known constraints / gotchas

- Session window `us_morning` = 13:00–16:00Z (17:00–20:00 Dubai); no new entries at/after
  14:30Z; forced WAIT from 14:45Z (only while FLAT with no pending order); flatten at
  session end.
- Scoring flags as above; never `--cleanup-store` on reusable stores; stale
  `.staging-*.parquet` breaks session start.
- `eval prepare` takes ~6–8 min per store (`--skip-mt5-capture`, GC ingest from `.dbn.zst`
  cache, `$0`).
- `replay-step next` returns exit 3 `DECISION_PENDING` if a decision was not submitted;
  `wake.py advance` handles this.
- 2-agent tier omits `orderflow_analyst`; forced-WAIT rails unchanged.
- Model/provider: `~/.pi/agent/settings.json` → `litellm.providers.litellm` (`baseUrl`,
  `apiKey`); model id via env `V2_MODEL`.
- Massive API key: `~/.config/agentic-trading/massive_api_key` (0600); never echo it.
- Git: never `git push` without explicit user approval; code changes need independent
  subagent review before use/commit.
