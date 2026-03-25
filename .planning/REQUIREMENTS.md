# Requirements: NQ SSR Trading System

**Defined:** 2026-03-15
**Updated:** 2026-03-25 (v2.0 requirements added; traceability updated after roadmap)
**Core Value:** Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## v2.0 Requirements

Requirements for v2.0 milestone: Monte Carlo Analysis Suite.

### Configuration

- [ ] **CFG-01**: User can configure all simulation parameters in a clearly labeled top-of-file CONFIG block (`N_SIMULATIONS`, `STARTING_EQUITY`, `RUIN_THRESHOLD`, `PROP_DRAWDOWN_LIMIT`, `PROP_PROFIT_TARGET`, `INPUT_FILE`)

### Data Ingestion

- [ ] **INGEST-01**: Script reads a TradingView Strategy Tester CSV export with UTF-8 BOM-safe encoding and a defensive column alias mapping covering all known TradingView column name variants
- [ ] **INGEST-02**: Script filters to exit rows only and extracts a clean 1D float array of per-trade P&L
- [ ] **INGEST-03**: Script exits with a human-readable error (not a traceback) when the CSV is missing, empty, has no recognizable profit column, or contains fewer than 20 trades; warns but continues for 20–50 trades

### Simulation Engine

- [ ] **SIM-01**: Engine generates N bootstrap iterations by sampling trades with replacement using a vectorized numpy call (no Python-level loop)
- [ ] **SIM-02**: Each iteration produces a complete equity curve starting at `STARTING_EQUITY`, stored as one row of an `(N, n_trades+1)` matrix

### Analysis

- [ ] **ANLYS-01**: Script computes the maximum drawdown for each simulated equity curve using running-peak logic
- [ ] **ANLYS-02**: Script computes the final equity value for each simulated equity curve
- [ ] **ANLYS-03**: Script calculates probability of ruin as the fraction of simulations where minimum equity fell below `STARTING_EQUITY − RUIN_THRESHOLD`
- [ ] **ANLYS-04**: Script calculates prop firm pass rate as the fraction of simulations where final equity exceeded `PROP_PROFIT_TARGET` AND max drawdown stayed within `PROP_DRAWDOWN_LIMIT`
- [ ] **ANLYS-05**: Script computes percentile bands (10/25/50/75/90/95/99) across all simulations at each trade step for the confidence interval chart

### Visualisation

- [ ] **CHART-01**: Script produces a drawdown distribution histogram with annotated vertical lines at the 50th/75th/90th/95th/99th percentile drawdowns and a red reference line at `PROP_DRAWDOWN_LIMIT`
- [ ] **CHART-02**: Script produces a return distribution histogram annotated with mean, median, std deviation, a green line at `PROP_PROFIT_TARGET`, and the historical actual return marked
- [ ] **CHART-03**: Script produces an equity curve confidence interval plot with shaded 10/25/75/90th percentile bands, median curve, historical equity overlay, and horizontal reference lines at starting equity, profit target, and drawdown limit

### Console Output

- [ ] **CONS-01**: Script prints a summary table to stdout: total trades, win rate, avg win, avg loss, profit factor; P(ruin), P(pass); final equity and max drawdown at the 10th/25th/50th/75th/90th/95th/99th percentiles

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

## Future Requirements (v3+)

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
| CFG-01 | Phase 9 | Pending |
| INGEST-01 | Phase 9 | Pending |
| INGEST-02 | Phase 9 | Pending |
| INGEST-03 | Phase 9 | Pending |
| SIM-01 | Phase 10 | Pending |
| SIM-02 | Phase 10 | Pending |
| ANLYS-01 | Phase 10 | Pending |
| ANLYS-02 | Phase 10 | Pending |
| ANLYS-03 | Phase 10 | Pending |
| ANLYS-04 | Phase 10 | Pending |
| ANLYS-05 | Phase 10 | Pending |
| CONS-01 | Phase 11 | Pending |
| CHART-01 | Phase 12 | Pending |
| CHART-02 | Phase 12 | Pending |
| CHART-03 | Phase 12 | Pending |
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
- v2.0 requirements: 15 total — mapped to phases 9–12, coverage 100%
- v1.1 requirements: 14 total — mapped to phases 7–8, coverage 100%

---
*Requirements defined: 2026-03-15*
*Last updated: 2026-03-25 after v2.0 roadmap finalized*
