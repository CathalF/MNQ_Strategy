# Architecture Patterns

**Domain:** TradingView Pine Script v6 — ICT/SMC Visual Indicator (SSR Setup)
**Project:** NQ SSR TradingView Indicator
**Researched:** 2026-03-15
**Confidence:** HIGH (Pine Script v6 architecture is well-documented; author has direct training knowledge through August 2025)

---

## Recommended Architecture

A Pine Script indicator is a single `.pine` file. There are no multi-file imports outside of
published Pine libraries (`import` keyword). For a complex indicator of this scope, the
file is organized into clearly delimited sections with comment banners, and all stateful
objects are declared with `var` at the top of script scope. `request.security()` calls
must always appear at the script's top level — never inside conditionals or functions —
because Pine evaluates all `request.security()` calls on every bar regardless of position.

### Single-File Section Layout

```
//@version=6
indicator(...)

// ─────────────────────────────────────────────
// SECTION 1: INPUTS
// ─────────────────────────────────────────────
// All input() declarations

// ─────────────────────────────────────────────
// SECTION 2: CONSTANTS & CONFIGURATION
// ─────────────────────────────────────────────
// Color palettes, magic numbers, session strings

// ─────────────────────────────────────────────
// SECTION 3: MTF DATA REQUESTS
// ─────────────────────────────────────────────
// ALL request.security() calls — must be unconditional at top level

// ─────────────────────────────────────────────
// SECTION 4: SESSION & KEY LEVELS
// ─────────────────────────────────────────────
// PDH/PDL/ONH/ONL computation, session time checks

// ─────────────────────────────────────────────
// SECTION 5: SWING POINT DETECTION
// ─────────────────────────────────────────────
// Pivot high/low detection on current TF

// ─────────────────────────────────────────────
// SECTION 6: LIQUIDITY SWEEP DETECTION
// ─────────────────────────────────────────────
// Sweep logic against key levels and swing points

// ─────────────────────────────────────────────
// SECTION 7: BREAK OF STRUCTURE (BOS) DETECTION
// ─────────────────────────────────────────────
// BOS logic, timeout invalidation

// ─────────────────────────────────────────────
// SECTION 8: FVG DETECTION
// ─────────────────────────────────────────────
// 3-candle gap identification

// ─────────────────────────────────────────────
// SECTION 9: ORDER BLOCK DETECTION
// ─────────────────────────────────────────────
// Last opposing candle before BOS

// ─────────────────────────────────────────────
// SECTION 10: CONFLUENCE SCORING
// ─────────────────────────────────────────────
// VWAP proximity, Fib alignment, HTF OB overlap

// ─────────────────────────────────────────────
// SECTION 11: HTF BIAS ENGINE
// ─────────────────────────────────────────────
// 4H structure HH/HL vs LH/LL, 1H BOS direction

// ─────────────────────────────────────────────
// SECTION 12: DRAWING MANAGEMENT
// ─────────────────────────────────────────────
// Array-based pools, cleanup functions, draw calls

// ─────────────────────────────────────────────
// SECTION 13: LABELS & TABLE
// ─────────────────────────────────────────────
// Bias dashboard table, sweep/BOS labels
```

---

## Component Boundaries

