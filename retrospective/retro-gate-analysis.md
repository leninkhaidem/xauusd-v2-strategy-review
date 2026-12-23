## v2.3.0 XAUUSD Retrospective — Entry/Exit Quality & False Negatives

**Read-only analysis; repo untouched** (temp scripts in `/tmp` only). Data: 11 trades / 182 decisions across `run_v230_{wka,wkb,hc}`.

### 1. Win vs loss profile (n=11: 4 TP + 2 session-end = 6W; 4 full stops; 1 BE)

| Case | Time | Outcome | stopATR | barR | Conv (S/M/O) | ofOnly | DXY | minHi |
|---|---|---|---|---|---|---|---|---|
| v2a_03 | 14:15 | **TP** | 1.58 | 1.61 | LEAN/STRONG/STRONG | – | N | 45 |
| v2b_01a | 13:30 | **TP** | 1.53 | 1.34 | STRONG/LEAN/STRONG | – | N | – |
| v2b_01b | 13:45 | **+18** | 1.76 | 2.43 | LEAN/STRONG/N | – | N | – |
| v2b_02 | 14:30 | **TP** | 1.45 | 1.11 | STRONG/LEAN/STRONG | – | N | 1380 |
| v2b_04 | 14:00 | **+16** | 1.46 | 1.01 | LEAN/STRONG/N | – | B | – |
| v2c_03 | 14:00 | **TP** | 1.52 | 0.95 | STRONG/STRONG/N | – | B | 60 |
| v2a_04 | 14:00 | BE | 1.44 | 1.02 | LEAN/STRONG/N | – | B | – |
| v2a_05 | 13:30 | **−35** | **1.91** | **3.00** | LEAN/STRONG/STRONG | – | bear | 90 |
| v2b_03 | 13:45 | **−40** | 1.44 | **1.65** | LEAN/LEAN/STRONG | **yes** | N | 60 |
| v2b_05 | 14:00 | **−34** | **2.10** | **2.23** | LEAN/LEAN/STRONG | **yes** | N | 1410 |
| v2c_01 | 13:30 | **−44** | **1.86** | **1.98** | STRONG/LEAN/STRONG | – | N | 90 |

**Separators (all n≤11, treat as hypotheses):**
- **stopATR ≥1.8 → 0W/3L; <1.8 → 6W/1L/1BE (86% non-BE).** Loser avg 1.83 vs winner 1.55; two widest stops (2.10, 1.91) both lost.
- **barR ≥1.6 → 2W/4L (33%); <1.6 → 4W/0L/1BE.** Loser avg 2.22 vs winner 1.41 → entering late in an extended M15 bar is the "chasing" signature.
- **orderflow-STRONG-only (S&M both LEAN) → 2/2 lost.**
- **Time:** 3/4 losses at 13:30–13:45; ≥14:00 → 4W/1L/1BE. Likely *confounded* with barR/stop (earliest wakes had the extended bars).
- **minHi=None → 3W/1BE/0L**; minHi=90 → 0/2. **US500≤−0.9 → 1W/3L.** **DXY-bullish shorts → 2W/1BE/0L.** All small-n.
- Conviction count (nStrong≥2 67% vs 1 50%) did not cleanly separate.

### 2. WAIT scan (168 WAITs)
90 forced (no reports: post-1445 65, pre-high 32, blackout 23, outside-session 12); 37 position-open (hold bracket); **41 flat entry-candidate gate evals**:
- **23 E3 opposite-direction conflict (56%)**, 8 E3-macro-neutral, 3 E3-struct-neutral → **E3 involved in 34/41 (83%)**.
- E5 alone 2, E1 alone 1, **E4 STRONG alone only 1 (2.4%)**, PASS_ALL/geometry 1 (STOP_TOO_WIDE 3.70ATR).

**False negatives:**
- **Loosening E4 barely matters**: only 1 LEAN-LEAN case (v2b_02 13:00 LEAN_BULL/LEAN_BULL/NEUTRAL) → forward −1.78 ATR, would-have-been *loss*. Adding LEAN-LEAN trades adds no edge here.
- **E3 conflicts are the real missed-trade pool**: flow direction (when non-neutral) 8 hypWin/4 hypLoss, mean end **+1.34 ATR**; structure-dir 7/15 (~0 ATR); macro-dir 9/7. Rule "exactly one STRONG side breaks the E3 tie" → 16 evals (~9 unique setups): **7W/2L/7none ≈ 78% resolved win rate.** Plausible recovery, but speculative.

### 3. Ranked changes to reach 60–70% without hurting expectancy

| Rank | Change | Effect on n=11 | Conf |
|---|---|---|---|
| **1** | **Cap stop width at ~1.8×ATR (skip if wider)** — tighten playbook's 2.5× ceiling | 6W/1L/1BE, net **+$231** vs +$118 gross, PF 6.7 | Med-High |
| **2** | **Require structure OR macro STRONG in E4** (don't let orderflow alone satisfy E4) | Removes 2/2 ofOnly losers; with #1 → **0 losses** | Med |
| **3** | **Extension guard:** skip MARKET entry when entry M15 bar ratio ≥~1.6 (or require 1-wake confirmation / normalised bar) | Removes v2b_03; also 2 winners (threshold-sensitive) | Med-Low |
| 4 | **E3 conflict tie-break** (single-STRONG side, else orderflow) — *false-negative recovery, not a loss filter* | Adds ~5 hypothetic wins / 2 losses; raises trade count & expectancy | Speculative |
| 5 | Macro/session tweaks: skip shorts when US500≤−0.9ATR; require DXY-tailwind; avoid the 60–90m pre-event window | small-n, mixed | Speculative |
| 6 | Partial TP (50% at +0.8–1.0R) / BE | Does **not** fix the 4 full stops (never reached +0.8R); only locks the 2 session-end runners & BE | Low (win-rate), improves PF |

**Bottom line:** Win rate is not limited by E4/STRONG requirements or by too-few entries — it's limited by *entry quality*: wide-stop and post-extended-bar entries produced all 4 full stops. Tightening stop width (#1) plus the E4 anchor (#2) removes all 4 losers at the cost of zero winners in-sample, lifting non-BE win rate from 60% → **75–100%** and roughly doubling net. E3 conflicts are a separate, larger false-negative pool but a speculative forward-test item, not a proven win-rate lever.

**Caveats:** n=11 trades / 41 gate evals; thresholds (1.8 ATR, barR 1.6) are in-sample and data-sniffed — forward-validate before freezing. My gross net (+$118) differs slightly from stated +$109.12 (commissions/spread). Winner/loser separation is confounded (wide bars → wide stops), so treat #1/#3 as one "no-chasing/no-wide-stop" mechanism rather than independent edges.