# NQ SSR TradingView Indicator

## What This Is

A TradingView Pine Script indicator that visually detects and marks Sweep-Shift-Retest (SSR) setups on NQ/MNQ futures charts. It draws liquidity sweeps, breaks of structure, Fair Value Gaps, and order blocks in real-time, with multi-timeframe bias analysis and key reference levels (PDH/PDL/ONH/ONL/VWAP) overlaid on the chart.

## Core Value

Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Detect and mark liquidity sweeps at key levels (PDH, PDL, ONH, ONL, session highs/lows, 5M/15M swing points)
- [ ] Detect and draw 5M break of structure (BOS) lines with directional arrows
- [ ] Identify and shade Fair Value Gap (FVG) zones between candle wicks, color-coded by direction
- [ ] Identify and highlight Order Block (OB) zones with midpoint entry reference lines
- [ ] Plot key reference levels: PDH, PDL, ONH, ONL, and VWAP as horizontal lines
- [ ] Multi-timeframe support: work on any chart timeframe, pull HTF bias from 1H/4H via request.security()
- [ ] Determine and display HTF bias (4H structure: HH/HL vs LH/LL)
- [ ] Determine and display LTF BOS direction (1H most recent BOS)
- [ ] Show VWAP positioning bias (bullish/bearish/neutral)
- [ ] Confluence checking: highlight zones that align with VWAP, Fibonacci 50-79%, or HTF order blocks
- [ ] Session-aware: respect trading session windows (London-NY Overlap, NY Open, etc.)
- [ ] Sweep confirmation logic: price wicks through level and reverses within 1-3 candles

### Out of Scope

- Automated trade execution — this is a visual indicator, not an auto-trading strategy
- Position sizing calculations — handled by the trader manually
- P&L tracking / trade journaling — use separate tools
- Alert system — may add later, not v1
- Prop firm pass tracking — separate concern
- Backtesting / strategy tester mode — visual indicator only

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
| Visual-only (no auto-trade) | Keeps indicator simple, trader makes final execution decision | — Pending |
| All four SSR visual elements in v1 | User wants complete SSR visualization from the start | — Pending |

---
*Last updated: 2026-03-15 after initialization*
