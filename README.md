# XAUUSD V2 Clean Slate Strategy — Independent Review Package

This repository contains the full strategy definition and evaluation record of an
XAUUSD intraday multi-agent trading strategy ("V2 Clean Slate", current frozen version
`v2.5.0`), packaged for an independent review.

**Goal of this review:** find anything we are missing in hindsight — design flaws,
overfitting, statistical/interpretation errors, and concrete improvements — especially
regarding **win rate (target 60–70%) with positive stressed expectancy**.

## Contents

| Path | What it is |
|---|---|
| `strategy/playbook.md` | **Frozen v2.5.0 Lead Desk PM playbook** — the core strategy rules (entry gate E1–E5, rails R1–R3, stop geometry, fixed 1.0R TP, management M1/M2). |
| `strategy/prompts/lead_desk_pm.md` | PM system prompt (submission schema, arithmetic requirements, stop-building steps). |
| `strategy/prompts/structure_analyst.md` | Structure analyst prompt + categorical conviction rubric. |
| `strategy/prompts/macro_analyst.md` | Macro analyst prompt (DXY/USDJPY/XAG vote arithmetic + scrubbed macro headlines). |
| `strategy/prompts/orderflow_analyst.md` | GC order-flow analyst prompt (CVD, volume profile, VWAP, absorption). |
| `strategy/pre_registration.md` | Pre-registered evaluation criteria, version history, iteration pre-registrations. |
| `strategy/CHANGELOG.md` | Version history of playbook/prompt changes. |
| `strategy/status.md` | Live orchestrator status notes (run dirs, results, next steps). |
| `retrospective/` | Sub-agent and orchestrator retrospective reports on v2.3.0 losses and the v2.4.0 day-1 miss; includes the two high-effort design reviews. |
| `evaluation/` | Handoff notes, morning report, sweep progress log, desk protocol. |
| `results/RESULTS.md` | Compact summary of all stressed backtest scores and per-trade outcomes. |

## Evaluation setup (summary)

- Instrument: XAUUSD, 3-digit CFD pricing, 15-minute bars, session `us_morning`
  13:00–16:00 UTC, new-entry cutoff 14:30 UTC, forced flat from 14:45 UTC, 13 wakes/day.
- Costs (stress profile applied to every score): 2000 ms decision latency, 100 points
  slippage, $7.00/lot commission, 3-digit specs, $10,000 starting equity.
- Evaluation was blind: analysts and PM never saw real dates, journals, scores, or PnL.
- Dev set: 14 days (Week A 2026-11-02..06, Week B 2026-12-14..18, Holdout C
  2026-12-01/04/08/10). Holdout D (5 untouched days) is **not yet used**.
- "Strict win rate" here = closed trades with `net_pnl_usd > 0` ÷ closed trades.

## What we would like from you

Please read the strategy files and the retrospective/results, then answer:

1. **Is the strategy logically coherent and likely to have positive stressed expectancy?**
   Any rules that contradict each other, are under-specified, or are likely to be
   misapplied by an LLM PM?
2. **Win rate vs R:R:** fixed TP is 1.0R with stops 1.5–2.5×ATR. Is there a better
   exit/management design (partial TP, trailing, BE placement, M2 rule) to reach a
   durable 60–70% win rate *and* positive expectancy?
3. **Entry gate E1–E5 / specialist rubrics:** what is missing or wrong (e.g. macro
   silver-only votes, E3 direction conflicts, E4 strength requirement, orderflow-only
   STRONG)? Should any gate be tightened/loosened?
4. **Stop geometry (v2.5.0):** primary structural invalidation with 0.25×ATR buffer, then
   fallback anchors (GC val/vah, VWAP, POC, prior-session H/L, last-bar extreme), then
   1.5×ATR floor fallback. Is this sound? Any hidden failure modes?
5. **Statistical/process issues:** sample sizes (11 trades over 14 days; 4 trades in the
   2-agent variant; 1-day pilots), pre-registration gaps, selection bias, overfitting
   from iterating on the same 14 dev days.
6. **One concrete change** you would prioritize next, and what you would stop doing.

## Known caveats (stated honestly)

- The v2.3.0 14-day sample is only 11 trades; per-rule counterfactuals are in-sample and
  optimistic.
- The 14-day dev set has been reused across versions (v2.1→v2.5); Holdout D is untouched
  but small (5 days).
- v2.3.0's single same-day win on 2026-11-02 came from a PM stop-geometry deviation from
  the written playbook (documented in `retrospective/DAY1_MISS_REVIEW.md`).
- The v2.5.0 geometry fix changed stop placement rules for existing setups as well as
  recovering previously skipped `STOP_TOO_WIDE` wakes (disclosed in pre-registration).
- The current v2.5.0 change has only a 1-day pilot result at packaging time.