| Component | Responsibility | Inputs | Outputs | Communicates With |
|-----------|---------------|--------|---------|-------------------|
| **Inputs** | All user-configurable settings | — | `input.*` variables | All components |
| **MTF Data Requests** | Fetch 1H and 4H OHLC via `request.security()` | `syminfo.tickerid`, timeframe strings | `htf_high[]`, `htf_low[]`, `htf_close[]` series | HTF Bias Engine |
| **Session & Key Levels** | Compute PDH/PDL/ONH/ONL; detect session windows | Daily/overnight OHLC, `time`, timezone | Level floats, `in_session` bool, `in_no_trade_zone` bool | Sweep Detection, Drawing |
| **Swing Point Detection** | Find pivot highs/lows on current TF using `ta.pivothigh` / `ta.pivotlow` | Current TF OHLC, lookback input | `swing_high`, `swing_low`, `swing_high_bar`, `swing_low_bar` | Sweep Detection, BOS Detection |
| **Liquidity Sweep Detection** | Detect wick-through-and-close-back on key levels | Key levels, swing points, OHLC | `sweep_active` bool, `sweep_direction`, `sweep_extreme`, `sweep_bar` | BOS Detection, Drawing |
| **BOS Detection** | Detect 5M close beyond opposing swing after sweep | Sweep state, swing points, OHLC | `bos_active` bool, `bos_price`, `bos_bar`, `bos_direction` | FVG/OB Detection, Drawing |
| **FVG Detection** | Identify 3-candle fair value gaps between sweep and BOS bars | OHLC, `sweep_bar`, `bos_bar` | `fvg_high`, `fvg_low`, `fvg_mid`, `fvg_direction`, `fvg_valid` | Confluence Scoring, Drawing |
| **Order Block Detection** | Find last opposing candle before BOS | OHLC, `sweep_bar`, `bos_bar`, `bos_direction` | `ob_high`, `ob_low`, `ob_mid`, `ob_valid` | Confluence Scoring, Drawing |
| **Confluence Scoring** | Score FVG/OB zones; check VWAP, Fib 50-79%, HTF OB overlap | Zone bounds, VWAP, HTF data, Fib levels | `confluence_count`, `setup_valid` bool | Drawing, Labels |
| **HTF Bias Engine** | Determine 4H market structure and 1H BOS direction | MTF OHLC series | `htf_bias` ("BULLISH"/"BEARISH"/"NEUTRAL"), `ltf_bos`, `conflict_flag` | Confluence Scoring, Labels/Table |
| **VWAP** | Session-anchored VWAP; positioning bias | Current TF OHLC, volume | `vwap_value`, `vwap_bias` | Confluence Scoring, Key Levels |
| **Drawing Management** | Create, update, and delete all visual objects | All detection state | Boxes, lines, labels rendered on chart | — |
| **Labels & Dashboard Table** | Bias summary table, sweep/BOS event labels | All bias/state vars | `table`, `label` objects | — |

---

## Data Flow

Candle data flows in one direction through a detection pipeline. Each stage reads raw OHLC
and the previous stage's output state. Drawing is the terminal stage — it only consumes,
never feeds back.

```
[Raw OHLC + Volume + Time]
        │
        ▼
[MTF Data Requests] ─────────────────────────────────────────────┐
        │                                                          │
        ▼                                                          ▼
[Session & Key Levels]                                   [HTF Bias Engine]
  PDH/PDL/ONH/ONL                                    4H: HH/HL vs LH/LL
  Session windows                                    1H: BOS direction
  VWAP                                               conflict_flag
        │                                                    │
        ▼                                                    │
[Swing Point Detection]                                      │
  ta.pivothigh / ta.pivotlow                                 │
  swing_high, swing_low                                      │
        │                                                    │
        ▼                                                    │
[Liquidity Sweep Detection]                                  │
  Wick-through + reversal logic                              │
  sweep_active, sweep_direction, sweep_extreme               │
        │                                                    │
        ▼                                                    │
[BOS Detection]                                              │
  Close beyond opposing swing                                │
  bos_active, bos_price, bos_bar                             │
        │                                                    │
        ▼                                                    │
[FVG Detection]          [Order Block Detection]             │
  3-candle gap            Last opposing candle before BOS    │
  fvg_high/low/mid        ob_high/low/mid                    │
        │                        │                           │
        └──────────┬─────────────┘                          │
                   ▼                                         │
          [Confluence Scoring] ◄──────────────────────────────┘
            VWAP proximity
            Fib 50-79% check
            HTF OB overlap
            confluence_count, setup_valid
                   │
                   ▼
          [Drawing Management]
            Boxes (FVG, OB zones, key level bands)
            Lines  (BOS line, sweep wick, VWAP, PDH/PDL/ONH/ONL)
            Labels (sweep marker, BOS arrow, zone label)
            Table  (HTF bias dashboard)
```

Key pipeline rules:
- BOS detection only activates when `sweep_active == true` (sweep must precede BOS)
- FVG/OB detection only scans the range `[sweep_bar, bos_bar]` (not the full chart)
- Confluence scoring only runs when `fvg_valid OR ob_valid` (zone must exist first)
- Drawing only executes when state has changed or `barstate.islast` (no-op on non-event bars)
- All `request.security()` calls execute unconditionally on every bar (Pine Script requirement)

---

## Patterns to Follow

