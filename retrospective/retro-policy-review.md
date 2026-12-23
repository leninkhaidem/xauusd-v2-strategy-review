**Conclusion:** In-sample evidence says v2.3.0’s win rate is suppressed mainly by (1) a TP set beyond the typical MFE, (2) re-allowing MARKET entries after extended bars, (3) silver-only macro votes, and (4) orderflow-only E4 qualification. M1 breakeven is **not** a net flaw in this sample — it saved a full loss on 11-06 in both configs. Two-agent under-trading is primarily an anchor/STOP_TOO_WIDE problem, not a signal-quality problem.

### Ranked flaws

1. **TP 1.4R is too far; no partial/trailing; management is wake-sampled** — **HIGH / evidence-backed (in-sample)**  
   `playbook.md:64-66`, `lead_desk_pm.md:36,43-44`. MFE in R: three losses/small wins topped at 1.06–1.33R (`v2a_05` 1.06R → −1R; `v2a_04` 1.07R → BE; `v2b_01b` 1.33R → +0.48R; `v2b_04` 1.28R → +0.33R); only 4 trades reached ≥1.4R. Counterfactual TP=1.0R (M5 bars, no stress): **8W/3L = 72.7%, +0.455R** vs 54.5%, +0.178R. Proposal: TP 1.0–1.2R (or 50% at 1.0R + runner); broker-side trailing rather than 15-min wake sampling (v2a_05 shows intrabar spikes missed).

2. **Entry-extension guard removed in v2.3.0** — **HIGH / evidence-backed**  
   `CHANGELOG.md`, `playbook.md:52-58`. Ratio ≥1.98: 0 TP, 3 SL, 1 +0.48R (`v2b_05` 2.23, `v2c_01` 1.98, `v2a_05` 3.00, `v2b_01b` 2.43); ratio ≤1.65: 4 TP, 1 BE, 1 SL, 1 +0.33R. Proposal: restore MARKET bar-ratio cap ≤1.8–2.0× ATR; consider shock at >2.5× ATR.

3. **Macro silver-dominant vote arithmetic** — **HIGH / evidence-backed (n=5)**  
   `macro_analyst.md:34-49`. DXY/USDJPY ±0.05% deadbands often neutral; XAG ±0.10% dominates and is autocorrelated with gold. Silver-only entries: `v2b_01a` +1.349R, `v2b_02` +1.48R, `v2b_03` −1.002R, `v2b_05` −1.003R, `v2c_01` −1.000R = **40% win, −0.18R sum**; multi-asset: 4/6 positive, **+2.45R sum**. Proposal: require ≥2 votes from distinct classes (DXY or USDJPY must confirm; XAG tie-break only), or normalize thresholds by asset volatility.

4. **E4 lets orderflow STRONG alone carry LEAN+LEAN consensus** — **HIGH / evidence-backed (n=2)**  
   `playbook.md:44-47`. `v2b_03` and `v2b_05` were structure LEAN + macro LEAN, qualified only by orderflow STRONG → both −1R. Option 2 (no orderflow, E4 requiring structure/macro STRONG) had 0 full losses. Also E5 ignores LEAN-opposite orderflow. Proposal: require at least one of structure/macro STRONG; orderflow confirms only; block or downgrade on any opposite orderflow.

5. **Stop-geometry OR anchor & STOP_TOO_WIDE** — **HIGH (2-agent) / MEDIUM-HIGH**  
   `playbook.md:60-63`, `structure_analyst.md:56-63`. Seven consensus-valid O2 wakes skipped (o2a_03 STRONG+STRONG 5.0× ATR; o2c_03 STRONG+STRONG 5.76×; o2a_02 3.79×; o2b_01 2.87×; o2c_04 2.97×) → O2 4 trades, fails trades≥10. Structural `invalidation_sl` picks the farther of bar high/pivot (`max` BEAR / `min` BULL), not nearest; 3-agent fits 1.5–2.5 ATR only via GC VAH/VAL. All 4 full losses stopped in 33–47 min (stops 1.44–2.1× ATR). Proposal: explicit anchor precedence + non-GC fallback (VWAP/PDH-PDL/recent M15 pivot/entry ±1.5× ATR); fix structural invalidation to nearest valid pivot; allow 1.5–3.0× ATR or close-confirmed stops.

