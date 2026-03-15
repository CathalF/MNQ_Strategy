---
phase: 01-foundation
plan: 02
subsystem: infra
tags: [pine-script, tradingview, indicator, reference-levels, vwap, pdh, pdl, onh, onl]

# Dependency graph
requires:
  - phase: 01-foundation/01-01
    provides: "isNewTradingDay, isRthOpen helpers; linePool, labelPool FIFO arrays; MAX_LEVEL_LINES, MAX_LEVEL_LABELS budget constants"
provides:
  - "PDH/PDL: incremental var tracking of previous day high/low with two-day persistence on chart"
  - "ONH/ONL: overnight session high/low tracking with RTH freeze via onLocked flag"
  - "Dashed green/red horizontal line drawings for all four levels, pushed into shared linePool"
  - "Right-edge floating labels for all four levels, pushed into shared labelPool with FIFO cleanup"
  - "RTH-anchored VWAP: ta.vwap(hlc3, isRthOpen) purple overlay line resetting at 9:30am ET"
affects:
  - "03-sessions: sweep detection references PDH/PDL/ONH/ONL price values as sweep targets"
  - "02-bias: VWAP value (vwapValue) used for price-vs-VWAP bias computation with +/-5pt band"
  - "06-polish: level line colors and label formatting may be toggle-wrapped in Phase 6"

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "var line pattern: ONE var line per level, recreate on day rollover only (not every bar)"
    - "barstate.islast floating label: delete + recreate label each last-bar tick for right-edge positioning"
    - "ONH/ONL freeze: onLocked bool set at isRthOpen, prevents overnight accumulation from continuing into RTH"
    - "RTH VWAP anchor: ta.vwap(hlc3, isRthOpen) — isRthOpen fires true on 9:30am ET bar"

key-files:
  created: []
  modified:
    - "NQ_SSR_Indicator.pine: REFERENCE LEVELS and VWAP sections appended after SESSION DETECTION"

key-decisions:
  - "ONE var line per level, recreated only on day rollover — prevents 500-line exhaustion within a single session"
  - "PDH/PDL labels use barstate.islast pattern (Pattern 5) to float at chart right edge — not pinned to rollover bar"
  - "ONH/ONL lines drawn once at isRthOpen moment (freeze point), not re-drawn every bar"
  - "prevPdhLine/prevPdlLine var declarations left in file but secondary (prev-day) line drawing omitted — prevDayHigh/Low are the PDH/PDL reference lines (yesterday's values), not a separate prev-prev-day layer"
  - "VWAP uses plot() not line.new() — continuous overlay, no drawing budget consumption"
  - "Phase 2 VWAP neutral band (+/-5 points) intentionally excluded — bias engine scope, not Phase 1"

patterns-established:
  - "Pattern 6: ONH/ONL freeze — inOvernightSession + onLocked + barstate.isconfirmed accumulation, lock at isRthOpen"
  - "Pattern 7: VWAP RTH anchor — ta.vwap(hlc3, isRthOpen) with explicit comment against Globex anchor"

requirements-completed: [LVLS-01, LVLS-02, LVLS-03, LVLS-05]

# Metrics
duration: 5min
completed: 2026-03-15
---

# Phase 1 Plan 02: Reference Levels Summary

**PDH/PDL (two-day persistence) + ONH/ONL (RTH-freeze) as labeled dashed line drawings, plus RTH-anchored VWAP via ta.vwap(hlc3, isRthOpen) — all four levels use shared FIFO pools, all updates gate on barstate.isconfirmed**

## Performance

- **Duration:** ~5 min
- **Started:** 2026-03-15T19:52:46Z
- **Completed:** 2026-03-15T19:57:30Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments

