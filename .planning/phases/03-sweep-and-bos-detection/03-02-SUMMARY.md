---
phase: 03-sweep-and-bos-detection
plan: 02
subsystem: detection
tags: [pine-script, bos-detection, sweep-state-machine, timeout, drawing-pools, mtf]

# Dependency graph
requires:
  - phase: 03-sweep-and-bos-detection plan 01
    provides: sweepActive, sweepDirection, sweepTimeMs, bos5mSwingHigh/Low, grayOutSweepLabel(), labelPool/linePool arrays
  - phase: 01-foundation
    provides: linePool/labelPool FIFO arrays, barstate.isconfirmed pattern
provides:
  - bosConfirmed single-bar pulse variable for Phase 4 consumption
  - bosPrice (swing point price that was broken) for Phase 4/5 Fibonacci
  - bosBar (bar_index of BOS candle) for Phase 4 zone range
  - BOS horizontal line drawings at broken swing price (extend.right, green/red)
  - BOS arrow labels (BOS ↑ / BOS ↓) at BOS confirmation candle
  - 30-minute wall-clock sweep auto-invalidation with gray-out
  - Raised drawing pool caps (MAX_LEVEL_LINES=30, MAX_LEVEL_LABELS=35, MAX_BOS_LINES=20)
affects:
  - 04-fvg-ob-identification (consumes bosConfirmed, bosPrice, bosBar for zone detection)
  - 05-fib-confluence (consumes bosPrice for Fibonacci swing high/low)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - "bosConfirmed single-bar pulse pattern: reset at new sweep cycle start, fires true on BOS bar only"
    - "Timeout-before-detection ordering: timedOut check precedes BOS check so simultaneous BOS+timeout resolves as BOS"
    - "MAX_BOS_LINES separate cap within shared linePool — separate budget for BOS vs reference levels"
    - "bosFired local bool guards the second BOS direction check (prevents double-fire on same bar)"

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "bosConfirmed resets at new sweep cycle start (not immediately after BOS fires) — Phase 4 needs to read true on BOS bar before reset"
  - "Timeout check runs BEFORE BOS detection — a simultaneous timeout+BOS bar resolves as BOS (timeout is a fallback, not override)"
  - "BOS line uses MAX_BOS_LINES (20) FIFO cap not MAX_LEVEL_LINES (30) — separate budget prevents reference level eviction"
  - "sweepLabelId NOT reset on BOS — Phase 4 may reference sweep label position; reset deferred to next sweep cycle"
  - "BOS text uses direct Unicode arrows (↑ ↓) in string literals — Pine Script does not support \\u escape sequences"

patterns-established:
  - "Phase output variable pattern: var bool bosConfirmed + var float bosPrice + var int bosBar as downstream state triple"
  - "Day rollover extends to BOS state: bosConfirmed/bosPrice/bosBar reset inside isNewTradingDay block alongside sweep resets"

requirements-completed: [BOS-01, BOS-02, BOS-03, BOS-04]

# Metrics
duration: 3min
completed: 2026-03-16
---

# Phase 3 Plan 02: BOS Detection Summary

**Close-only BOS detection with 30-min wall-clock timeout, direction-coded horizontal lines and arrow labels, raised drawing pool caps, and Phase 4 state variable exports (bosConfirmed/bosPrice/bosBar)**

## Performance

- **Duration:** 3 min
- **Started:** 2026-03-16T13:59:33Z
- **Completed:** 2026-03-16T14:02:00Z
- **Tasks:** 2 of 3 auto tasks complete (Task 3 = human-verify checkpoint, pending approval)
- **Files modified:** 1

