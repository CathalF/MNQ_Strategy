# Phase 1: Foundation - Context

**Gathered:** 2026-03-15
**Status:** Ready for planning

<domain>
## Phase Boundary

Indicator scaffold, drawing pool infrastructure, key reference levels (PDH/PDL/ONH/ONL/VWAP), session window visual markers, and MTF plumbing. Phase 1 delivers a working, chart-renderable indicator with correct reference levels and session zones. No SSR detection logic in this phase — that starts in Phase 3.

</domain>

<decisions>
## Implementation Decisions

### VWAP Anchor
- RTH anchor: VWAP resets at 9:30am ET (the regular trading hours open), not the Globex 6pm open
- This matches what most NQ intraday traders use and aligns with third-party VWAP tools
- 5-point neutral band: price > VWAP + 5 = BULLISH, price < VWAP - 5 = BEARISH, within 5 pts = NEUTRAL (exactly as defined in BIAS-03)
- VWAP plotted as a visible line on chart (overlay, not background-only)
- VWAP line color: purple

### Session Zone Visual Style
- Background shading (translucent color fill across bar range) for all session windows
- Midday Chop zone (11:00–13:30 ET) uses a more prominent/warning amber style — visually distinct from tradeable sessions to signal no-new-entry period
- Session label appears at the start (left edge) of each session block (e.g., "London-NY", "NY Open")
- Color palette: Claude's discretion — choose muted, non-conflicting colors that don't clash with green/red SSR elements

### Reference Level Appearance
- All PDH/PDL/ONH/ONL lines: dashed style
- Labels float at the right edge of the chart (always visible regardless of zoom)
- Label format: name + price (e.g., "PDH: 21,450.25")
- Color coding: highs = green, lows = red (consistent with overall directional scheme)

### Historical Display Depth
- PDH/PDL: prior day's levels remain visible as secondary reference after rollover (today's + yesterday's both on chart)
- ONH/ONL: persist through the full trading day after RTH open — do not remove at 9:30am ET
- Session zone shading: current trading day only — no historical session backgrounds for prior days
- Drawing objects (FVG boxes, OB zones, BOS lines — used in later phases): fixed ~100-bar lookback; objects older than ~100 bars deleted regardless of mitigation status

### Claude's Discretion
- Session color palette selection (must avoid green/red conflicts with SSR drawings)
- Exact line width, label font size, and label background alpha
- Whether prior-day PDH/PDL lines are drawn at reduced opacity to distinguish from current-day levels

</decisions>

<specifics>
## Specific Ideas

- The 5-point VWAP neutral band is explicitly from REQUIREMENTS.md BIAS-03 — do not change the threshold
- ONH/ONL must stay visible during RTH because sweeps of overnight levels are a core SSR trigger (Phase 3 sweep detection will reference them)
- The ~100-bar drawing cleanup limit is a practical constraint, not a hard requirement — researcher should verify this is sufficient for a typical 5M intraday session (390 RTH bars/day)

</specifics>

<code_context>
## Existing Code Insights

### Reusable Assets
- No existing Pine Script codebase — this is greenfield. Phase 1 creates the foundational file.

### Established Patterns
- Pine Script v6 is the target (`//@version=6`)
- `indicator()` declaration must include `overlay=true`, `max_boxes_count=500`, `max_lines_count=500`, `max_labels_count=500`, `max_bars_back=500`
- All session boundary calculations must use explicit `"America/New_York"` timezone to handle DST correctly — never rely on bare `hour`/`minute` built-ins for NQ futures
- PDH/PDL/ONH/ONL must use incremental `var` tracking (not `ta.highest()`/`ta.lowest()` with large lookbacks) to avoid timeout on 1M charts
- All `request.security()` calls: `lookahead=barmerge.lookahead_off` always
- FIFO array pattern for drawing management required from day one (see PITFALLS.md Pitfall 2)
- `ta.vwap(hlc3)` with RTH-anchored reset — custom implementation needed since `ta.vwap` built-in anchors to Globex open for CME futures

### Integration Points
- Phase 1 establishes the drawing pool arrays that all later phases (3, 4, 5) will push into
- VWAP value computed here becomes the reference fed into Phase 2 bias engine and Phase 5 confluence scoring
- Session detection logic here gates Phase 3 sweep detection (only detect sweeps during active sessions)

</code_context>

<deferred>
## Deferred Ideas

None — discussion stayed within Phase 1 scope.

</deferred>

---

*Phase: 01-foundation*
*Context gathered: 2026-03-15*
