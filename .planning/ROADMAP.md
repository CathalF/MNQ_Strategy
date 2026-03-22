# Roadmap: NQ SSR TradingView Indicator

## Overview

Build a Pine Script v6 TradingView indicator that visually detects and marks the complete Sweep-Shift-Retest (SSR) setup on NQ/MNQ futures charts. The build follows the SSR pipeline order: foundation infrastructure first (drawing pools, session detection, key levels, MTF scaffolding), then the HTF bias engine, then sequential SSR phase detection (Sweep → BOS → Zone → Confluence), and finally polish and toggles. Each phase delivers a verifiable, runnable piece of the indicator — nothing ships unless it compiles and visually validates on a real NQ chart.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Foundation** - Indicator scaffold, drawing pools, session detection, key reference levels, and MTF infrastructure (completed 2026-03-15)
- [x] **Phase 2: HTF Bias Engine** - 4H structure bias, 1H BOS direction, VWAP positioning, volatility regime, and bias dashboard panel (completed 2026-03-16)
- [x] **Phase 3: Sweep and BOS Detection** - Liquidity sweep detection with wick-reversal confirmation and 5M break of structure state machine (completed 2026-03-16)
- [x] **Phase 4: Zone Detection** - FVG and Order Block identification within confirmed sweep-to-BOS range (completed 2026-03-16)
- [x] **Phase 5: Confluence and SSR Status Panel** - Confluence scoring against VWAP, Fib, and HTF OB, plus four-phase SSR status table (completed 2026-03-22)
- [x] **Phase 6: Polish and Toggles** - Per-component input toggles, consistent color-coding, multi-timeframe validation, and DST boundary testing (completed 2026-03-22)

## Phase Details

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
- [ ] 01-02-PLAN.md — Reference levels: PDH/PDL (with prior-day persistence), ONH/ONL (with RTH freeze), RTH-anchored VWAP
- [ ] 01-03-PLAN.md — Session shading: bgcolor() windows for all five sessions with priority logic, one-shot labels, Phase 1 visual checkpoint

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
- [ ] 03-02-PLAN.md — BOS detection, 30-min wall-clock timeout, BOS line/label drawings, pool cap increases, Phase 3 visual checkpoint (BOS-01 through BOS-04)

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
- [ ] 04-01-PLAN.md — Phase 3 BOS block sweep context preservation + Phase 4 zone state var declarations
- [ ] 04-02-PLAN.md — FVG scan + OB scan + zone box/midpoint drawings + invalidation + Phase 5 exposure vars + visual checkpoint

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
- [ ] 05-01-PLAN.md — MTF pre-work (htf1h_open tuple expansion, fibSweepExtreme preservation), confluence state vars, box reference vars (lastFvgBox/lastObBox), CONF-01/02/03/04 scoring block, box border mutation, SSR state var updates
- [ ] 05-02-PLAN.md — SSR STATUS panel table declaration (top-right, 5 rows x 2 cols), barstate.islast rendering block for all 4 phase rows, visual checkpoint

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
- [ ] 06-01-PLAN.md — Toggle inputs + drawing gates: declare 8 input.bool() toggles in 4 groups, wire all drawing creation sites, color audit + MTF validation checklist

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 3/3 | Complete   | 2026-03-15 |
| 2. HTF Bias Engine | 2/2 | Complete   | 2026-03-16 |
| 3. Sweep and BOS Detection | 2/2 | Complete   | 2026-03-16 |
| 4. Zone Detection | 2/2 | Complete   | 2026-03-16 |
| 5. Confluence and SSR Status Panel | 2/2 | Complete   | 2026-03-22 |
| 6. Polish and Toggles | 1/1 | Complete   | 2026-03-22 |