## Accomplishments
- Raised drawing pool caps from 10/10 to 30/35 and added MAX_BOS_LINES=20 constant — Phase 1/2 reference levels are now protected from BOS drawing eviction
- Added bosConfirmed/bosPrice/bosBar state variable triple — Phase 4 can read these on the exact bar BOS fires
- Implemented full BOS detection block: close-only trigger (not wick), correct direction inversion (bearish sweep → bullish BOS, bullish sweep → bearish BOS), 30-min wall-clock timeout via (time - sweepTimeMs) >= 1_800_000, gray-out on timeout
- BOS drawings: horizontal line at broken swing price with extend.right pushed into linePool; arrow label (BOS ↑ / BOS ↓) at BOS candle pushed into labelPool; both FIFO-capped
- Day rollover block extended to reset bosConfirmed/bosPrice/bosBar alongside sweep state

## Task Commits

Each task was committed atomically:

1. **Task 1: Raise drawing pool caps and add BOS state variables** - `56d79bf` (feat)
2. **Task 2: BOS detection logic, 30-min timeout, and BOS drawings** - `226c877` (feat)
3. **Task 3: Phase 3 visual checkpoint** - pending human approval

**Plan metadata:** _(see final docs commit)_

## Files Created/Modified
- `NQ_SSR_Indicator.pine` - Added raised pool caps, MAX_BOS_LINES constant, BOS state vars, BOS detection block with timeout, BOS line/label drawing, day rollover BOS reset

## Decisions Made
- bosConfirmed pulse reset deferred to new sweep cycle start (not immediately after BOS fires) so Phase 4 reads true on the BOS confirmation bar before the next sweep resets it
- Timeout check ordered before BOS detection: a bar where both timeout fires and close crosses swing resolves as BOS (timeout is a time-elapsed fallback, not a hard cancel)
- MAX_BOS_LINES (20) used as FIFO cap for BOS lines rather than MAX_LEVEL_LINES (30) — keeps BOS drawing budget separate from reference level budget to prevent eviction
- sweepLabelId not reset on BOS fire — Phase 4 may use the sweep label position; deferred reset to next sweep cycle start
- Unicode arrows ↑ ↓ embedded directly in Pine Script string literals (not \\u escape sequences which Pine does not support)

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None. Pine Script has no CLI compile command — compile verification requires manual paste into TradingView editor. All code follows established patterns (barstate.isconfirmed gating, FIFO pool push, lookahead_off).

## User Setup Required

**Phase 3 visual checkpoint required before Phase 4.**

1. Open TradingView, navigate to NQ1! 5M chart
2. Open Pine Script editor, paste full contents of `NQ_SSR_Indicator.pine`
3. Confirm "Script loaded successfully" — zero errors or warnings

**Visual checks (12 items from Task 3):**
4. Sweep markers: arrow labels at wick extremes, direction-coded green/red, level-named text
5. BOS trigger: fires on CLOSE beyond swing point, not on wick — find a wick-only penetration with no BOS label
6. BOS drawings: horizontal line at broken swing price with extend.right, arrow label at BOS candle
7. Timeout: 30-min-elapsed sweep labels appear in gray; state resets cleanly
8. No retroactive changes: replay confirms labels stay anchored to original bars
9. No regression: Phase 1/2 reference lines and bias dashboard still visible and unaffected
10. BOS color matches direction: green for bullish BOS, red for bearish BOS
11. No sweep labels during 11:00-13:30 ET Midday Chop window
12. Replay: advance through at least one sweep→BOS and one sweep→timeout sequence

**Resume signal:** Type "approved" when all 12 checks pass.

## Next Phase Readiness

- Pending: Phase 3 human visual checkpoint (Task 3) — user must load indicator on NQ1! 5M and confirm 12 visual checks
- Once approved: Phase 4 (FVG/OB identification) can proceed — bosConfirmed, bosPrice, bosBar are all populated and correctly typed
- bos5mSwingHigh/Low available as BOS swing targets (from Plan 01)
- Drawing pools have headroom: 30 lines, 35 labels, 200 boxes (all well under 500 limit)

---
*Phase: 03-sweep-and-bos-detection*
*Completed: 2026-03-16*
