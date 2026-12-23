## V2.3.0 XAUUSD Loss Autopsy — Structured Report

### 1. Trade-by-trade root causes (4 full stops + 1 BE)

| Trade | Entry / Hold | Macro verdict (votes) | Structure | Flow | Bar range ×ATR / close_pos | Ext. from VWAP | Stop ×ATR | Root cause |
|---|---|---|---|---|---|---|---|---|
| **v2c_01** SELL −$44.28 | 12-08 13:30 / 32m | LEAN_BEAR 0.40 — **silver-only** (DXY, USDJPY deadband) | STRONG_BEAR clean break | STRONG 5/5 | **1.98** / 0.08 | **1.07** | 1.86 | (c) extended near-exhaustion bar closing on low → 15-pt snapback; (a) silver-only macro not USD-confirmed. Not event-related (JOLTS 90m away). |
| **v2b_03** SELL −$40.26 | 12-16 13:45 / 48m | LEAN_BEAR 0.35 — **silver-only** | **LEAN** (cp 0.69, no clean break) | STRONG 4/1 | 1.65 / 0.69 | 0.25 | **1.44** | (a) weakest macro, silver-only; (d) stop at VAH 3649.79 sat 2.87 ATR below real swing_high 3662.55; 13.4-pt noise bounce stopped it, then price fell to 3618. Entered 15m after Core Retail Sales blackout ended. |
| **v2b_05** SELL −$33.86 | 12-15 14:00 / 38m | LEAN_BEAR 0.58 — **silver-only** | **LEAN** (2.23 cap) | STRONG 5/5 | **2.23** / 0.10 | **2.84** | 2.10 | (c) extreme chase after climax down bar far below value; mean-reversion bounce never recovered. 30m after Core PPI. |
| **v2a_05** BUY −$34.50 | 11-03 13:30 / 98m | STRONG_BULL 0.78 (3-leg) | **LEAN** (3.00 climax, cp 0.89) | STRONG 5/0 | **3.00** / 0.89 | **1.90** | 1.91 | (c) climax-bar chase at +1.9 ATR above VWAP; faded immediately; event at 15:00 coincidental (peak +0.64R never near +0.8R/TP). |
| **v2a_04** SELL BE $0 | 11-06 14:00 / 47m | STRONG_BEAR 0.78 (3-leg) | LEAN 0.45 (no strong break) | NEUTRAL | 1.02 / 0.11 | 0.54 | 1.44 | (b)/(e) post-NFP chop + weak structure; **M1 BE worked** — price later hit 4056 (near original SL 4059.68), so BE saved ~1R. |

### 2. Losses vs 6 wins — commonalities
- **Macro quality:** 3/4 losses were **silver-only** macro (XAG is gold's own high-beta proxy; DXY+USDJPY in deadband), with lowest confidences 0.35–0.58. Winners: only 2/6 silver-only, and both had STRONG structure clean break + orderly bar.
- **Strength bar:** 3/4 losses had **structure LEAN** (no clean break or ratio-capped); all 4 losses had **STRONG orderflow** (momentum chasing), whereas only 3/6 winners did.
- **Entry extension:** 4/4 losses on bars ≥1.65× ATR (mean 2.22) vs 5/6 winners ≤1.61 (mean 1.54); directional distance from VWAP mean 1.52 ATR (losses) vs 0.90 (wins).
- **Only-flow trades:** both trades where orderflow was the *sole* STRONG (structure LEAN + macro LEAN) lost (v2b_03, v2b_05). Zero winners fit that bucket.
- **Post-release chop:** 3/4 losses + BE entered 15–30 min after a HIGH release.
- **Stop width:** losses mean 1.83× ATR vs winners 1.55×; v2b_03's 1.44× was noise-stopped (direction was right).

### 3. Avoidability & proposals (quantified on n=11; baseline net from journals $118.03, strict WR 54.5%, PF 1.77, avgR +0.21)

1. **Tighten E4 — orderflow STRONG alone no longer satisfies the strength bar (require structure or macro STRONG).** Removes v2b_03 & v2b_05, keeps all 6 winners → n=9, **WR 66.7%**, net +$192, PF 3.44, avgR +0.48. *Overfit risk: LOW* (categorical, mechanistic). Caveat: n=9 < pre-reg Stage-2 minimum 10 trades.
2. **Reinstate the v2.2.0 anti-extension MARKET guard** (skip if last M15 bar ≥ ~2.0× ATR or directional distance from projected VWAP > ~1.5× ATR). v2.3.0 removed this assuming the ATR stop absorbed extension — refuted by v2a_05/v2b_05/v2c_01. Removes v2a_05 & v2b_05, keeps all 6 winners → n=9, **WR 66.7%**, net +$186, PF 3.20. *Overfit risk: MODERATE* (separation thin: max kept winner 1.21 vs first removed 1.90; fix threshold by mechanism, not sweep).
3. **Silver-only macro validation:** require ≥1 USD leg (DXY/USDJPY) for STRONG macro; if only XAG votes, allow only with structure STRONG_* clean break + orderly bar ≤1.5× ATR. Removes v2c_01, v2b_03, v2b_05, keeps both silver-only winners → n=8, **WR 75%**, net +$236, PF 7.85. Unconditional silver-only ban: n=6, WR 66.7%, net +$113.5 (loses two big winners). *Overfit risk: MODERATE-HIGH* (two-feature conditional).
4. **Stop anchored to real structural invalidation** (swing high/low + 0.25 ATR when within 2.5× ATR; skip if wider; enforce 1.5× floor). Converts v2b_03 to ~+1R session-end win (stop 3659.6 survives 3646.4 max, direction right). *Overfit risk: MODERATE* (changes geometry/R:R on other trades; needs fresh run).
5. **Post-HIGH-release cooldown** (no entry on first wake after blackout clears; require one closed post-release M15 bar). Removes v2b_03 but also v2b_04 (win) → roughly neutral WR (+0–5pp). *Overfit risk: HIGH.*

**Recommended path:** P1 alone or P1+P2 hits 60–70% WR (66.7% on 9 trades; 75% on 8) with positive expectancy. Keep **M1 BE unchanged** (positive-EV, saved v2a_04). Per pre-registration, bump the playbook version and do not re-tune on the same 14 days; trade-count threshold (≥10) will need explicit acknowledgement or a fresh window.

### Caveats
- Small sample (n=11); all per-rule deltas are in-sample and optimistic.
- Sum of `sim_trades.net_pnl_usd` = $118.03 vs reported $109.12 (accounting difference); relative comparisons unaffected.
- v2c_01 and v2a_05 were genuine reversals (wider stops would not have saved them); only entry-quality/extension filters avoid them.