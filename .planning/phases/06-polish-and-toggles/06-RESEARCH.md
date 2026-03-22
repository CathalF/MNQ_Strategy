# Phase 6: Polish and Toggles - Research

**Researched:** 2026-03-22
**Domain:** Pine Script v6 — input toggles, drawing gating, color audit, MTF validation
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Toggle organization:**
- Use Pine Script `input.group` parameter to organize toggles into grouped sections:
  - `"● Key Levels"` — key levels (PDH/PDL/ONH/ONL/VWAP) toggle
  - `"● Session Zones"` — session background shading toggle
  - `"● Detection"` — separate toggles for: sweep markers, BOS lines+arrows, FVG boxes, OB boxes
  - `"● Panels"` — separate toggles for: HTF bias panel, SSR status panel
- Total: 8 individual toggles across 4 groups
- FVG and OB have **separate** toggles (one for each zone type)
- Sweeps and BOS have **separate** toggles (one for sweep markers, one for BOS drawings)

**Toggle-off behavior:**
- When a toggle is turned off, **prevent new drawing objects from being created** — do not iterate and delete existing pool objects
- Existing drawings from the current session stay visible until FIFO eviction naturally removes them
- Simplest implementation: gate each draw block with `if showXxx` before creating any drawing object

**Color audit scope:**
- FNDN-05 applies to **SSR directional elements only**:
  - Sweep markers, BOS lines + arrows, FVG boxes, OB boxes, confluence border highlights, SSR panel CONFIRMED/INVALID status cells
- Session bgcolors (silver, blue, teal, orange, purple, yellow) are **excluded**
- HTF bias table internals are **excluded**

**Key level color convention:**
- Keep existing convention: **highs=green** (PDH, ONH), **lows=red** (PDL, ONL)
- Do NOT recode to bearish/bullish implication

**Color configuration:**
- **No user color inputs** — hardcode green/red only
- Phase 6 is about consistency and toggles, not color themes

**MTF validation approach:**
- Phase 6 **actively audits the code** for TF-specific hardcoding
- Found TF-specific issues are **fixed in this phase**, not deferred
- Timeout logic (30-min BOS invalidation): Claude decides the fix after code audit
- After code fixes, produce a **manual validation checklist** covering:
  - Load indicator on 1M, 5M, 15M, and 1H — confirm compiles, no runtime errors, visual elements render
  - Navigate to a DST change date (e.g., 2025-03-09 US spring forward, 2024-11-03 fall back) — confirm session zone times and level rollover are correct

### Claude's Discretion
- Exact Pine Script variable names for toggle inputs (e.g., `showKeyLevels`, `showSessionZones`, etc.)
- Whether to add a title/separator label above each input group (Pine Script supports section headers)
- Specific color values to normalize if any inconsistencies are found during audit (must remain in green/red family)

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| FNDN-04 | User can toggle each major component on/off via input settings | input.bool() with group parameter; gate draw blocks; table.delete() for panels |
| FNDN-05 | Consistent directional color-coding throughout (bullish=green, bearish=red) | Code audit confirms directional elements already use green/red; SSR panel status cells need audit |
</phase_requirements>

---

## Summary

Phase 6 has three workstreams that are fully independent and can be planned as separate tasks: (1) add 8 input toggles in 4 groups and gate every drawing creation site behind them, (2) audit directional color usage in the SSR-specific elements and normalize any inconsistencies, and (3) audit the codebase for timeframe-specific hardcoding and produce a manual validation checklist.

The code audit (conducted during research) found that the drawing-creation architecture is already well-suited for toggle gating. Every drawing object is created inside a conditional block (`if barstate.isconfirmed ... then line.new()`), so adding `and showXxx` to each condition requires only surgical edits. No architectural changes are needed. The 30-minute BOS timeout at line 811 already uses wall-clock UNIX millisecond comparison (`time - sweepTimeMs >= 1800000`) — this is timeframe-agnostic and requires no fix.

