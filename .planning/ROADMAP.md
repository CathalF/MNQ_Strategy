# Roadmap: NQ SSR Trading System

## Milestones

- ✅ **v1.0 Full SSR Detection Indicator** - Phases 1–6 (shipped 2026-03-22)
- ✅ **v1.1 Signals and Backtest** - Phases 7–8 (shipped 2026-03-24)
- 🚧 **v2.0 Monte Carlo Analysis Suite** - Phases 9–12 (in progress)

## Phases

<details>
<summary>✅ v1.0 Full SSR Detection Indicator (Phases 1–6) — SHIPPED 2026-03-22</summary>

### Phase 1: Foundation
**Goal**: The indicator loads on an NQ chart without errors, key reference levels render as labeled horizontal lines, session windows are shaded correctly, VWAP plots, and drawing infrastructure is in place so no subsequent phase can accidentally exceed TradingView's drawing limits.
**Depends on**: Nothing (first phase)
**Requirements**: FNDN-01, FNDN-02, FNDN-03, LVLS-01, LVLS-02, LVLS-03, LVLS-04, LVLS-05, SESS-01, SESS-02, SESS-03, SESS-04, MTF-01, MTF-02, MTF-03
**Success Criteria** (what must be TRUE):
  1. Indicator compiles and loads on CME_MINI:NQ1! or MNQ1! chart without runtime errors on any timeframe (1M, 5M, 15M, 1H)
  2. PDH, PDL, ONH, ONL lines are visible as labeled horizontal lines and update automatically when the session rolls over
  3. VWAP line plots as a continuous overlay and updates each bar
  4. Session windows (London-NY Overlap, NY Open Drive, Midday Chop, NY Afternoon, Power Hour) are visually marked with correct ET start/end times, including across a DST boundary
  5. Adding 100+ bars of price action does not cause drawing objects to pile up or disappear unexpectedly — FIFO pool management keeps totals within declared limits
**Plans**: 3 plans

Plans:
- [x] 01-01-PLAN.md — Indicator scaffold: indicator() declaration, FIFO drawing pool arrays, MTF request.security() stubs, session and day boundary boolean helpers
- [x] 01-02-PLAN.md — Reference levels: PDH/PDL (with prior-day persistence), ONH/ONL (with RTH freeze), RTH-anchored VWAP
- [x] 01-03-PLAN.md — Session shading: bgcolor() windows for all five sessions with priority logic, one-shot labels, Phase 1 visual checkpoint

### Phase 2: HTF Bias Engine
**Goal**: The indicator displays a glanceable bias dashboard panel showing 4H structural bias, 1H BOS direction, VWAP positioning, and a volatility regime label — all derived from confirmed bars with no repainting.
**Depends on**: Phase 1
**Requirements**: BIAS-01, BIAS-02, BIAS-03, BIAS-04, BIAS-05, VOLT-01, VOLT-02, VOLT-03
**Success Criteria** (what must be TRUE):
  1. On-chart dashboard table shows 4H bias (BULLISH / BEARISH / NEUTRAL), 1H BOS direction, and VWAP bias — readable at a glance without switching timeframes
  2. Volatility regime label (NORMAL / HIGH / LOW) is visible on the chart and updates as ATR changes relative to its 20-day average
  3. Conflict flag is set and visible when 4H bias disagrees with 1H BOS direction
  4. Closing the chart and reopening it shows the same bias values — signals do not reprint or change retroactively on historical bars
**Plans**: 2 plans

Plans:
- [x] 02-01-PLAN.md — MTF tuple expansion, 4H structural bias, 1H BOS direction, VWAP bias, and volatility regime computation
- [x] 02-02-PLAN.md — Dashboard table rendering, overall bias composite, conflict flag, and Phase 2 visual checkpoint

