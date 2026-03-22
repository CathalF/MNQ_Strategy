# Phase 5: Confluence and SSR Status Panel - Research

**Researched:** 2026-03-22
**Domain:** PineScript v6 — confluence scoring, table panel state machine, box mutation
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- SSR Status Panel position: **top-right** corner
- Panel structure: **5 rows x 2 columns** — header row ("SSR STATUS") + 4 phase rows
- Columns: Phase name (left) | Status value (right)
- Status labels: **PENDING / ACTIVE / CONFIRMED / INVALID**
- Status cell background colors: green=CONFIRMED, red=INVALID, gray=PENDING, amber=ACTIVE
- Panel renders only at `barstate.islast` (same pattern as HTF bias table)
- Valid zones: **thicker border (width 2) + white border color** — distinct from default thin directional border
- No-confluence zones: left **unchanged** — same thin green/red border as drawn by Phase 4
- Confluence calculated **once on the bosConfirmed bar** — border set at draw time, not recalculated live
- No "VALID" text label added to boxes
- CONF-01: Check `zoneMidpoint` within **5 points** of `vwapValue` (threshold locked from Phase 2)
- CONF-02: Fibonacci impulse leg = `sweepExtremePrice` (sweep wick) to `bosPrice` (BOS swing point); valid range 50-79% retracement; Fibonacci levels NOT drawn on chart
- CONF-03: **1H OB only** (not 15M); uses existing `htf1h_high`, `htf1h_low`, `htf1h_close` tuple
- CONF-04: Setup marked VALID when **confluence count >= 1**
- Panel reset on: Phase 3 timeout, Phase 4 no-zone invalidation, new sweep cycle
- **No price-enters-zone detection in Phase 5**
- When CONFLUENCE is INVALID (0 hits): panel stays visible showing failed pipeline until next sweep

### Claude's Discretion
- Exact table cell dimensions, font size, and padding (should be compact — not larger than HTF bias table)
- Exact amber color value for ACTIVE state (should match Midday Chop amber from Phase 1)
- Whether `sweepExtremePrice` needs a preservation var (researcher must verify — see findings below)
- FIFO behavior for any confluence labels or secondary drawings (use existing pools)

### Deferred Ideas (OUT OF SCOPE)
- 15M OB detection for CONF-03 — deferred to v2
- Price-enters-zone detection for panel reset — deferred to v2
- Fibonacci level drawing on chart — explicitly out of scope per REQUIREMENTS.md
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| CONF-01 | Zone checked for VWAP proximity (within 5 points of zone) | `vwapValue` already computed; `math.abs(zoneMidpoint - vwapValue) <= 5.0` pattern |
| CONF-02 | Zone checked for alignment with 50-79% Fibonacci retracement of impulse leg | `fibSweepExtreme` preservation var required; range band calculation from leg endpoints |
| CONF-03 | Zone checked for overlap with 1H order block | `htf1h_high/low/close` tuple already present; detect last opposing-color 1H candle |
| CONF-04 | Confluence count displayed; setup marked valid only when count >= 1 | Count int 0-3; border mutation via `box.set_border_color` + `box.set_border_width` |
| SSRP-01 | On-chart table panel showing current SSR phase status | `var table ssrTable` at `position.top_right`; 5 rows x 2 cols |
| SSRP-02 | Each phase shows status: pending, active, confirmed, or invalidated | Four state strings per phase; color-mapped at `barstate.islast` |
| SSRP-03 | Panel updates in real-time as phases progress or timeout | All state vars are `var`; `barstate.islast` renders current values each tick |
| SSRP-04 | Panel resets when setup completes or is invalidated | Reset strings to "PENDING" on invalidation/timeout/new-sweep events |
</phase_requirements>

---

## Summary

Phase 5 is a read-only consumer of state variables written by Phases 1-4. Its two jobs are: (1) score each detected zone against three confluence criteria and visually flag qualifying zones by mutating their box borders, and (2) maintain a live SSR Status Panel that reflects the four-phase pipeline progression in real time.

The confluence scoring model is a simple integer count (0-3): VWAP proximity check, Fibonacci band overlap check, and 1H order block overlap check. All required inputs (`vwapValue`, `bosPrice`, `zoneHigh`, `zoneLow`, `zoneMidpoint`, `htf1h_*`) are already declared in earlier phases. The one exception is `sweepExtremePrice` — it is cleared to `na` in the Phase 3 BOS-fired block before Phase 5 can read it, so a preservation variable (`fibSweepExtreme`) must be assigned in the same pre-clear block as `zoneSearchFromBar`.

