# Phase 1: Foundation - Research

**Researched:** 2026-03-15
**Domain:** Pine Script v6 — Indicator scaffold, drawing infrastructure, reference levels, session visualization, VWAP, MTF plumbing
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**VWAP Anchor**
- RTH anchor: VWAP resets at 9:30am ET (the regular trading hours open), not the Globex 6pm open
- This matches what most NQ intraday traders use and aligns with third-party VWAP tools
- 5-point neutral band: price > VWAP + 5 = BULLISH, price < VWAP - 5 = BEARISH, within 5 pts = NEUTRAL (exactly as defined in BIAS-03)
- VWAP plotted as a visible line on chart (overlay, not background-only)
- VWAP line color: purple

**Session Zone Visual Style**
- Background shading (translucent color fill across bar range) for all session windows
- Midday Chop zone (11:00–13:30 ET) uses a more prominent/warning amber style — visually distinct from tradeable sessions to signal no-new-entry period
- Session label appears at the start (left edge) of each session block (e.g., "London-NY", "NY Open")
- Color palette: Claude's discretion — choose muted, non-conflicting colors that don't clash with green/red SSR elements

**Reference Level Appearance**
- All PDH/PDL/ONH/ONL lines: dashed style
- Labels float at the right edge of the chart (always visible regardless of zoom)
- Label format: name + price (e.g., "PDH: 21,450.25")
- Color coding: highs = green, lows = red (consistent with overall directional scheme)

**Historical Display Depth**
- PDH/PDL: prior day's levels remain visible as secondary reference after rollover (today's + yesterday's both on chart)
- ONH/ONL: persist through the full trading day after RTH open — do not remove at 9:30am ET
- Session zone shading: current trading day only — no historical session backgrounds for prior days
- Drawing objects (FVG boxes, OB zones, BOS lines — used in later phases): fixed ~100-bar lookback; objects older than ~100 bars deleted regardless of mitigation status

### Claude's Discretion
- Session color palette selection (must avoid green/red conflicts with SSR drawings)
- Exact line width, label font size, and label background alpha
- Whether prior-day PDH/PDL lines are drawn at reduced opacity to distinguish from current-day levels

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within Phase 1 scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| FNDN-01 | Indicator declares max drawing limits (boxes, lines, labels) in `indicator()` call | indicator() parameters: max_boxes_count=500, max_lines_count=500, max_labels_count=500 — confirmed at hard limit |
| FNDN-02 | Drawing objects managed via array pools with FIFO cleanup | array.push() + array.shift() + delete() pattern — confirmed in official docs |
| FNDN-03 | All pattern detection uses `barstate.isconfirmed` gating to prevent repainting | barstate.isconfirmed behavior confirmed; caveat: do NOT use inside request.security() expression |
| LVLS-01 | PDH and PDL as labeled dashed horizontal lines | line.new() with style=line.style_dashed + extend.right; label at right edge using bar_index + offset |
| LVLS-02 | ONH and ONL as labeled dashed horizontal lines | Same pattern as LVLS-01; var tracking with time_tradingday for overnight session boundary |
| LVLS-03 | VWAP as overlay line | ta.vwap(hlc3, anchor) with custom RTH reset condition; manual accumulation needed for 9:30 ET anchor |
| LVLS-04 | Session boundaries computed using explicit ET timezone | time() function with "America/New_York" parameter handles DST automatically |
| LVLS-05 | Key levels update automatically at session transitions | time_tradingday change detection for PDH/PDL rollover; session string detection for ONH/ONL boundaries |
| SESS-01 | London-NY Overlap session marker (08:00–10:30 ET) | bgcolor() approach — no drawing count cost; time() with "0800-1030" session string + "America/New_York" |
| SESS-02 | NY Open Drive session marker (09:30–11:00 ET) | Same bgcolor() approach with overlapping window handling |
| SESS-03 | Midday Chop zone (11:00–13:30 ET) with amber/warning style | bgcolor() with higher-opacity amber color (color.new(color.orange, 60)) |
| SESS-04 | NY Afternoon (13:30–15:00 ET) and Power Hour (15:00–16:00 ET) | bgcolor() pattern per session window |
| MTF-01 | Indicator works on any chart timeframe | No timeframe lock in indicator(); session detection via time() not bar count |
| MTF-02 | All request.security() calls use lookahead=barmerge.lookahead_off | Confirmed as default in v6; must be explicit for clarity |
| MTF-03 | request.security() calls consolidated via tuple returns | Tuple return syntax confirmed; 127-element combined limit; group 4H and 1H calls |
</phase_requirements>

