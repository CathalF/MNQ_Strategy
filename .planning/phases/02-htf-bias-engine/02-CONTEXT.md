# Phase 2: HTF Bias Engine - Context

**Gathered:** 2026-03-15
**Status:** Ready for planning

<domain>
## Phase Boundary

Add a glanceable bias dashboard panel to the indicator showing 4H structural bias, 1H BOS direction, VWAP positioning bias, volatility regime, and an overall daily bias — all derived from confirmed bars with no repainting. No SSR detection logic in this phase.

</domain>

<decisions>
## Implementation Decisions

### Dashboard table layout
- Position: bottom-right corner of the chart
- 5 rows total: Overall Bias (row 1, top) + 4H Bias / 1H BOS / VWAP Bias / Volatility (rows 2–5)
- Value column uses cell background color coding — green cell for BULLISH, red for BEARISH, gray for NEUTRAL/MIXED
- Conflict row: a 5th additional row labeled CONFLICT with amber background appears when 4H bias disagrees with 1H BOS direction (BIAS-04)

### Overall daily bias (BIAS-05, row 1)
- Strictest composite: shows BULLISH only when 4H + 1H BOS + VWAP all three agree on BULLISH
- Shows BEARISH only when all three agree on BEARISH
- When any signal disagrees: shows MIXED with gray/neutral background
- CONFLICT amber row appears separately when 4H and 1H specifically disagree (independent of MIXED)

### 4H structural bias calculation (BIAS-01)
- Method: detect last 2 confirmed 4H swing highs and 2 swing lows using `ta.pivothigh()` / `ta.pivotlow()` built-ins
- Pivot parameters: left=2, right=2 (confirmed when 2 bars each side are lower/higher)
- BULLISH: recent swing high > prior swing high AND recent swing low > prior swing low (HH + HL)
- BEARISH: recent swing high < prior swing high AND recent swing low < prior swing low (LH + LL)
- NEUTRAL: mixed signals (e.g., HH but LL = expanding range) — no bias until structure clarifies
- All pivot detection gated on `barstate.isconfirmed` (no repainting)
- Uses existing `htf4h_high`, `htf4h_low`, `htf4h_close` tuple from the Phase 1 `request.security()` call

### 1H BOS direction (BIAS-02)
- BOS confirmed when a 1H candle CLOSES beyond the most recent opposing 1H swing point (same rule as BOS-02 for 5M)
- Close required — wick-through alone does not count
- Uses existing `htf1h_high`, `htf1h_low`, `htf1h_close` tuple from Phase 1
- 1H swing points detected via `ta.pivothigh()` / `ta.pivotlow()` on the 1H data

### VWAP positioning bias (BIAS-03)
- BULLISH: price > vwapValue + 5 points
- BEARISH: price < vwapValue − 5 points
- NEUTRAL: price within ±5 points of vwapValue
- Uses `vwapValue` already computed in Phase 1 (RTH-anchored, purple line)
- 5-point threshold is locked — do not change

### Volatility regime (VOLT-01, VOLT-02, VOLT-03)
- ATR period: 14 bars on the 1H chart via `request.security()` (new tuple element on 1H call)
- Average: 20-day moving average of that 1H ATR
- HIGH: current ATR > 150% of 20-day average
- LOW: current ATR < 70% of 20-day average
- NORMAL: ATR between 70%–150% of average
- Color coding in table: HIGH = red cell, LOW = blue cell, NORMAL = gray cell

### Conflict flag (BIAS-04)
- Triggered when 4H structural bias ≠ 1H BOS direction (e.g., 4H = BULLISH, 1H BOS = BEARISH)
- When triggered: an additional CONFLICT row with amber background appears at the bottom of the dashboard table
- Does NOT affect the individual signal rows' colors — they still show their own green/red/gray

### Claude's Discretion
- Exact table cell dimensions, font size, and padding
- Label text width and column sizing
- Whether to include a header row ("SSR Bias" title above the table)
- Exact amber color value for conflict row (must visually match Midday Chop amber already on chart)

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `htf4h_high`, `htf4h_low`, `htf4h_close`: already returned from the 4H `request.security()` tuple — Phase 2 expands this tuple to add `htf4h_open` if needed for pivot detection, but does NOT create a new `request.security()` call
- `htf1h_high`, `htf1h_low`, `htf1h_close`: already returned from 1H tuple — Phase 2 expands to add ATR calculation via tuple
- `vwapValue` (float): RTH-anchored VWAP already computed, available for VWAP bias comparison
- `linePool`, `labelPool`, `boxPool`: shared drawing pools — table cells are NOT managed via these (table API is separate in Pine Script v6)
- `barstate.isconfirmed` pattern: must gate all bias state updates

### Established Patterns
- All `request.security()` calls: expand existing tuples, never add new calls (MTF-03 budget constraint)
- `barstate.isconfirmed` required on all state-mutating logic
- Green = bullish direction, red = bearish direction — established in Phase 1 reference levels
- Amber/orange at ~68 alpha = warning/no-entry signal — established in Midday Chop shading

### Integration Points
- Phase 2 bias values (4H bias, 1H BOS direction) will be consumed by Phase 3 sweep detection for session gating
- Phase 2 VWAP bias feeds into Phase 5 confluence scoring (CONF-01)
- Overall daily bias flag may gate Phase 3/4 drawing intensity in later phases

</code_context>

<specifics>
## Specific Ideas

- The dashboard table row order (top to bottom): Overall Bias → 4H Bias → 1H BOS → VWAP Bias → Volatility; with CONFLICT row appearing conditionally at the bottom
- The amber conflict row should visually match the Midday Chop bgcolor orange used in Phase 1 session shading — same warning language
- The overall bias is the trader's primary "go / no-go" signal — it must be instantly readable at row 1

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within Phase 2 scope.

</deferred>

---

*Phase: 02-htf-bias-engine*
*Context gathered: 2026-03-15*
