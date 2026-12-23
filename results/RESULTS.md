# Results summary (stressed scores)

Costs: 2000ms latency, 100pts slippage, $7/lot commission, $10,000 equity. 3-digit XAUUSD.

## 3-Agent + GC, v2.3.0 — 14-day dev set (Weeks A+B+C)

| Run | Window | Trades | Wins | Losses | Net | PF | Avg R | Worst DD | WR |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| run_v230_wka | Week A | 3 | 2 | 1 | 21.30 | 1.593 | 0.064 | 35.94 | 66.7% |
| run_v230_wkb | Week B | 6 | 4 | 2 | 72.97 | 1.966 | 0.210 | 41.11 | 66.7% |
| run_v230_hc | Holdout C | 2 | 1 | 1 | 14.85 | 1.349 | 0.254 | 42.53 | 50.0% |

Combined: **11 trades, 7 wins, 4 losses, net +$109.12, PF 1.709, avg R 0.178, strict WR 63.6%**.

Trades (stress simulation):

| Run | Case | Side | Vol | Entry | Exit | Exit reason | Net $ | R |
|---|---|---|---:|---:|---:|---|---:|---:|
| run_v230_wka | v2a_03 | BUY | 0.03 | 3941.711 | 3960.774 | EXIT_TP | 56.98 | 1.199 |
| run_v230_wka | v2a_04 | SELL | 0.03 | 4045.504 | 4045.345 | EXIT_SL | 0.27 | 0.006 |
| run_v230_wka | v2a_05 | BUY | 0.02 | 3953.754 | 3935.852 | EXIT_SL | -35.94 | -1.012 |
| run_v230_wkb | v2b_01 | SELL | 0.05 | 3650.485 | 3637.661 | EXIT_TP | 63.77 | 1.272 |
| run_v230_wkb | v2b_01 | SELL | 0.03 | 3644.43 | 3638.381 | EXIT_SESSION_END | 17.94 | 0.480 |
| run_v230_wkb | v2b_02 | SELL | 0.03 | 3695.876 | 3677.856 | EXIT_TP | 53.85 | 1.285 |
| run_v230_wkb | v2b_03 | SELL | 0.03 | 3636.279 | 3649.911 | EXIT_SL | -41.11 | -1.014 |
| run_v230_wkb | v2b_04 | SELL | 0.04 | 3675.767 | 3672.467 | EXIT_SESSION_END | 12.92 | 0.253 |
| run_v230_wkb | v2b_05 | SELL | 0.02 | 3675.055 | 3692.187 | EXIT_SL | -34.40 | -1.013 |
| run_v230_hc | v2c_01 | SELL | 0.03 | 3760.075 | 3774.183 | EXIT_SL | -42.53 | -1.013 |
| run_v230_hc | v2c_03 | SELL | 0.03 | 3644.564 | 3625.365 | EXIT_TP | 57.39 | 1.520 |

## Option 2 — 2-Agent MT5-only (structure+macro, no GC), v2.3.0 — 14-day dev set

| Run | Window | Trades | Wins | Losses | Net | PF | Avg R | Worst DD |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| run_o2_wka | Week A | 1 | 1 | 0 | 0.27 | n/a | 0.006 | 0.00 |
| run_o2_wkb | Week B | 2 | 1 | 1 | 63.40 | 168.717 | 0.631 | 0.38 |
| run_o2_hc | Holdout C | 1 | 1 | 0 | 57.38 | n/a | 1.520 | 0.00 |

Combined: **4 trades, 3 wins, 1 losses, net +$121.05, PF 321.23, avg R 0.697**.

Trades:

| Run | Case | Side | Vol | Entry | Exit | Exit reason | Net $ | R |
|---|---|---|---:|---:|---:|---|---:|---:|
| run_o2_wka | o2a_05 | SELL | 0.03 | 4045.504 | 4045.345 | EXIT_SL | 0.27 | 0.006 |
| run_o2_wkb | o2b_05 | SELL | 0.05 | 3650.485 | 3637.66 | EXIT_TP | 63.77 | 1.272 |
| run_o2_wkb | o2b_05 | SELL | 0.02 | 3638.262 | 3638.381 | EXIT_SESSION_END | -0.38 | -0.011 |
| run_o2_hc | o2c_01 | SELL | 0.03 | 3644.564 | 3625.366 | EXIT_TP | 57.38 | 1.520 |

## v2.4.0 day-1 diagnostic (2026-11-02, fixed TP 1.0R, old stop geometry)

0 trades, net $0.00. 13 WAIT decisions. 14:00/14:15 E1–E5 passed but `STOP_TOO_WIDE` (structural invalidation 3.7–3.8×ATR). See `retrospective/DAY1_MISS_REVIEW.md`.

## v2.5.0 1-day pilot (2026-11-02, geometry fix + fixed TP 1.0R)

- Trade: BUY 0.03 @3937.267 (stressed fill) / SL 3923.827 / TP 3951.547 → EXIT_TP, net **+$42.63**, R **+1.057**, commission $0.21.
- 1 trade, 1 win, strict WR 100% (n=1).

## v2.5.0 day-2 (authorized single day, 2026-11-03)

- 1 trade: BUY 0.03 @3963.682 (stressed fill) / SL 3947.918 / TP 3980.73 → **EXIT_SL**,
  net **-$47.50**, R **-1.012** (stressed).
- 1 trade, 0 wins, 1 loss, strict WR 0% (n=1).
- Running v2.5.0 2-day total: 2 trades (1W/1L), stressed net **-$4.87**.