The SSR panel follows the established Phase 2 `biasTable` pattern exactly: `var table ssrTable` declared once at `position.top_right`, all `table.cell()` calls inside `barstate.islast`. The indicator file is `//@version=6`, and both `box.set_border_color()` and `box.set_border_width()` are confirmed to exist in PineScript v6 as setter functions that directly mutate the original box object.

**Primary recommendation:** Implement in a single atomic block — confluence scoring, box mutation, and SSR state var updates all triggered on the `bosConfirmed` bar; panel rendering separately at `barstate.islast`.

---

## Standard Stack

### Core (PineScript v6 Built-ins)

| Built-in | Purpose | Why Standard |
|----------|---------|--------------|
| `var table` | One-time table declaration | Standard pattern from Phase 2; `var` prevents recreation every bar |
| `table.new(position.top_right, 2, 5, ...)` | Create SSR panel | Established pattern; `position.top_right` avoids HTF bias table conflict |
| `table.cell(id, col, row, text, ...)` | Write/update cell contents | Each call redefines ALL cell properties — write both branches always |
| `barstate.islast` | Gate all table rendering | Prevents O(N) table recreation on every historical bar |
| `barstate.isconfirmed` | Gate all state mutations | FNDN-03 project rule — no repainting |
| `box.set_border_color(id, color)` | Mutate box border color post-creation | Confirmed in v6; modifies original object via reference |
| `box.set_border_width(id, width)` | Mutate box border width post-creation | Confirmed in v6; integers only — no wrapping needed for width 1/2 |
| `math.abs(a - b)` | VWAP proximity check | Absolute distance comparison |

### Supporting

| Built-in | Purpose | When to Use |
|----------|---------|-------------|
| `size.small` | Table text size | Matches HTF bias table size convention already established |
| `color.new(color.orange, 68)` | Amber ACTIVE state | Matches Midday Chop amber (Phase 1 locked decision) |
| `color.new(color.gray, 40)` | PENDING state | Matches Phase 2 biasTable neutral color convention |
| `color.new(color.green, 20)` | CONFIRMED state | Matches Phase 2 biasTable bullish color |
| `color.new(color.red, 20)` | INVALID state | Matches Phase 2 biasTable bearish color |
| `array.get(boxPool, ...)` | Access drawn box refs for mutation | Required to retrieve FVG/OB box IDs after draw |

### No Installation Required

PineScript v6 built-ins — all standard. No external libraries.

---

## Architecture Patterns

### Recommended Code Structure

Phase 5 code is organized into three distinct blocks, added in this order after the Phase 4 zone scan section:

```
// ── CONFLUENCE STATE ─────────────────────────────────────────────────────────
// var declarations for SSR panel state strings (PENDING/ACTIVE/CONFIRMED/INVALID)
// var float fibSweepExtreme (preservation var — assigned in Phase 3 BOS block)

// ── CONFLUENCE SCORING ────────────────────────────────────────────────────────
// Triggered once on bosConfirmed bar (same trigger as Phase 4 zone scan)
// Runs AFTER Phase 4 zone scan completes (reads zoneActive, zoneHigh, etc.)

// ── SSR STATUS PANEL ──────────────────────────────────────────────────────────
// var table ssrTable declared once
// All table.cell() calls inside barstate.islast block
```

### Pattern 1: sweepExtremePrice Preservation (CRITICAL)

`sweepExtremePrice` is set to `na` on the BOS-fired bar before Phase 5 reads it. The Phase 3 BOS block already uses a pre-clear preserve pattern for `zoneSearchFromBar`. Phase 5 extends this same pattern with a new `var float fibSweepExtreme`.

```pine
// Source: NQ_SSR_Indicator.pine lines 862-870 (existing pattern to extend)
// In the bosFired block, BEFORE sweepExtremePrice := na:

// Preserve for Phase 4 (existing)
zoneSearchFromBar  := sweepCandleBar
zoneSweepDirection := sweepDirection
// ADD — Preserve for Phase 5 Fibonacci (new line here)
fibSweepExtreme    := sweepExtremePrice   // captured before := na below

// Existing clears (unchanged)
sweepActive       := false
sweepDirection    := na
sweepExtremePrice := na    // <-- fibSweepExtreme must be set BEFORE this line
sweepCandleBar    := na
sweepTimeMs       := na
```

