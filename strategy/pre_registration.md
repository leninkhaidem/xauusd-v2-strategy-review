# V2 Clean Slate — Pre-Registered Evaluation Criteria

Frozen: 2026-12-22 (before any V2 blind run).
Harness: pi / model `spark-q4-35b2` (litellm, DGX Spark endpoint), inherited by all
subagents. (Earlier cohorts ran on earlier endpoint models; the v2.3.0 Stage 1 sweep is
bound to `spark-q4-35b2`.)
Playbook: `playbook.md` (frozen v2.5.0), specialist prompts in `prompts/` (v2.5.0); see
Version history for the bumped versions.

All metrics are **stressed** (`--stress --stress-latency-ms 2000 --stress-slippage-points 100
--stress-commission-per-lot 7.0`), 3-digit XAUUSD specs, `--account-equity 10000`,
`--blind-date`, `--allow-macro-text-in-blind`, `--flatten-at-session-end`.
`--blind-date` and `--allow-macro-text-in-blind` are the mandatory blind-eval session flags:
the harness (`wake.py advance`) fails closed when a blind session lacks
`--allow-macro-text-in-blind`, which delivers the scrubbed `macro_news` snapshot to the
`macro@v2` Context Profile. Specialist slices are Context Profiles projections
(`scripts/v2_clean_slate/strategy_config.py` pins the role→profile mapping; the ad-hoc
`slice_ctx.py` slicer is retired); the macro profile keeps the prompt-named calendar-event
fields under `calendar_state` and emits no duplicate `calendar_events` alias.

## Stage 1 — Falsification gate: V2 (3-Agent + filtered GC) on Weeks B+C (9 days)

Run FIRST (Week B = 2026-12-14..18, Holdout C = 2026-12-01/04/08/10). Shuffled opaque case IDs.

PASS (all must hold) → proceed to Stage 2:
1. `net_pnl_usd > 0`
2. `profit_factor >= 1.5`
3. `avg_r > 0`
4. `trades >= 6` (guards against over-filtering)
5. `worst_session_dd_usd >= -100.0` (i.e. max DD ≤ $100)
6. Breadth: at least 3 sessions with positive net PnL, and no single session contributes
   more than 60% of total gross profit
7. Blindness audit PASS: `0` date leaks, `0` forbidden reads, exact expected specialist spawn
   counts, `0` unclean kills; `0` INVALID/BLOCKED submissions other than risk-engine vetoes

FAIL (any of the above) → stop; forensic autopsy of the 9-day run; do NOT re-tune V2 on the
same days without bumping the playbook version and recording the change.

## Stage 2 — 14-day dev-set verdict: V2 (3-Agent + filtered GC) on Weeks A+B+C (14 days)

Only if Stage 1 PASS; frozen V2, no rule changes.

PASS (all must hold) → V2 becomes the dev-set champion config:
1. `net_pnl_usd > 0`
2. `profit_factor >= 1.5`
3. `avg_r > 0`
4. `trades >= 10`
5. `worst_session_dd_usd >= -120.0`
6. Per-week consistency: each of Week A, Week B, Holdout C window has stressed net PnL
   `>= -50.0`
7. Blindness audit PASS

## Option 2 control — `$0/mo` 2-Agent MT5-only, same frozen V2, same 14 days

Same Stage-1/Stage-2 thresholds applied for informational ranking (no independent pass/fail).

Champion selection for the single Holdout D shot:
- Both configs that pass Stage 2 are eligible.
- Holdout D shot goes to the config with the higher 14-day stressed `net_pnl_usd`;
  tie → 3-Agent + GC.

## Stage 3 — True OOS: Holdout D (5 untouched consecutive trading days), run ONCE blind

Selected only after Stage 2 champion freeze. `--cost-only` GC quote first; explicit user
approval before any Databento spend above $0. Frozen champion rules untouched.

PASS (all must hold):
1. `net_pnl_usd > 0`
2. `profit_factor >= 1.3`
3. `avg_r > 0`
4. `trades >= 5`
5. `worst_session_dd_usd >= -80.0`
6. Blindness audit PASS

FAIL → V2 is not validated; no skill codification, no live/demo transition.

## Out of scope for pass/fail (reported only)

- Wider session window (needs fresh MT5 tick capture beyond 16:30Z); no effect on Stages 1–3.
- Baseline (unstressed) metrics, commission totals, per-session diagnostics.

## Reporting rules

- Report every session's stressed net PnL, WR, PF, avg R, worst DD (no cherry-picking).
- Also report trade count per week; a config with < 1 trade/week is reported as
  "under-triggered" regardless of PnL.
- `docs/strategy-research-log.md` gets one row per iteration with the exact numbers.

## Version history (pre-run revisions)

- **v2.0.0** (frozen initial): original V2 rules; specialist prompts used free-text
  conviction rubrics.
