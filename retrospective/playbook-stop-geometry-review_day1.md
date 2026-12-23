## 1) Exact wording and internal contradictions

**Playbook §2 stop (playbook.md:60–63):**
> - **Stop loss:** beyond the structural invalidation swing (`structure.invalidation_sl`) or GC `vah`/`val` by at least `0.25x M15 ATR` buffer. Total stop width must be between `1.5x` and `2.5x` M15 ATR; if the structural invalidation is closer than `1.5x ATR`, widen the stop to `1.5x ATR`; if it is wider than `2.5x ATR`, skip the trade (`STOP_TOO_WIDE`).

**structure_analyst.md:58–60:**
> - `invalidation_sl`: numeric price on the losing side of the bias direction that a stop must clear: for `*_BEAR` → `max(H, nearest_levels.swing_high.price)`; for `*_BULL` → `min(Lo, nearest_levels.swing_low.price)`; `null` if `NEUTRAL`.

**structure_analyst.md:61–63 (target_tp):**
> - `target_tp`: nearest opposing structural level in the bias direction: for `*_BEAR` → `min(prior_session_low, nearest_levels.swing_low.price)` below `C`; for `*_BULL` → `max(prior_session_high, nearest_levels.swing_high.price)` above `C`; `null` if `NEUTRAL`.

Ambiguities/contradictions:
1. **"or" has no precedence/selection rule.** Unclear whether stop must clear *both* anchors or *either/nearest*. On 11-02 14:00 `invalidation_sl` = 3.70xATR while GC VAL = 3.30x, VWAP = 1.09x, POC = 2.39x; the rule gives no way to choose. The v2.4.0 PM treated both structural and VAL as mandatory ("both wider → skip") at `v24a_01` 14:00/14:15.
2. **"if structural invalidation wider than 2.5xATR, skip" versus "or GC vah/val".** The skip clause is grammatically scoped to `it = structural invalidation`, but the preceding sentence constrains *total* width. It is undefined whether a close GC anchor rescues a far structural invalidation.
3. **GC `vah`/`val` is not side-filtered.** At 14:15 `projected_cfd_vah` 3946.174 is *above* entry 3940.411 (irrelevant to a BUY stop); only `val` 3907.274 is on the losing side. The rule names both without a losing-side test. Also `vwap`/`poc` are not named even though present, and in the **2-agent O2 tier** `levels` is `{null...}` (`gc_state: NOT_CONFIGURED`, `orderflow_summary` absent) → the GC anchor does not exist.
4. **1.5x floor vs 0.25x buffer.** If invalidation is 1.4xATR away, "widen to 1.5xATR" leaves only 0.10x beyond it, violating the "at least 0.25xATR buffer" clause; order of clamp/buffer is undefined.
5. **A 1.5x floor when structural is far is not authorized.** Text only invokes the floor when invalidation is *closer* than 1.5x. The v2.3.0 PM used a 1.5x floor despite structural being 3.8x — a textual deviation.
6. **Analyst picks the FARTHER pivot, not the nearer one.** For BULL `min(Lo, swing_low)` always selects the lower/farther of last-bar low and `swing_low`; for BEAR `max(H, swing_high)` always selects the higher/farther. On 11-02 14:15, `Lo` = 3934.681 (0.59xATR) but `min` picked `swing_low` 3903.535 (3.80xATR).
7. **target_tp is not actually side-filtered and picks the farther target.** For BULL `max(prior_session_high, swing_high)` picks the higher/farther, and neither formula enforces `> C` / `< C`; if both candidates sit on the wrong side it emits a non-target. It is also redundant under fixed 1.0R TP.

## 2) Quantified sweep evidence

STOP_TOO_WIDE across all fresh journals (11 wakes total):

| run | date / wake(s) | blocked sessions | invalidation distance |
|---|---|---|---|
| v2.3.0 3-agent (14 days) | 11-02 14:00; 12-04 14:15 | 2/14 (14%); 1 day lost entirely (12-04 0t) | 3.70x; 5.77x |
| O2 2-agent (14 days) | 11-02 14:15; 11-03 13:15/13:45/14:00; 12-04 14:15; 12-08 13:30; 12-16 13:45 | 5/14 (36%); 6 of 7 had E1–E5 pass | 3.80, 2.78, 5.01, 4.64, 5.77, 2.97, 2.87x |
| v2.4.0 day 1 (11-02) | 14:00, 14:15 | 1/1 run day; 0 trades | 3.70x, 3.80x |

Range **2.78–5.77x ATR**; 6 of 11 ≥4.0x; 3 just above 2.5x. In the 3-agent 12-04 case GC POC 1.66x / VWAP 2.29x were inside the band; in 11-02 VWAP 1.09–1.10x and POC 2.39–2.55x were inside/near.

Trades (v2.3.0 + O2, n=15): 8 wins, 7 losses; all stop ratios **1.44–2.36x ATR** (mean 1.66), 6 EXIT_SL, 6 EXIT_TP, 3 session-end.
- Full-stop losers (r = −1.00): **4** in 1.44–2.10x band — 12-16 1.44x (−$40.26), 12-08 1.86x (−$44.28), 11-03 1.91x (−$34.50), 12-15 2.10x (−$33.86). Two near-breakeven EXIT_SL at 1.44x (−$0.01). 
- Winners clustered **1.45–1.76x**; **no winner above 1.76x**, and all 4 trades >1.8x lost. Widening beyond ~1.6–1.8x produced no observed win; the 2.5x cap was never needed by a winner. That argues for *nearest valid anchor inside the band*, not blanket widening.