### Pattern 1: `var` Array-Based Drawing Pool

Pine Script enforces drawing object limits (500 boxes, 500 lines, 500 labels per script).
The standard pattern is to maintain a `var` array of drawing objects, append on creation,
and shift-delete from the front when the array exceeds a configured max.

```pine
var box[] fvg_boxes = array.new<box>()

// On FVG detection event:
if fvg_detected
    new_box = box.new(left=fvg_start_bar, top=fvg_high, right=bar_index, bottom=fvg_low,
                      bgcolor=color.new(color.green, 80), border_color=color.green)
    array.push(fvg_boxes, new_box)
    // Enforce max count — delete oldest when over limit
    if array.size(fvg_boxes) > max_fvg_display
        box.delete(array.shift(fvg_boxes))
```

Apply this pattern to: FVG boxes, OB boxes, BOS lines, sweep labels, key level lines.
Each zone type gets its own dedicated array. Never mix drawing types in one array.

### Pattern 2: Unconditional MTF Requests at Top Level

`request.security()` must never be inside an `if` block or a function that is conditionally
called. Wrap in a function that is called unconditionally, or call directly at script scope.

```pine
// CORRECT — called at top level, result used conditionally later
[htf4h_high, htf4h_low, htf4h_close] = request.security(syminfo.tickerid, "240",
    [high, low, close], lookahead=barmerge.lookahead_off)

// WRONG — inside conditional
// if show_htf_bias
//     htf4h_close = request.security(...)  // Pine will error or behave unexpectedly
```

### Pattern 3: Confirmed-Bar Logic with `barstate.isconfirmed`

All detection logic (sweeps, BOS, FVG, OB) should trigger only on confirmed (closed) bars,
not on the currently forming bar. This prevents false signals on intrabar wicks that later
resolve differently.

```pine
if barstate.isconfirmed
    // Run all detection logic here
    detect_sweep()
    detect_bos()
    detect_fvg()
```

### Pattern 4: State Machine for SSR Sequence

The SSR setup is a four-phase sequential state machine. A single `var int ssr_phase`
variable (or equivalent booleans) gates which detection logic is active.

```pine
// SSR phases: 0 = watching, 1 = sweep seen, 2 = bos seen, 3 = zone active, 4 = setup valid
var int ssr_phase = 0
var int sweep_bar_idx = na
var float sweep_extreme = na
var string sweep_direction = na

// Advance phase only forward; reset on timeout or invalidation
if ssr_phase == 0 and sweep_detected
    ssr_phase := 1
    sweep_bar_idx := bar_index
else if ssr_phase == 1 and bos_detected
    ssr_phase := 2
else if ssr_phase == 1 and (bar_index - sweep_bar_idx) > bos_timeout_bars
    ssr_phase := 0  // timeout invalidation
```

### Pattern 5: Extend Right on Key Level Lines

PDH, PDL, ONH, ONL, and VWAP are horizontal reference lines that should extend to the right
edge of the chart. Use `line.new()` with `extend=extend.right` rather than setting the
`x2` parameter to `bar_index`. Update these lines' `y` values on each day-open bar rather
than deleting and recreating them each bar.

```pine
var line pdh_line = na
if is_new_day
    line.delete(pdh_line)
    pdh_line := line.new(x1=bar_index, y1=prev_day_high, x2=bar_index + 1,
                         y2=prev_day_high, extend=extend.right,
                         color=color.new(color.blue, 0), width=1, style=line.style_dashed)
```

### Pattern 6: Session Detection via `time()` Function

Use the built-in `time()` function with a session string and timezone to gate trading-session
logic. NQ/MNQ requires Eastern Time (America/New_York).

```pine
london_ny_overlap = time("5", "0800-1030", "America/New_York")
ny_open           = time("5", "0930-1100", "America/New_York")
in_primary_session = not na(london_ny_overlap) or not na(ny_open)
```

### Pattern 7: `ta.pivothigh` / `ta.pivotlow` for Swing Detection

Pine's built-in pivot functions detect swing highs/lows with a configurable left/right bar
lookback. They return `na` when no pivot is found at the current bar. Because they look
`right` bars into the future, confirmed swing highs are detected `right` bars after they
form — this lag must be accounted for in BOS detection.

