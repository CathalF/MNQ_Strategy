# Phase 5: Confluence and SSR Status Panel - Context

**Gathered:** 2026-03-18
**Status:** Ready for planning

<domain>
## Phase Boundary

Score each detected FVG/OB zone for confluence against three criteria (VWAP proximity, Fibonacci 50-79% retracement, 1H order block overlap) and render an SSR Status Panel showing the four-phase pipeline (Sweep / BOS / Zone / Confluence) in real-time. A zone is marked valid only when confluence count >= 1. Zone detection and drawing are Phase 4; toggles and color consistency are Phase 6.

</domain>

<decisions>
## Implementation Decisions

### SSR Status Panel position and layout
- Position: **top-right** corner (HTF bias table already occupies bottom-right — no conflict)
- Structure: **5 rows × 2 columns** — header row ("SSR STATUS") + 4 phase rows
- Columns: Phase name (left) | Status value (right)
- Status labels: **PENDING / ACTIVE / CONFIRMED / INVALID** (matches SSRP-02 language exactly)
- Status cell background color: green for CONFIRMED/VALID, red for INVALID, gray for PENDING, amber for ACTIVE
- Panel renders only at `barstate.islast` (same pattern as HTF bias table — no recreation per bar)

### Valid zone visual flagging (confluence >= 1)
- Valid zones: **thicker border (width 2) + white border color** — distinct from default thin directional border
- No-confluence zones: left visually **unchanged** — same thin green/red border as drawn by Phase 4
- Confluence calculated **once on the bosConfirmed bar** — border set at draw time, not recalculated live
- No "VALID" text label added to the box — the SSR panel CONFLUENCE row communicates the result
- No gray-out or hiding of no-confluence zones — they remain as historical reference levels

### CONF-01: VWAP proximity
- Check if `zoneMidpoint` is within **5 points** of `vwapValue` (threshold locked from Phase 2, BIAS-03)
- Uses `vwapValue` already computed by Phase 1 (RTH-anchored, no new call needed)

### CONF-02: Fibonacci retracement
- Impulse leg: `sweepExtremePrice` (sweep wick) to `bosPrice` (BOS swing point)
- Valid Fibonacci range: **50-79%** retracement of that impulse leg
- Check if `zoneHigh` / `zoneLow` overlaps the 50-79% price band
- Purely internal calculation — **Fibonacci levels are NOT drawn on chart** (REQUIREMENTS.md out-of-scope)
- Note: researcher must confirm whether `sweepExtremePrice` is still accessible on the bosConfirmed bar, or whether Phase 4 must preserve it in a new var (flagged in STATE.md as pre-work)

### CONF-03: HTF Order Block overlap
- **1H OB only** (not 15M — avoids adding new `request.security()` call, MTF-03 compliant)
- 1H OB definition: last opposing-color 1H candle before the most recent confirmed 1H BOS — same rule as Phase 4 OB logic, applied to 1H data
- 1H data already available in `htf1h_high`, `htf1h_low`, `htf1h_close` tuple from Phase 1/2
- Check if 1H OB range overlaps `zoneHigh` / `zoneLow`

### CONF-04: Validity threshold
- Setup marked VALID when **confluence count >= 1** (any single check passes)
- Maximum possible count: 3 (VWAP + Fib + 1H OB)
- SSR panel CONFLUENCE row shows: PENDING → ACTIVE (calculating) → CONFIRMED (>=1) or INVALID (0)

### Panel reset trigger
- Panel resets to all-PENDING on **invalidation events only**:
  - Phase 3 timeout (30+ min, no BOS after sweep)
  - Phase 4 zone invalidation (no FVG or OB found in sweep-to-BOS range)
  - New sweep fires (which implicitly starts a fresh pipeline cycle)
- **No price-enters-zone detection in Phase 5** — panel holds the last setup state until next sweep
- When CONFLUENCE is INVALID (0 hits): panel stays visible showing full failed pipeline — trader sees Sweep CONFIRMED → BOS CONFIRMED → Zone CONFIRMED → Confluence INVALID — educational, resets on next sweep

