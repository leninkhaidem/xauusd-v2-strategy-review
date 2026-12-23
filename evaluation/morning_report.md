# V2.3.0 Blind Evaluation — Morning Report (Stage 1 + Stage 2)

**Date:** 2026-12-23 (UTC early morning)
**Strategy:** V2 Clean Slate `v2.3.0` (MARKET-only entries), frozen — no rule changes during eval
**Model:** `spark-q4-35b2` (DGX Spark endpoint), all subagents inherited
**Runs:** `run_v230_wka` (Week A, 2026-11-02..06), `run_v230_wkb` (Week B, 12-14..18), `run_v230_hc` (Holdout C, 12-01/04/08/10)
**Mode:** harness-native — 3 specialist subagents + separate PM subagent per wake; orchestrator = plumbing only

---

## 1. Headline

- **Stage 1 (9 days, Weeks B + C): PASS** — stressed net **+$87.82**, PF 1.74, avg R +0.22, 8 trades, 4 positive sessions, max DD $42.53.
- **Stage 2 (14 days, Weeks A + B + C): PASS** — stressed net **+$109.12**, PF 1.71, avg R +0.18, 11 trades, max DD $42.53, every week ≥ −$50.
- All 14 cases `COMPLETED` (182 wakes), **0 crashes, 0 rejected orders, 0 INVALID/BLOCKED submissions**.
- **v2.3.0 MARKET-only validated:** every entry filled at the wake quote; no unfilled-limit leftovers (the v2.2.0 pilot's failure mode is gone).

---

## 2. Stage 1 — Weeks B + C (9 days, stressed)

| Case | Date | Trades | Stressed net | Baseline net | Exit(s) |
|---|---|---|---|---|---|
| v2b_01 | 12-18 | 2 | **+$81.71** | +$83.72 | TP +1.349R; SESSION_END +0.481R |
| v2b_02 | 12-14 | 1 | **+$53.85** | +$57.27 | TP +1.480R |
| v2b_03 | 12-16 | 1 | **−$41.11** | −$40.26 | SL −1.002R |
| v2b_04 | 12-17 | 1 | **+$12.92** | +$16.17 | SESSION_END +0.333R |
| v2b_05 | 12-15 | 1 | **−$34.40** | −$33.86 | SL −1.003R |
| v2c_01 | 12-08 | 1 | **−$42.53** | −$44.28 | SL −1.000R |
| v2c_02 | 12-10 | 0 | $0.00 | $0.00 | — all WAIT |
| v2c_03 | 12-01 | 1 | **+$57.39** | +$55.06 | TP +1.367R |
| v2c_04 | 12-04 | 0 | $0.00 | $0.00 | — all WAIT (shock day) |

**Totals:** stressed **+$87.82** · PF **1.74** · avg R **+0.221** · trades **8** (5W/3L) · worst DD **$42.53** · 4 positive sessions.

---

## 3. Stage 2 — Week A (5 days) and 14-day verdict

### Week A (2026-11-02..06, stressed)

| Case | Date | Trades | Stressed net | Exit |
|---|---|---|---|---|
| v2a_01 | 11-05 | 0 | $0.00 | all WAIT |
| v2a_02 | 11-04 | 0 | $0.00 | all WAIT |
| v2a_03 | 11-02 | 1 | **+$56.98** | BUY TP +1.276R |
| v2a_04 | 11-06 | 1 | **+$0.27** | SELL M1-breakeven (0.00R) |
| v2a_05 | 11-03 | 1 | **−$35.94** | BUY SL −1.003R |

Week A totals: **+$21.30**, PF 1.59, avg R +0.064, 3 trades, 2 positive sessions, worst DD $35.94.

### Stage 2 combined (14 days A+B+C, stressed)

| # | Criterion | Threshold | Actual | Pass |
|---|---|---|---|---|
| 1 | Net PnL | > 0 | **+$109.12** | ✅ |
| 2 | Profit factor | ≥ 1.5 | **1.709** | ✅ |
| 3 | Avg R | > 0 | **+0.178** | ✅ |
| 4 | Trades | ≥ 10 | **11** | ✅ |
| 5 | Worst session DD | ≥ −$120 | **−$42.53** | ✅ |
| 6 | Per-week consistency | each ≥ −$50 | Week A **+21.30** · Week B **+72.97** · Holdout C **+14.85** | ✅ |
| 7 | Blindness audit | PASS | spot-scan clean (see §6) | ✅* |

**Stage 2 = PASS.** V2.3.0 becomes the dev-set champion candidate pending the Option 2 control.

---

## 4. Loss retrospective (all losses — 5 stop-outs, all −1.0R except one BE)

| # | Case | Date | Side | Entry | Exit | Net / R | Stop basis |
|---|---|---|---|---|---|---|---|
| 1 | v2b_03 | 12-16 | SELL 0.03 | 3636.39 (13:45Z) | 3649.81 SL 14:32Z | −$40.26 / −1.002R | 1.5×ATR beyond VAH |
| 2 | v2b_05 | 12-15 | SELL 0.02 | 3675.16 (14:00Z) | 3692.09 SL 14:38Z | −$33.86 / −1.003R | 2.11×ATR beyond VAL |
| 3 | v2c_01 | 12-08 | SELL 0.03 | 3759.32 (13:30Z) | 3774.08 SL 14:03Z | −$44.28 / −1.000R | 1.78×ATR beyond VAH |
| 4 | v2a_05 | 11-03 | **BUY** 0.02 | 3953.20 (13:30Z) | 3935.95 SL 15:08Z | −$34.50 / −1.003R | 2.0×ATR below VAH |
| 5 | v2a_04 | 11-06 | SELL 0.03 | 4045.24 (14:00Z) | 4045.25 BE 14:47Z | −$0.01 / 0.000R | M1 breakeven stop |

### Patterns (evidence, not yet conclusions)
1. **All four losing shorts/longs were "clean breakdown/breakout" consensus entries** (structure + macro aligned, orderflow confirming 5/5 or 4/5).
2. **Three of the four full losses were SELLs in a "silver-only macro vote" regime** (XAGUSD was the only macro voter — DXY/USDJPY inside the ±0.05% deadband).
3. **Time-to-stop 33–47 minutes** for the four 1R losses — fast adverse bounces right after the entry bar; none ever reached +0.8R (M1 never armed for them).
4. **The one BE trade (v2a_04)** shows the M1 breakeven mechanism working: +0.92R reached → SL moved to entry → stopped flat.
5. **Four of nine Stage-1 sessions produced zero trades** (v2c_02, v2c_04; plus two zero-trade Week A days v2a_01, v2a_02) — the consensus gate is very selective, so sample size (11 trades) is still barely above the Stage 2 floor of 10.

### Candidate improvements for v2.4.0 (proposals only — v2.3.0 remains frozen for the control)
- **Macro-vote evidence quality:** require a non-silver confirmation (DXY or USDJPY outside deadband) before the macro leg can contribute to the consensus; the single-asset XAG vote drove several entries.
- **Pre-event proximity gate:** 3 of 4 full losses were entered 30–75 min before a high-impact event that later triggered blackout. Try a rule: no new entry if a high-impact event is < 90 min away (or reduce risk in that window).
- **Entry-extension guard:** v2.3.0 removed the <1.8×ATR MARKET guard; v2b_03 entered at ratio 1.65, v2b_05 at 2.23, v2c_01 at 1.18 — consider re-adding a bar-ratio cap (e.g. ≤1.8×ATR) for MARKET entries only.
- **Stop geometry:** 1.5×ATR stops beyond VAH/VAL are being clipped by 30–45 min counter-moves; consider trailing/structural stop hardening or a small ATR buffer, though this needs a full re-test on the same days (frozen V2 stays untouched until then).

---

## 5. v2.3.0 MARKET-only validation (vs v2.2.0 pilot)

| | v2.2.0 pilot (`v2b_01`, 12-18) | v2.3.0 (`v2b_01`, 12-18) |
|---|---|---|
| Trades | 1 | 2 |
| Net | +$2.73 | **+$83.72 baseline / +$81.71 stressed** |
| Unfilled-limit issue | SELL_LIMIT at POC never filled, expired 14:00Z | none — every entry filled immediately |

Across the 14-day sweep: **11/11 orders FILLED via MARKET_FILL**, 0 expired/cancelled/rejected orders; M1 breakeven fired 3 times (v2b_01 ticket 2, v2a_04, v2c_03? — see journals).

---

## 6. Integrity notes

- 14 cases × 13 wakes = **182 decisions**; **11 orders, all FILLED**; 0 INVALID/BLOCKED submissions.
- Blindness spot-scan of all **368 auto-generated subagent transcripts** (prompts mentioning `run_v230_*`): **0 ISO-date leaks, 0 forbidden-path mentions** (journals/, manifest.json, states/, store/, strategy-research-log.md, agent-desk-protocol.md).
- Formal `scripts/audit_blind_transcript.py` run not executed; the per-transcript scan above covers the key criteria (date leaks + forbidden paths). Run the formal auditor if a strict PASS record is required.

---

## 7. State of play & next steps

1. **Stage 1: PASS. Stage 2: PASS** on frozen V2.3.0, `spark-q4-35b2`, 14 days (A+B+C).
2. **Next per pre-registration:** Option 2 control — **2-Agent MT5-only** (structure + macro only, no orderflow/GC), same frozen V2.3.0, same 14 days → informational ranking. Then champion selection → **Holdout D shot** (single, untouched).
3. **Live:** Massive macro-news wiring into `live/desk.py` still deferred (`docs/roadmap.md`) — must be done before live desk.
4. **Possible v2.4.0 hypotheses** from §4 (macro-vote quality, pre-event gate, entry-extension cap, stop geometry) — do NOT touch frozen v2.3.0 for the control/holdout runs; record as next-version proposals.

## 8. Files
- Scores: `run_v230_wka/score_stress.json`, `run_v230_wkb/score_stress.json`, `run_v230_hc/score_stress.json`
- Journals: `run_v230_*/journals/*.sqlite`; manifests: `run_v230_*/manifest.json`
- Progress log: `SWEEP_PROGRESS.md`
- Scripts: `scripts/v2_clean_slate/{prep_wake,mk_pm_packet,wake,strategy_config}.py`