The declaration `var float fibSweepExtreme = na` belongs in the CONFLUENCE STATE section but must be declared before the Phase 3 BOS block that assigns it. In practice: declare it in the Zone Detection State block alongside `obTop`/`obBottom`, or just before the Phase 3 BOS section.

### Pattern 2: Confluence Scoring on bosConfirmed Bar

The scoring block runs once per setup, inside `bosConfirmed and barstate.isconfirmed and zoneActive`. All three checks are independent boolean evaluations.

```pine
// Source: research verified against existing codebase patterns
if bosConfirmed and barstate.isconfirmed and zoneActive

    int confluenceCount = 0

    // CONF-01: VWAP proximity — zone midpoint within 5 pts of VWAP
    bool confVwap = math.abs(zoneMidpoint - vwapValue) <= 5.0

    // CONF-02: Fibonacci retracement 50-79% band overlap
    // fibSweepExtreme = sweep wick extreme (preserved before sweepExtremePrice := na)
    // bosPrice = BOS swing point price (persists after BOS fires)
    // Impulse direction determines which end is "from" vs "to"
    float fibLeg     = math.abs(fibSweepExtreme - bosPrice)
    float fib50Price = na
    float fib79Price = na
    bool  confFib    = false
    if not na(fibSweepExtreme) and not na(bosPrice) and fibLeg > 0.0
        // For bearish sweep + bullish BOS: sweep extreme is HIGH, bosPrice is below
        // Retracement goes FROM bosPrice upward toward fibSweepExtreme
        // 50% = bosPrice + 0.50 * fibLeg; 79% = bosPrice + 0.79 * fibLeg
        float fibLow  = math.min(fibSweepExtreme, bosPrice)
        float fibHigh = math.max(fibSweepExtreme, bosPrice)
        fib50Price = fibLow + 0.50 * fibLeg
        fib79Price = fibLow + 0.79 * fibLeg
        // Zone overlaps Fib band if zoneHigh >= fib50Price AND zoneLow <= fib79Price
        confFib = zoneHigh >= fib50Price and zoneLow <= fib79Price

    // CONF-03: 1H OB overlap
    // Use same OB definition as Phase 4: last opposing-color 1H candle before recent 1H BOS
    // htf1h_high, htf1h_low, htf1h_close, htf1h_open available from existing tuple
    bool conf1hOB = false
    // (1H OB detection logic — see Code Examples below)

    if confVwap
        confluenceCount += 1
    if confFib
        confluenceCount += 1
    if conf1hOB
        confluenceCount += 1

    // Flag validity and update SSR state vars
    bool setupValid = confluenceCount >= 1
    // ... update ssrSweepStatus, ssrBosStatus, ssrZoneStatus, ssrConfStatus
    // ... mutate box borders if setupValid
```

### Pattern 3: 1H Order Block Detection for CONF-03

The 1H tuple already provides `htf1h_high`, `htf1h_low`, `htf1h_close`. For CONF-03, the indicator needs `htf1h_open` to determine candle color. **Action required:** add `open` to the existing 1H tuple in the MTF PLUMBING section (one additional element, still one `request.security()` call — MTF-03 compliant).

```pine
// Source: existing 1H tuple at lines 45-53 (expand by one element)
[htf1h_high, htf1h_low, htf1h_close, htf1h_open, htf1h_atr, htf1h_atrAvg, htf1h_ph, htf1h_pl] =
    request.security(
        syminfo.tickerid, "60",
        [high, low, close, open,
         ta.atr(14), ta.sma(ta.atr(14), 480),
         ta.pivothigh(high, 2, 2), ta.pivotlow(low, 2, 2)],
        lookahead = barmerge.lookahead_off
    )

// CONF-03 check: last opposing-color 1H candle in recent lookback
// For bullish BOS (bearish sweep): look for last bearish 1H candle (close < open)
// For bearish BOS (bullish sweep): look for last bullish 1H candle (close > open)
// Check if that candle's range [htf1h_low[i], htf1h_high[i]] overlaps zoneHigh/zoneLow

// Overlap condition: obRange.high >= zone.low AND obRange.low <= zone.high
bool conf1hOB = false
for i = 1 to 10
    if not conf1hOB
        bool is1hBearish = htf1h_close[i] < htf1h_open[i]
        bool is1hBullish = htf1h_close[i] > htf1h_open[i]
        bool matchingCandle = (zoneSweepDirection == "BEARISH" and is1hBearish) or
                              (zoneSweepDirection == "BULLISH" and is1hBullish)
        if matchingCandle
            bool overlaps = htf1h_high[i] >= zoneLow and htf1h_low[i] <= zoneHigh
            if overlaps
                conf1hOB := true
```