---

## Summary

Phase 1 establishes the entire visual and structural foundation that every later phase builds on. The three core technical challenges are: (1) implementing a custom RTH-anchored VWAP since the built-in `ta.vwap()` anchors to the Globex open for CME futures, not the 9:30am ET RTH open; (2) correctly detecting session and day boundaries for NQ futures which trade overnight, requiring `time_tradingday` rather than naive `dayofmonth` comparisons; and (3) designing a drawing pool FIFO system from day one so later phases (3, 4, 5) can push into shared arrays without ever accidentally exceeding TradingView's hard limits.

The standard approach for session shading is `bgcolor()` rather than `box.new()` — bgcolor does not consume the drawing object budget, which is the right call given that drawing slots must be reserved for Phase 3 (BOS lines, sweep markers), Phase 4 (FVG/OB boxes), and Phase 5 (confluence labels). For PDH/PDL/ONH/ONL reference lines, `line.new()` with `extend.right` and `style=line.style_dashed` is the correct approach, with a companion `label.new()` positioned near the right edge for always-visible labeling.

**Primary recommendation:** Use `bgcolor()` for all session shading (zero drawing budget cost), `var`-tracked incremental high/low for level detection (avoids `ta.highest()` timeouts), custom manual VWAP accumulation with `time()` reset at 9:30 ET (since `ta.vwap()` anchors to Globex for futures), and a shared FIFO array pool initialized in Phase 1 for all drawing types.

---

## Standard Stack

### Core
| Library/API | Version | Purpose | Why Standard |
|-------------|---------|---------|--------------|
| Pine Script | v6 | Indicator language | Only language for TradingView; v6 is current with dynamic requests |
| `indicator()` | v6 | Script declaration and drawing limits | Required entry point; max_*_count parameters set hard ceilings |
| `ta.vwap()` | v6 | VWAP with anchor param | Built-in but requires custom accumulation for NQ RTH anchor (see pitfalls) |
| `line.new()` | v6 | Dashed horizontal reference lines | Native drawing primitive; extend.right keeps levels visible |
| `label.new()` | v6 | Right-edge floating price labels | Native labeling; positional updates via label.set_x() on each bar |
| `bgcolor()` | v6 | Session window shading | Costs zero drawing objects — critical for staying within 500-limit budget |
| `request.security()` | v6 | MTF data for VWAP + future phases | Only MTF mechanism; tuple syntax consolidates calls |
| `time()` | v6 | Session boundary detection with timezone | DST-safe via "America/New_York" IANA identifier |
| `time_tradingday` | v6 | Day rollover detection for overnight futures | Correctly handles NQ overnight sessions; avoids dayofmonth pitfall |

### Supporting
| API | Purpose | When to Use |
|-----|---------|-------------|
| `barstate.isconfirmed` | Gate all level updates to closed bars only | Every session/level update — prevents repainting on live bar |
| `array.new<line>()` | FIFO pool for line objects | Initialize in Phase 1; later phases push into same array |
| `array.new<label>()` | FIFO pool for label objects | Same — shared pools across all phases |
| `array.new<box>()` | FIFO pool for box objects | Needed by Phase 4 (FVGs, OBs) but declared in Phase 1 |
| `math.max()` / `math.min()` | Incremental high/low tracking | Used inside var-tracked session level accumulation |
| `str.format()` | Label text formatting | "PDH: {0,number,#,##0.00}" style for price display |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `bgcolor()` for session shading | `box.new()` with translucent fill | box.new gives more positional control but consumes drawing budget; bgcolor is correct choice here |
| Manual VWAP accumulation | `ta.vwap(hlc3, anchor)` | ta.vwap's anchor parameter accepts a condition series, which works — but for RTH futures reset at 9:30 ET requires a custom time condition; manual accumulation is equally valid and more explicit |
| `time_tradingday` for day detection | `timeframe.change("1D")` | timeframe.change("1D") can misfire on overnight futures bars; time_tradingday is the correct primitive |
| `line.new() + label.new()` | `plot()` with style=plot.style_linebr | plot() lines are static; cannot update Y position for current-day levels or delete prior-day levels independently |