### Phase 3: Sweep and BOS Detection
**Goal**: The indicator detects confirmed liquidity sweeps at key levels and then watches for a 5M break of structure, advancing the SSR state machine through phases 1 and 2, auto-invalidating if no BOS occurs within 30 minutes of the sweep.
**Depends on**: Phase 2
**Requirements**: SWEP-01, SWEP-02, SWEP-03, SWEP-04, BOS-01, BOS-02, BOS-03, BOS-04
**Success Criteria** (what must be TRUE):
  1. Sweep markers appear on chart when price wicks through a tracked level (PDH, PDL, ONH, ONL, session high/low, 5M/15M swing point) and reverses within 1-3 candles; no sweep marker fires on a mere touch without reversal
  2. BOS arrow and line draw on the chart only when a 5M candle CLOSES beyond the opposing swing point — wick-only moves do not trigger it
  3. An active sweep with no BOS within 30 minutes automatically clears the sweep marker and resets the SSR state to idle — no stale signals remain on the chart
  4. Sweep and BOS events visible on a replayed historical session match what the indicator showed in real-time (no retroactive changes)
**Plans**: 2 plans

Plans:
- [x] 03-01-PLAN.md — 5M/15M pivot security calls, session high/low tracker, sweep state machine and label drawing (SWEP-01 through SWEP-04)
- [x] 03-02-PLAN.md — BOS detection, 30-min wall-clock timeout, BOS line/label drawings, pool cap increases, Phase 3 visual checkpoint (BOS-01 through BOS-04)

### Phase 4: Zone Detection
**Goal**: After a confirmed BOS, the indicator identifies and draws the FVG and/or Order Block re-entry zones within the sweep-to-BOS candle range, or invalidates the setup if neither zone type exists.
**Depends on**: Phase 3
**Requirements**: ZONE-01, ZONE-02, ZONE-03, ZONE-04, ZONE-05
**Success Criteria** (what must be TRUE):
  1. FVG zones appear as shaded boxes (bullish=green, bearish=red) with a midpoint line when the 3-candle no-overlap pattern is found between the sweep bar and the BOS bar
  2. Order Block zones appear as highlighted boxes with a midpoint entry reference line, marking the last opposing-color candle before the BOS
  3. If no FVG or OB exists in the sweep-to-BOS range, the setup is marked invalidated — no zone box is drawn and the SSR state machine resets
  4. Zone boxes do not appear or disappear when scrolling historical bars — they are stable and tied to confirmed candle data
**Plans**: 2 plans

Plans:
- [x] 04-01-PLAN.md — Phase 3 BOS block sweep context preservation + Phase 4 zone state var declarations
- [x] 04-02-PLAN.md — FVG scan + OB scan + zone box/midpoint drawings + invalidation + Phase 5 exposure vars + visual checkpoint

### Phase 5: Confluence and SSR Status Panel
**Goal**: Each detected zone is scored for confluence (VWAP proximity, Fibonacci 50-79% range, HTF order block overlap) and the SSR status panel displays the live four-phase progression — marking a setup valid only when confluence count is at least 1.
**Depends on**: Phase 4
**Requirements**: CONF-01, CONF-02, CONF-03, CONF-04, SSRP-01, SSRP-02, SSRP-03, SSRP-04
**Success Criteria** (what must be TRUE):
  1. On-chart SSR status panel shows all four phases (Sweep / BOS / Zone / Confluence) with their current status (pending, active, confirmed, invalidated) and updates in real-time as each phase completes
  2. A zone is visually flagged as valid only when the confluence count is >= 1; zones with zero confluence are marked or suppressed
  3. Panel resets to all-pending state after a setup completes (price reaches zone) or is invalidated (timeout or no zone)
  4. Confluence check logic correctly identifies: zone within 5 pts of VWAP, zone within the 50-79% Fibonacci retracement of the impulse leg, and zone overlapping a 15M or 1H order block
**Plans**: 2 plans

Plans:
- [x] 05-01-PLAN.md — MTF pre-work (htf1h_open tuple expansion, fibSweepExtreme preservation), confluence state vars, box reference vars (lastFvgBox/lastObBox), CONF-01/02/03/04 scoring block, box border mutation, SSR state var updates
- [x] 05-02-PLAN.md — SSR STATUS panel table declaration (top-right, 5 rows x 2 cols), barstate.islast rendering block for all 4 phase rows, visual checkpoint

