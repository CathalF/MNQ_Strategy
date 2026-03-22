# Phase 6: Polish and Toggles - Context

**Gathered:** 2026-03-22
**Status:** Ready for planning

<domain>
## Phase Boundary

Add per-component on/off input toggles for every major visual element, audit and normalize directional color-coding across all SSR drawing types, fix any timeframe-specific hardcoding found during audit, and produce a manual validation checklist for 1M/5M/15M/1H and DST boundary testing. No new detection logic or new visual elements in this phase.

</domain>

<decisions>
## Implementation Decisions

### Toggle organization
- Use Pine Script `input.group` parameter to organize toggles into grouped sections:
  - `"● Key Levels"` — key levels (PDH/PDL/ONH/ONL/VWAP) toggle
  - `"● Session Zones"` — session background shading toggle
  - `"● Detection"` — separate toggles for: sweep markers, BOS lines+arrows, FVG boxes, OB boxes
  - `"● Panels"` — separate toggles for: HTF bias panel, SSR status panel
- Total: 8 individual toggles across 4 groups
- FVG and OB have **separate** toggles (one for each zone type)
- Sweeps and BOS have **separate** toggles (one for sweep markers, one for BOS drawings)

### Toggle-off behavior
- When a toggle is turned off, **prevent new drawing objects from being created** — do not iterate and delete existing pool objects
- Existing drawings from the current session stay visible until FIFO eviction naturally removes them
- Simplest implementation: gate each draw block with `if showXxx` before creating any drawing object

### Color audit scope
- FNDN-05 applies to **SSR directional elements only**:
  - Sweep markers, BOS lines + arrows, FVG boxes, OB boxes, confluence border highlights, SSR panel CONFIRMED/INVALID status cells
- Session bgcolors (silver, blue, teal, orange, purple, yellow) are **excluded** — they were set as Claude's discretion in Phase 1 and are contextual, not directional
- HTF bias table internals are **excluded** — their color logic (green/red/gray/amber cells) was explicitly decided in Phase 2

### Key level color convention
- Keep existing convention: **highs=green** (PDH, ONH), **lows=red** (PDL, ONL)
- Do NOT recode to bearish/bullish implication — the existing visual language is established and working

### Color configuration
- **No user color inputs** — hardcode green/red only
- Phase 6 is about consistency and toggles, not color themes
- Future color customization is explicitly out of scope for v1

### MTF validation approach
- Phase 6 **actively audits the code** for TF-specific hardcoding (e.g., any bar-count assumptions that assume 5M chart)
- Found TF-specific issues are **fixed in this phase**, not deferred
- Timeout logic (30-min BOS invalidation): **Claude decides the fix after code audit** — if wall-clock UNIX timestamp math is already used, document and verify; if bar-count math is found, replace with `timeframe.in_seconds()`-based calculation
- After code fixes, produce a **manual validation checklist** covering:
  - Load indicator on 1M, 5M, 15M, and 1H — confirm compiles, no runtime errors, visual elements render
  - Navigate to a DST change date (e.g., 2025-03-09 US spring forward, 2024-11-03 fall back) — confirm session zone times and level rollover are correct

### Claude's Discretion
- Exact Pine Script variable names for toggle inputs (e.g., `showKeyLevels`, `showSessionZones`, etc.)
- Whether to add a title/separator label above each input group (Pine Script supports section headers)
- Specific color values to normalize if any inconsistencies are found during audit (must remain in green/red family)

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `linePool`, `labelPool`, `boxPool`: all drawing objects created via these pools — toggle gates go at the draw-creation site before `array.push(pool, obj)`
- `inMiddayChop`, `isNewTradingDay`, `barstate.isconfirmed`, `barstate.islast`: established booleans — toggle gates compose with these (e.g., `if showSweeps and sweepFired`)
- `grayOutSweepLabel()`: mutation function for sweep label color — toggle-off should NOT gray out; it should simply not create new sweep labels

### Established Patterns
- All drawing creation: `if someCondition then line.new(...)` / `label.new(...)` / `box.new(...)` pattern — toggle gate is an additional `and showXxx` in the condition
- `var table` declared once, updated at `barstate.islast` — toggle for panels should wrap the entire `if barstate.islast` block for that table, OR hide via `table.delete()` on toggle-off
- `barstate.isconfirmed` guard required on all state updates — toggle gates do NOT bypass this; they only affect drawing creation, not state tracking

### Integration Points
- Toggle inputs should be declared at the top of the file, before drawing pool declarations — standard Pine Script convention
- Phase 5 CONTEXT.md explicitly noted: "Phase 6 will add toggle inputs — code should be structured to make toggling the SSR panel straightforward (one conditional block around table rendering)" — this is the expected integration pattern

</code_context>

<specifics>
## Specific Ideas

- 8 total toggles, 4 groups — the settings panel should feel organized, not overwhelming
- The grouped structure mirrors how a trader thinks: "turn off all the zone drawings" = uncheck FVG + OB under Detection
- DST validation checklist item: navigate to 2025-03-09 or 2024-11-03 on NQ1! 5M chart and verify session zone start times match expected ET windows

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 06-polish-and-toggles*
*Context gathered: 2026-03-22*
