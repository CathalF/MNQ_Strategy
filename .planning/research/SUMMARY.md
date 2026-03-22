# Project Research Summary

**Project:** NQ SSR TradingView Indicator — v1.1 Signals & Backtest
**Domain:** Pine Script v6 — Signal Layer + Companion Strategy() Addition to SSR State Machine Indicator
**Researched:** 2026-03-22
**Confidence:** HIGH (architecture and pitfalls derived from direct source audit of NQ_SSR_Indicator.pine; API signatures from training data through August 2025 — verify against current TradingView docs before code generation)

## Executive Summary

This milestone adds two components to an existing, fully-working 1505-line Pine Script v6 indicator: a signal layer (buy/sell arrows plus alertcondition() calls wired to the SSR state machine's four-phase completion event) and a companion strategy() script (a separate .pine file that replicates the full SSR detection pipeline to enable Strategy Tester backtesting). The core challenge is not the complexity of individual API calls — alertcondition(), label.new(), strategy.entry(), and strategy.exit() are each straightforward — but precision: the signal must hook into the correct execution-order slot inside the existing state machine, and the companion strategy must replicate the indicator's detection logic verbatim without simplification. Any deviation silently corrupts either alert reliability or backtest validity.

The recommended approach is a strict two-phase build. Phase A modifies the existing indicator file with four targeted insertions: add a toggle input, declare two signal boolean vars, insert the signal fire block between line 1235 (confluence block end) and line 1239 (bosConfirmed := false reset), and place two unconditional alertcondition() calls at script scope. Phase B creates NQ_SSR_Strategy.pine as a copy-and-extend of the indicator — Sections 1-8 are the indicator's detection logic stripped of all drawing calls, Section 9 is the new strategy.entry()/strategy.exit() block. The strategy is not a rewrite of SSR logic; it is the indicator's logic in a different compilation context. Completing Phase A before Phase B is non-negotiable: visual validation of signal arrows on chart confirms the detection hook is correct before that logic is duplicated into the strategy file.

The top risk category is silent misconfiguration. alertcondition() firing on every bar the condition remains true (not just the transition bar), strategy.entry() executing after bosConfirmed is reset (producing zero fills), strategy() omitting session gates (inflating backtest win rate), and stop loss referencing sweepExtremePrice instead of fibSweepExtreme (the former is na at entry time) — each of these compiles cleanly and runs without error, but produces wrong output. Prevention requires edge-trigger discipline, strict block ordering, verbatim replication of session gates, and not-na guards before placing orders. All four are documented with prevention code in PITFALLS.md.

## Key Findings

### Recommended Stack

The v1.1 milestone requires no new technology beyond what is already in the v1.0 indicator. All new API calls are from the Pine Script v6 standard library. See STACK.md for full parameter tables with rationale.

**Core additions:**
- `alertcondition(condition, title, message)`: Registers named, user-selectable alert conditions in TradingView's alert dialog. Must appear at unconditional script scope. Two calls required — one per direction. The condition argument must be an edge-trigger boolean, not a persistent state check.
- `label.new()` with `label.style_arrowup` / `label.style_arrowdown`: Buy/sell arrow markers. Already in use for BOS/sweep labels. Push into a dedicated `signalLabelPool` (cap=20) rather than the shared `labelPool` to prevent FIFO eviction of sweep and BOS labels.
- `strategy()` declaration with `commission_type=strategy.commission.cash_per_contract`, `commission_value=4.20` (conservative MNQ round-trip), `slippage=2` (2 ticks), `pyramiding=0`, `calc_on_every_tick=false`. Each parameter is set conservatively — underestimating costs produces misleading backtest results.
- `strategy.entry()` / `strategy.exit()` with `stop=fibSweepExtreme +/- 2` and `limit=zoneMidpoint + 2 * riskDist` (2R target). Must reference fibSweepExtreme, not sweepExtremePrice — the latter is cleared to na before the entry block executes.
- `strategy.close_all()` on a hard-close session window (15:00 CT / 16:00 ET) to enforce the end-of-day flat rule.

**Critical version constraint:** Pine Script v6. The indicator declares `//@version=6`; the strategy must match. Verify `alertcondition()` and `strategy()` parameter names against https://www.tradingview.com/pine-script-reference/v6/ before code generation — training data cutoff is August 2025.

### Expected Features

**Must have — signal layer (table stakes):**
- Buy arrow (green, arrowup style) below signal bar on SSR long confirmation
- Sell arrow (red, arrowdown style) above signal bar on SSR short confirmation
- Edge-trigger firing: arrow draws exactly once on the bar ssrConfStatus transitions to CONFIRMED, never on subsequent bars while the status persists
- alertcondition() for buy signal — separate wirable condition in TradingView alert dialog
- alertcondition() for sell signal — separate call with distinct title so trader can assign different sounds or webhook targets
- showSignals toggle input — consistent with v1.0's 8-toggle pattern; controls arrow visibility only, not alertcondition() registration

**Must have — strategy layer (table stakes):**
- strategy() declaration with initial_capital=50000, commission per contract, slippage, pyramiding=0
- Session filter: no entries during Midday Chop (11:00-13:30 ET) or overnight
- Entry at zoneMidpoint (limit order), stop at fibSweepExtreme +/- 2 points, take profit at 2R
- Hard close at 16:00 ET via strategy.close_all()
- barstate.isconfirmed gate on all strategy.entry() calls (prevents lookahead bias)
- not na() guard on zoneMidpoint and fibSweepExtreme before placing orders

**Should have (differentiators):**
- Structured alert message with ticker, bar time, zone midpoint, and stop reference — enables webhook-to-journal integration
- Signal label text showing zone midpoint and confluence count ("SSR BUY | 19875.50 | Conf:2") — communicates setup quality at a glance; requires promoting confluenceCount from a local variable to var int ssrConfluenceCount
- Daily trade count gate (max 3) in strategy — matches strategy document rule
- Consecutive loss gate (max 2) in strategy — prevents drawdown understatement in backtest
- configSignalSession input — optionally restricts signal arrows to primary sessions

**Defer to v2+:**
- Break-even stop move at 1R — adds complexity; validate base backtest results first
- Custom metrics table (table.new() in strategy) — built-in Strategy Tester panel covers win rate, profit factor, and max drawdown
- Per-session performance breakdown — post-validation analysis tool
- Partial exits (50/25/25) — adds complexity without improving signal quality assessment for the validation phase

### Architecture Approach

The indicator and strategy are Pine Script compilation units with no runtime connection — Pine Script has no private module import system, so the strategy cannot reference the indicator's variables. The indicator file receives four targeted additions to wire the signal layer. The strategy file is the indicator's detection pipeline (Sections 1-8, stripped of drawing calls) plus a new Section 9 for order execution. This copy-and-extend model is the only viable architecture given the Pine constraint. Any attempt to "simplify" the detection logic for the strategy version makes the backtest test a different signal than the indicator displays, destroying its value as a validation tool.

**Major components:**
1. **Signal edge-trigger (new, inside existing indicator file)** — Converts the persistent ssrConfStatus state into a single-bar boolean pulse using a prevSsrConfirmed latch. The pattern mirrors the existing bosConfirmed pulse. This is the correctness foundation for all downstream signal behavior.
2. **Signal drawing layer (new, inside existing indicator file)** — label.new() calls with arrowup/arrowdown styles, positioned at bar low/high of signal bar, pushed to a dedicated signalLabelPool (cap=20, separate from shared labelPool).
3. **alertcondition() declarations (new, inside existing indicator file)** — Two unconditional top-level calls referencing buySignal/sellSignal. Cannot appear inside any conditional block; the condition argument is the gate.
4. **NQ_SSR_Strategy.pine — detection replication (new file, Sections 1-8)** — Verbatim copy of indicator detection logic (MTF requests, session gates, swing points, sweep state machine, BOS detection, zone scan, confluence scoring) with all label/box/line drawing calls removed. The ssrConfStatus reset timing must be replicated exactly.
5. **NQ_SSR_Strategy.pine — order execution (new file, Section 9)** — strategy.entry()/strategy.exit() placed inside the bosConfirmed pulse block, before the bosConfirmed := false reset. Entry at zoneMidpoint, stop at fibSweepExtreme +/- 2, TP at 2R, hard close at EOD.

**Key dependency:** Phase A must be completed and visually validated on chart before Phase B begins. Signal arrows in the indicator confirm the detection hook is correctly wired. If arrows appear on wrong bars, the strategy would enter on wrong bars too — and that failure would be invisible until manual trade-by-trade comparison.

### Critical Pitfalls

1. **alertcondition() fires on every bar the condition is true, not just the first** — ssrConfStatus stays CONFIRMED across multiple bars. Use an edge-trigger: `confJustConfirmed = ssrConfStatus == "CONFIRMED" and not prevSsrConfirmed`. Without this, the trader receives 10-20 push notifications for a single setup. The same edge-trigger must gate the signal arrow drawing.

2. **strategy.entry() placed after bosConfirmed := false reset — zero trades result** — The strategy must place strategy.entry() INSIDE the bosConfirmed pulse block, BEFORE the reset on line 1239. One line of ordering difference produces zero fills in the Strategy Tester with no compiler error or warning.

3. **Stop loss uses sweepExtremePrice (na at entry time) instead of fibSweepExtreme (preserved)** — sweepExtremePrice is cleared to na at indicator line 911. fibSweepExtreme is the preserved copy (line 907). Using sweepExtremePrice in strategy.exit(stop=...) silently places no stop loss — trades run indefinitely through the backtest history.

4. **Strategy omits session gates — backtest enters during Midday Chop, inflating win rate** — Session gate booleans must be replicated verbatim from the indicator source. Do not reconstruct session time() expressions from memory; copy them with the exact timezone strings.

5. **Signal arrow labels pushed into shared labelPool deplete sweep/BOS labels** — The shared labelPool has a FIFO cap (MAX_LEVEL_LABELS=35). Adding signal arrows to this pool causes sweep and BOS labels to disappear via FIFO eviction. Dedicate a separate signalLabelPool (cap=20) before drawing the first signal arrow.

## Implications for Roadmap

The dependency structure is rigid and enforces a two-phase build. Signal layer hooks and edge-trigger discipline must be established in Phase A and visually validated before any Phase B strategy code is written. Phase B is a copy-and-extend of Phase A's validated detection state.

### Phase A: Signal Layer (indicator file modifications)

**Rationale:** Signal arrows are the correctness oracle for the strategy. Visual validation of Phase A on chart confirms the detection hook is correctly wired before that hook is duplicated into the strategy file. Phase A is also lower risk — four targeted insertions that add to the existing file without modifying detection logic.

**Delivers:** Buy/sell arrows on chart at SSR confirmation bars; alertcondition() wiring for push/email notifications; signal toggle input consistent with existing UX.

**Addresses (from FEATURES.md):** All signal-layer table-stakes features; structured alert message (differentiator).

**Avoids (from PITFALLS.md):**
- Pitfall 1: Edge-trigger pattern (prevSsrConfirmed latch) established before wiring alertcondition()
- Pitfall 4: Dedicated signalLabelPool created before first signal arrow is drawn
- Pitfall 11: alertcondition() placed at unconditional script scope, not inside if showSignals block
- Pitfall 14: Toggle tooltip documents that it controls arrows only, not alert registration

**Build steps (ordered by dependency):**
1. Add showSignals toggle input — zero risk, no effect on existing logic
2. Declare var bool buySignal and var bool sellSignal — inert until assigned
3. Insert signal fire block after line 1235, before line 1239 — medium risk, touching the confluence block; test bosConfirmed := false still fires correctly afterward
4. Add two unconditional alertcondition() calls at script scope
5. Visual validation: arrows appear only on SSR confirmation bars, only during valid sessions; alert dialog shows both conditions as separate wirable options

**Research flag:** Standard patterns — no additional research needed. All APIs and exact line numbers documented in STACK.md and ARCHITECTURE.md.

### Phase B: Companion Strategy File

**Rationale:** Strategy file depends on Phase A validation. It is the highest-effort work (4-8h for detection replication alone) and the highest-risk phase because simplification of detection logic silently breaks backtest validity. Any divergence between indicator signals and strategy entries becomes visible only during manual comparison of chart markers — catching it requires running both scripts on the same chart simultaneously.

**Delivers:** NQ_SSR_Strategy.pine loadable in TradingView Strategy Tester showing P&L, win rate, profit factor, and max drawdown for the SSR setup over historical NQ/MNQ data.

**Addresses (from FEATURES.md):** All strategy-layer table-stakes features; daily trade count gate and consecutive loss gate (differentiators); hard close at EOD.

**Avoids (from PITFALLS.md):**
- Pitfall 2: barstate.isconfirmed gate on all strategy.entry() calls
- Pitfall 3: strategy.entry() placed before bosConfirmed := false reset
- Pitfall 5: Session gates replicated verbatim from indicator source
- Pitfall 6: commission_type=cash_per_contract, commission_value=4.20, slippage=2
- Pitfall 7: not na(zoneMidpoint) and not na(fibSweepExtreme) guard before entry
- Pitfall 10: Full detection pipeline copied verbatim, not simplified
- Pitfall 12: calc_on_every_tick=false in strategy() declaration
- Pitfall 13: Stop uses fibSweepExtreme (preserved at line 907), not sweepExtremePrice (cleared at line 911)

**Build steps (ordered by dependency):**
1. Scaffold strategy() declaration with all commission/slippage/pyramiding parameters
2. Replicate MTF data requests (copy from indicator lines 52-91)
3. Replicate session detection and key levels (copy from indicator lines 93-393, remove drawing calls)
4. Replicate sweep state machine (copy from indicator lines 569-814, remove drawing calls)
5. Replicate BOS detection (copy from indicator lines 816-915, remove drawing calls) — the fibSweepExtreme preservation block at line 907 is critical; do not omit it
6. Replicate zone scan and confluence scoring (copy from indicator lines 946-1240, remove drawing calls)
7. Add strategy entry/exit block inside bosConfirmed pulse, before reset
8. Add hard close (strategy.close_all() at 15:00 CT)
9. Add daily trade count gate and consecutive loss gate
10. Backtest validation on 5M NQ1! / MNQ1!, 2+ years of history; confirm entry triangles align with indicator signal arrows on same chart

**Research flag:** Spot-check strategy() parameter names (commission_type, commission_value, calc_on_every_tick) against the current Pine Script v6 reference before Step 1. Also verify current CME MNQ commission rates at https://www.cmegroup.com/trading/fees.html before finalizing commission_value. Both are MEDIUM confidence from training data.

### Phase Ordering Rationale

- Phase A before Phase B: Phase B is a copy of Phase A's detection hook. Validate the hook before duplicating it.
- Within Phase A, toggle before vars before signal block before alertcondition(): each step depends on the previous. The alertcondition() calls reference buySignal/sellSignal which must be declared and assigned first.
- Within Phase B, detection sections in indicator order: the execution order of the strategy script must mirror the indicator. Zone scan depends on bosConfirmed; confluence depends on zone scan; entry depends on confluence. Building out of order silently produces wrong state.
- Hard close and trade gates after basic entry/exit: these are guards layered on a working base system. Adding them before the base is validated obscures whether failures are in the base or the guard logic.

### Research Flags

Needs spot-check before implementation:
- **Phase B (strategy() declaration):** Verify exact parameter names for commission_type, commission_value, calc_on_every_tick against https://www.tradingview.com/pine-script-reference/v6/. MEDIUM confidence — API has been stable but names changed between Pine v4 and v5; possible v6 changes exist.
- **Phase B (commission value):** Verify current CME MNQ exchange fee schedule at https://www.cmegroup.com/trading/fees.html. The $4.20 round-trip figure is conservative-directional but not confirmed current.

Standard patterns (skip additional research):
- **Phase A (label.new() signal arrows):** label.style_arrowup/arrowdown with y=low/high is standard Pine pattern already in use in the indicator. No research needed.
- **Phase A (alertcondition() top-level scope):** Documented Pine Script behavior; confirmed by a well-known "should be called at top level" compiler error. No ambiguity.
- **Phase B (strategy.entry() / strategy.exit() with stop + limit):** Standard Pine strategy API. High confidence on structure and parameter names.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM-HIGH | alertcondition(), strategy(), label.new() API patterns are HIGH confidence; commission_type exact parameter name is MEDIUM — verify before use |
| Features | HIGH | Derived from direct source audit of NQ_SSR_Indicator.pine and authoritative PROJECT.md / NQ_Strategy_ClaudeCode.md; no feature ambiguity |
| Architecture | HIGH | Derived from reading all 1505 lines of the indicator source; execution order documented with exact line numbers; no inference required |
| Pitfalls | HIGH | All critical pitfalls derived from Pine Script's documented behavior and direct source analysis; each is verifiable in the source |

**Overall confidence:** HIGH

### Gaps to Address

- **strategy() API parameter names:** commission_type, commission_value, and calc_on_every_tick should be verified against the Pine Script v6 reference before code generation. Risk is low (stable API) but non-zero. Handle by opening the reference page for strategy() before writing the declaration.
- **Actual broker commission rates:** The $4.20 round-trip figure is a conservative high-end estimate for MNQ. Document in the strategy script that commission_value should be updated to match the trader's actual broker rate before using backtest results for prop firm analysis.
- **confluenceCount variable scope:** confluenceCount is currently a local variable inside the Phase 5 confluence block (indicator line ~1179). It must be promoted to var int ssrConfluenceCount to be accessible in the signal label text. Audit all references to confluenceCount in the Phase 5 block before the Phase A Step 3 insertion to avoid breaking existing confluence logic.
- **label budget after signalLabelPool addition:** The indicator currently uses approximately 80 labels, well under the 500-label limit. Verify the indicator() max_labels_count parameter covers both pools before adding signalLabelPool. Low risk but check the indicator() declaration before writing the pool.

## Sources

### Primary (HIGH confidence)
- `NQ_SSR_Indicator.pine` — full source read, 1505 lines; variable names, line numbers, and execution order verified directly (ground truth)
- `.planning/PROJECT.md` — v1.1 milestone feature requirements and architectural decisions
- `NQ_Strategy_ClaudeCode.md` — entry/stop/target rules, session windows, daily limits, account parameters
- `.planning/REQUIREMENTS.md` — ALRT-01/02, ENTR-01/02 requirement IDs

### Secondary (MEDIUM-HIGH confidence)
- Pine Script v6 Language Reference Manual — alertcondition(), strategy(), strategy.entry(), strategy.exit(), barstate.isconfirmed, label.new() API signatures (training data through August 2025; verify at https://www.tradingview.com/pine-script-reference/v6/)
- Pine Script v6 User Manual — confirmed: no module/import system for private scripts; alertcondition() top-level scope requirement; calc_on_every_tick behavior

### Tertiary (MEDIUM confidence, verify before use)
- CME Group fee schedule — MNQ exchange fee components for commission_value calculation (verify at https://www.cmegroup.com/trading/fees.html)
- Community best practice — alertcondition() vs alert() distinction; one-bar pulse pattern; strategy() commission_type for futures

---
*Research completed: 2026-03-22*
*Ready for roadmap: yes*