The color audit found that all SSR directional elements (sweep labels, BOS lines+labels, FVG boxes, OB boxes, confluence border mutations) are consistently coded as `color.green` for bullish and `color.red` for bearish. The SSR status panel CONFIRMED cell uses `color.new(color.green, 20)` and INVALID uses `color.new(color.red, 20)` — consistent. No color normalization changes are needed; the audit will confirm and document this finding.

**Primary recommendation:** All three workstreams can be planned as sequential tasks within a single plan: Task 1 = declare 8 input.bool() calls, Task 2 = gate each draw site, Task 3 = color audit + document findings, Task 4 = MTF audit + checklist.

---

## Standard Stack

### Core

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Pine Script | v6 (current) | Language runtime | Already in use (`//@version=6` at line 1) |
| `input.bool()` | v6 built-in | Boolean checkbox input | Standard Pine v6 toggle mechanism |
| `input.group` parameter | v6 built-in | Group inputs into named sections | Official mechanism for organized Settings/Inputs UI |
| `table.delete()` | v6 built-in | Remove a table from the chart | Panel toggle-off mechanism |

### Supporting

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `plot()` with `display` parameter | v6 built-in | Hide/show VWAP overlay | Toggle VWAP without affecting chart scale |
| `bgcolor()` with na | v6 built-in | Conditionally suppress session shading | Session Zones toggle-off |
| `active` parameter on `input.*()` | v6 (July 2025) | Gray out dependent inputs | Cosmetic UX improvement if sub-inputs exist |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Gating draw blocks with `and showXxx` | Iterating pools and calling `.delete()` | Pool iteration is O(N) and destroys historical drawings; gating is O(1) and preserves history (locked decision) |
| `table.delete()` for panels | Hiding panel by writing empty cells | table.delete() is the clean API; empty cells still consume object space |
| `display.none` on plot() for VWAP | `plot(showVwap ? vwapValue : na)` | `display.none` is cleaner — does not affect chart scale; `na` approach still affects scale |

**Installation:** No new packages. All mechanisms are Pine Script v6 built-ins.

---

## Architecture Patterns

### Recommended Project Structure

No file structure change. All changes are within `NQ_SSR_Indicator.pine`. Input declarations go at the top of the file, immediately after the `indicator()` call and before the drawing pool declarations (per existing code comment at line 75: "Toggle inputs should be declared at the top of the file, before drawing pool declarations").

### Pattern 1: input.bool with group parameter

**What:** Declare a boolean toggle input that appears under a named section heading in the Inputs tab.
**When to use:** All 8 toggles in Phase 6.
**Example:**
```pine
// Source: TradingView official Pine Script docs — Concepts/Inputs
showKeyLevels   = input.bool(true, "Key Levels",    group = "● Key Levels")
showSessionZones = input.bool(true, "Session Zones", group = "● Session Zones")
showSweeps      = input.bool(true, "Sweep Markers", group = "● Detection")
showBOS         = input.bool(true, "BOS Lines",     group = "● Detection")
showFVG         = input.bool(true, "FVG Boxes",     group = "● Detection")
showOB          = input.bool(true, "OB Boxes",      group = "● Detection")
showBiasPanel   = input.bool(true, "HTF Bias Panel",group = "● Panels")
showSsrPanel    = input.bool(true, "SSR Panel",     group = "● Panels")
```

The `group` string is the section heading. Inputs with identical group strings appear under the same section. Sections appear in the order their first input is declared.

### Pattern 2: Gate draw blocks with the toggle bool

**What:** Add `and showXxx` to the existing `if` condition preceding every `line.new()`, `label.new()`, or `box.new()` call for that component.
**When to use:** All drawing creation sites except `plot()` (which uses the `display` parameter).
**Example:**
```pine
// Before (existing pattern):
if barstate.isconfirmed and isNewTradingDay
    if not na(prevDayHigh)
        pdhLine := line.new(...)

// After (gated):
if barstate.isconfirmed and isNewTradingDay and showKeyLevels
    if not na(prevDayHigh)
        pdhLine := line.new(...)
```

Key rule from CONTEXT.md: the gate only stops **creation** of new objects. It does NOT delete existing drawings, does NOT gray them out, does NOT bypass `barstate.isconfirmed`. State tracking variables (`prevDayHigh`, `sweepActive`, etc.) must continue to update unconditionally.