### Phase 6: Polish and Toggles
**Goal**: Every visual component can be individually toggled on/off via input settings, directional color-coding is consistent across all drawing types, and the indicator is validated across multiple timeframes and a DST boundary.
**Depends on**: Phase 5
**Requirements**: FNDN-04, FNDN-05
**Success Criteria** (what must be TRUE):
  1. Toggling any component (key levels, session zones, sweeps, BOS, FVGs, OBs, bias panel, SSR panel) on or off via the indicator settings immediately shows or hides that component without errors or leftover drawings
  2. Bullish elements are consistently green and bearish elements consistently red across every drawing type (sweep markers, BOS arrows, FVG boxes, OB boxes, bias panel entries)
  3. Indicator loads and functions correctly on 1M, 5M, 15M, and 1H chart timeframes — MTF data pulls without errors on all of them
**Plans**: 1 plan

Plans:
- [x] 06-01-PLAN.md — Toggle inputs + drawing gates: declare 8 input.bool() toggles in 4 groups, wire all drawing creation sites, color audit + MTF validation checklist

</details>

<details>
<summary>✅ v1.1 Signals and Backtest (Phases 7–8) — SHIPPED 2026-03-24</summary>

### Phase 7: Signal Layer
**Goal**: The existing indicator file surfaces confirmed SSR setups as actionable buy/sell signals — a single arrow+label fires exactly once on the confirmation bar, and two separately wirable alertcondition() calls enable TradingView push and email notifications.
**Depends on**: Phase 6
**Requirements**: SIGNAL-01, SIGNAL-02, SIGNAL-03, SIGNAL-04, ALRT-01, ALRT-02, ALRT-03
**Success Criteria** (what must be TRUE):
  1. A green arrowup label appears exactly once below the bar on which all 4 SSR phases confirm a bullish setup — it does not re-fire on subsequent bars while the confirmed status persists
  2. A red arrowdown label appears exactly once above the bar on which all 4 SSR phases confirm a bearish setup — it does not re-fire on subsequent bars while the confirmed status persists
  3. Each signal label displays zone midpoint price and confluence count in the format "SSR BUY | 19875.50 | Conf:2" (or SELL equivalent), readable directly on the chart
  4. TradingView's alert dialog shows two separately wirable conditions ("SSR Buy Signal" and "SSR Sell Signal"); each alert message contains ticker symbol, bar time, zone midpoint price, and stop reference price
  5. Toggling showSignals off hides all signal arrows and labels immediately; the two alertcondition() registrations remain active and wirable in the alert dialog regardless of toggle state
**Plans**: 2 plans

Plans:
- [x] 07-01-PLAN.md — Signal declarations: showSignals toggle, signalLabelPool, ssrConfluenceCount promotion, signal label creation block (SIGNAL-01, 02, 03, 04)
- [x] 07-02-PLAN.md — Alert wiring: hidden plot() exports, alertcondition() calls at script scope, Phase 7 visual checkpoint (ALRT-01, 02, 03)

### Phase 8: Strategy Script
**Goal**: A companion NQ_SSR_Strategy.pine file replicates the full SSR detection pipeline in a strategy() compilation context, enabling Strategy Tester to report P&L, win rate, profit factor, and max drawdown for the SSR setup over historical NQ/MNQ data with realistic MNQ commission, slippage, and risk rules applied.
**Depends on**: Phase 7
**Requirements**: STRAT-01, STRAT-02, STRAT-03, STRAT-04, STRAT-05, STRAT-06, STRAT-07
**Success Criteria** (what must be TRUE):
  1. NQ_SSR_Strategy.pine loads in TradingView Strategy Tester on NQ1! or MNQ1! and displays an equity curve, win rate, profit factor, and max drawdown — no runtime errors on any tested bar range
  2. Entry triangles plotted by the strategy script align bar-for-bar with signal arrows from the indicator when both scripts are applied to the same chart simultaneously — zero divergence
  3. No trade entries appear during Midday Chop (11:00–13:30 ET) or overnight sessions; all open positions are closed at 16:00 ET regardless of P&L
  4. Each trade in the Strategy Tester trade list shows entry at zone midpoint, stop at sweep extreme ± 2 pts, and take-profit at 2R (2× entry-to-stop distance)
  5. The strategy stops entering new trades after 3 entries on a given trading day and pauses entries after 2 consecutive losing trades — both gates visible in the backtest trade list
**Plans**: 2 plans