### Pattern 4: Box Border Mutation

Both `box.set_border_color()` and `box.set_border_width()` are confirmed in PineScript v6. They modify the original box object via reference. Since boxes drawn in Phase 4 are pushed into `boxPool`, Phase 5 needs references to the most recently drawn boxes.

**Design decision for planner:** Phase 4 draws boxes into `boxPool` but does not expose individual box references. Phase 5 needs to mutate the borders of boxes drawn on the `bosConfirmed` bar. Two approaches:

Option A — Store box references in dedicated vars alongside other zone state vars:
```pine
// Add to Zone Detection State section:
var box lastFvgBox = na   // reference to most recently drawn FVG box
var box lastObBox  = na   // reference to most recently drawn OB box

// In Phase 4 FVG draw block, add:
lastFvgBox := fvgBox   // track for Phase 5 border mutation

// In Phase 4 OB draw block, add:
lastObBox := obBox     // track for Phase 5 border mutation

// In Phase 5 confluence scoring, after confluenceCount computed:
if setupValid
    if not na(lastFvgBox)
        box.set_border_color(lastFvgBox, color.white)
        box.set_border_width(lastFvgBox, 2)
    if not na(lastObBox)
        box.set_border_color(lastObBox, color.white)
        box.set_border_width(lastObBox, 2)
```

Option B — Iterate `boxPool` and mutate last N entries. More fragile; prefer Option A.

**Recommendation:** Option A. Two `var box` state vars added to Zone Detection State section.

### Pattern 5: SSR Panel State Machine

Four `var string` state variables, one per phase:

```pine
var string ssrSweepStatus = "PENDING"
var string ssrBosStatus   = "PENDING"
var string ssrZoneStatus  = "PENDING"
var string ssrConfStatus  = "PENDING"
```

State transitions:
- **SWEEP ACTIVE** (sweepActive becomes true): `ssrSweepStatus := "ACTIVE"` — set in Phase 3 sweep confirmation block or read at barstate.isconfirmed
- **SWEEP CONFIRMED** (bosConfirmed fires): `ssrSweepStatus := "CONFIRMED"`, `ssrBosStatus := "ACTIVE"` → then `"CONFIRMED"` on same bar
- **ZONE CONFIRMED** (zoneActive = true after zone scan): `ssrZoneStatus := "CONFIRMED"`
- **ZONE INVALID** (anyZoneFound = false): `ssrZoneStatus := "INVALID"`
- **CONFLUENCE CONFIRMED** (confluenceCount >= 1): `ssrConfStatus := "CONFIRMED"`
- **CONFLUENCE INVALID** (confluenceCount = 0): `ssrConfStatus := "INVALID"`
- **RESET** (timeout, new sweep): all four := "PENDING"

Because sweep/BOS/zone/confluence all fire on the same `bosConfirmed` bar, status updates for all four phases can be set atomically in one block.

### Pattern 6: SSR Panel Rendering (barstate.islast)

Follows Phase 2 biasTable pattern exactly:

```pine
// Source: NQ_SSR_Indicator.pine lines 1200-1285 (established biasTable pattern)

var table ssrTable = table.new(
    position.top_right, 2, 5,
    bgcolor      = color.new(color.black, 20),
    border_color = color.new(color.gray, 40),
    border_width = 1,
    frame_color  = color.new(color.gray, 40),
    frame_width  = 1
)

if barstate.islast
    color bgPending   = color.new(color.gray,   40)
    color bgActive    = color.new(color.orange, 68)   // matches Midday Chop amber
    color bgConfirmed = color.new(color.green,  20)
    color bgInvalid   = color.new(color.red,    20)
    color bgHeader    = color.new(color.gray,   50)

    // Row 0: Header
    table.cell(ssrTable, 0, 0, "SSR STATUS",
        text_color = color.white, text_size = size.small,
        bgcolor = bgHeader)
    table.cell(ssrTable, 1, 0, "",
        bgcolor = bgHeader)

    // Row 1: Sweep phase
    table.cell(ssrTable, 0, 1, "Sweep",
        text_color = color.white, text_size = size.small,
        bgcolor = color.new(color.gray, 60))
    table.cell(ssrTable, 1, 1, ssrSweepStatus,
        text_color = color.white, text_size = size.small,
        bgcolor = ssrSweepStatus == "CONFIRMED" ? bgConfirmed :
                  ssrSweepStatus == "INVALID"   ? bgInvalid   :
                  ssrSweepStatus == "ACTIVE"    ? bgActive    : bgPending)

    // (Rows 2-4: BOS, Zone, Confluence — same structure)
```

