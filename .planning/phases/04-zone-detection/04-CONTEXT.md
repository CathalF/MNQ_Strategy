# Phase 4: Zone Detection - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

After a confirmed BOS, scan the sweep-to-BOS candle range for FVG and/or Order Block re-entry zones. Draw them as labeled, semi-transparent boxes with midpoint lines. If neither zone type is found, invalidate the setup and gray out the sweep marker. Zone confluence scoring is Phase 5.

</domain>

<decisions>
## Implementation Decisions

### FVG vs OB — when both exist
- Draw BOTH boxes when both are found in the sweep-to-BOS range — gives full zone stack for the trader
- Each box is labeled: "FVG" or "OB" as text inside/above the box
- Visual style: semi-transparent fill (green for bullish, red for bearish), solid border, dashed midpoint line through center
- No price label on the midpoint line — the FVG/OB text label inside the box is sufficient identification

### Multiple zones in range
- All FVGs in the sweep-to-BOS range get drawn (typically 1-2 on NQ 5M)
- Only one OB per setup: the last opposing-color candle before BOS (strategy definition is singular)
- Old zone boxes stay on chart when a new setup forms — no active-zone vs historical differentiation (FIFO eviction only)
- Drawing pool: use the 200-slot `boxPool` already reserved; default FIFO eviction when full

### Zone box geometry
- Box spans from sweep candle bar (left edge) to BOS candle bar (right edge) — fixed width at formation
- No right extension beyond BOS candle bar
- No price labels on box edges — visual marker only

### Invalidation feedback
- When no FVG or OB is found: gray out the sweep marker using the same mute-color pattern established in Phase 3
- BOS line and arrow drawn by Phase 3 remain on chart unchanged — Phase 4 does not remove Phase 3 drawings
- State machine resets immediately after invalidation — no cooldown, new sweeps can start fresh right away
- All zone boxes look the same regardless of state (no "active zone" visual distinction)

### Claude's Discretion
- Exact opacity value for the semi-transparent box fill (in range of 70-85% transparency)
- Whether "FVG"/"OB" label sits inside the box or as a small label above the box top edge
- Gray-out color value for sweep marker on zone invalidation (should match Phase 3 timeout gray)
- Exact `boxPool` FIFO cap values within the established 200-object budget

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `boxPool` (array, `MAX_BOX_OBJECTS = 200`): reserved for this phase — use directly for FVG and OB boxes
- `bosConfirmed` (bool, single-bar pulse): Phase 4 reads this on the bar it fires to trigger zone scan
- `bosPrice` (float): swing point price that was broken — right boundary of impulse leg for zone scan
- `bosBar` (int): bar_index of BOS candle — right edge of zone box geometry
- `sweepExtremePrice` (float): wick extreme of sweep candle — needed for scan range start
- `sweepCandleBar` (int): **CRITICAL NOTE** — this is reset to `na` when BOS fires (same bar as `bosConfirmed`). Phase 4 needs this to define the left edge of the scan range. Researcher must determine whether Phase 4 can read it before reset on the BOS bar, or whether a new `var int zoneSearchFromBar` variable must be added to Phase 3 to preserve it for Phase 4.
- `sweepDirection` (string): "BULLISH" or "BEARISH" — determines which zone type to look for. Also reset on BOS bar. Same concern as `sweepCandleBar`.
- `grayOutSweepLabel()`: established pattern for muting sweep labels — reuse directly for zone invalidation gray-out
- `labelPool`, `linePool`: existing FIFO pools — midpoint lines may use `linePool` if drawn as lines vs inline box midpoints

### Established Patterns
- `barstate.isconfirmed` guard on all state updates (mandatory)
- Green = bullish direction, red = bearish direction (Phase 1 — consistent across all drawing types)
- Semi-transparent box style not yet used but `boxPool` pattern is established
- FIFO pool helper pattern: `array.push(pool, obj)` + `if array.size(pool) > MAX then box.delete(array.shift(pool))` — same as `linePool`/`labelPool`

### Integration Points
- Phase 4 reads: `bosConfirmed`, `bosPrice`, `bosBar`, `sweepCandleBar` (or preserved copy), `sweepDirection` (or preserved copy)
- Phase 4 must expose for Phase 5: `zoneActive` (bool), `zoneType` (string: "FVG", "OB", or "NONE"), `zoneHigh` (float), `zoneLow` (float), `zoneMidpoint` (float)
- Phase 5 confluence uses: `zoneMidpoint` for VWAP proximity check, `zoneHigh`/`zoneLow` for Fib range overlap, `bosPrice` (from Phase 3) as impulse leg endpoint for Fibonacci calculation

</code_context>

<specifics>
## Specific Ideas

- The gray-out on zone invalidation should visually match the Phase 3 timeout gray-out — same color, same moment. The trader should read it the same way: "sweep happened, setup failed."
- Zone boxes being static/historical is intentional — the trader uses them as reference levels even after a setup completes, to see where price previously respected or broke through zones.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 04-zone-detection*
*Context gathered: 2026-03-16*
