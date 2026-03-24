# NQ SSR Trading System

## What This Is

A Pine Script v6 TradingView indicator and companion Python analysis toolset for the NQ/MNQ SSR (Sweep-Shift-Retest) trading setup. The indicator visually detects and marks SSR setups in real-time; the companion strategy() script validates entries in TradingView's Strategy Tester; the Python Monte Carlo module stress-tests historical trade sequences to surface probabilistic risk and return expectations.

## Core Value

Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## Current Milestone: v2.0 Monte Carlo Analysis Suite

**Goal:** Build a Python Monte Carlo simulation engine that ingests TradingView Strategy Tester CSV exports and produces probabilistic risk/return analysis for the SSR strategy.

**Target features:**
- CSV import from TradingView Strategy Tester export (defensive column handling)
- Monte Carlo bootstrap resampling (N=10,000 runs, with replacement)
- Drawdown distribution histogram with 50th/75th/90th/95th/99th percentile annotations
- Return distribution histogram with mean, median, std deviation, percentile bands
- Probability of ruin calculation (configurable threshold, default: -50%)
- Equity curve confidence interval plot (10th/25th/75th/90th percentile bands + median + historical overlay)
- Top-of-file config block for all parameters
- Console summary table (trade stats + simulated outcome percentiles)

## Requirements

### Validated

<!-- Shipped in v1.0 (2026-03-22) — phases 1–6 complete -->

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

<!-- Shipped in v1.1 (2026-03-24) — phases 7–8 complete -->

- ✓ Buy/sell signal arrows + labels fire on chart when all 4 SSR phases confirm (confluence ≥ 1) — v1.1
- ✓ alertcondition() for buy and sell signals (separately wirable) — v1.1
- ✓ Signal toggle (9th toggle) — v1.1
- ✓ Companion strategy() script replicating full SSR detection pipeline — v1.1
- ✓ Strategy entry model: fib OTE limit at .618 retrace of BOS candle, 2-contract partial exits at 120pt/250pt — v1.1
- ✓ Strategy session gates, daily trade count cap (3/day), consecutive loss gate (2 losses) — v1.1

### Active

- [ ] User can run `python monte_carlo.py` against a TradingView Strategy Tester CSV export
- [ ] Script imports trade data with defensive column detection (handles TradingView format variants)
- [ ] Script runs Monte Carlo bootstrap resampling across N configurable iterations
- [ ] Script produces a drawdown distribution histogram with percentile annotations
- [ ] Script produces a return distribution histogram with statistical summary
- [ ] Script calculates probability of ruin (equity below configurable threshold)
- [ ] Script plots equity curve with percentile confidence interval bands and historical overlay
- [ ] All simulation parameters are configurable via a top-of-file config block
- [ ] Script prints a summary table to console with trade stats and simulated outcome percentiles

### Out of Scope

- Automated trade execution in live markets — visual signals only, trader executes manually
- Position sizing calculations — handled by the trader manually
- P&L tracking / trade journaling — use separate tools
- Prop firm pass tracking — separate concern
- Walk-forward optimization — out of scope for v2.0 Monte Carlo foundation

## Context

- The strategy trades MNQ (Micro Nasdaq futures) on a $50,000 prop firm evaluation account
- Only one setup is traded: the SSR (Sweep-Shift-Retest) pattern
- The SSR has four sequential phases: Liquidity Sweep → BOS → Re-entry Zone (FVG/OB/Breaker) → Confluence Check
- TradingView Pine Script v6 is the target platform for the indicator and strategy scripts
- Python tooling runs locally; input is TradingView Strategy Tester CSV export
- The strategy document (`NQ_Strategy_ClaudeCode.md`) contains all SSR rule definitions

## Constraints

- **Pine Script platform**: Limited to Pine Script v6 capabilities and TradingView's rendering engine
- **Pine Script performance**: Complex multi-timeframe lookbacks must be efficient (drawing pool limits)
- **Python dependencies**: numpy, pandas, matplotlib only — no heavy ML or finance libraries
- **Python CLI**: Script must run as `python monte_carlo.py` with no GUI framework required
- **Data**: TradingView CSV column names can vary by version — must handle defensively

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Pine Script v6 | Latest version with best features and performance | ✓ Good |
| Multi-timeframe adaptive | Allows use on any timeframe, not locked to 5M | ✓ Good |
| Visual-only (no auto-trade) | Keeps indicator simple, trader makes final execution decision | ✓ Good |
| Companion strategy() separate file | Keeps indicator() clean; strategy() has separate compilation context | ✓ Good |
| Fib OTE .618 entry, unconditional | Zone already validated at confluence stage; requiring fib-in-zone caused adverse selection | ✓ Good |
| Stop at sweep extreme, 2-lot partial exits | Mirrors actual SSR trade rules; meaningful backtest risk model | — Pending |
| Python for Monte Carlo (separate from Pine) | Pine Script cannot bootstrap or compute cross-run statistics; Python is the right tool | — Pending |
| Bootstrap with replacement | Industry-standard Monte Carlo for trade sequence simulation; preserves win rate distribution | — Pending |

---
*Last updated: 2026-03-24 after v1.1 complete, v2.0 milestone started*