### Pattern 3: VWAP toggle via plot() display parameter

**What:** The `plot()` call cannot be conditionally skipped in Pine Script — it must always execute. Use the `display` parameter to hide/show it.
**When to use:** The single `plot(vwapValue, ...)` call at line 381.
**Example:**
```pine
// Source: TradingView official Pine Script docs — Visuals/Plots
plot(vwapValue, color=color.purple, linewidth=2, title="VWAP (RTH)",
     display = showKeyLevels ? display.all : display.none)
```

Note: `display.none` hides the plot AND prevents it from affecting chart scale. Passing `na` would hide visually but still affect scale — `display.none` is the correct approach.

### Pattern 4: Panel toggle via table.delete()

**What:** The `var table` objects (`biasTable`, `ssrTable`) are created once at script start. To hide them, delete the table when the toggle is false and re-create when true.
**When to use:** `showBiasPanel` and `showSsrPanel` toggles.

There are two valid approaches; the simpler one fits the existing code structure:

**Option A — Wrap the barstate.islast cell-writing block:**
```pine
if barstate.islast
    if showBiasPanel
        // ... all table.cell() calls for biasTable ...
    else
        table.delete(biasTable)
        biasTable := table.new(...)   // reinitialize so it's ready when re-enabled
```

**Option B — Re-create table conditionally each time** (more complex, not recommended given existing pattern).

The CONTEXT.md explicitly says: "Toggle for panels should wrap the entire `if barstate.islast` block for that table, OR hide via `table.delete()` on toggle-off." Option A implements both parts of this guidance.

Important note on `var table` and `table.delete()`: after `table.delete()`, the `var` reference still holds a stale ID. The table must be re-assigned with `table.new()` before writing cells again, otherwise the next write to the deleted table causes a runtime error. The recommended pattern is:

```pine
var table biasTable = table.new(position.bottom_right, 2, 7, ...)

if barstate.islast
    if showBiasPanel
        // write cells normally
    else
        table.delete(biasTable)
        biasTable := table.new(position.bottom_right, 2, 7, ...)
```

### Pattern 5: Session zones toggle via bgcolor() conditional

**What:** `bgcolor()` cannot be deleted — it fires on every bar. Toggle it off by passing `na` for the color.
**When to use:** `showSessionZones` toggle.
**Example:**
```pine
// Before:
bgcolor(inAsia ? color.new(color.silver, 92) : na, title="Asia Session")

// After:
bgcolor(showSessionZones and inAsia ? color.new(color.silver, 92) : na, title="Asia Session")
```

This applies to all 7 `bgcolor()` calls at lines 393–399.

### Anti-Patterns to Avoid

- **Deleting pool contents on toggle-off:** Iterating `linePool`, `labelPool`, `boxPool` and calling `line.delete()` / `label.delete()` on each would destroy ALL historical drawings including key level lines. Locked decision: gate creation only.
- **Gating state updates with toggle bools:** Never put `sweepActive`, `bosConfirmed`, or any detection state variable behind a toggle gate. Detection must run continuously; only drawing creation is conditional.
- **Calling `table.delete()` without re-assigning:** After deleting a table, the `var` reference is stale. A subsequent `table.cell()` call against it causes a runtime error. Always re-create immediately after delete.
- **Using `plot(showX ? value : na)` for VWAP:** Passing `na` to `plot()` still contributes to scale calculation. Use `display = showX ? display.all : display.none` instead.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Input section headers | Custom label drawing or table UI | `group` parameter on `input.bool()` | Pine Script has native section heading support — identical group strings auto-group |
| Toggle-dependent input graying | Separate logic to conditionally render inputs | `active` parameter on `input.*()` | Built-in in v6 (July 2025); grays out the UI element automatically |
| "Hide all" button | Extra master toggle with loop | Individual `input.bool()` per component | TV's built-in "Reset to defaults" is the master reset; per-component is the UX pattern |

**Key insight:** Pine Script's input system handles all grouping and organization natively. The only code required is declaring the inputs and wiring the booleans to draw gates.

---

## Common Pitfalls