**CRITICAL:** Both branches of every conditional cell must be written. Omitting the `else` branch leaves ghost cells when state changes (confirmed from Phase 2 biasTable conflict row pattern at line 1273).

### Anti-Patterns to Avoid

- **Writing only the true branch of conditional cells:** Leaves ghost colored cells after state changes. Always write both branches for every conditional cell.
- **Calling `table.cell()` outside `barstate.islast`:** Causes O(N) table recreation on every bar. Gate all table calls on `barstate.islast`.
- **Declaring `var table` inside `barstate.islast` block:** Table gets recreated every bar despite `var`. Declare `var table` at top level; only `table.cell()` calls go inside `barstate.islast`.
- **Using `sweepExtremePrice` directly in Phase 5:** It is `na` on the `bosConfirmed` bar. Use `fibSweepExtreme` (preservation var).
- **Adding a new `request.security()` call for 1H open:** Do NOT add a new call. Add `open` as an additional element to the existing 1H tuple (one extra element, same call, MTF-03 compliant).
- **Fibonacci direction error:** The 50-79% band is a range within the impulse leg. Use `math.min`/`math.max` of the two endpoints to determine the low and high of the leg before applying multipliers — do not assume direction from sweep type.
- **Setting `bosConfirmed := false` at start of scoring block:** Phase 4 already resets `bosConfirmed := false` at the end of the zone scan (line 1117). Phase 5 must read its state vars before that reset. Since Phase 5 code runs after Phase 4 code sequentially, and both are inside the same `barstate.isconfirmed` guard, Phase 5 must be placed BEFORE the `bosConfirmed := false` at line 1117 (or use a preserved trigger variable).

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Box border mutation post-creation | Custom redraw logic (delete + recreate box) | `box.set_border_color()` + `box.set_border_width()` | Direct mutation; confirmed v6 API |
| Table panel | Custom label positioning / dynamic labels | `table.new()` + `table.cell()` | Native; zero drawing budget cost |
| VWAP value | Recompute VWAP | `vwapValue` from Phase 1 | Already RTH-anchored; recomputing risks anchor mismatch |
| Fibonacci band | External indicator call | Inline `math.min/max + 0.50 * fibLeg` | Pure arithmetic; trivial in-line |
| 1H candle data | New `request.security()` call | Expand existing 1H tuple with `open` element | MTF-03: no new calls; one element addition stays within call budget |

**Key insight:** Phase 5 is a pure consumer of existing state. Every value it needs is already computed — the work is wiring, not building.

---

## Common Pitfalls

### Pitfall 1: sweepExtremePrice is na on the bosConfirmed bar
**What goes wrong:** Phase 5 Fibonacci check silently produces `na` for both fib50Price and fib79Price, confFib is always false, CONF-02 never fires.
**Why it happens:** `sweepExtremePrice := na` is on line 868, which executes before Phase 5 runs on the same confirmed bar.
**How to avoid:** Declare `var float fibSweepExtreme = na` and assign it in the Phase 3 BOS pre-clear block, at line 863-864 alongside the existing `zoneSearchFromBar` assignment.
**Warning signs:** CONF-02 always shows 0 on every setup regardless of price structure.

### Pitfall 2: bosConfirmed is false when Phase 5 tries to read it
**What goes wrong:** Zone scan at line 1117 resets `bosConfirmed := false`. If Phase 5 confluence block is placed after line 1117, it never triggers.
**Why it happens:** Phase 4 zone scan ends with `bosConfirmed := false` as a single-bar-pulse cleanup.
**How to avoid:** Place Phase 5 confluence scoring block INSIDE the Phase 4 zone scan block, BEFORE the `bosConfirmed := false` reset at line 1117 — OR use a separate `var bool confluenceNeeded` flag set by Phase 4 zone scan when `zoneActive` is set true, consumed by Phase 5 on the same or next bar.
**Warning signs:** SSR panel CONFLUENCE row never advances past PENDING.