- **v2.1.0** (pre-sweep calibration fix, recorded BEFORE the 9-day sweep started):
  diagnostic run on one dev day (2026-12-14, v2.0.0) produced 21/21 `LEAN_*`/`NEUTRAL`
  verdicts and 0 trades because the LLM hedged and never emitted `STRONG_*`.
  Fix: specialist conviction rubrics replaced with explicit arithmetic checklists
  ("no hedging" directives) and orderflow `key_levels` pinned to CFD-projected XAUUSD prices.
  No change to the entry gate, geometry, management, or risk rails.
  v2.0.0 diagnostic run artifacts: `scratch/v2_clean_slate/run_wkbc_wkb` (case v2b_02 only).
  The 9-day sweep restarts from a fresh run dir with v2.1.0.
- **v2.2.0** (pre-sweep, 2026-12-22): `macro_analyst` now consumes scrubbed `macro_news`
  headlines (`HL_####` ids in `evidence_ids`, headline flow stated in `summary`); macro
  Context Profile bumped to `macro@v2` keeping only `{headline_id, impact, title, summary,
  currencies, tags, age_seconds}` per headline (drops the `source`/`url`/`provenance`
  `REDACTED` constants and blinded epoch ints). Macro headlines are mandatory in every blind
  evaluation and the live desk (`--allow-macro-text-in-blind`, Massive/Benzinga capture into
  `store/macro_news/`). No change to the entry gate, geometry, management, risk rails, or the
  arithmetic conviction rules. The 9-day sweep restarts from a fresh run dir with v2.2.0.
- **v2.3.0** (pre-sweep, 2026-12-22, after the v2.2.0 1-day pilot `v2b_01`): entries are
  `MARKET` only. Playbook §2 drops the pullback `BUY_LIMIT`/`SELL_LIMIT` entry rule and the
  `<1.8x ATR` + `≤0.5x ATR from reference` MARKET guard (the ATR-scaled stop already absorbs
  the extended-bar risk); §4 pending-order rules kept for legacy orders only; `lead_desk_pm`
  prompt requires `order_type: MARKET` and `ttl_minutes: null`, `expires_at_ns: null`.
  Harness-only adjacent change: `eval prepare --allow-macro-text-in-blind` flag plumbed
  through `prepare_eval_suite`. No strategy platform-code change; no change to the entry
  gate, stop/TP geometry, management, risk rails, or specialist rubrics. Pilot evidence
  (n=1 day, same day v2.1.0 vs v2.2.0): the
  v2.2.0 `SELL_LIMIT` at GC POC never filled while v2.1.0 `MARKET` entries took +1.35R and
  +1.40R. The 9-day sweep runs on v2.3.0.
- **Harness revision (no strategy version bump):** blind-eval harness migrated onto platform
  **Context Profiles** (`structure@v1`/`macro@v2`/`orderflow@v1`, role pins in
  `scripts/v2_clean_slate/strategy_config.py`), `scripts/v2_clean_slate/slice_ctx.py` retired,
  and `--allow-macro-text-in-blind` made a mandatory blind-eval flag so the macro profile
  carries scrubbed `macro_news` headlines. Frozen prompts and playbook content are unchanged.
- **v2.4.0** (iteration 1, 2026-12-23, after the v2.3.0 14-day sweep + retrospective): fixed
  take-profit at **1.0R** (`entry ± 1.0 × stop_dist`). Playbook §2 TP 1.3–1.5R band and
  structural-target clause removed; `lead_desk_pm` R-math/TP constraint updated; provenance
  strings bumped to v2.4.0. No change to the entry gate, stop geometry, management, risk
  rails, or specialist rubrics. Retrospective evidence: 4 trades peaked at 1.06–1.33R without
  touching 1.4R TP; in-sample TP≈1.0R counterfactual strict WR 54.5%→72.7%, avg R
  +0.178→+0.455. Evaluated on the same 14-day dev set (A+B+C); Holdout D untouched.
- **v2.5.0** (iteration 2, 2026-12-23, after v2.4.0 day-1 diagnostic): stop-geometry fix.
  Playbook §2 primary anchor = `structure.metadata.invalidation_sl` buffered 0.25×ATR;
  if wider than 2.5×ATR (or null), try losing-side fallback anchors (GC val/vah, vwap,
  poc, prior-session low/high, last-bar extreme) nearest buffered ≤2.5×ATR; if none fits,
  use the `1.5×ATR` floor (`STOP_FLOOR_FALLBACK`); `STOP_TOO_WIDE` only if ATR
  missing/non-finite or no finite losing-side anchor exists. `structure_analyst`
  `invalidation_sl` = nearest losing-side pivot strictly beyond C, `target_tp` = nearest
  opposing level strictly beyond C (side-filtered). PM prompt stop-building arithmetic.
  TP stays fixed 1.0R. Day-1 diagnostic: 2026-11-02 moved 70.07 pts (7.2×ATR) but v2.4.0
  took 0 trades because §2 had no anchor precedence/fallback and the analyst picked the
  farther pivot (3.70–3.80×ATR invalidation blocked E1–E5-valid wakes at 14:00/14:15);
  v2.3.0's same-day win was an off-playbook PM deviation. 1-day pilot only (user-authorized).