### Claude's Discretion
- Exact table cell dimensions, font size, and padding for SSR panel (should be compact — not larger than HTF bias table)
- Exact amber color value for ACTIVE state (should match Midday Chop amber from Phase 1 session shading)
- Whether `sweepExtremePrice` needs a preservation var in Phase 4 (or can be read before reset on bosConfirmed bar) — researcher must verify
- FIFO behavior for any confluence labels or secondary drawings (use existing pools)

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `vwapValue` (float): RTH-anchored VWAP, Phase 1 — use directly for CONF-01 proximity check
- `bosPrice` (float): BOS swing point price, Phase 3 — one endpoint of the Fibonacci impulse leg
- `sweepExtremePrice` (float): sweep wick extreme, Phase 3 — other Fib endpoint (may need preservation var — see Decisions)
- `zoneActive` (bool), `zoneType` (string), `zoneHigh` (float), `zoneLow` (float), `zoneMidpoint` (float): Phase 4 exposure vars — all ready for Phase 5 to read
- `fvgActive`, `obActive` (bools): Phase 4 — distinguish zone type for panel display
- `htf1h_high`, `htf1h_low`, `htf1h_close`: Phase 1/2 1H tuple — used for 1H OB detection (CONF-03)
- HTF bias table (var table, Phase 2): already occupies bottom-right — SSR panel must use a separate `var table` at top-right
- `barstate.islast` pattern (Phase 2): gate all `table.cell()` calls inside this block — prevents table recreation every bar
- `bosConfirmed` (bool, single-bar pulse): Phase 5 reads this to trigger confluence calculation (same bar as zone scan)

### Established Patterns
- `barstate.isconfirmed` guard on all state updates
- `barstate.islast` for all table rendering (Phase 2 bias table)
- `var table` declared once, cell contents updated via `table.cell()` — no FIFO pool needed (table API is separate)
- Green = bullish / CONFIRMED, red = bearish / INVALID, gray = PENDING, amber = warning/ACTIVE
- All `request.security()` expand existing tuples — never add new calls (MTF-03)
- Box border modification: Phase 5 may need to store a reference to the drawn boxes to change their border at confluence-check time — researcher must check if box.set_border_color() and box.set_border_width() are available in Pine Script v6

### Integration Points
- Phase 5 reads Phase 4 exposure vars (`zoneActive`, `zoneHigh`, `zoneLow`, `zoneMidpoint`, `zoneType`, `fvgActive`, `obActive`)
- Phase 5 reads Phase 3 values (`bosPrice`, `sweepExtremePrice` or preserved copy, `zoneSweepDirection`)
- Phase 5 reads Phase 1 values (`vwapValue`) and Phase 1/2 1H tuple (`htf1h_*`)
- Phase 6 will add toggle inputs — Phase 5 code should be structured to make toggling the SSR panel on/off straightforward (one conditional block around the table rendering)

</code_context>

<specifics>
## Specific Ideas

- The SSR panel is the trader's real-time pipeline tracker — it should be readable at a glance without needing to cross-reference chart drawings
- The panel state progression mirrors the SSR setup flow: each row "lights up" as the phase completes, giving the trader a live readout of where the setup is in its lifecycle
- Staying visible after CONFLUENCE: INVALID is intentional — the trader can look back and understand why the setup didn't qualify (e.g., zone formed but no VWAP/Fib/OB alignment)

</specifics>

<deferred>
## Deferred Ideas

- 15M OB detection for CONF-03 — deferred to v2 (BRKR-01 territory). 1H OB is sufficient for v1.
- Price-enters-zone detection for panel reset — deferred to v2 (could become an alert trigger, ALRT-02)
- Fibonacci level drawing on chart — explicitly out of scope per REQUIREMENTS.md out-of-scope table

</deferred>

---

*Phase: 05-confluence-and-ssr-status-panel*
*Context gathered: 2026-03-18*