**Recommended resolution:** Place the Phase 5 confluence scoring block between the zone result assignment (line 1112: `zoneActive := true`) and the bosConfirmed reset (line 1117: `bosConfirmed := false`). They are in the same outer `if bosConfirmed and barstate.isconfirmed` block — Phase 5 code belongs here as a continuation, not a separate `if bosConfirmed` block.

### Pitfall 3: Ghost table cells after status state change
**What goes wrong:** Panel shows stale color (e.g., green CONFIRMED) even after reset to PENDING.
**Why it happens:** Only the conditional (e.g., `if ssrSweepStatus == "CONFIRMED"`) branch writes the cell, leaving the prior state visible.
**How to avoid:** The ternary color expression pattern (`status == "CONFIRMED" ? bgConfirmed : status == "INVALID" ? bgInvalid : ...`) naturally covers all cases in one `table.cell()` call — use this, not `if/else` splits.
**Warning signs:** Panel doesn't visually reset after invalidation event.

### Pitfall 4: 1H OB open not in tuple
**What goes wrong:** Compiler error — `htf1h_open` is undefined; or CONF-03 check uses wrong candle color direction.
**Why it happens:** Current 1H tuple (lines 45-53) includes `high, low, close, atr, atrAvg, ph, pl` but NOT `open`.
**How to avoid:** Add `open` as the fourth element of the 1H tuple in MTF PLUMBING section. Update all downstream tuple variable names to include `htf1h_open`. This is the only MTF pre-work required for Phase 5.
**Warning signs:** Script compile error referencing `htf1h_open` undefined.

### Pitfall 5: Fibonacci direction inversion
**What goes wrong:** The 50-79% band is computed in the wrong direction, so zones always outside or always inside regardless of actual price structure.
**Why it happens:** Assuming the impulse always goes "up" (e.g., using `bosPrice + 0.50 * fibLeg` without checking direction).
**How to avoid:** Always use `fibLow = math.min(fibSweepExtreme, bosPrice)` and `fibHigh = math.max(...)`, then `fib50 = fibLow + 0.50 * fibLeg`. The zone overlap check `zoneHigh >= fib50Price and zoneLow <= fib79Price` correctly handles both bullish and bearish setups.
**Warning signs:** CONF-02 fires on nearly every setup or nearly never.

### Pitfall 6: Panel state not resetting on new sweep
**What goes wrong:** Panel shows stale CONFIRMED/INVALID from previous setup during next sweep active period.
**Why it happens:** Reset triggers only fire on the specific invalidation paths (timeout, no-zone). New sweep cycle start also needs to reset panel state.
**How to avoid:** Add `ssrSweepStatus := "ACTIVE"` (and reset BOS/Zone/Confluence to "PENDING") when a new sweep is confirmed. This naturally updates the panel via `barstate.islast`.
**Warning signs:** Panel shows prior CONFLUENCE: CONFIRMED while new Sweep just fired.

### Pitfall 7: Fibonacci check skipped when zoneHigh/zoneLow span both sides of Fib band
**What goes wrong:** A zone that straddles the 50% level (bottom below 50%, top above) is not counted as overlapping.
**Why it happens:** Using strict containment (zone must be entirely within 50-79%) instead of overlap.
**How to avoid:** Use the overlap check: `zoneHigh >= fib50Price and zoneLow <= fib79Price`. This fires when ANY part of the zone intersects the band.
**Warning signs:** Large zones with strong confluence never pass CONF-02.

---

## Code Examples

### Complete Fibonacci band calculation
```pine
// Source: research verified pattern — no external library needed
// fibSweepExtreme = sweep wick extreme (preserved var, set in Phase 3 BOS block)
// bosPrice = BOS swing point (persists after BOS fires — Phase 3 var)
float fibLeg  = math.abs(fibSweepExtreme - bosPrice)
float fibLow  = math.min(fibSweepExtreme, bosPrice)
bool  confFib = false
if not na(fibSweepExtreme) and not na(bosPrice) and fibLeg > 0.0
    float fib50 = fibLow + 0.50 * fibLeg
    float fib79 = fibLow + 0.79 * fibLeg
    // Zone overlaps band: any part of zone is inside 50-79% price range
    confFib := zoneHigh >= fib50 and zoneLow <= fib79
```