**Installation:** No package installation. Pine Script executes entirely within TradingView's browser-based editor.

---

## Architecture Patterns

### Recommended File Structure
Pine Script is a single-file language. The indicator source is one `.pine` file. Organize internal structure as:

```
//@version=6
indicator(...)           // [1] Script declaration with all max_*_count limits

// ── INPUTS ────────────────────────────────────────────────────────────────
// Group inputs by feature area (levels, sessions, display)

// ── DRAWING POOLS ─────────────────────────────────────────────────────────
// var arrays for line, label, box IDs — initialized once, shared by all phases

// ── SESSION DETECTION ─────────────────────────────────────────────────────
// time() calls with America/New_York — compute bool flags for each session

// ── DAY TRACKING ──────────────────────────────────────────────────────────
// time_tradingday change detection → trigger PDH/PDL/ONH/ONL rollover

// ── REFERENCE LEVELS ──────────────────────────────────────────────────────
// var-tracked incremental high/low for PDH, PDL, ONH, ONL
// Draw/update lines and labels on barstate.isconfirmed

// ── VWAP ──────────────────────────────────────────────────────────────────
// Custom accumulation reset at 9:30 ET → plot as purple line

// ── SESSION SHADING ───────────────────────────────────────────────────────
// bgcolor() calls per session window

// ── MTF PLUMBING ──────────────────────────────────────────────────────────
// request.security() stubs (4H, 1H) — tuple returns — used by Phase 2+
```

### Pattern 1: FIFO Drawing Pool
**What:** Array of drawing IDs; push new, shift-and-delete oldest when at capacity.
**When to use:** Every time a drawing object is created anywhere in the indicator.

```pinescript
// Source: TradingView Pine Script docs — Language/Arrays (FIFO Queue)
var MAX_LINES = 50   // per-feature budget, not global max
var linePool = array.new<line>(0)

if barstate.isconfirmed and newLevelCondition
    newLine = line.new(
        x1 = bar_index, y1 = levelPrice,
        x2 = bar_index + 1, y2 = levelPrice,
        extend = extend.right,
        style = line.style_dashed,
        color = levelColor,
        width = 1
    )
    array.push(linePool, newLine)
    if array.size(linePool) > MAX_LINES
        line.delete(array.shift(linePool))
```

### Pattern 2: RTH-Anchored VWAP Reset at 9:30 ET
**What:** Detect first bar of RTH session (9:30 ET) to reset VWAP accumulation.
**When to use:** VWAP calculation; also reusable pattern for any RTH-reset metric.

```pinescript
// Source: TradingView docs — Concepts/Time + Pine Script v6 ta.vwap() reference
// RTH opens 9:30 ET — reset condition triggers on THAT bar
bool isRthOpen = not na(time("1", "0930-0931", "America/New_York"))

// Option A: Use ta.vwap() anchor parameter (v6 feature)
vwapValue = ta.vwap(hlc3, isRthOpen)

// Option B: Manual accumulation (explicit, no built-in ambiguity)
var float cumVolPrice = 0.0
var float cumVol = 0.0
if isRthOpen
    cumVolPrice := hlc3 * volume
    cumVol := volume
else
    cumVolPrice += hlc3 * volume
    cumVol += volume
vwapValue = cumVolPrice / cumVol
```

**Note:** `ta.vwap(source, anchor)` with a boolean condition series IS supported in Pine Script v6 (anchor param added in v5+). Both approaches are valid; Option A is more concise. Option B is more transparent for debugging.

### Pattern 3: Day Rollover Detection for NQ Futures
**What:** Detect new trading day using `time_tradingday` — safe for overnight futures.
**When to use:** PDH/PDL rollover; resetting any per-day state.

```pinescript
// Source: TradingView docs — Concepts/Time — time_tradingday variable
bool isNewTradingDay = time_tradingday != time_tradingday[1]

var float prevDayHigh = na
var float prevDayLow  = na
var float currDayHigh = na
var float currDayLow  = na

if isNewTradingDay
    prevDayHigh := currDayHigh
    prevDayLow  := currDayLow
    currDayHigh := high
    currDayLow  := low
else
    currDayHigh := math.max(currDayHigh, high)
    currDayLow  := math.min(currDayLow, low)
```

