# Day-1 Miss Review — 2026-11-02 (v2.4.0, 3-agent) — orchestrator synthesis

Sources: `day1-miss-forensics_day1.md` (high-effort sub-agent),
`playbook-stop-geometry-review_day1.md` (high-effort sub-agent), M15 store bars,
journals `run_v240_wka/journals/v24a_01.sqlite` & `run_v230_wka/journals/v2a_03.sqlite`.

## What price did

- Session 13:00–16:00: low **3896.225** → high **3966.292** = **70.07 pts = 7.23× ATR(9.696)**.
- 13:30 M15 bar: O3909.116 H3949.663 L3907.994 C3943.266 = 41.669 pts = **4.68× ATR**.
- Actionable leg: 14:00/14:15 entry (~3937.7–3940.4) → 14:45 high 3966.292 =
  +3.10×ATR / +2.67×ATR = **~+1.8–2.1R MFE** with a 1.5×ATR floor stop.

## Why we missed it (every block in order)

1. 13:00–13:30 `NO_CONSENSUS` — E1–E3 selectivity/bad luck (normal).
2. 13:45 `SHOCK_HALT` — R2 shock rail (shock bar 4.68×ATR); by design.
3. 14:00 & 14:15 — **E1–E5 PASSED** (structure LEAN_BULL, macro STRONG_BULL,
   orderflow STRONG_BULL) but **`STOP_TOO_WIDE`**:
   - `structure.invalidation_sl` = 3903.535 → 34.15 / 36.88 pts = **3.70× / 3.80× ATR**
     raw (**3.95× / 4.05×** buffered);
   - GC `val` 3907.22/3907.27 → **3.30× / 3.42× ATR** raw (3.55× / 3.67× buffered);
   - playbook §2 only permits structural invalidation_sl or GC vah/val and says skip
     if wider than 2.5×ATR → mandatory skip; ATR had risen 5.74→9.70 after the shock bar.
4. 14:30 forced pre-high 30m WAIT (15:00 high-impact event); 14:45+ cutoff/blackout.
5. Same day in v2.3.0 (`v2a_03`): PM took BUY 0.03 @3941.202, SL 3925.866 (=1.5×ATR
   floor), TP 3960.774 → TP **+$58.72 (+1.276R)**. But its own 14:00 decision was
   `STOP_TOO_WIDE`; at 14:15 it applied the 1.5×ATR floor even though §2 only invokes
   the floor when structural invalidation is *closer* than 1.5×ATR — an off-playbook
   PM deviation.

## Playbook verdict: §2 stop geometry is defective / under-specified

- "structural invalidation_sl **or** GC vah/val" has **no precedence/selection rule**.
- No fallback anchor when the structural invalidation is >2.5×ATR (repeated `STOP_TOO_WIDE`
  also hit 2/14 v2.3.0 days and 5/14 Option-2 days; 11 wakes, widths 2.78–5.77×ATR).
- `structure_analyst.md:58–60` deterministically picks the **farther** pivot:
  BULL `min(Lo, swing_low)` → picked stale 3903.535 instead of last-bar low 3934.681.
  `target_tp` is also not side-filtered.
- GC `vah`/`val` is not side-filtered; `vwap`/`poc` are not allowed anchors even though
  present; 2-agent tier has no GC levels at all → 7 skipped setups.
- Buffer (0.25×ATR) vs 1.5× floor clamp order is undefined.
- The 2.5× cap is not required by the $50 risk budget (a 4×ATR 39-pt stop at 0.01 lot
  ≈ $39 risk is inside budget).

## Proposed fix (both sub-agents agree; evidence-backed for the defect)

- **Stop-loss anchor precedence (playbook §2 + lead_desk_pm prompt):**
  1. Losing-side candidates only: `structure.invalidation_sl`, GC `val` (BUY)/`vah`
     (SELL), `vwap`, `poc`, prior-session low/high, last closed M15 low (BUY)/high (SELL).
  2. Buffered stop = anchor ∓ 0.25×ATR; choose the **nearest** candidate with width
     ≤2.5×ATR (prefer structural invalidation on ties).
  3. If width <1.5×ATR clamp to 1.5×ATR; if no candidate ≤2.5×ATR, use the
     **1.5×ATR floor fallback** (`STOP_FLOOR_FALLBACK`); `STOP_TOO_WIDE` only if ATR
     missing/non-finite or no finite losing-side anchor exists.
- **structure_analyst:** `invalidation_sl` = NEAREST pivot on losing side strictly beyond C
  (`max` for BULL, `min` for BEAR); `target_tp` = nearest opposing level strictly beyond C.
- Rule adopted (v2.5.0): primary = buffered `structure.metadata.invalidation_sl` if in
  [1.5, 2.5]×ATR; fallback anchors only when primary >2.5×ATR or null; 1.5×ATR floor
  fallback if none fits. NOTE: fixing `structure_analyst` to the nearest losing-side pivot
  also changes `invalidation_sl` on some existing setups, so v2.3.0-vs-v2.5.0 is a
  geometry+TP version change, not a pure un-skip delta.

## Day-1 recomputation with the fix (entry 3940.411, ATR 9.696)

- last M15 low 3934.681 + buffer = 3932.257 (0.84×ATR) → clamp to **1.5×ATR floor
  3925.866**; TP 1.0R = 3954.957 → hit at 14:30 (H3965.218) → **+1.0R win**.
- Alternatively swing_high 3919.456 + buffer = 3917.032 = 2.41×ATR valid → TP 3963.79
  hit at 14:45 H3966.292 → **+1.0R win**. At 14:00 similar.
- So the day was recoverable; the miss was a geometry-spec gap, not a lack of signal.

## Caveats / open questions

- n=1 forward; fallback-stop expectancy on other skipped setups is speculative.
- Under fixed TP 1.0R the recovered trade captures 1.0R vs 1.78–2.06R MFE; TP 1.4R
  would have captured 1.4R (TP-1.0R may cap tight-stop trend entries).
- v2.3.0's 11-02 win was an off-playbook PM deviation and should not be counted as
  validation of the written rules.
- Options: (A) finish v2.4.0 TP-1.0R iteration on the 14 days unchanged, then v2.5.0
  geometry-only; or (B) record v2.4.0 day 1 as diagnostic and issue v2.5.0 with the
  geometry fix (decide whether TP stays 1.0R or reverts to 1.4R).