### Pitfall 1: Gating state tracking behind toggle bools

**What goes wrong:** Adding `and showSweeps` to the sweep detection `if` block disables state machine advancement — `sweepActive`, `sweepDirection`, `sweepTimeMs` stop updating. BOS detection then never fires because `sweepActive` stays false.
**Why it happens:** The toggle variable is handy and it's tempting to put it high in the block.
**How to avoid:** Toggle bools ONLY gate the `label.new()` / `line.new()` / `box.new()` call specifically. All preceding state logic runs unconditionally.
**Warning signs:** After toggling Detection off then back on, no new sweeps or BOS fire.

### Pitfall 2: table.delete() without immediate re-assignment

**What goes wrong:** `table.delete(biasTable)` is called when `showBiasPanel = false`. On the next bar, `showBiasPanel` becomes true. The code writes `table.cell(biasTable, ...)` but `biasTable` still holds the deleted table's ID — runtime error.
**Why it happens:** `var` persists the old reference; delete does not nullify it.
**How to avoid:** Immediately after `table.delete(biasTable)`, reassign `biasTable := table.new(...)`. The table is ready with a fresh ID for the next `barstate.islast` cycle.
**Warning signs:** Script shows "cannot call method on deleted table" error intermittently when toggling panel off then on.

### Pitfall 3: bgcolor() toggle using the wrong conditional structure