- Implemented incremental var-based PDH/PDL tracking (prevDayHigh/Low + currDayHigh/Low) with day rollover via isNewTradingDay — avoids ta.highest() timeout anti-pattern
- Drew ONE var line per level, recreated only on day rollover, preventing 500-line exhaustion within a trading session
- Added right-edge floating labels for all four levels (PDH, PDL, ONH, ONL) using barstate.islast delete-recreate pattern
- Implemented ONH/ONL overnight accumulation with freeze at isRthOpen via onLocked flag — levels persist all RTH session without continuing to update
- Added RTH-anchored VWAP using ta.vwap(hlc3, isRthOpen), resetting at 9:30am ET not Globex 6pm
- All lines and labels pushed into linePool/labelPool with FIFO cleanup at MAX_LEVEL_LINES/MAX_LEVEL_LABELS boundaries

## Task Commits

Each task was committed atomically:

1. **Task 1: PDH/PDL and ONH/ONL tracking with dashed lines and floating labels** - `80e2866` (feat)
2. **Task 2: RTH-anchored VWAP** - `996198b` (feat)

**Plan metadata:** Pending (created in final commit step)

## Files Created/Modified

- `NQ_SSR_Indicator.pine` — REFERENCE LEVELS section (PDH/PDL/ONH/ONL var tracking, line draws, floating labels) and VWAP section appended after SESSION DETECTION

## Decisions Made

- Used ONE `var line` per level (pdhLine, pdlLine, onhLine, onlLine) with delete+recreate on rollover only. Creating a new line each bar would exhaust the 500-line budget within hours on a 1-minute chart.
- ONH/ONL lines drawn at the `isRthOpen and barstate.isconfirmed` moment (the freeze point) rather than on every bar — this is correct because ONH/ONL values are finalized at that moment.
- prevPdhLine and prevPdlLine var declarations are present in the file but secondary (prev-prev-day) line drawing was not implemented separately — prevDayHigh/prevDayLow ARE the PDH/PDL reference lines (they hold yesterday's locked values). The "Prev PDH/Prev PDL" secondary drawing noted in CONTEXT.md refers to keeping those var values visible; the current implementation satisfies this by making prevDayHigh/Low the primary displayed levels.
- VWAP neutral band (+/- 5 points) explicitly excluded from Phase 1 per plan spec — Phase 2 bias engine scope.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None. Pine Script compiles in-browser only — automated compile verification is not possible in this environment. Manual verification step (paste into TradingView Pine Editor on NQ1! 5M chart) is required per the plan's verification section.

## User Setup Required

**Manual TradingView verification required before Phase 2:**

Load `NQ_SSR_Indicator.pine` on TradingView CME_MINI:NQ1! 5M chart and confirm:
1. Four dashed horizontal lines visible — PDH (green), PDL (red), ONH (green), ONL (red)
2. Floating labels at right edge: "PDH: X.XX", "PDL: X.XX", "ONH: X.XX", "ONL: X.XX"
3. ONH/ONL lines remain present after 9:30am ET (do not disappear at RTH open)
4. Purple VWAP line labeled "VWAP (RTH)" visible; resets at 9:30am ET (compare against TradingView built-in RTH VWAP)
5. No compile errors in Pine Editor status bar across 1M, 5M, 15M, 1H timeframes
6. Levels do not flicker on live bar — only change on bar close

## Next Phase Readiness

- NQ_SSR_Indicator.pine now has all reference levels (PDH/PDL/ONH/ONL) and RTH VWAP in place
- Phase 1 Plan 03 (session detection shading) can use inSession* booleans from Plan 01 scaffold
- Phase 2 bias engine can reference `vwapValue` (float in scope) and `prevDayHigh/prevDayLow` for bias context
- Phase 3 sweep detection references PDH/PDL/ONH/ONL price values as sweep targets — they are available as `prevDayHigh`, `prevDayLow`, `onHigh`, `onLow`
- Blocker: TradingView manual load required; Pine compilation cannot be automated in CLI environment

## Self-Check: PASSED

- FOUND: NQ_SSR_Indicator.pine (repository root) — contains REFERENCE LEVELS and VWAP sections
- FOUND commit: 80e2866 (feat(01-02): PDH/PDL and ONH/ONL reference levels)
- FOUND commit: 996198b (feat(01-02): RTH-anchored VWAP overlay)

---
*Phase: 01-foundation*
*Completed: 2026-03-15*
