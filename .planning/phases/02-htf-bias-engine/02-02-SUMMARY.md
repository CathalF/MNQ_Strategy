---
phase: 02-htf-bias-engine
plan: 02
subsystem: indicator
tags: [pine-script, dashboard, table, bias, conflict-flag, barstate-islast]

# Dependency graph
requires:
  - phase: 02-htf-bias-engine
    plan: 01
    provides: bias4h, bos1h, vwapBias, voltRegime var strings from confirmed-bar state machines
provides:
  - overallBias composite string (BULLISH only when all three signals agree; MIXED otherwise)
  - conflictFlag bool (fires when bias4h and bos1h are both directional and disagree)
  - biasTable rendered at position.bottom_right with header + 5 data rows + conflict row
  - Human-verified Phase 2 visual checkpoint (all 7 checks approved)
affects:
  - 03-sweep-detection (reads bias4h/bos1h for directional gating)
  - 05-confluence (reads vwapBias for CONF-01)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - var table declared once outside barstate.islast, all table.cell() calls inside barstate.islast
    - Both branches of conflictFlag written to prevent ghost cells in row 6
    - Pre-computed color variables inside barstate.islast to avoid repeating ternary logic inline
    - overallBias ternary chain — MIXED is the fallback when neither all-BULLISH nor all-BEARISH is met

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "var table biasTable declared once at top level — prevents table recreation on every bar; all table.cell() calls gated inside barstate.islast"
  - "Both branches of conflictFlag written to row 6 — the else branch writes transparent empty cells to prevent ghost amber cells from lingering after conflict resolves"
  - "conflictFlag requires both signals to be non-NEUTRAL before firing — bias4h != NEUTRAL and bos1h != NEUTRAL and bias4h != bos1h — avoids spurious conflicts when data is absent"
  - "bgAmber = color.new(color.orange, 68) matches Phase 1 Midday Chop shading color exactly as locked in CONTEXT.md"

patterns-established:
  - "Table ghost-cell prevention: always write both if/else branches for conditional rows"
  - "Color pre-computation: compute all bgcolor values as named color variables before table.cell() calls for readability"
  - "Overall composite: strictest-consensus pattern — BULLISH only when all contributing signals agree BULLISH"

requirements-completed: [BIAS-04, BIAS-05, VOLT-03]

# Metrics
duration: ~15min (includes human visual checkpoint)
completed: 2026-03-16
---

# Phase 2 Plan 2: HTF Bias Dashboard Summary

**Bottom-right dashboard table rendering 5 bias rows (Overall / 4H Bias / 1H BOS / VWAP / Volatility) with color-coded cells, an amber CONFLICT row when 4H and 1H BOS disagree, and human-verified on NQ1! with all 7 visual checks approved.**

## Performance

- **Duration:** ~15 min (includes human visual checkpoint wait)
- **Started:** 2026-03-16T09:17:11Z
- **Completed:** 2026-03-16
- **Tasks:** 3 (2 auto + 1 human-verify checkpoint)
- **Files modified:** 1

## Accomplishments

- Implemented overallBias composite: BULLISH only when bias4h + bos1h + vwapBias all equal BULLISH; BEARISH only when all three agree BEARISH; MIXED for any disagreement
- Implemented conflictFlag: fires only when both bias4h and bos1h are directional (non-NEUTRAL) and disagree — avoids spurious conflict on insufficient data
- Rendered biasTable at position.bottom_right with 2 columns, 7 rows — header + 5 data rows + conflict row — using var declaration and barstate.islast pattern
- Applied ghost-cell prevention: both branches of conflictFlag write to row 6 (amber when true, transparent when false)
- Human visual checkpoint approved: all 7 checks passed including conflict row behavior, no repainting, and Phase 1 visuals intact

## Task Commits

Each task was committed atomically:

1. **Task 1: Overall bias composite and conflict flag** - `9a8c568` (feat)
2. **Task 2: Dashboard table rendering with all rows and conflict row** - `a58964d` (feat)
3. **Task 3: Checkpoint — visual verification** - no code commit (human gate, approved)

## Files Created/Modified

- `NQ_SSR_Indicator.pine` — BIAS DASHBOARD section appended: overallBias/conflictFlag logic + biasTable declaration + all table.cell() rendering inside barstate.islast

## Decisions Made

- `var table biasTable` declared once outside any conditional block — Pine Script v6 requires var for objects that should not be recreated every bar. All `table.cell()` calls are inside `if barstate.islast` to update only on the last chart bar.
- Both branches of `conflictFlag` write to row 6. The else branch uses `color.new(color.black, 100)` (fully transparent) to clear cells. Omitting the else branch would leave amber cells visible after conflict resolves — a "ghost cell" pitfall documented in the phase research.
- `conflictFlag` condition: `bias4h != "NEUTRAL" and bos1h != "NEUTRAL" and bias4h != bos1h`. This ensures conflict only fires when both signals have a directional opinion and they disagree. A NEUTRAL signal means no confirmed structure, not a conflicting one.
- `bgAmber = color.new(color.orange, 68)` exactly matches the Midday Chop session shading color established in Phase 1, Plan 03 — locked in CONTEXT.md.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- Complete Phase 2 bias dashboard is live and human-verified on NQ1!
- All eight Phase 2 requirements confirmed: BIAS-01 through BIAS-05, VOLT-01 through VOLT-03
- Phase 3 sweep detection can read `bias4h` and `bos1h` directly for directional gating
- Phase 5 confluence can read `vwapBias` for CONF-01
- No blockers for Phase 3

## Self-Check: PASSED

- FOUND commit 9a8c568 (Task 1: overall bias composite and conflict flag)
- FOUND commit a58964d (Task 2: dashboard table rendering with all rows and conflict row)
- FOUND: NQ_SSR_Indicator.pine
- FOUND: .planning/phases/02-htf-bias-engine/02-02-SUMMARY.md

---
*Phase: 02-htf-bias-engine*
*Completed: 2026-03-16*