## Iteration 1 — v2.4.0 exit calibration (pre-registered before run)

**STATUS: HALTED after day 1 (2026-11-02) — diagnostic only, 0 trades; the 14-day run
was NOT completed** (superseded by Iteration 2; see below).

**Hypothesis (single change):** v2.3.0's fixed 1.4R take-profit is beyond the typical
realized MFE; setting **fixed TP = 1.0R** (`entry ± 1.0 × stop_dist`) converts the
frequent 1.06–1.33R movers into closed wins and raises both strict win rate and stressed
expectancy without reducing trade count.

**Change (v2.4.0 only):** playbook §2 take-profit band 1.3–1.5R → fixed 1.0R; PM prompt
R-math/target and hard TP constraint updated; provenance strings bumped. No other rule,
gate, geometry, management or specialist rubric touched.

**Test set:** same 14-day dev set (Weeks A+B+C), blind, same stress parameters.

**PASS (all must hold) → KEEP v2.4.0:**
1. `strict_win_rate >= 60%` (closed trades with `net_pnl_usd > 0` ÷ closed trades)
2. `net_pnl_usd > 0` (stressed)
3. `profit_factor >= 1.5`
4. `avg_r > 0`
5. `trades >= 10`
6. `worst_session_dd_usd >= -120.0`
7. Per-week consistency: each of Week A, Week B, Holdout C has stressed net PnL `>= -50.0`

**FAIL (any) →** record result, do not re-tune on the same days without the next version
bump; iteration 2 (entry-quality fixes queued from retrospective) is not mixed into this
iteration.

## Iteration 2 — v2.5.0 stop-geometry fix (pre-registered before 1-day pilot)

**Diagnosis (v2.4.0 day-1 diagnostic, 2026-11-02):** price moved 70.07 pts (7.2× ATR) but
the desk took 0 trades. E1–E5 passed at 14:00/14:15, yet playbook §2 blocked with
`STOP_TOO_WIDE`: `structure.invalidation_sl` was 3.70–3.80× ATR (3.95–4.05× buffered),
GC `val` 3.3–3.4× ATR; §2 had no anchor precedence or fallback, and
`structure_analyst` deterministically picked the farther pivot (BULL `min(Lo, swing_low)`
returned stale 3903.535 instead of last-bar low 3934.681). v2.3.0's same-day win was an
off-playbook PM deviation (1.5×ATR floor despite structural invalidation >2.5×ATR).

**Change (v2.5.0):**
- playbook §2 stop-loss: **primary** = `structure.metadata.invalidation_sl` buffered by
  `0.25× M15 ATR`; used directly if `1.5×ATR <= d <= 2.5×ATR`, widened to `1.5×ATR` if
  closer. **Fallback** only when primary `> 2.5×ATR` or null: losing-side anchors (GC
  val BUY/vah SELL, vwap, poc, prior-session low BUY/high SELL, last closed M15 low
  BUY/high SELL), nearest buffered anchor with `d <= 2.5×ATR`, clamp `< 1.5×ATR` to
  `1.5×ATR`. **Floor fallback** if none fits: `entry ∓ 1.5×ATR` (`STOP_FLOOR_FALLBACK`).
  `STOP_TOO_WIDE` only if ATR missing/non-finite or no finite losing-side anchor exists.
- `structure_analyst`: `invalidation_sl` = NEAREST pivot strictly on the losing side of
  `C` (`max` for BULL, `min` for BEAR); `target_tp` = nearest opposing level strictly
  beyond `C` (side-filtered).
- `lead_desk_pm` prompt: explicit stop-building arithmetic + stop_loss hard constraint.
- TP stays fixed `1.0R` (from v2.4.0); entry gate E1–E5, rails R1–R3, M1/M2 and
  specialist rubrics otherwise unchanged.

**Scope / known behavior changes (disclosed):** this is not only an un-skip change. Fixing
`structure_analyst` to return the *nearest* losing-side pivot changes `invalidation_sl` on
some existing setups, and the revised §2 can therefore place stops differently than v2.3.0
(e.g. clamping near pivots up to exactly 1.5×ATR, or switching to a fallback anchor when
the primary is >2.5×ATR). v2.3.0-vs-v2.5.0 deltas are therefore geometry+TP, not a pure
`STOP_TOO_WIDE` recovery delta. The 1-day pilot evaluates the mechanics; future full-run
comparison must treat this as a version change.

**Pilot (user-authorized: 1 day only; further days/iterations require user approval):**
same day `2026-11-02` (v2.5.0 pilot run, blind, same stress parameters).
Pilot verification (not a full Stage pass):
1. No `STOP_TOO_WIDE` at 14:00/14:15 when E1–E5 pass and a losing-side anchor exists.
2. At least one entry is taken on the day.
3. If a trade closes: report stressed net, strict WR, avg R, exit reason — no re-tuning.

**Subsequent days / full 14-day iteration are NOT authorized until the user reviews the
1-day pilot result.**