### Pattern 4: Session Detection for bgcolor() Shading
**What:** Boolean condition per session window; `bgcolor()` applies color on matching bars.
**When to use:** All five session windows (London-NY, NY Open, Midday Chop, NY Afternoon, Power Hour).

```pinescript
// Source: TradingView docs — Concepts/Sessions, time() function reference
bool inLondonNY   = not na(time("", "0800-1030", "America/New_York"))
bool inNYOpen     = not na(time("", "0930-1100", "America/New_York"))
bool inMiddayChop = not na(time("", "1100-1330", "America/New_York"))
bool inNYAfternoon= not na(time("", "1330-1500", "America/New_York"))
bool inPowerHour  = not na(time("", "1500-1600", "America/New_York"))

// bgcolor() — costs zero drawing objects
bgcolor(inLondonNY    ? color.new(color.blue,   88) : na, title="London-NY Overlap")
bgcolor(inNYOpen      ? color.new(color.teal,   88) : na, title="NY Open Drive")
bgcolor(inMiddayChop  ? color.new(color.orange, 70) : na, title="Midday Chop")
bgcolor(inNYAfternoon ? color.new(color.purple, 90) : na, title="NY Afternoon")
bgcolor(inPowerHour   ? color.new(color.yellow, 85) : na, title="Power Hour")
```

**Note on overlapping sessions (London-NY and NY Open both active 09:30–10:30):** bgcolor() stacks additively. Consider rendering only the most-specific session when windows overlap, or accept the blended color as intentional layering.

### Pattern 5: Right-Edge Floating Label
**What:** Label that always appears near the right visible edge, updated every bar.
**When to use:** PDH, PDL, ONH, ONL price labels.

```pinescript
// Source: TradingView docs — Visuals/Text and shapes, label.new() reference
var label pdh_label = na

if barstate.islast
    label.delete(pdh_label)
    pdh_label := label.new(
        x     = bar_index + 3,   // 3 bars into future for right-edge float
        y     = pdhPrice,
        text  = "PDH: " + str.tostring(pdhPrice, format.mintick),
        xloc  = xloc.bar_index,
        style = label.style_label_left,
        color = color.new(color.green, 85),
        textcolor = color.green,
        size  = size.small
    )
```

**Alternative:** Use `xloc.bar_time` with `chart.right_visible_bar_time` for true right-edge pinning. The bar_index+N approach is simpler and sufficient for most zoom levels.

### Pattern 6: ONH/ONL Overnight Session Tracking
**What:** Track overnight session high/low (6:00pm–9:30am ET), freeze values at RTH open.
**When to use:** ONH, ONL levels that must persist all day (sweeps of overnight levels are Phase 3 core trigger).

```pinescript
// Source: Pattern derived from time() session detection + var tracking
bool inOvernightSession = not na(time("", "1800-0930", "America/New_York"))
// Note: overnight crosses midnight — Pine Script time() handles this via session string

var float onHigh = na
var float onLow  = na
var bool  onLocked = false  // freeze after RTH open

if isNewTradingDay
    onHigh   := na
    onLow    := na
    onLocked := false

if inOvernightSession and not onLocked and barstate.isconfirmed
    onHigh := na(onHigh) ? high : math.max(onHigh, high)
    onLow  := na(onLow)  ? low  : math.min(onLow, low)

if isRthOpen
    onLocked := true   // freeze ONH/ONL — do not update after 9:30 ET
```

### Anti-Patterns to Avoid

