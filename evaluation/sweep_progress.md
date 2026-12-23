# V2.3.0 Sweep — Progress Log (orchestrator-private)

**Strategy:** v2.3.0 (MARKET-only), **Model:** spark-q4-35b2, `us_morning`, 2 parallel cases.
**Runs:** `run_v230_wkb` (Week B), `run_v230_hc` (Holdout C), `run_v230_wka` (Week A — Stage 2).

## Stage 1 (Weeks B + C) — COMPLETE 9/9

| Case | Date | Status | Trades | Baseline $ | Stressed $ | Notes |
|---|---|---|---|---|---|---|
| v2b_01 | 12-18 | COMPLETED | 2 | +83.72 | +81.71 | TP +1.349R, SESSION_END +0.481R |
| v2b_02 | 12-14 | COMPLETED | 1 | +57.27 | +53.85 | TP +1.480R |
| v2b_03 | 12-16 | COMPLETED | 1 | −40.26 | −41.11 | SL −1.002R (loss) |
| v2b_04 | 12-17 | COMPLETED | 1 | +16.17 | +12.92 | SESSION_END +0.333R |
| v2b_05 | 12-15 | COMPLETED | 1 | −33.86 | −34.40 | SL −1.003R (loss) |
| v2c_01 | 12-08 | COMPLETED | 1 | −44.28 | −42.53 | SL −1.000R (loss) |
| v2c_02 | 12-10 | COMPLETED | 0 | 0 | 0 | all WAIT |
| v2c_03 | 12-01 | COMPLETED | 1 | +55.06 | +57.39 | TP +1.367R |
| v2c_04 | 12-04 | COMPLETED | 0 | 0 | 0 | all WAIT (shock day) |

**Combined stressed:** net +$87.82 · PF 1.744 · avg_r +0.221 · trades 8 · 5W/3L · worst DD $42.53 · 4 positive sessions
**Stage 1 verdict: PASS** (per `pre_registration.md`)

## Stage 2 (Week A 2026-11-02..06) — IN PROGRESS

- Macro news captured for 5 Week A dates (Massive) into `iter0_baseline_gc/store/macro_news/massive/`.
- `eval prepare` → `run_v230_wka`, prefix `v2a`, seed 3301, `--allow-macro-text-in-blind`.
- Cases: `v2a_01`=11-02, `v2a_02`=11-03, `v2a_03`=11-04, `v2a_04`=11-05, `v2a_05`=11-06.

## Trade ledger (source of truth: journals)

| Case | Side | Vol | Entry | Exit | Reason | Net $ | R |
|---|---|---|---|---|---|---|---|
| v2b_01 | SELL | 0.05 | 3650.782 | 3637.661 | TP | +65.61 | +1.349 |
| v2b_01 | SELL | 0.03 | 3644.320 | 3638.281 | SESSION_END | +18.12 | +0.481 |
| v2b_02 | SELL | 0.03 | 3696.947 | 3677.856 | TP | +57.27 | +1.480 |
| v2b_03 | SELL | 0.03 | 3636.390 | 3649.811 | SL | −40.26 | −1.002 |
| v2b_04 | SELL | 0.04 | 3676.409 | 3672.367 | SESSION_END | +16.17 | +0.333 |
| v2b_05 | SELL | 0.02 | 3675.159 | 3692.087 | SL | −33.86 | −1.003 |
| v2c_01 | SELL | 0.03 | 3759.322 | 3774.083 | SL | −44.28 | −1.000 |
| v2c_03 | SELL | 0.03 | 3643.719 | 3625.365 | TP | +55.06 | +1.367 |

## Stage 2 sweep progress

| Case | Status | Trades | Net $ |
|---|---|---|---|
| v2a_01 | pending | — | — |
| v2a_02 | pending | — | — |
| v2a_03 | pending | — | — |
| v2a_04 | pending | — | — |
| v2a_05 | pending | — | — |

---

## Option 2 control — 2-Agent MT5-only (IN PROGRESS)

Prepared (no GC source/metrics, MT5-only), 14 days:
- `run_o2_wka` (prefix `o2a`, dates 11-02..06, seed 5101)
- `run_o2_wkb` (prefix `o2b`, dates 12-14..18, seed 5202)
- `run_o2_hc` (prefix `o2c`, dates 12-01,04,08,10, seed 5303)