**What goes wrong:** `if showSessionZones then bgcolor(...)` — Pine Script `bgcolor()` must be called at the top level, not inside an `if` block (it's a function, not a statement).
**Why it happens:** Misunderstanding Pine Script's execution model for built-in visual functions.
**How to avoid:** Keep `bgcolor()` calls at the top level. Pass `na` as the color argument when the toggle is false:
```pine
bgcolor(showSessionZones and inAsia ? color.new(color.silver, 92) : na)
```
**Warning signs:** Compiler error "cannot call bgcolor inside if block" or session colors never appear regardless of toggle state.

### Pitfall 4: plot() called conditionally

**What goes wrong:** `if showKeyLevels then plot(vwapValue, ...)` — `plot()` cannot be inside a conditional block in Pine Script. The function must execute on every bar.
**Why it happens:** Treating `plot()` like `line.new()`.
**How to avoid:** Always call `plot()` unconditionally; use the `display` parameter for visibility control.
**Warning signs:** Compiler error "function 'plot' cannot be placed inside 'if' block."

### Pitfall 5: Inconsistent group strings silently creating duplicate sections

**What goes wrong:** `group = "● Key Levels"` on one input and `group = "●Key Levels"` (missing space) on another creates two separate sections.
**Why it happens:** Group strings are case- and whitespace-sensitive.
**How to avoid:** Define group name strings as constants at the top of the file and reference those constants in every input declaration.
**Warning signs:** Two nearly-identical section headers appear in the Inputs tab instead of one.

---

## Code Examples

Verified patterns from official sources and code audit:

### 8 Toggle Declarations (top of file, after indicator() call)

```pine
// Source: TradingView official Pine Script docs — Concepts/Inputs
// Group string constants — prevent typos that create duplicate sections
string GRP_LEVELS  = "● Key Levels"
string GRP_SESS    = "● Session Zones"
string GRP_DETECT  = "● Detection"
string GRP_PANELS  = "● Panels"

bool showKeyLevels    = input.bool(true, "Key Levels (PDH/PDL/ONH/ONL/VWAP)", group = GRP_LEVELS)
bool showSessionZones = input.bool(true, "Session Zones",                       group = GRP_SESS)
bool showSweeps       = input.bool(true, "Sweep Markers",                       group = GRP_DETECT)
bool showBOS          = input.bool(true, "BOS Lines & Arrows",                  group = GRP_DETECT)
bool showFVG          = input.bool(true, "FVG Boxes",                           group = GRP_DETECT)
bool showOB           = input.bool(true, "OB Boxes",                            group = GRP_DETECT)
bool showBiasPanel    = input.bool(true, "HTF Bias Panel",                      group = GRP_PANELS)
bool showSsrPanel     = input.bool(true, "SSR Panel",                           group = GRP_PANELS)
```

### VWAP plot() toggle

```pine
// Source: TradingView official Pine Script docs — Visuals/Plots
plot(vwapValue, color=color.purple, linewidth=2, title="VWAP (RTH)",
     display = showKeyLevels ? display.all : display.none)
```

### Session zones bgcolor() toggle

```pine
bgcolor(showSessionZones and inAsia       ? color.new(color.silver, 92) : na, title="Asia Session")
bgcolor(showSessionZones and inLondon     ? color.new(color.blue,   85) : na, title="London Session")
// ... same pattern for all 7 bgcolor() calls
```

### Key level line creation gate (existing line ~174)

```pine
if barstate.isconfirmed and isNewTradingDay and showKeyLevels
    if not na(prevDayHigh)
        line.delete(pdhLine)
        pdhLine := line.new(...)
```

### Sweep label creation gate (existing line ~618)

```pine
// Only gate the label.new() call; state machine code before it runs unconditionally
sweepLabelId := label.new(...)         // was ungated
// becomes:
if showSweeps
    sweepLabelId := label.new(...)
```

### BOS line+label creation gate (existing lines ~850–878)

```pine
if showBOS
    bosLine = line.new(...)
    array.push(linePool, bosLine)
    ...
    bosLabel = label.new(...)
    array.push(labelPool, bosLabel)
    ...
```

### Panel toggle via table.delete + re-create

```pine
if barstate.islast
    if showBiasPanel
        // all existing table.cell() calls for biasTable — unchanged
        table.cell(biasTable, 0, 0, "SSR BIAS", ...)
        // ...
    else
        table.delete(biasTable)
        biasTable := table.new(position.bottom_right, 2, 7,
            bgcolor = color.new(color.black, 20), ...)
```

---

## Color Audit Findings

The code audit of `NQ_SSR_Indicator.pine` examined all SSR directional elements listed in CONTEXT.md scope:

| Element | Bullish Color | Bearish Color | Status |
|---------|--------------|---------------|--------|
| Sweep label (line 624) | `color.green` | `color.red` | CONSISTENT |
| BOS line (line 857) | `color.green` | `color.red` | CONSISTENT |
| BOS label (line 872) | `color.green` | `color.red` | CONSISTENT |
| FVG box fill (line 968) | `color.new(color.green, 80)` | `color.new(color.red, 80)` | CONSISTENT |
| FVG box border (line 969) | `color.green` | `color.red` | CONSISTENT |
| OB box fill (line 1048) | `color.new(color.green, 80)` | `color.new(color.red, 80)` | CONSISTENT |
| OB box border (line 1049) | `color.green` | `color.red` | CONSISTENT |
| Confluence border mutation (line 1205–1208) | `color.white` (valid setup) | — | CONSISTENT (white = valid, not directional) |
| SSR panel CONFIRMED cell (line 1403) | `color.new(color.green, 20)` | — | CONSISTENT |
| SSR panel INVALID cell (line 1404) | — | `color.new(color.red, 20)` | CONSISTENT |

**Audit conclusion:** All SSR directional elements are already consistently green=bullish, red=bearish. FNDN-05 is satisfied by the existing code. The Phase 6 task for FNDN-05 is to perform this audit, document the findings, and confirm no changes are required.

---

## MTF Audit Findings

The code audit examined `NQ_SSR_Indicator.pine` for timeframe-specific hardcoding:

### BOS Timeout (BOS-04) — Line 811

```pine
timedOut = not na(sweepTimeMs) and (time - sweepTimeMs) >= 1800000
```

**Finding:** Uses wall-clock UNIX millisecond comparison. `time` is always UNIX ms regardless of chart timeframe. `sweepTimeMs` is assigned from `time` at sweep confirmation. `1800000` = 30 minutes in ms. This calculation is timeframe-agnostic. **No fix required.**

### ATR Average (VOLT-01/02) — Lines 48–50

```pine
ta.sma(ta.atr(14), 480)   // inside 1H security() context
```

**Finding:** `480` = 24 hours/day × 20 days = 480 1H bars. This is inside `request.security(..., "60", ...)` so it always counts 1H bars regardless of chart timeframe. **No fix required.**

### PIVOT_BARS Constant — Line 59

```pine
var int PIVOT_BARS = 3   // tunable pivot sensitivity (leftbars = rightbars)
```

**Finding:** Used in `request.security()` calls on "5" and "15" minute security contexts. The bar count applies to those fixed timeframes, not the chart timeframe. **No fix required.**

### isRthOpen detection — Line 83

```pine
bool isRthOpen = not na(time("1", "0930-0931", "America/New_York"))
```

**Finding:** Uses `"1"` (1-minute resolution) as the session window. On coarser timeframes (15M, 1H), the bar containing 9:30 ET satisfies this. On finer timeframes (1M), exactly one bar fires. Both behaviors are correct for the intended purpose (freeze ONH/ONL, anchor VWAP). **No fix required.**

### Overall MTF Audit Result

No timeframe-specific hardcoding requiring fixes was found. The existing implementation correctly uses:
- UNIX ms for all time-based comparisons
- IANA timezone strings for all session window definitions
- Fixed-TF `request.security()` contexts for MTF data (not chart-TF bar counts)

---

## Validation Architecture

### Test Framework

Pine Script indicators cannot be unit-tested with standard test frameworks (jest, pytest, etc.) — the runtime is TradingView's proprietary engine. All validation is manual chart inspection.

| Property | Value |
|----------|-------|
| Framework | Manual chart validation (TradingView web app) |
| Config file | None — no automated test runner |
| Quick run command | Load indicator on chart, inspect visually |
| Full suite command | See manual validation checklist below |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| FNDN-04 | Toggle each component on/off, no errors | manual | Load indicator, toggle each input, verify show/hide | N/A — manual only |
| FNDN-05 | Bullish=green, bearish=red consistently | manual | Load indicator, force a sweep+BOS setup, inspect colors | N/A — manual only |

**Justification for manual-only:** Pine Script indicators execute inside TradingView's runtime sandbox. There is no headless execution path, no Pine Script test harness, and no API to programmatically toggle inputs and inspect drawing state. All validation requires a live TradingView chart.

### Manual Validation Checklist (Phase 6 deliverable)

The checklist produced as a Phase 6 task output should cover:

**Toggle validation (FNDN-04):**
1. Load indicator on NQ1! 5M chart — confirm zero compile errors
2. Open Settings > Inputs — confirm 4 sections visible: Key Levels, Session Zones, Detection, Panels
3. Uncheck "Key Levels" — PDH/PDL/ONH/ONL lines and labels disappear, VWAP disappears
4. Recheck "Key Levels" — all key level drawings reappear on next bar
5. Uncheck "Session Zones" — all bgcolor shading disappears
6. Recheck "Session Zones" — session shading reappears
7. Uncheck "Sweep Markers" — no new sweep labels drawn (historical labels remain)
8. Uncheck "BOS Lines & Arrows" — no new BOS drawings
9. Uncheck "FVG Boxes" — no new FVG boxes drawn
10. Uncheck "OB Boxes" — no new OB boxes drawn
11. Uncheck "HTF Bias Panel" — biasTable disappears from bottom-right
12. Recheck "HTF Bias Panel" — biasTable reappears
13. Uncheck "SSR Panel" — ssrTable disappears from top-right
14. Recheck "SSR Panel" — ssrTable reappears

**Color consistency validation (FNDN-05):**
15. Locate a bullish sweep+BOS setup on chart — confirm sweep label is green, BOS line is green, BOS arrow is green
16. Locate a bearish sweep+BOS setup — confirm sweep label is red, BOS line is red, BOS arrow is red
17. Confirm FVG box for bullish BOS is green fill, bearish BOS is red fill
18. Confirm OB box colors match FVG direction convention

**MTF validation:**
19. Load indicator on 1M chart — confirm compiles, no runtime errors, visual elements render
20. Load indicator on 5M chart — baseline, confirm all visuals correct
21. Load indicator on 15M chart — confirm compiles, all visuals render
22. Load indicator on 1H chart — confirm compiles, all visuals render
23. On 1H chart, navigate to 2025-03-09 (US DST spring forward) — confirm session zone backgrounds appear at correct ET windows; confirm PDH/PDL and ONH/ONL roll correctly at day boundary

### Wave 0 Gaps
None — existing test infrastructure not applicable (Pine Script manual validation only). No automated test files to create.

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Conditional `if` blocks around `plot()` | `display` parameter on `plot()` | Pine Script v4+ | `display.none` hides from scale calculation; `if plot()` was a compile error |
| No input grouping (flat inputs list) | `group` parameter on `input.*()` | Pine Script v4/v5 | Organized sections in Inputs tab; essential for indicators with many inputs |
| Individual input graying via custom logic | `active` parameter on `input.*()` | Pine Script v6 (July 2025) | Native grayed-out UI for dependent inputs |

**Deprecated/outdated:**
- `input()` (bare): Deprecated in favor of typed `input.bool()`, `input.int()`, etc. The existing code has no `input()` calls — it already follows the current pattern.

---

## Open Questions

1. **Table re-create on toggle-off: exact table.new() parameters**
   - What we know: `biasTable` uses `position.bottom_right, 2, 7` with specific bgcolor/border/frame. `ssrTable` uses `position.top_right, 2, 5` with same style params.
   - What's unclear: Whether exact parameter values need to be duplicated in the re-create call (they do), or if there's a clone API (there is not in Pine Script v6).
   - Recommendation: Copy the exact `table.new()` call from the `var` declaration into the else branch. The planner should note this as a task detail.

2. **showKeyLevels toggle covers both line drawing and label drawing**
   - What we know: Key level lines are created in two separate conditional blocks (day rollover at ~line 170 and RTH open at ~line 314). Labels are created inside `barstate.islast` at ~line 231.
   - What's unclear: Should `showKeyLevels` gate all of these — lines, labels, and VWAP? Or should VWAP have its own sub-toggle?
   - Recommendation: Per CONTEXT.md locked decisions, Key Levels is ONE toggle covering PDH/PDL/ONH/ONL/VWAP. The single `showKeyLevels` bool should gate all drawing sites for these components.

3. **Session Labels vs Session Zones toggle scope**
   - What we know: Session shading is `bgcolor()`. Session labels (`asiaLabels`, `londonLabels`, etc.) are separate `label.new()` calls at ~lines 432–537.
   - What's unclear: CONTEXT.md says `showSessionZones` covers "session background shading." Whether session labels are included in "Session Zones" or implicitly included is unstated.
   - Recommendation: Include session labels in the `showSessionZones` gate — they are the same visual component from a user perspective. The planner should make this explicit in the task description.

---

## Sources

### Primary (HIGH confidence)
- TradingView official Pine Script docs — Concepts/Inputs (https://www.tradingview.com/pine-script-docs/concepts/inputs/) — `input.bool()` signature, `group` parameter behavior
- TradingView official Pine Script docs — Visuals/Plots (https://www.tradingview.com/pine-script-docs/visuals/plots/) — `display.none` on `plot()`
- Direct code audit of `NQ_SSR_Indicator.pine` (lines 1–1458) — all architectural findings, color audit, MTF audit, and timeout logic review

### Secondary (MEDIUM confidence)
- TradingView official Pine Script docs — Visuals/Tables (https://www.tradingview.com/pine-script-docs/visuals/tables/) — `table.delete()` behavior and table re-creation pattern
- WebSearch verified with official docs: `active` parameter on `input.*()` added July 2025

### Tertiary (LOW confidence)
- None. All findings backed by official docs or direct code audit.

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — verified against official TradingView Pine Script v6 docs and direct code audit
- Architecture: HIGH — gating patterns verified against existing code structure; no experimental approaches
- Pitfalls: HIGH — drawn from official docs (plot/bgcolor constraints), direct code reading (table.delete stale reference), and established Pine Script execution model
- Color audit: HIGH — direct line-by-line code audit with source line citations
- MTF audit: HIGH — direct code inspection confirmed all time math is UNIX ms; no bar-count assumptions found

**Research date:** 2026-03-22
**Valid until:** 2026-09-22 (Pine Script v6 stable; input API unlikely to change in 6 months)