- **`ta.highest(high, 390)` for PDH/PDL:** Large lookback functions can cause script timeouts on 1M charts (390 RTH bars/day = 390-bar lookback). Use incremental `var` tracking instead.
- **`dayofmonth != dayofmonth[1]` for day detection:** Fails on overnight futures (NQ bars that open Sunday 6pm show Sunday's date but belong to Monday's trading day). Always use `time_tradingday != time_tradingday[1]`.
- **Drawing inside `request.security()` expression:** Drawing objects cannot be created inside the expression argument of `request.security()`. Compute values in security, apply drawings in main scope.
- **`barstate.isconfirmed` inside `request.security()`:** Explicitly noted in docs as unpredictable — never gate MTF expressions on this variable.
- **Creating a new line every bar for reference levels:** Creates 390+ lines/day on 1M charts, immediately exhausting the 500-line budget. Create once, then update Y position with `line.set_y1()` / `line.set_y2()` on confirmed bars.
- **Using `plot()` for reference levels:** `plot()` produces a continuous connected line from bar to bar — cannot be deleted or repositioned per-level. Use `line.new()` for discrete horizontal reference levels.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| VWAP with standard deviation bands | Custom std dev accumulation | `ta.vwap(source, anchor, stdev_mult)` | Returns [vwap, upper, lower] — Phase 1 only needs the first return value; bands available for free in Phase 5 |
| Session time detection | Manual UTC hour arithmetic | `time("", "HHMM-HHMM", "America/New_York")` | Handles DST transitions automatically; UTC offsets fail 2x/year |
| Drawing garbage collection | Manual deletion loops | FIFO array.push/array.shift pattern + Pine's own GC | Pine deletes beyond-max objects automatically; FIFO ensures WHICH objects survive |
| Chart timezone conversion | UTC ± offset calculations | `"America/New_York"` IANA identifier in time() | IANA IDs are DST-aware; fixed offsets (UTC-5) are not |
| Tuple unpacking from MTF | Separate request.security() per value | Single call with `[val1, val2, val3] = request.security(...)` | Each unique call counts toward 40-call budget; tuples share one call slot |

**Key insight:** The most dangerous hand-roll in this domain is timezone arithmetic. Pine's `time()` function with an IANA timezone string is the only correct approach for NQ futures, which trade across DST transitions.

---

## Common Pitfalls

### Pitfall 1: `ta.vwap()` Anchors to Globex Open for Futures
**What goes wrong:** Using `ta.vwap(hlc3)` without an anchor on a CME NQ chart causes VWAP to reset at the Globex 6:00pm ET open, not the 9:30am RTH open that intraday traders reference.
**Why it happens:** The built-in `ta.vwap()` with no anchor argument resets at the "session" boundary, which for NQ1! is the Globex open.
**How to avoid:** Always pass an explicit anchor condition: `ta.vwap(hlc3, isRthOpen)` where `isRthOpen` is derived from `time("", "0930-0931", "America/New_York")`.
**Warning signs:** VWAP line jumps at 6pm rather than 9:30am; VWAP value on pre-market bars is numerically similar to the previous RTH close rather than drifting from 9:30.

### Pitfall 2: Drawing Count Exhaustion
**What goes wrong:** Indicator creates new line/label objects every bar without deletion, reaching TradingView's 500-object ceiling partway through the trading day.
**Why it happens:** Reference level code that runs `line.new()` unconditionally (not just on level change) will create one new object per bar — 390 objects in a single RTH session on 1M chart.
**How to avoid:** Create drawing objects ONCE when the level value changes (on `barstate.isconfirmed`), then UPDATE the existing object's coordinates for subsequent bar adjustments. Store one `var line` per level, not an array of all created lines.
**Warning signs:** Chart drawing errors mid-session; "Too many drawing objects" errors in Pine Script console.