2-agent tier: dispatch ONLY structure + macro specialists per wake; build PM packet with
`mk_pm_packet.py --two-agent` (omits orderflow report); PM must not reference orderflow.

State at pause:
- `o2b_01` wake 4 (13:45Z) — specialists done (struct LEAN_BEAR, macro LEAN_BEAR), PM packet built, PM dispatched (background #b879169e).
- `o2b_02` wake 1 (13:00Z) — specialists done (struct LEAN_BULL, macro LEAN_BULL), PM packet built, PM dispatched (background #062edb99).
- Next: read PM results, verify submit, advance both cases, continue loop; then o2b_03..05, o2c_01..04, o2a_01..05.
- V2_MODEL=spark-q4-35b2 for every wake.py / mk_pm_packet call.

---

## Option 2 control — 2-Agent MT5-only: **COMPLETE** (2026-12-23)

14 cases (o2a_01..05, o2b_01..05, o2c_01..04), all COMPLETED.
Trades (stressed, 2000ms/100pts/$7 lot):
- o2b_05 SELL 0.05 → TP +$63.775 (+1.272R)
- o2b_05 SELL 0.02 → session end −$0.378 (−0.011R)
- o2c_01 SELL 0.03 → TP +$57.384 (+1.520R)
- o2a_05 SELL 0.03 → SL after M1 breakeven +$0.267 (+0.006R)

Stressed aggregate: 4 trades | net +$121.05 | PF ~321 (win $121.43 / loss $0.38) |
avg_r +0.697 | worst session DD $0.38 | positive sessions 3/14 |
per-week: WKA +0.27, WKB +63.40, HC +57.38 (all ≥ −50).

vs 3-Agent+GC v2.3.0: 11 trades | +$109.12 | PF 1.709 | +0.178R | DD $42.53 | 4 positive sessions.

Stage-2 threshold check for Option 2 (informational): all pass EXCEPT trades ≥ 10 (only 4).
Champion rule (pre_registration.md): "Both configs that pass Stage 2 are eligible. Holdout D
shot goes to the config with the higher 14-day stressed net_pnl_usd; tie → 3-Agent+GC."
→ ambiguity: Option 2 has higher net (+121.05 vs +109.12) but fails trades≥10.

Structural notes on 2-agent tier (for report):
- E4 stricter: requires structure or macro STRONG (no orderflow STRONG credit). 2 of 11
  3-agent entries (v2b_03, v2b_05, both −1R losers) were orderflow-STRONG-only and would
  not exist in 2-agent.
- STOP_TOO_WIDE skips due to no GC vah/val anchors: o2c_03 (5.77×ATR), o2c_04 w3 (2.97×),
  o2a_03 w2 (2.78×) & w4 (5.01×), o2a_02 w6 (3.80×), o2a_03 w5 (4.64×), o2a_03 w4,
  o2a_02 w6, etc. — 6+ otherwise-valid consensus signals skipped purely for lack of a
  closer non-structural stop anchor.

---

## ITERATION 1 — v2.4.0 (fixed TP 1.0R) — STARTED 2026-12-23

Pre-registered in `docs/v2_clean_slate/pre_registration.md` (Iteration 1 section).
Single hypothesis: fixed take-profit at 1.0R (was 1.3–1.5R band, 1.4R default).
Change committed: `87059fc feat(v2.4.0): fixed 1.0R take-profit (iteration 1 exit calibration)`.
Independent review: `review-v240` (CLEAN after fixes).

Runs prepared on the same 14-day dev set (A+B+C), fresh case prefixes/seeds:
- `run_v240_wka` (v24a_01..05) seed 6401 — store `iter0_baseline_gc/store`
- `run_v240_wkb` (v24b_01..05) seed 6402 — store `week_b_oos/store`
- `run_v240_hc` (v24c_01..04) seed 6403 — store `holdout_c_oos/store`

PASS criteria (all): strict_win_rate ≥ 60%, stressed net > 0, PF ≥ 1.5, avg_r > 0,
trades ≥ 10, worst_session_dd ≥ −$120, per-week net ≥ −$50.

Holdout D: NOT spent. Champion selection: pending iteration 1 verdict.
Anomaly during prep: killed first prep left a corrupt `.staging-*.parquet` in GC store;
removed and re-prepared.

### Iteration 1 — Day 1 result: v24a_01 (2026-11-02, seed 6401)

All prep for the 3 run dirs finished 08:47:35Z (no kills). Ran ONLY `v24a_01`:
- 13 wake decisions, **0 trades**, net $0.00, 0 entries, all WAIT.
- Reasons: 13:00-13:30 NO_CONSENSUS; 13:45 SHOCK_HALT (4.68×ATR); 14:00 &
  14:15 STOP_TOO_WIDE (structural inv 3903.535 was 3.7-3.8×ATR from entry; GC val
  3907.27 was ~3.4-3.7×ATR), 14:30 FORCED_WAIT_PRE_HIGH_30M (15:00 event), 14:45+
  forced cutoff/blackout; 16:00 outside session.
- Comparison: v2.3.0 on the same day (v2a_03) took BUY 0.03 @3941.202 with SL 3925.866
  (exactly 1.5×ATR floor), TP 3960.774, +$58.72 TP. But v2.3.0's own wake-14:00 decision
  was STOP_TOO_WIDE; at 14:15 the PM used the 1.5×ATR floor even though structural
  invalidation (3903.535) was *wider* than 2.5×ATR — a PM deviation from playbook §2
  (playbook only widens to 1.5×ATR when structural is *closer*). v2.4.0 PM followed the
  playbook strictly and skipped → 0 trades.
- Score file: `run_v240_wka/score_v24a_01_stress.json` (trade_count 0, net 0.0).

---

## ITERATION 2 — v2.5.0 (stop-geometry fix + TP 1.0R) — 1-DAY PILOT DONE 2026-12-23

Commit: `b049d22 feat(v2.5.0): stop-geometry fix (anchor precedence + nearest pivot + 1.5xATR floor fallback)`.
Independent review: `review-v250` CLEAN.

1-day pilot run dir: `run_v250_pilot` (case v25p_01, 2026-11-02, seed 7501, blind).
High reasoning effort on all subagents (inherited model).

Result: **1 trade, 1 win, stressed net +$42.63, avg R +1.057, strict WR 100% (n=1)**.
- 13:00–13:30 WAIT (no consensus); 13:45 WAIT SHOCK_HALT (4.68×ATR).
- **14:00 PROPOSE_ENTRY BUY 0.03 @3937.758** (filled 3937.267 stressed), SL 3923.827
  (=1.5×ATR floor, `STOP_WIDENED_TO_1_5_ATR_FLOOR`), TP 3951.547 (1.0R) → **EXIT_TP**,
  net +$42.63 stressed, +1.057R.
- 14:15/14:30 WAIT hold bracket (below M1/M2); 14:45+ forced waits (flat after TP).
- Pilot criteria met: no STOP_TOO_WIDE at 14:00/14:15, >=1 entry taken, stressed result reported.
- Score file: `run_v250_pilot/score_v25p_01_stress.json`.

Awaiting user authorization before any further days / iterations.

### v2.5.0 day-2 (authorized single day): v25d2_01 (2026-11-03, seed 7502)

- 13:00 WAIT (E4 no STRONG); 13:15 WAIT (E5 flow STRONG_BEAR opposes BUY);
  13:30 WAIT (SHOCK_HALT, ratio 3.0007); 13:45 PROPOSE_ENTRY BUY 0.03 @3964.383,
  SL 3948.036 (primary invalidation 3950.444 − 0.25×ATR, d=16.35 ≈1.68×ATR),
  TP 3980.73 (1.0R); 14:00/14:15 WAIT hold bracket (floated -0.19R then -0.92R);
  SL hit → EXIT_SL.
- Stressed score: 1 trade, 0 wins, 1 loss, net **-$47.50**, avg R **-1.012**,
  commission $0.21 (`run_v250_d2/score_v25d2_01_stress.json`).
- v2.5.0 2-day running total: 2 trades (1W/1L), stressed net -$4.87.
