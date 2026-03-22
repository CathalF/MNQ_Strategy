# Requirements: NQ SSR TradingView Indicator

**Defined:** 2026-03-15
**Core Value:** Automatically identify and visually highlight valid SSR setups so the trader can focus on execution rather than manual chart reading.

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation

- [x] **FNDN-01**: Indicator declares max drawing limits (boxes, lines, labels) in `indicator()` call
- [x] **FNDN-02**: Drawing objects are managed via array pools with FIFO cleanup to prevent hitting TradingView limits
- [x] **FNDN-03**: All pattern detection uses `barstate.isconfirmed` gating to prevent repainting
- [x] **FNDN-04**: User can toggle each major component on/off via input settings
- [x] **FNDN-05**: Consistent directional color-coding throughout (bullish=green, bearish=red)

### Key Levels

- [x] **LVLS-01**: User can see Previous Day High (PDH) and Previous Day Low (PDL) as labeled horizontal lines
- [x] **LVLS-02**: User can see Overnight High (ONH) and Overnight Low (ONL) as labeled horizontal lines
- [x] **LVLS-03**: User can see VWAP as an overlay line
- [x] **LVLS-04**: Session boundaries computed using explicit ET timezone (`"America/New_York"`) to handle DST correctly
- [x] **LVLS-05**: Key levels update automatically at session transitions

### Session Management

- [x] **SESS-01**: User can see visual session boundary markers for London-NY Overlap (08:00-10:30 ET)
- [x] **SESS-02**: User can see visual session boundary markers for NY Open Drive (09:30-11:00 ET)
- [x] **SESS-03**: User can see Midday Chop zone marked (11:00-13:30 ET) as a no-new-entry period
- [x] **SESS-04**: User can see NY Afternoon (13:30-15:00 ET) and Power Hour (15:00-16:00 ET) sessions

### HTF Bias

- [x] **BIAS-01**: Indicator pulls 4H chart data via `request.security()` with `lookahead_off` to determine HTF structure (HH/HL vs LH/LL)
- [x] **BIAS-02**: Indicator pulls 1H chart data to identify most recent break of structure direction
- [x] **BIAS-03**: VWAP positioning bias computed (bullish if price > VWAP, bearish if below, neutral within 5 pts)
- [x] **BIAS-04**: Conflict flag set when HTF bias disagrees with LTF BOS direction
- [x] **BIAS-05**: On-chart HTF bias dashboard panel displays 4H bias, 1H BOS direction, VWAP bias, and overall daily bias

### Volatility

- [x] **VOLT-01**: Indicator computes 14-period ATR on 1H chart via `request.security()`
- [x] **VOLT-02**: Indicator computes 20-day moving average of ATR for comparison
- [x] **VOLT-03**: Volatility regime displayed as label on chart (NORMAL / HIGH / LOW) based on ATR vs average thresholds

### Sweep Detection

- [x] **SWEP-01**: Indicator detects when price wicks through a key level (PDH, PDL, ONH, ONL, session highs/lows, 5M/15M swing points)
- [x] **SWEP-02**: Sweep confirmation requires price to reverse back through the level within 1-3 candles
- [x] **SWEP-03**: Sweep direction and extreme price are stored for downstream SSR phases
- [x] **SWEP-04**: Sweep markers drawn on chart with labels showing which level was swept

### Break of Structure

- [x] **BOS-01**: After a confirmed sweep, indicator scans for price breaking the most recent opposing 5M swing point
- [x] **BOS-02**: BOS requires candle CLOSE beyond the swing point (not just wick)
- [x] **BOS-03**: BOS lines drawn on chart with directional arrows (bullish/bearish)
- [x] **BOS-04**: If 30+ minutes pass after sweep with no BOS, the setup is automatically invalidated

### Zone Detection

- [x] **ZONE-01**: Fair Value Gaps (FVGs) detected between sweep candle and BOS candle — 3-candle pattern where candle 1 and candle 3 wicks don't overlap
- [x] **ZONE-02**: FVG zones drawn as shaded boxes, color-coded by direction, with midpoint line
- [x] **ZONE-03**: Order Blocks (OBs) detected — last opposing-color candle before BOS
- [x] **ZONE-04**: OB zones drawn as highlighted boxes with midpoint entry reference line
- [x] **ZONE-05**: If no FVG or OB is found, setup is invalidated (breaker blocks deferred to v2)

### Confluence

- [x] **CONF-01**: Zone checked for VWAP proximity (within 5 points of zone)
- [x] **CONF-02**: Zone checked for alignment with 50-79% Fibonacci retracement of the impulse leg (sweep extreme to BOS level)
- [x] **CONF-03**: Zone checked for overlap with 15M or 1H order block
- [x] **CONF-04**: Confluence count displayed; setup marked valid only when count >= 1

### SSR Status Panel

