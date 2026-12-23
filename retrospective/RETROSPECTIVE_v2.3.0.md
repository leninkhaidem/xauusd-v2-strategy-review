# V2.3.0 Retrospective (orchestrator synthesis of 3 independent sub-agent reports)

Sources: `retro-loss-autopsy.md`, `retro-gate-analysis.md`, `retro-policy-review.md`
(in this folder). Data: 14-day v2.3.0 sweep (3-Agent+GC) + Option 2 control.

## Headline numbers

| Metric (stressed, 14d) | 3-Agent+GC | 2-Agent MT5-only |
|---|---|---|
| Trades | 11 | 4 |
| Wins (TP) | 6 | 2 (+1 BE-positive) |
| Losses (full −1R) | 4 | 0 (1 −0.011R) |
| Breakeven (M1) | 1 | 1 |
| Strict win rate | **54.5%** | 50% (75% non-losing) |
| Net | +$109.12 | +$121.05 |
| PF | 1.709 | 321 (1 loss $0.38) |
| Avg R | +0.178 | +0.697 |
| Worst DD | $42.53 | $0.38 |

Target set by user: **success rate ≥60–70% AND profitable**.

## Root causes of the 4 full losses (all −1.0R) — 3 sub-agents agree on the big three

1. **Entry chase / extension (4 of 4 losses).** Loss entries came on M15 bars 1.65–3.00×
   ATR (mean 2.22); winners ≤1.61× (mean 1.54). 3/4 losses had structure **LEAN** (no clean
   break or ratio-capped). v2.3.0 removed the v2.2.0 anti-extension MARKET guard.
2. **Wide stops (3 of 4 losses).** Stop width ≥1.8× ATR went 0W/3L; <1.8× went 6W/1L/1BE.
   Structural `invalidation_sl` picks the *farther* of bar extreme/pivot; in the 2-agent arm
   (no GC vah/val) 7 consensus-valid wakes were skipped as `STOP_TOO_WIDE` (2.78–5.77×ATR).
3. **Silver-only macro votes (3 of 4 losses).** Macro verdict driven only by XAGUSD while
   DXY/USDJPY sat in the ±0.05% deadband (confidence 0.35–0.58). Silver-only entries: 5
   trades → 2W/3L (40%), −0.18R sum; multi-asset-vote entries: 4/6 positive, +2.45R sum.
4. **E4 credit to orderflow alone.** `v2b_03`, `v2b_05` were structure LEAN + macro LEAN
   qualified ONLY by orderflow STRONG → both −1R. Option 2 (E4 requires structure/macro
   STRONG) produced 0 full losses.
5. **TP 1.4R beyond typical MFE.** 4 trades topped out at 1.06–1.33R without touching TP
   (3 ended small win/BE/loss). In-sample counterfactual TP≈1.0R: 8W/3L = **72.7%**, avgR
   **+0.455R** (vs 54.5%, +0.178R). Some of this is wake-sampled management (M2 bank never
   fired in 364 decisions; 0 CLOSEs).
6. Secondary/structural: session-cutoff contradiction (no new entry ≥14:30Z vs forced-WAIT
   from 14:45Z), late entries truncated at 16:00 flatten; pre-event proximity (3 losses
   entered 60–90 min before HIGH events, but 90m also removes winners); `target_tp` formula
   not side-filtered; `opposing_absorption` direction-blind; M2 dead rule with no M1>M2
   precedence.
7. **False-negative pool:** 83% of flat entry-candidate WAITs were E3 opposite-direction
   conflicts. In conflicts, orderflow direction was 8 hypothetic wins / 4 losses (mean end
   +1.34 ATR); tie-break "exactly one STRONG leg decides" → 7W/2L. Speculative, raises
   trade count.

## What worked (keep)

- **MARKET-only entries** (v2.3.0) — all 11 orders filled at the wake quote.
- **M1 breakeven at +0.8R** — saved a full loss on 11-06 in both arms (no premature BE exits).
- **Categorical conviction scale + mandatory arithmetic** — reproducible, auditable.
- Risk controls: R1–R3, stop always present, no averaging, no discretionary closing of
  losers, max 1 position/symbol, forced-WAIT rails, stress-cost parameters.

## Proposed v2.4.0 change list (ranked; evidence-based unless noted)

| # | Change | Expected effect (in-sample) | Confidence |
|---|---|---|---|
| 1 | **TP 1.0–1.2R, or 50% at 1.0R + runner** | ~73% WR, +0.45R avg | HIGH (in-sample) |
| 2 | **E4: require structure OR macro STRONG** (orderflow confirms only) | removes 2/2 orderflow-only losers | HIGH |
| 3 | **Restore anti-extension guard** (skip MARKET when last M15 bar ≥1.8×ATR or price >1.5×ATR from VWAP) | removes 2–3 losers, keeps winners | MED-HIGH |
| 4 | **Macro vote quality**: require ≥1 USD leg (DXY or USDJPY) for a contested / STRONG macro call; XAG-only allowed only with structure STRONG clean break + orderly bar | removes 3 losers, keeps both silver-only winners | MED-HIGH |
| 5 | **Stop geometry**: cap ≤~1.8–2.0×ATR; anchor precedence (GC vah/val if within band → nearest valid structural pivot → fallback VWAP/PDH-PDL/M15 pivot / 1.5×ATR); fix `target_tp` side filter | 3/4 losses were >1.8×ATR; also fixes 2-agent STOP_TOO_WIDE under-trading | MED-HIGH |
| 6 | **Fix or delete M2**; define M1>M2 precedence; allow broker-side trailing or intrabar BE | removes dead rule; captures runners (MFE 1.06–1.33R) | MED |
| 7 | **Single session cutoff** (align 14:30 vs 14:45); consider last entry ≤14:00 for ≥2h runway | removes contradiction, fewer truncated trades | MED |
| 8 | **Pre-event proximity gate 60m** (conditional on silver-only/extended bar) | mixed evidence (also blocks 2 winners at 90m) | LOW-MED |
| 9 | **E3 conflict tie-break** ("exactly one STRONG side decides") | raises trade count, ~78% hypothetical WR | SPECULATIVE |
| 10 | Clarify `opposing_absorption` direction; fix `target_tp` formula | latent correctness | MED (latent) |

## Open governance issues

- **Champion ambiguity**: pre-reg says both configs passing Stage 2 are eligible, higher
  14d stressed net wins; tie → 3-Agent+GC. Option 2 has higher net (+$121.05 vs +$109.12)
  but fails `trades ≥ 10` (4 trades). Under strict reading only 3-Agent+GC is eligible.
- **Holdout D not yet spent** — paused for this retrospective.
- **Trade-count fragility**: combining fixes #1–#5 will cut trade count below 10 in-sample
  (6–9 trades). Must pair with #9/#5 (anchor fallback restores 2-agent entries) and/or
  extend the test window; cannot re-tune on the same 14 days (version bump + fresh days).
- All per-rule deltas are in-sample on n=11 and optimistic; only forward tests count.