Plans:
- [x] 08-01-PLAN.md — strategy() declaration + risk parameter inputs + full SSR detection pipeline replication stripped of all visual code (STRAT-01, STRAT-02)
- [x] 08-02-PLAN.md — Strategy entry/exit block, gate counters, EOD hard close, human-verify checkpoint (STRAT-03, STRAT-04, STRAT-05, STRAT-06, STRAT-07)

</details>

### 🚧 v2.0 Monte Carlo Analysis Suite (In Progress)

**Milestone Goal:** Build a standalone Python script (`monte_carlo.py`) that ingests a TradingView Strategy Tester CSV export, runs 10,000 bootstrap resampling simulations, and produces a console summary table plus three matplotlib charts — giving the trader probabilistic risk/return analysis of the SSR strategy against a $50k prop firm evaluation account.

#### Phase 9: Data Foundation
**Goal**: The script reads a TradingView Strategy Tester CSV export and produces a verified clean float array of per-trade P&L values, with all simulation parameters configurable from a single top-of-file CONFIG block, and all error conditions surfaced as readable messages rather than Python tracebacks.
**Depends on**: Phase 8
**Requirements**: CFG-01, INGEST-01, INGEST-02, INGEST-03
**Success Criteria** (what must be TRUE):
  1. Running `python monte_carlo.py` with a valid TradingView CSV produces a printed confirmation of how many trades were loaded (e.g., "Loaded 87 trades from trades.csv") with no Python traceback
  2. All simulation parameters (N_SIMULATIONS, STARTING_EQUITY, RUIN_THRESHOLD, PROP_DRAWDOWN_LIMIT, PROP_PROFIT_TARGET, INPUT_FILE) are visible and editable in a clearly labeled CONFIG block at the top of the file — no parameter is buried in function bodies
  3. Running the script with a missing file, an empty CSV, a CSV with no recognizable profit column, or fewer than 20 trades exits with a human-readable error message (not a traceback); a 20–50 trade CSV prints a warning but continues
  4. The loaded trade array contains only per-trade P&L floats from exit rows — entry rows (which carry zero P&L) are filtered out before the array is returned
**Plans**: TBD

Plans:
- [ ] 09-01-PLAN.md — CONFIG block, requirements.txt, script scaffold; CSV ingestion with UTF-8-BOM-safe encoding, defensive column alias mapping, exit-row filter, and human-readable error/warning handling (CFG-01, INGEST-01, INGEST-02, INGEST-03)

#### Phase 10: Simulation Engine and Analysis
**Goal**: The simulation engine generates 10,000 bootstrap equity curves from the loaded trade array, then computes all derived metrics — per-simulation max drawdown, final equity, probability of ruin, prop firm pass rate, and full percentile bands across all curves at each trade step — using vectorized numpy operations with no Python-level loops over iterations.
**Depends on**: Phase 9
**Requirements**: SIM-01, SIM-02, ANLYS-01, ANLYS-02, ANLYS-03, ANLYS-04, ANLYS-05
**Success Criteria** (what must be TRUE):
  1. The bootstrap call produces an (N, n_trades+1) float64 matrix in a single vectorized numpy operation — no Python for-loop over iterations exists in the simulation code
  2. Each row of the equity matrix is a complete equity curve starting at STARTING_EQUITY; cumulative sum is correctly applied so the first column equals STARTING_EQUITY and the last column equals STARTING_EQUITY plus that run's cumulative P&L
  3. Max drawdown per simulation is computed using running-peak logic (peak minus trough at each step), producing a (N,) array where a run that never draws down has value 0
  4. Probability of ruin prints as a scalar percentage that rises predictably when RUIN_THRESHOLD is loosened and falls when the input trade array has a strong positive edge — manual sanity-check confirms the direction
  5. The (7, n_trades+1) percentile band matrix used for the equity curve chart is computed empirically across the N simulation curves (not from a Gaussian formula), at the 10/25/50/75/90/95/99 percentile levels
**Plans**: TBD

Plans:
- [ ] 10-01-PLAN.md — Bootstrap resampling matrix (SIM-01, SIM-02); max drawdown per run via running-peak, final equity array (ANLYS-01, ANLYS-02); P(ruin) and P(pass) scalar calculations (ANLYS-03, ANLYS-04); percentile band matrix across all simulations at each trade step (ANLYS-05)