### Box border mutation for valid zone
```pine
// Source: PineScript v6 official docs — box.set_border_color, box.set_border_width confirmed
// lastFvgBox and lastObBox are var box refs assigned in Phase 4 draw blocks
if confluenceCount >= 1
    if not na(lastFvgBox)
        box.set_border_color(lastFvgBox, color.white)
        box.set_border_width(lastFvgBox, 2)
    if not na(lastObBox)
        box.set_border_color(lastObBox, color.white)
        box.set_border_width(lastObBox, 2)
```

### Table panel declaration and header row
```pine
// Source: NQ_SSR_Indicator.pine lines 1200-1208 (established biasTable pattern, adapted)
var table ssrTable = table.new(
    position.top_right, 2, 5,
    bgcolor      = color.new(color.black, 20),
    border_color = color.new(color.gray, 40),
    border_width = 1,
    frame_color  = color.new(color.gray, 40),
    frame_width  = 1
)

if barstate.islast
    // Pre-compute all colors at top of block (matches biasTable pattern)
    color bgPending   = color.new(color.gray,   40)
    color bgActive    = color.new(color.orange, 68)
    color bgConfirmed = color.new(color.green,  20)
    color bgInvalid   = color.new(color.red,    20)
    color bgHeader    = color.new(color.gray,   50)
    color bgLabel     = color.new(color.gray,   60)

    // Row 0: Header (both cells always written — no conditional branch)
    table.cell(ssrTable, 0, 0, "SSR STATUS",
        text_color = color.white, text_size = size.small, bgcolor = bgHeader)
    table.cell(ssrTable, 1, 0, "",
        bgcolor = bgHeader)

    // Helper: status → bgcolor (ternary covers all 4 states in one expression)
    // statusColor(s) pattern: status == "CONFIRMED" ? bgConfirmed : ...
    // Applied inline per cell (Pine does not have inline helper functions easily)
```

### 1H tuple expansion (MTF pre-work)
```pine
// Source: existing lines 45-53 in NQ_SSR_Indicator.pine — add open as 4th element
[htf1h_high, htf1h_low, htf1h_close, htf1h_open,
 htf1h_atr, htf1h_atrAvg, htf1h_ph, htf1h_pl] = request.security(
    syminfo.tickerid, "60",
    [high, low, close, open,
     ta.atr(14), ta.sma(ta.atr(14), 480),
     ta.pivothigh(high, 2, 2), ta.pivotlow(low, 2, 2)],
    lookahead = barmerge.lookahead_off
)
```

---

## State of the Art

| Old Approach | Current Approach | Impact |
|--------------|------------------|--------|
| Delete + recreate box to change border | `box.set_border_color()` + `box.set_border_width()` (v5/v6) | No drawing budget cost; clean mutation |
| Separate `request.security()` per new field | Tuple expansion of existing call | Stays within MTF-03 call budget |
| Recalculating VWAP in Phase 5 | Read `vwapValue` from Phase 1 | No anchor drift; single source of truth |
| `bool` variables with `na` state (v5) | v6: `bool` is only `true`/`false` | Phase 5 `var bool` declarations must initialize to `false`, not `na` |

**v6-specific note confirmed:** In PineScript v6, `bool` cannot be `na`. All Phase 5 `var bool` state variables (e.g., `var bool confVwap`) must be declared as `false`. This is already the project's established pattern (`var bool sweepActive = false`, `var bool bosConfirmed = false`, etc.) — no new pattern needed.

---

## Open Questions

1. **Placement of Phase 5 confluence block relative to bosConfirmed reset**
   - What we know: Phase 4 zone scan ends with `bosConfirmed := false` at line 1117. Phase 5 needs `bosConfirmed` true to trigger.
   - What's unclear: Whether Phase 5 should be a continuation inside the Phase 4 `if bosConfirmed` block or a separate block using a preserved trigger.
   - Recommendation: Continuation inside the Phase 4 zone scan block, after `zoneActive := true` at line 1112, before `bosConfirmed := false` at line 1117. This is the simplest approach and matches how Phase 4 itself is structured.

2. **SSR panel status for Sweep ACTIVE state**
   - What we know: `sweepActive` becomes true in the Phase 3 sweep confirmation block (inside `barstate.isconfirmed`). `barstate.islast` renders the panel with current var values each tick.
   - What's unclear: Whether to update `ssrSweepStatus` in the Phase 3 block or read `sweepActive` directly in the panel render.
   - Recommendation: Update `ssrSweepStatus := "ACTIVE"` in the Phase 3 sweep confirmation block when sweep promotes from pending to active. This keeps the SSR state vars as the single source of truth and makes reset logic clean.