- [x] **SSRP-01**: On-chart table panel showing current SSR phase status (Sweep / BOS / Zone / Confluence)
- [x] **SSRP-02**: Each phase shows status: pending, active, confirmed, or invalidated
- [x] **SSRP-03**: Panel updates in real-time as phases progress or timeout
- [x] **SSRP-04**: Panel resets when setup completes or is invalidated

### Multi-Timeframe

- [x] **MTF-01**: Indicator works on any chart timeframe, not locked to 5M
- [x] **MTF-02**: All `request.security()` calls use `lookahead=barmerge.lookahead_off` to prevent repainting
- [x] **MTF-03**: `request.security()` calls consolidated via tuple returns to stay within call budget (~40 calls)

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### Extended Detection

- **BRKR-01**: Breaker Block identification (former S/R flip zones) as tertiary re-entry zone
- **SWNG-01**: Swing point labeling on chart (H, L, HH, HL, LH, LL markers)

### Alerts

- **ALRT-01**: TradingView alert when valid SSR setup forms
- **ALRT-02**: TradingView alert when entry conditions are met (price retraces into valid zone)

### News Integration

- **NEWS-01**: Manual input field for high-impact event time
- **NEWS-02**: No-entry zone shading (event time ±30 min)

### Entry Signals

- **ENTR-01**: Buy/sell arrows when all SSR conditions align plus confirmation candle prints
- **ENTR-02**: Stop loss and target level lines drawn from entry point

## Out of Scope

| Feature | Reason |
|---------|--------|
| Automated trade execution | Visual indicator only; trader executes manually |
| Position sizing calculator | Requires account balance; handle manually per strategy doc |
| P&L tracking / trade journal | Pine Script can't persist state across sessions; use separate tools |
| Backtesting / strategy tester mode | Requires rewriting as Pine Script strategy; different execution model |
| Prop firm pass tracker | Separate concern; use spreadsheet |
| Full Fibonacci drawing | Adds visual noise; v1 computes Fib range check internally without drawing levels |
| Multiple simultaneous SSR tracking | Only one setup at a time per the strategy rules |
| Economic calendar data feed | Pine Script has no native calendar API; manual input deferred to v2 |
| Wyckoff / Elliott Wave overlays | Different methodology; not part of SSR system |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| FNDN-01 | Phase 1 | Complete (01-01) |
| FNDN-02 | Phase 1 | Complete (01-01) |
| FNDN-03 | Phase 1 | Complete (01-01) |
| FNDN-04 | Phase 6 | Complete |
| FNDN-05 | Phase 6 | Complete |
| LVLS-01 | Phase 1 | Complete |
| LVLS-02 | Phase 1 | Complete |
| LVLS-03 | Phase 1 | Complete |
| LVLS-04 | Phase 1 | Complete (01-01) |
| LVLS-05 | Phase 1 | Complete |
| SESS-01 | Phase 1 | Complete |
| SESS-02 | Phase 1 | Complete |
| SESS-03 | Phase 1 | Complete |
| SESS-04 | Phase 1 | Complete |
| BIAS-01 | Phase 2 | Complete |
| BIAS-02 | Phase 2 | Complete |
| BIAS-03 | Phase 2 | Complete |
| BIAS-04 | Phase 2 | Complete |
| BIAS-05 | Phase 2 | Complete |
| VOLT-01 | Phase 2 | Complete |
| VOLT-02 | Phase 2 | Complete |
| VOLT-03 | Phase 2 | Complete |
| SWEP-01 | Phase 3 | Complete |
| SWEP-02 | Phase 3 | Complete |
| SWEP-03 | Phase 3 | Complete |
| SWEP-04 | Phase 3 | Complete |
| BOS-01 | Phase 3 | Complete |
| BOS-02 | Phase 3 | Complete |
| BOS-03 | Phase 3 | Complete |
| BOS-04 | Phase 3 | Complete |
| ZONE-01 | Phase 4 | Complete |
| ZONE-02 | Phase 4 | Complete |
| ZONE-03 | Phase 4 | Complete |
| ZONE-04 | Phase 4 | Complete |
| ZONE-05 | Phase 4 | Complete |
| CONF-01 | Phase 5 | Complete |
| CONF-02 | Phase 5 | Complete |
| CONF-03 | Phase 5 | Complete |
| CONF-04 | Phase 5 | Complete |
| SSRP-01 | Phase 5 | Complete |
| SSRP-02 | Phase 5 | Complete |
| SSRP-03 | Phase 5 | Complete |
| SSRP-04 | Phase 5 | Complete |
| MTF-01 | Phase 1 | Complete (01-01) |
| MTF-02 | Phase 1 | Complete (01-01) |
| MTF-03 | Phase 1 | Complete (01-01) |

**Coverage:**
- v1 requirements: 46 total
- Mapped to phases: 46
- Unmapped: 0 ✓

---
*Requirements defined: 2026-03-15*
*Last updated: 2026-03-15 after 01-01 completion (FNDN-01/02/03, LVLS-04, MTF-01/02/03 marked complete)*