#### Phase 11: Console Output
**Goal**: The script prints a formatted summary table to stdout that validates simulation math before any chart is rendered — showing input trade statistics from the raw CSV and simulated outcome percentiles side-by-side, with probability of ruin and prop firm pass rate displayed prominently at the top.
**Depends on**: Phase 10
**Requirements**: CONS-01
**Success Criteria** (what must be TRUE):
  1. Running the script against a known trade set prints a table where total trades, win rate, average winner, average loser, and profit factor all match manual calculations from the same CSV
  2. The simulated percentile table rows (10th through 99th) show both final equity and max drawdown columns — the 50th percentile final equity should be close to (but not identical to) the historical total P&L, confirming bootstrap randomness is working
  3. Probability of ruin and prop firm pass rate appear at the top of the console output, clearly labeled, before the percentile table
**Plans**: TBD

Plans:
- [ ] 11-01-PLAN.md — Console summary table: input trade stats block (total trades, win rate, avg win/loss, profit factor), P(ruin) and P(pass) header lines, simulated outcome percentile table at 10/25/50/75/90/95/99 for final equity and max drawdown (CONS-01)

#### Phase 12: Visualisation
**Goal**: The script produces three matplotlib figures — a drawdown distribution histogram, a return distribution histogram, and an equity curve confidence interval chart — each annotated with prop firm reference lines and percentile markers so the trader can visually assess whether the SSR strategy is viable for the $50k prop evaluation.
**Depends on**: Phase 11
**Requirements**: CHART-01, CHART-02, CHART-03
**Success Criteria** (what must be TRUE):
  1. The drawdown histogram shows the distribution of max drawdowns across all N simulations, with annotated vertical lines at the 50/75/90/95/99th percentile drawdowns and a distinct red vertical line at PROP_DRAWDOWN_LIMIT — the trader can read off immediately what fraction of simulations exceeded the prop firm's limit
  2. The return histogram shows the distribution of final equity across all N simulations, annotated with mean, median, and std deviation values, a green vertical line at PROP_PROFIT_TARGET, and a marker showing the actual historical return — the trader can see at a glance whether the historical result was typical or an outlier
  3. The equity curve chart shows shaded confidence bands at the 10/25/75/90th percentile ranges, a median curve, the historical equity overlay in a distinct color, and horizontal reference lines at starting equity, profit target, and drawdown limit — all three reference lines are labeled so the chart is readable without consulting the config block
**Plans**: TBD

Plans:
- [ ] 12-01-PLAN.md — Drawdown distribution histogram with percentile axvline annotations and PROP_DRAWDOWN_LIMIT reference line (CHART-01)
- [ ] 12-02-PLAN.md — Return distribution histogram with mean/median/std annotations, PROP_PROFIT_TARGET line, and historical return marker (CHART-02)
- [ ] 12-03-PLAN.md — Equity curve confidence interval plot: fill_between() for 10/25/75/90th bands, median curve, historical overlay, three labeled horizontal reference lines (CHART-03)

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 10 → 11 → 12

| Phase | Milestone | Plans Complete | Status | Completed |
|-------|-----------|----------------|--------|-----------|
| 1. Foundation | v1.0 | 3/3 | Complete | 2026-03-15 |
| 2. HTF Bias Engine | v1.0 | 2/2 | Complete | 2026-03-16 |
| 3. Sweep and BOS Detection | v1.0 | 2/2 | Complete | 2026-03-16 |
| 4. Zone Detection | v1.0 | 2/2 | Complete | 2026-03-16 |
| 5. Confluence and SSR Status Panel | v1.0 | 2/2 | Complete | 2026-03-22 |
| 6. Polish and Toggles | v1.0 | 1/1 | Complete | 2026-03-22 |
| 7. Signal Layer | v1.1 | 2/2 | Complete | 2026-03-23 |
| 8. Strategy Script | v1.1 | 2/2 | Complete | 2026-03-24 |
| 9. Data Foundation | v2.0 | 0/1 | Not started | - |
| 10. Simulation Engine and Analysis | v2.0 | 0/1 | Not started | - |
| 11. Console Output | v2.0 | 0/1 | Not started | - |
| 12. Visualisation | v2.0 | 0/3 | Not started | - |