## 3) Proposed exact replacement text

**playbook.md:60–63 →**
```
- **Stop loss (BUY: below entry; SELL: above entry):**
  1. Candidate anchors must lie on the losing side of the quote (BUY: price < entry;
     SELL: price > entry): `structure.invalidation_sl`, `levels.val` (BUY) /
     `levels.vah` (SELL), `levels.vwap`, `levels.poc`,
     `nearest_levels.prior_session_low` (BUY) / `prior_session_high` (SELL), and the
     losing-side extreme of the last closed M15 bar (`last_m15_bar.low` BUY /
     `.high` SELL). Ignore absent/null anchors.
  2. For each candidate compute buffered stop = anchor - 0.25*M15_ATR (BUY) or
     anchor + 0.25*M15_ATR (SELL); `d = |entry - buffered stop|`. Choose the candidate
     with the smallest `d` satisfying `d <= 2.5*M15_ATR` (nearest valid anchor inside
     the band; prefer `structure.invalidation_sl` on ties).
  3. If chosen `d < 1.5*M15_ATR`, widen the stop to exactly `1.5*M15_ATR` from entry;
     otherwise keep the buffered stop.
  4. If no candidate qualifies (none exists or all > `2.5*M15_ATR`), fall back to
     `entry - 1.5*M15_ATR` (BUY) / `entry + 1.5*M15_ATR` (SELL). Never exceed
     `2.5*M15_ATR`. The stop stays on the losing side of entry and is never removed.
  5. `STOP_TOO_WIDE` only if `M15 ATR` is missing/non-finite or no stop in
     `[1.5x, 2.5x] x M15_ATR` can be formed.
```
(Rails R1–R3 unchanged; no stop removal; pure arithmetic.)

**structure_analyst.md:58–60 →**
```
- `invalidation_sl`: NEAREST structural invalidation on the losing side of `C`:
  for `*_BULL` -> `max` of `{Lo, nearest_levels.swing_low.price}` strictly `< C`;
  for `*_BEAR` -> `min` of `{H, nearest_levels.swing_high.price}` strictly `> C`;
  `null` if `NEUTRAL` or no candidate lies on the losing side.
```
**structure_analyst.md:61–63 →**
```
- `target_tp`: NEAREST opposing structural level in the bias direction strictly beyond `C`:
  for `*_BULL` -> `min` of `{prior_session_high, nearest_levels.swing_high.price}` `> C`;
  for `*_BEAR` -> `max` of `{prior_session_low, nearest_levels.swing_low.price}` `< C`;
  `null` if `NEUTRAL` or no candidate qualifies.
```
**lead_desk_pm.md (add under R-math, ~line 36):**
```
- Build the stop yourself per playbook §2: test all losing-side anchors from the brief
  (`nearest_levels`, `levels`, `last_m15_bar`, `structure.invalidation_sl`), pick the
  nearest buffered anchor with `d <= 2.5*M15_ATR`, clamp to `1.5*M15_ATR`, else
  `entry +/- 1.5*M15_ATR`. Emit `STOP_TOO_WIDE` only if M15 ATR is missing/non-finite or
  no stop in `[1.5,2.5]*ATR` exists. Never invent anchors; in 2-agent tiers `levels`
  may be all null.
```

## 4) Verdict

This is a **playbook/specification defect**, not primarily a PM error: §2 is internally inconsistent and under-specified, and `structure_analyst.md:58–60` deterministically selects the farther pivot. The v2.4.0 PM's SKIP is a literal, defensible reading; the v2.3.0 PM's 11-02 win used VWAP + a 1.5x floor and ignored the 3.8x structural invalidation + skip clause — **an unauthorized deviation that should not be relied on as validation** (n=1). It does usefully demonstrate the fallback approach can work (would also have won under v2.4.0 TP 1.0R: price reached 3960.774 > 1.0R TP 3954.96), but must be formalized and re-tested.

## 5) Iteration sequencing

- **Do not edit frozen v2.4.0 mid-iteration.** Only day 1 of run_v240_wka has decisions (0 trades, 2 STOP_TOO_WIDE), so iteration 1 is ~1/14 complete. Either finish v2.4.0 iteration 1 on the 14-day dev set unchanged (preserves pre-registered TP-1.0R attribution), then release **v2.5.0 geometry-only**; or, if cost requires aborting, record day 1 as diagnostic and accept that TP-1.0R attribution is confounded. Recommendation: finish v2.4.0, then v2.5.0.
- **v2.5.0 pre-registration (before run):** single change = stop geometry (above three edits); hold TP = 1.0R, E1–E5, R1–R3, M1–M2 and specialist rubrics fixed; bump provenance to v2.5.0. Hypothesis: STOP_TOO_WIDE under-trigger (2/14 3-agent days; 5/14 O2 days; 11 wakes, 2.78–5.77xATR) suppressed valid E1–E5 entries because of undefined anchor precedence and farther-pivot selection; nearest-anchor precedence restores trade count without degrading stressed expectancy/DD.
- **Test/validate:** same 14-day dev set (A+B+C), blind, same stress flags; add a deterministic unit test for anchor selection/invalidation_sl arithmetic before launch; freeze hashed prompts/playbook. Primary endpoints: STOP_TOO_WIDE wake count (expect drop, especially 11-02, 11-03, 12-04, 12-08, 12-16), `trades >= 10`, strict WR/PF/avg R/net PnL, worst DD `>= -120`, per-week consistency `>= -50`, blindness audit. Holdout D untouched.

*Read-only review: no files were modified.*