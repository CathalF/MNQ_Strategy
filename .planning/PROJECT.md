# NQ SSR TradingView Indicator

## What This Is

A TradingView Pine Script indicator that visually detects and marks Sweep-Shift-Retest (SSR) setups on NQ/MNQ futures charts. It draws liquidity sweeps, breaks of structure, Fair Value Gaps, and order blocks in real-time, with multi-timeframe bias analysis and key reference levels (PDH/PDL/ONH/ONL/VWAP) overlaid on the chart.

## Core Value

Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## Current Milestone: v1.1 Signals & Backtest

**Goal:** Surface confirmed SSR setups as actionable buy/sell signals with TradingView alerts, and validate signal quality via a companion Strategy Tester script.

**Target features:**
- Buy/sell arrow + label on chart when all 4 SSR phases confirm (confluence ≥ 1)
- TradingView alertcondition() for push/email notifications on signals
- Companion strategy() script for Strategy Tester (entry at zone midpoint, stop at sweep extreme, 2R target)

## Requirements

### Validated

<!-- Shipped in v1.0 (2026-03-22) — all 6 phases complete -->

- ✓ Detect and mark liquidity sweeps at key levels (PDH, PDL, ONH, ONL, session highs/lows, 5M/15M swing points) — v1.0
- ✓ Detect and draw 5M break of structure (BOS) lines with directional arrows — v1.0
- ✓ Identify and shade Fair Value Gap (FVG) zones between candle wicks, color-coded by direction — v1.0
- ✓ Identify and highlight Order Block (OB) zones with midpoint entry reference lines — v1.0
- ✓ Plot key reference levels: PDH, PDL, ONH, ONL, and VWAP as horizontal lines — v1.0
- ✓ Multi-timeframe support: work on any chart timeframe, pull HTF bias from 1H/4H via request.security() — v1.0
- ✓ Determine and display HTF bias (4H structure: HH/HL vs LH/LL) — v1.0
- ✓ Determine and display LTF BOS direction (1H most recent BOS) — v1.0
- ✓ Show VWAP positioning bias (bullish/bearish/neutral) — v1.0
- ✓ Confluence checking: highlight zones that align with VWAP, Fibonacci 50-79%, or HTF order blocks — v1.0
- ✓ Session-aware: respect trading session windows (London-NY Overlap, NY Open, etc.) — v1.0
- ✓ Sweep confirmation logic: price wicks through level and reverses within 1-3 candles — v1.0
- ✓ Per-component input toggles for all visual elements — v1.0

### Active

- [ ] Buy signal arrow + label fires on chart when all 4 SSR phases confirm (bullish direction + confluence ≥ 1)
- [ ] Sell signal arrow + label fires on chart when all 4 SSR phases confirm (bearish direction + confluence ≥ 1)
- [ ] alertcondition() for buy signal and sell signal (separately wirable in TradingView alert dialog)
- [ ] Signal toggle: show/hide signal arrows/labels via input settings
- [ ] Companion strategy() script file that replicates SSR detection logic
- [ ] Strategy enters at zone midpoint (FVG or OB) on signal bar
- [ ] Stop loss at sweep extreme (the bar that triggered the sweep)
- [ ] Take profit at 2R (2× entry-to-stop distance)
- [ ] Strategy respects session windows (no entries outside valid trading sessions)

### Out of Scope

- Automated trade execution in live markets — visual signals only, trader executes manually
- Position sizing calculations — handled by the trader manually
- P&L tracking / trade journaling — use separate tools
- Prop firm pass tracking — separate concern

## Context

- The strategy trades MNQ (Micro Nasdaq futures) on a $50,000 prop firm evaluation account
- Only one setup is traded: the SSR (Sweep-Shift-Retest) pattern
- The SSR has four sequential phases: Liquidity Sweep → BOS → Re-entry Zone (FVG/OB/Breaker) → Confluence Check
- TradingView Pine Script v6 is the target platform
- The indicator must handle NQ/MNQ futures data with correct session times (ET timezone)
- Key levels are derived from prior day and overnight sessions
- The strategy document (`NQ_Strategy_ClaudeCode.md`) contains all rule definitions

## Constraints

- **Platform**: TradingView Pine Script — limited to Pine Script v6 capabilities and TradingView's rendering engine
- **Performance**: Pine Script has computation limits; complex multi-timeframe lookbacks must be efficient
- **Rendering**: TradingView limits the number of drawings (boxes, lines, labels) — must manage draw count
- **Data**: Futures session data requires correct session/timezone handling for PDH/PDL/ONH/ONL calculation

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Pine Script v6 | Latest version with best features and performance | — Pending |
| Multi-timeframe adaptive | Allows use on any timeframe, not locked to 5M | — Pending |
| Visual-only (no auto-trade) | Keeps indicator simple, trader makes final execution decision | ✓ Good |
| All four SSR visual elements in v1 | User wants complete SSR visualization from the start | ✓ Good |
| Companion strategy() separate file | Keeps indicator() clean; strategy() has separate compilation context | — Pending |
| Entry at zone midpoint | Realistic entry price; avoids chasing top/bottom of zone | — Pending |
| Stop at sweep extreme, 2R target | Mirrors actual SSR trade rules; meaningful backtest risk model | — Pending |

---
*Last updated: 2026-03-22 after v1.0 complete, v1.1 milestone started*