3. **`lastFvgBox` and `lastObBox` reset on invalidation**
   - What we know: When `anyZoneFound = false`, Phase 4 resets `zoneActive`, `zoneHigh`, etc. but does not reset box references (there are no boxes to reference).
   - Recommendation: Reset `lastFvgBox := na` and `lastObBox := na` in the Phase 4 invalidation branch alongside `zoneActive := false` to prevent stale references.

---

## Validation Architecture

> `nyquist_validation` is `true` in `.planning/config.json` — section included.

### Test Framework

| Property | Value |
|----------|-------|
| Framework | Manual visual verification on TradingView chart |
| Config file | None — PineScript; no automated test runner |
| Quick run command | Paste into TradingView Pine Editor → Add to chart → visual inspection |
| Full suite command | Same; apply to NQ1! 5M chart with known historical SSR setups |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| CONF-01 | VWAP proximity fires when zone midpoint within 5 pts of VWAP | manual-visual | Verify on setup where zone is near VWAP — CONFIRMED cell should light green | N/A |
| CONF-02 | Fibonacci 50-79% fires when zone overlaps band | manual-visual | Verify on setup where zone is in the 50-79% retracement — CONFIRMED cell should light green | N/A |
| CONF-03 | 1H OB overlap fires when zone intersects last opposing-color 1H candle | manual-visual | Verify on setup with visible 1H OB in zone range | N/A |
| CONF-04 | Confluence count >= 1 triggers valid zone border (white, width 2) | manual-visual | At least one CONF-0x check passes → box border turns white/thick | N/A |
| SSRP-01 | Panel visible at top-right, 5 rows x 2 cols | manual-visual | Compile, load chart — panel appears top-right | N/A |
| SSRP-02 | Each phase shows correct status string and color | manual-visual | Walk through a full SSR setup cycle; each row advances correctly | N/A |
| SSRP-03 | Panel updates in real-time during live bar | manual-visual | Monitor during live trading; ACTIVE state visible on sweep formation | N/A |
| SSRP-04 | Panel resets to all-PENDING after invalidation | manual-visual | Force a timeout (wait 30+ min after sweep without BOS) — all rows reset | N/A |

All tests are manual-only: PineScript v6 has no automated test runner. Verification is identical to prior phases — visual confirmation on TradingView with known NQ1! setups.

### Sampling Rate
- **Per task commit:** Paste script into TradingView Pine Editor, confirm zero compile errors, confirm panel appears
- **Per wave merge:** Full visual walkthrough on 3+ historical NQ1! setups confirming each CONF check fires correctly
- **Phase gate:** All 8 visual checks passed before `/gsd:verify-work`

### Wave 0 Gaps
None — no test infrastructure to create. PineScript has no unit test framework. All validation is manual visual verification in TradingView.

---

## Sources

### Primary (HIGH confidence)
- `NQ_SSR_Indicator.pine` (project codebase, lines 45-53, 545-873, 1064-1118, 1200-1285) — existing patterns confirmed
- [PineScript v6 Visuals / Lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/) — `box.set_border_color`, `box.set_border_width` confirmed as v6 setter functions
- [PineScript v6 Visuals / Tables](https://www.tradingview.com/pine-script-docs/visuals/tables/) — `table.new`, `table.cell`, position constants, cell update behavior confirmed
- [PineScript v6 Migration Guide](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/) — `bool` cannot be `na` in v6 confirmed; no breaking table/box changes

### Secondary (MEDIUM confidence)
- [PineScript v6 Bar States](https://www.tradingview.com/pine-script-docs/concepts/bar-states/) — `barstate.islast` vs `barstate.isrealtime` behavior for table updates
- [TradingCode: Set box border colour](https://www.tradingcode.net/tradingview/set-box-border-colour/) — `box.set_border_color` signature and array-reference mutation behavior
- [TradingCode: Set box border width](https://www.tradingcode.net/tradingview/set-box-border-width/) — `box.set_border_width` integers-only confirmed

### Tertiary (LOW confidence)
- None — all critical claims verified with official sources or codebase inspection.

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all built-ins verified against v6 official docs and existing codebase
- Architecture: HIGH — patterns derived directly from existing Phase 2/3/4 code in the indicator
- Pitfalls: HIGH — Pitfalls 1-3 verified by direct code inspection of the indicator; Pitfalls 4-7 verified by cross-referencing API docs

**Research date:** 2026-03-22
**Valid until:** 2026-06-22 (stable PineScript v6 API — 90 days)
