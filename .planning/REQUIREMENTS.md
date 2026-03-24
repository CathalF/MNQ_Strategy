# Requirements: NQ SSR TradingView Indicator

**Defined:** 2026-03-15
**Updated:** 2026-03-22 (v1.1 requirements added; traceability updated after roadmap creation)
**Core Value:** Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## v1.1 Requirements

Requirements for v1.1 milestone: Signals & Backtest.

### Signal Layer

- [x] **SIGNAL-01**: Buy signal arrow (green arrowup style) appears below the signal bar when all 4 SSR phases confirm a bullish setup (confluence ≥ 1)
- [x] **SIGNAL-02**: Sell signal arrow (red arrowdown style) appears above the signal bar when all 4 SSR phases confirm a bearish setup (confluence ≥ 1)
- [x] **SIGNAL-03**: Signal label displays zone midpoint price and confluence count on the chart (e.g. "SSR BUY | 19875.50 | Conf:2")
- [x] **SIGNAL-04**: User can show/hide signal arrows and labels via showSignals input toggle (9th toggle, consistent with existing 8-toggle pattern)

### Alert Layer

- [x] **ALRT-01**: alertcondition() fires for buy signals as a separately wirable condition in TradingView's alert dialog — verified 2026-03-23
- [x] **ALRT-02**: alertcondition() fires for sell signals as a separately wirable condition in TradingView's alert dialog — verified 2026-03-23
- [x] **ALRT-03**: Alert message includes ticker symbol, bar time, zone midpoint price, and stop reference price — verified 2026-03-23

### Strategy Script

- [x] **STRAT-01**: Companion strategy() script file configured for MNQ: initial_capital=50000, commission per contract, slippage, pyramiding=0
- [x] **STRAT-02**: Full SSR detection pipeline replicated verbatim in the strategy script (no simplification) so entry triangles match indicator signal arrows on the same chart
- [x] **STRAT-03**: Strategy respects session gates — no entries during Midday Chop (11:00–13:30 ET) or overnight
- [x] **STRAT-04**: Strategy enters at zone midpoint (limit order), stops out at sweep extreme (fibSweepExtreme ± 2 pts), takes profit at 2R
- [x] **STRAT-05**: Strategy flattens all positions at 16:00 ET via strategy.close_all() (end-of-day hard close)
- [x] **STRAT-06**: Daily trade count gate: strategy stops entering new trades after 3 entries per trading day
- [x] **STRAT-07**: Consecutive loss gate: strategy pauses entries after 2 consecutive losing trades

## v1.0 Requirements (Validated — shipped 2026-03-22)

### Foundation

- ✓ **FNDN-01**: Drawing pool infrastructure (FIFO pools for lines, labels, boxes) — v1.0
- ✓ **FNDN-02**: Session detection booleans (London-NY Overlap, NY Open Drive, Midday Chop, NY Afternoon, Power Hour) — v1.0
- ✓ **FNDN-03**: Multi-timeframe request.security() scaffold (4H + 1H stubs) — v1.0
- ✓ **FNDN-04**: Per-component input toggles for all visual elements (8 toggles) — v1.0
- ✓ **FNDN-05**: Consistent directional color-coding (green=bullish, red=bearish) across all drawing types — v1.0

### Key Levels

- ✓ **LVLS-01**: PDH/PDL lines with prior-day persistence — v1.0
- ✓ **LVLS-02**: ONH/ONL lines frozen at RTH open — v1.0
- ✓ **LVLS-03**: RTH-anchored VWAP overlay — v1.0
- ✓ **LVLS-04**: Session shading via bgcolor() for all 5 windows — v1.0
- ✓ **LVLS-05**: Session labels (current day only, no pile-up) — v1.0

### HTF Bias

- ✓ **BIAS-01**: 4H structural bias (HH/HL = BULLISH, LH/LL = BEARISH, NEUTRAL) — v1.0
- ✓ **BIAS-02**: 1H BOS direction — v1.0
- ✓ **BIAS-03**: VWAP positioning bias (bullish/bearish/neutral) — v1.0
- ✓ **BIAS-04**: Volatility regime (NORMAL/HIGH/LOW via ATR vs 20-day average) — v1.0
- ✓ **BIAS-05**: On-chart bias dashboard panel with conflict flag — v1.0

### Sweep & BOS Detection

- ✓ **SWEP-01–04**: Sweep detection at PDH/PDL/ONH/ONL/session highs/swing points with wick-reversal confirmation — v1.0
- ✓ **BOS-01–04**: 5M close-confirmed BOS with 30-min timeout invalidation — v1.0

### Zone Detection

- ✓ **ZONE-01–05**: FVG and Order Block identification within sweep-to-BOS range; invalidation when no zone found — v1.0

### Confluence & Panel

- ✓ **CONF-01–04**: VWAP proximity, Fib 50-79%, HTF OB overlap scoring — v1.0
- ✓ **SSRP-01–04**: Four-phase SSR status panel — v1.0

## v2+ Requirements

### Signal Enhancements

- **SIGNAL-05**: Signal label includes RR display (entry, stop, target price levels as lines)
- **SIGNAL-06**: Configurable signal session filter — optionally restrict arrows to primary sessions only

### Strategy Enhancements

- **STRAT-08**: Break-even stop move at 1R — defer until base backtest is validated
- **STRAT-09**: Custom in-chart metrics table (per-session win rate breakdown)
- **STRAT-10**: Partial exits (50/25/25) — defer until base model is validated

## Out of Scope

| Feature | Reason |
|---------|--------|
| Automated live trade execution | Signal indicator + backtest tool only; trader executes manually |
| Webhook-to-broker execution | Outside TradingView Pine Script scope |
| Position sizing calculator | Handled by trader manually |
| P&L trade journaling | Use separate tools |
| Prop firm pass tracking | Separate concern |
| Per-session P&L breakdown in strategy | Post-validation analysis; Strategy Tester covers core metrics |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| SIGNAL-01 | Phase 7 | Complete (07-01) |
| SIGNAL-02 | Phase 7 | Complete (07-01) |
| SIGNAL-03 | Phase 7 | Complete (07-01) |
| SIGNAL-04 | Phase 7 | Complete (07-01) |
| ALRT-01 | Phase 7 | Complete |
| ALRT-02 | Phase 7 | Complete |
| ALRT-03 | Phase 7 | Complete |
| STRAT-01 | Phase 8 | Complete |
| STRAT-02 | Phase 8 | Complete |
| STRAT-03 | Phase 8 | Complete |
| STRAT-04 | Phase 8 | Complete |
| STRAT-05 | Phase 8 | Complete |
| STRAT-06 | Phase 8 | Complete |
| STRAT-07 | Phase 8 | Complete |

**Coverage:**
- v1.1 requirements: 14 total
- Mapped to phases: 14
- Unmapped: 0 — coverage 100%

---
*Requirements defined: 2026-03-15*
*Last updated: 2026-03-23 after Phase 7 Plan 01 completion*