### Pitfall 3: `dayofmonth` Misfires on Overnight Futures
**What goes wrong:** PDH/PDL rollover triggers on the wrong bar (Monday's NQ bar that opened Sunday at 6pm has `dayofmonth` = Sunday).
**Why it happens:** `dayofmonth` reflects the bar's OPEN time. For Sunday 6pm bars, `dayofmonth` is Sunday but the trading day is Monday.
**How to avoid:** Use `time_tradingday != time_tradingday[1]` for all day-rollover logic.
**Warning signs:** PDH/PDL lines reset at 6pm Sunday instead of at the Monday session boundary.

### Pitfall 4: `barstate.isconfirmed` Inside `request.security()` Expression
**What goes wrong:** Gating MTF expressions on `barstate.isconfirmed` produces unpredictable values; confirmed state on the current chart timeframe has no direct meaning on a higher timeframe.
**Why it happens:** Developers try to prevent repainting in the MTF call itself.
**How to avoid:** Use `lookahead=barmerge.lookahead_off` (default in v6) for repainting prevention. Gate drawing operations on `barstate.isconfirmed` in the MAIN scope, not inside the security expression.
**Warning signs:** MTF values flicker or show `na` on live bars unexpectedly.

### Pitfall 5: Overlapping Session Windows in `bgcolor()`
**What goes wrong:** London-NY Overlap (08:00–10:30) and NY Open Drive (09:30–11:00) overlap for 60 minutes. Both `bgcolor()` calls fire simultaneously, creating an unintended blended color.
**Why it happens:** bgcolor() stacks; multiple calls on the same bar add their alpha values.
**How to avoid:** Use priority logic — if `inNYOpen` then render NY Open color, else if `inLondonNY` then render London-NY color. Or accept the blend as intentional (document the expected blended color in comments).
**Warning signs:** The 09:30–10:30 window appears a different hue than either individual session color.

### Pitfall 6: Session Labels Repeating Every Bar
**What goes wrong:** Session label (e.g., "London-NY") is created anew each bar during the session, producing hundreds of overlapping labels.
**Why it happens:** Label-creation code inside a session detection block runs every bar.
**How to avoid:** Gate label creation on the FIRST bar of the session: `bool isSessionStart = inSession and not inSession[1]`.
**Warning signs:** Massive label count; label budget exhausted within one session.

### Pitfall 7: ONH/ONL Erased at 9:30 ET
**What goes wrong:** Overnight levels disappear when RTH opens, preventing Phase 3 sweep detection from referencing them.
**Why it happens:** Developer resets overnight accumulation vars when `isRthOpen` fires.
**How to avoid:** Set a `onLocked` flag at RTH open to FREEZE values without clearing them. Only reset ONH/ONL when `isNewTradingDay` fires (at the next 6pm).
**Warning signs:** Phase 3 sweep detection has no ONH/ONL reference during RTH.

---

## Code Examples

### Verified: indicator() Declaration
```pinescript
// Source: TradingView Pine Script docs — Writing/Limitations + Concepts/Charts
//@version=6
indicator(
    title            = "NQ SSR Indicator",
    shorttitle       = "SSR",
    overlay          = true,
    max_boxes_count  = 500,
    max_lines_count  = 500,
    max_labels_count = 500,
    max_bars_back    = 500
)
```

### Verified: FIFO Queue for Drawing Objects
```pinescript
// Source: TradingView Pine Script docs — Language/Arrays FIFO Queue section
var labelIds = array.new<label>(0)
var int MAX_LABELS = 20   // budget for this feature

if barstate.isconfirmed and someCondition
    newLbl = label.new(bar_index, price, "text")
    array.push(labelIds, newLbl)
    if array.size(labelIds) > MAX_LABELS
        label.delete(array.shift(labelIds))
```

### Verified: request.security() Tuple Return
```pinescript
// Source: TradingView Pine Script docs — Concepts/Other timeframes and data
[htf4h_high, htf4h_low, htf4h_close] = request.security(
    syminfo.tickerid,
    "240",
    [high, low, close],
    lookahead = barmerge.lookahead_off
)
```

### Verified: Session Time Detection with Timezone
```pinescript
// Source: TradingView Pine Script docs — Concepts/Time, time() function
// Returns the bar's open time if inside the session, na otherwise
bool inRTH = not na(time("", "0930-1600", "America/New_York"))
bool isRthFirstBar = inRTH and not inRTH[1]
```

### Verified: Dashed Horizontal Line with Right Extension
```pinescript
// Source: TradingView Pine Script docs — Visuals/Lines and boxes
var line pdhLine = na
if barstate.isconfirmed and isNewTradingDay
    line.delete(pdhLine)
    pdhLine := line.new(
        x1     = bar_index,
        y1     = prevDayHigh,
        x2     = bar_index + 1,
        y2     = prevDayHigh,
        extend = extend.right,
        style  = line.style_dashed,
        color  = color.new(color.green, 0),
        width  = 1
    )
```

### Verified: ta.vwap() with Anchor Condition
```pinescript
// Source: TradingView Pine Script v6 reference — ta.vwap(source, anchor, stdev_mult)
// Anchor fires true on the 9:30 ET bar, causing VWAP accumulation to reset
bool rthAnchor = not na(time("1", "0930-0931", "America/New_York"))
float vwapValue = ta.vwap(hlc3, rthAnchor)
plot(vwapValue, color=color.purple, linewidth=2, title="VWAP")
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `ta.vwap(source)` no anchor | `ta.vwap(source, anchor)` with condition | Pine Script v5.0+ | RTH-anchored VWAP now possible without full manual accumulation |
| Static `request.security()` only at global scope | Dynamic requests in v6 — series arguments, conditionals, loops | Pine Script v6 (2024) | More flexible MTF code; still subject to 40-call limit |
| `line.new()` with hardcoded x2 position | `extend = extend.right` parameter | Pine Script v4+ | Right-extending lines eliminate need to recalculate endpoints |
| Manual `for` loop to delete old drawings | Built-in GC + FIFO array pattern | Pine Script v4+ | GC handles overflow; FIFO ensures programmer controls which objects survive |
| `dayofmonth != dayofmonth[1]` for futures | `time_tradingday != time_tradingday[1]` | v5+ best practice | Correct for instruments with overnight sessions like NQ |

**Deprecated/outdated:**
- Fixed UTC offsets (`"UTC-5"`) for timezone: Fails at DST boundaries. Use `"America/New_York"` IANA string.
- `//@version=5` or earlier: Phase 1 targets v6 explicitly; dynamic requests and improved type system not available in v5.

---

## Open Questions

1. **100-bar drawing cleanup adequacy on 1M charts**
   - What we know: 390 RTH bars/day on 1M; user specified ~100-bar lookback for FVG/OB cleanup (Phase 4)
   - What's unclear: On a 5M chart (78 RTH bars/day), 100 bars = ~1.3 days of history. On 1M, 100 bars = ~15 minutes. Whether this is sufficient depends on the target chart timeframe.
   - Recommendation: Phase 1 should establish the FIFO pool array with a configurable lookback constant (e.g., `var int DRAWING_LOOKBACK = 100`). Actual value tuning is deferred to Phase 4 when FVGs/OBs exist to evaluate against.

2. **bgcolor() layer order for overlapping sessions**
   - What we know: London-NY (08:00–10:30) and NY Open (09:30–11:00) overlap 09:30–10:30; both bgcolor() calls fire
   - What's unclear: Whether TradingView's bgcolor() stacking produces an acceptable visual at the overlap, or whether priority logic is needed
   - Recommendation: Implement priority logic (NY Open takes precedence over London-NY during overlap) to keep visual output clean. This is a Claude's Discretion area per CONTEXT.md.

3. **bar_index + N for right-edge label positioning**
   - What we know: bar_index + 3 places label 3 bars into the future; this is valid in Pine Script v6
   - What's unclear: Whether the offset needs to be dynamic based on chart timeframe (3 bars on 1M vs 3 bars on 1D look very different)
   - Recommendation: Use `bar_index + 5` as a fixed small offset for Phase 1. A timeframe-adaptive offset (e.g., `bar_index + math.round(10 / timeframe.multiplier)`) can be added in Phase 6 polish.

---

## Validation Architecture

> nyquist_validation is enabled in .planning/config.json

### Test Framework
| Property | Value |
|----------|-------|
| Framework | Pine Script has no automated test framework (TradingView executes scripts in-browser only) |
| Config file | N/A — testing is chart-based visual verification |
| Quick run command | Load indicator on TradingView chart, check for script errors in Pine Editor |
| Full suite command | Manual visual verification checklist (see Phase Requirements → Test Map below) |

**Note:** Pine Script indicators cannot be unit-tested with automated test runners. All validation is visual/behavioral verification on a live TradingView chart. Each requirement maps to a specific observable behavior.

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Verification Method | Automated? |
|--------|----------|-----------|---------------------|-----------|
| FNDN-01 | indicator() includes all max_*_count=500 params | code-review | Read source, confirm declaration | Manual |
| FNDN-02 | No "too many drawings" errors after 1 full RTH session | integration | Load on NQ 1M/5M, let it run through RTH | Manual |
| FNDN-03 | Levels do not update on partially-formed live bars | behavioral | Watch live bar — level should only change on bar close | Manual |
| LVLS-01 | PDH/PDL dashed green/red lines present with labels | visual | Load on NQ chart — confirm lines visible with correct style | Manual |
| LVLS-02 | ONH/ONL dashed lines present and persist after 9:30 ET | visual | Load after overnight session — confirm lines remain visible at 10am | Manual |
| LVLS-03 | VWAP purple line resets at 9:30 ET (not 6pm) | visual | Compare against TradingView built-in VWAP anchored to RTH open | Manual |
| LVLS-04 | Session detection correct on DST transition days | behavioral | Check chart dates around Mar/Nov DST change days | Manual |
| LVLS-05 | PDH/PDL rollover to yesterday's values at new trading day | visual | Check 6:01pm ET — prior day values should now show as "PDH" | Manual |
| SESS-01 | London-NY background shade 08:00–10:30 ET | visual | Confirm shaded area on chart; check start/end bar times | Manual |
| SESS-02 | NY Open Drive shade 09:30–11:00 ET | visual | Same — note overlap with London-NY 09:30–10:30 | Manual |
| SESS-03 | Midday Chop amber 11:00–13:30 ET, visually distinct | visual | Amber shade clearly different from tradeable session colors | Manual |
| SESS-04 | NY Afternoon + Power Hour shades present | visual | Confirm both windows shaded on chart | Manual |
| MTF-01 | Indicator loads without errors on 1M, 5M, 15M, 1H | compatibility | Add to chart on each timeframe, confirm no Pine error | Manual |
| MTF-02 | No repainting on historical bars (lookahead_off) | behavioral | Check MTF values don't change on historical bar replay | Manual |
| MTF-03 | request.security() call count under 40 | code-review | Count unique security() calls in source | Manual |

### Sampling Rate
- **Per task commit:** Load on TradingView NQ 5M chart, confirm no script errors
- **Per wave merge:** Full visual checklist — all 15 requirements verified on 5M and 1M
- **Phase gate:** All visual checks pass on at least two timeframes before marking Phase 1 complete

### Wave 0 Gaps
None — Pine Script has no test infrastructure to install. All validation is chart-based and requires no scaffolding files. The "Wave 0" equivalent is ensuring the Pine Editor has no compile errors on load.

---

## Sources

### Primary (HIGH confidence)
- [TradingView Pine Script Docs — Writing/Limitations](https://www.tradingview.com/pine-script-docs/writing/limitations/) — drawing limits, request.security() call budget, tuple element limits
- [TradingView Pine Script Docs — Concepts/Other timeframes and data](https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/) — request.security() signature, lookahead options, tuple returns
- [TradingView Pine Script Docs — Visuals/Lines and boxes](https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/) — line.new() signature, extend.right, style parameters
- [TradingView Pine Script Docs — Language/Arrays](https://www.tradingview.com/pine-script-docs/language/arrays/) — FIFO queue pattern, array.push/shift
- [TradingView Pine Script Docs — Concepts/Time](https://www.tradingview.com/pine-script-docs/concepts/time/) — time() timezone parameter, time_tradingday, DST handling
- [Pine Script v6 Language Reference Manual](https://www.tradingview.com/pine-script-reference/v6/) — ta.vwap() anchor parameter, barstate.isconfirmed behavior

### Secondary (MEDIUM confidence)
- [TradingView Pine Script Docs — Visuals/Backgrounds](https://www.tradingview.com/pine-script-docs/visuals/backgrounds/) — bgcolor() confirmed as zero drawing-cost approach for session shading
- [Pine Wizards — ta.vwap() Function](https://pinewizards.com/technical-analysis-functions/ta-vwap-function-in-pine-script/) — anchor parameter examples verified against reference manual
- [TradingView Docs — Times, dates, and sessions FAQ](https://www.tradingview.com/pine-script-docs/faq/times-dates-and-sessions/) — time_tradingday for overnight futures day detection
- [Opinicus PDH/PDL/ONH/ONL Labels (public indicator)](https://www.tradingview.com/script/vpdmb0zZ-Opinicus-PDH-PDL-ONH-ONL-Labels/) — confirms NQ RTH 9:30–4:15 ET and overnight 6pm–9:30am session definitions match community convention

### Tertiary (LOW confidence — flag for validation)
- Session label positioning (bar_index + N offset) — works per docs but exact value needs empirical tuning on live chart
- bgcolor() stacking behavior on overlapping sessions — behavior confirmed by docs but visual result at overlap needs chart validation

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all core functions (indicator(), ta.vwap(), line.new(), bgcolor(), time(), array.*) confirmed in official Pine Script v6 docs
- Architecture: HIGH — FIFO pattern, day rollover via time_tradingday, session detection via time() all verified in official documentation
- Pitfalls: HIGH — overnight futures day detection issue (time_tradingday vs dayofmonth) and ta.vwap() Globex anchor issue confirmed by docs and community indicators; drawing count exhaustion confirmed by limitations page
- Validation architecture: HIGH — correctly reflects that Pine Script has no automated test runner; all testing is manual chart-based verification

**Research date:** 2026-03-15
**Valid until:** 2026-06-15 (Pine Script v6 is stable; 90-day validity reasonable for a language feature set)