```pine
swing_h = ta.pivothigh(high, pivot_left, pivot_right)
swing_l = ta.pivotlow(low, pivot_left, pivot_right)
// swing_h is non-na pivot_right bars AFTER the actual swing high bar
// Use bar_index - pivot_right to get the actual swing bar index
```

---

## Anti-Patterns to Avoid

### Anti-Pattern 1: Conditional `request.security()` Calls

**What:** Placing `request.security()` inside `if` blocks, ternary expressions, or
functions that are not always called.
**Why bad:** Pine Script evaluates all security calls in a fixed order at startup.
Conditional calls cause incorrect data, security ID errors, or Pine compilation failures.
**Instead:** Always call `request.security()` unconditionally at the top of the script,
store results in variables, then use those variables conditionally.

### Anti-Pattern 2: Unbounded Drawing Creation

**What:** Creating a new `box`, `line`, or `label` every bar without deleting old ones.
**Why bad:** TradingView enforces a hard limit of 500 boxes, 500 lines, and 500 labels.
Exceeding these causes the oldest drawings to silently disappear, breaking the visual.
**Instead:** Use the array-pool pattern (Pattern 1) with a configurable `max_display` cap.
Typical safe limits: 50 FVG boxes, 20 OB boxes, 100 lines, 50 labels — well below the 500 ceiling.

### Anti-Pattern 3: Recomputing HTF Swing Structure Every Bar

**What:** Running a full swing-point scan over HTF data on every bar using a loop.
**Why bad:** Pine Script has a computation time limit per bar. Scanning 500+ bars of 4H
data to rebuild structure every 5M bar will hit the limit and cause script errors or slowness.
**Instead:** Use `var` to store the last known HTF swing state and update it only when
`request.security()` returns a new confirmed pivot (incremental update, not full scan).

### Anti-Pattern 4: Using `barstate.islast` for All Detection Logic

**What:** Wrapping detection code in `barstate.islast` to "run once on the last bar."
**Why bad:** Pine Script is bar-replay based. Detection logic must accumulate state
bar-by-bar. If you only run detection on the last bar, you have no historical state and
the script produces no output on replay or historical bars.
**Instead:** Run detection on every `barstate.isconfirmed` bar; use `barstate.islast` only
for drawing operations that should only render at the current live position.

### Anti-Pattern 5: Hardcoded Bar Lookbacks for Session Highs/Lows

**What:** Using `ta.highest(high, 78)` to find "yesterday's high" assuming 78 bars = 1 day.
**Why bad:** NQ futures trade nearly 24 hours. The number of bars in a prior day varies
by chart timeframe and is not reliably constant. Session boundaries shift with DST.
**Instead:** Use `time()` with session strings to detect day boundaries, then track
high/low with `var` variables that reset on each new session open.

### Anti-Pattern 6: Drawing FVG Boxes That Extend Forever

**What:** Creating FVG/OB zone boxes with `extend=extend.right` so they stretch across
the entire chart.
**Why bad:** FVG zones are consumed (invalidated) when price trades through them. Extending
boxes forever makes it impossible to see which zones are still active vs. already touched.
**Instead:** Track each zone's status. On each bar, check if price has entered the zone.
If touched, either delete the box, change its color to "mitigated," or stop extending it
by setting `box.set_right(b, bar_index)` at the bar the zone was first touched.

---

## Component Build Order (Phase Dependencies)

The components form a strict dependency graph. Building in this order avoids rework.

```
1. FOUNDATION (no dependencies)
   ├── Inputs & configuration
   ├── Session detection & key levels (PDH/PDL/ONH/ONL)
   └── VWAP

2. MTF LAYER (depends on: Foundation)
   ├── MTF data requests (request.security wiring)
   └── HTF Bias Engine (4H structure, 1H BOS)

3. DETECTION LAYER (depends on: Foundation)
   ├── Swing point detection (ta.pivothigh/pivotlow)
   ├── Liquidity sweep detection (depends on: Swing + Key Levels)
   └── BOS detection (depends on: Sweep + Swing)

4. ZONE LAYER (depends on: Detection Layer)
   ├── FVG detection (depends on: BOS — scans sweep→BOS range)
   └── Order Block detection (depends on: BOS — finds last OB before BOS)

5. SCORING LAYER (depends on: Zone Layer + MTF Layer + Foundation)
   └── Confluence scoring (VWAP + Fib + HTF OB overlap)

6. PRESENTATION LAYER (depends on: all above)
   ├── Drawing management (all visual objects)
   └── Labels & dashboard table
```