6. **Session-cutoff contradiction & late-entry truncation** — **MEDIUM / evidence-backed**  
   `playbook.md:24` forced-WAIT at ≥14:45Z vs `playbook.md:35` no entry at/after 14:30Z. `v2b_02` entered exactly 14:30:00Z and won +1.48R; two late entries flattened at 16:00 (`v2b_01b` +0.48R, MFE 1.33; `v2b_04` +0.33R, MFE 1.28); O2 late re-entry ended −0.011R. Proposal: single cutoff; consider last entry 13:45–14:00 or ≥2h runway.

7. **M2 bank at +0.75R is a dead rule; no M1/M2 precedence** — **MEDIUM / evidence-backed**  
   `playbook.md:72-79`. **0 CLOSE actions in 364 decisions** (345 WAIT/15 entries/4 MANAGE): requires ≤15m event or ALL specialists STRONG-opposite (often impossible when orderflow NEUTRAL/ABSORPTION). Both M1 (≥0.8R) and M2 (≥0.75R) can satisfy at once with no priority. Proposal: redesign to 2-of-3 opposite or ≥1.0R before ≤30m event; define M1>M2; or delete.

8. **M1 breakeven at +0.8R — keep, don’t remove** — **LOW / evidence-backed**  
   `playbook.md:72-75`. M1 fired 4 times; only wake-sampled. In 3-agent, 11-06 MFE 1.07R then retraced; no-M1 counterfactual = full SL at 16:00; M1 saved −1R→0R. `v2b_02` reached TP anyway; `v2b_01b` ended +0.48R at session end; O2 same 11-06 saved too. No premature BE exit observed. The real gap is intrabar management (`v2a_05` MFE 1.06R never BE’d because spike occurred between wakes).

9. **Structure `target_tp` formula wrong-side / “nearest” contradiction** — **MEDIUM (latent) / evidence-backed**  
   `structure_analyst.md:56-63`. Uses `min` for BEAR / `max` for BULL without strict side filter; `v2b_03` emitted `target_tp=3647.769` for a SELL at 3635.8 (above entry). Fix: filter strictly profit-side of `C`, then nearest (max below C for BEAR, min above C for BULL), else null.

10. **Pre-event proximity gap** — **MEDIUM / mixed evidence**  
   `playbook.md:30-31` blocks only ≤30m. Three losses entered 60–90m before a HIGH event and stopped during pre-event drift (`v2b_03` 60m, `v2c_01` 90m, `v2a_05` 90m); a 90m gate also removes winners `v2a_03` (45m) and `v2c_03` (60m). Test 60m or conditional on silver-only/extended-bar entries.

11. **`opposing_absorption` direction-blind & E5 near-vacuous** — **LOW / speculative**  
   `orderflow_analyst.md:44-56`. Absorption forces conviction NEUTRAL; `opposing_absorption` is defined relative to `cvd` sign, not trade direction. Clarify or align to trade side.

12. **Selectivity / trade-count fragility and Option 2 champion ambiguity** — **MEDIUM governance**  
   11 trades/14 days, 4 zero-trade days; O2 has 9 `NO_STRONG_CONVICTION`, 10 `MACRO_NEUTRAL`, 8 `DIRECTION_CONFLICT`. Tightening macro/E4/ratio will cut below `trades >= 10`; pair with anchor fallback. `pre_registration.md:53-60` calls O2 informational yet requires Stage-2 pass for eligibility while O2 fails `trades>=10` despite higher net (+$121.05 vs +$109.12) — clarify before Holdout D.

### Must NOT change (risk controls)
- R1 30m pre-HIGH standdown; R2 shock/liquidation halt; R3 max 2 losses/session + session flatten; max 1 position/symbol; `session_losses>=2` forced wait.
- Stop always present; never removed; never widened after entry; never tightened into a loss; no averaging/counter-trend re-entry; never `CLOSE` a losing position with intact stop; no discretionary exit fiddling.
- MARKET-only entries (keep v2.3.0 fix; no resting limits).
- Categorical conviction scale (no numeric confidence thresholds), E1–E3 consensus core, blindness/isolation rules, stress cost parameters, single untouched Holdout D shot, version-bump-before-retune discipline.

**Caveat:** counterfactuals use M5 mid bars (M15 for 12-01), ignore stress slippage/spread/commission and wake granularity; n=11 in-sample. Treat TP 1.0R, ratio cap, silver-only and E4 changes as v2.4.0 hypotheses to validate on fresh days/holdout, not as same-day re-tuning of frozen v2.3.0. No files were modified.