**Critical build rule:** Do not start Section 8 (FVG) or Section 9 (OB) until Section 7
(BOS) is confirmed working — FVG and OB detection both depend on `bos_bar` being accurate.
A wrong `bos_bar` causes zone detection to scan the wrong candle range.

---

## Drawing Budget Allocation

TradingView limits: **500 boxes, 500 lines, 500 labels** per script (Pine Script v6 default
max_boxes_count, max_lines_count, max_labels_count can be set in `indicator()` call up to 500).

| Drawing Type | Object Type | Max Count | Cleanup Strategy |
|--------------|-------------|-----------|-----------------|
| FVG zones | `box` | 50 | Shift-delete oldest when array > 50 |
| OB zones | `box` | 20 | Shift-delete oldest when array > 20 |
| Breaker zones | `box` | 10 | Shift-delete oldest when array > 10 |
| Key levels (PDH/PDL/ONH/ONL) | `line` | 4 fixed | Delete + recreate on new trading day |
| VWAP line | `line` | 1 fixed | Update `y` value each bar |
| BOS event lines | `line` | 20 | Shift-delete oldest when array > 20 |
| Sweep wick markers | `line` | 20 | Shift-delete oldest |
| Swing point labels | `label` | 30 | Shift-delete oldest |
| Sweep event labels | `label` | 20 | Shift-delete oldest |
| BOS arrow labels | `label` | 20 | Shift-delete oldest |
| Dashboard table | `table` | 1 fixed | Update cells in-place |
| **Total boxes** | | **80** | Well under 500 limit |
| **Total lines** | | **65** | Well under 500 limit |
| **Total labels** | | **71** | Well under 500 limit |

Set in `indicator()` call:
```pine
indicator("NQ SSR", overlay=true, max_boxes_count=100, max_lines_count=100, max_labels_count=100)
```

---

## Scalability Considerations

| Concern | Current Scope (5M NQ) | If Adding More TFs | If Adding More Instruments |
|---------|-----------------------|--------------------|---------------------------|
| MTF requests | 2 (`request.security` calls for 1H, 4H) | Each TF = 1 more call; Pine limits to ~40 calls | Each instrument adds calls; stay under 40 total |
| Drawing count | ~80 boxes/lines/labels | Separate indicator per TF | Separate indicator per instrument |
| Computation | Light (pivot lookback ~5-10 bars) | Increases with HTF swing history | Linear per instrument |
| State variables | ~30 `var` declarations | +10-15 per TF added | +30 per instrument |

The single-file, single-instrument design is the correct scope for v1. Multi-instrument
support would require a separate indicator instance pinned to each symbol — Pine Script
cannot query multiple instruments simultaneously beyond the `request.security()` call limit.

---

## Key Architectural Decisions

| Decision | Rationale |
|----------|-----------|
| Single `.pine` file (no library split) | Library publishing requires public visibility; single file is simpler for private use |
| `var` arrays for all drawing pools | Required to manage drawing count within TradingView limits |
| `barstate.isconfirmed` gate on all detection | Eliminates false signals from intrabar wicks |
| State machine pattern for SSR phases | Enforces the sequential nature of the 4-phase SSR setup |
| Unconditional MTF calls at top level | Pine Script requirement — conditional security calls cause errors |
| `time()` with "America/New_York" for session gating | NQ/MNQ futures require ET timezone; handles DST automatically |
| Incremental HTF state updates (not full rescan) | Avoids hitting Pine computation limits on complex indicators |

---

## Sources

- Pine Script v6 Language Reference Manual (training knowledge, HIGH confidence)
- Pine Script v6 User Manual — Script Structure, Drawings, Timeframes chapters (HIGH confidence)
- TradingView Pine Script drawing limits: 500 boxes/lines/labels max per script (HIGH confidence)
- `request.security()` top-level requirement: documented Pine Script behavior (HIGH confidence)
- `ta.pivothigh` / `ta.pivotlow` lag behavior: documented in Pine reference (HIGH confidence)
- SSR setup structure and phase definitions: `NQ_Strategy_ClaudeCode.md` (project document)
