---
phase: 03-sweep-and-bos-detection
plan: 01
subsystem: detection
tags: [pine-script, sweep-detection, liquidity, mtf, pivots, session-tracking]

# Dependency graph
requires:
  - phase: 02-htf-bias-engine
    provides: inMiddayChop gate, prevDayHigh/prevDayLow, onHigh/onLow, session start booleans, isNewTradingDay
  - phase: 01-foundation
    provides: linePool/labelPool/boxPool FIFO arrays, MAX_LEVEL_LABELS constant, barstate.isconfirmed pattern
provides:
  - sweepActive, sweepDirection, sweepExtremePrice, sweepCandleBar, sweepTimeMs state variables for Plan 02 BOS detection
  - sweepLabelId stored label reference for gray-out mutation
  - bos5mSwingHigh/Low, bos15mSwingHigh/Low confirmed pivot levels for BOS targets
  - sessionHigh/sessionLow running session tracker with [1] offset for sweep targets
  - p5m_ph/p5m_pl, p15m_ph/p15m_pl MTF pivot security calls
affects:
  - 03-02-bos-detection (consumes sweepActive, sweepDirection, sweepCandleBar)
  - 04-fvg-ob-identification (consumes sweepActive for zone gating)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - PIVOT_BARS=3 named constant for tunable pivot sensitivity across 5M and 15M timeframes
    - pendingSweep/pendingBars two-stage state machine pattern for confirming wick reversals
    - keyLevelTriggered bool flag for same-bar priority ordering without nested if-else chains
    - grayOutSweepLabel() helper function with label.set_color() mutation instead of delete/recreate

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "PIVOT_BARS=3 constant shared across 5M and 15M security calls for consistent swing sensitivity — tune after visual validation"
  - "sessionHigh[1]/sessionLow[1] used as sweep targets (not [0]) to prevent false sweep read on same bar new high/low forms"
  - "keyLevelTriggered bool pattern for priority ordering — sequential if-not-triggered checks without nested structure"
  - "grayOutSweepLabel() mutates label color instead of deleting — preserves historical bar position for replay review"
  - "Pending window expires at pendingBars >= 3 (not > 3) — 3-bar maximum reversal window as specified in SWEP-02"

patterns-established:
  - "Two-stage detection pattern: wick-through sets PENDING, close-back-through confirms ACTIVE"
  - "Label mutation for invalidation: label.set_color() gray-out preserves chart history vs label.delete()"
  - "MTF pivot var tracking: p5m_ph/p15m_ph from security(), updated to bos*SwingHigh/Low inside barstate.isconfirmed"

requirements-completed: [SWEP-01, SWEP-02, SWEP-03, SWEP-04]

# Metrics
duration: 2min
completed: 2026-03-16
---

# Phase 3 Plan 01: Sweep Detection Summary

**IDLE-to-PENDING-to-ACTIVE sweep state machine detecting wick-through-level reversals at 8 level types (PDH/PDL/ONH/ONL/Sess Hi/Sess Lo/5M SW/15M SW) with direction-coded labels and gray-out invalidation**

## Performance

- **Duration:** 2 min
- **Started:** 2026-03-16T13:54:02Z
- **Completed:** 2026-03-16T13:56:00Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Added 5M and 15M request.security() pivot calls with PIVOT_BARS=3 constant, populating bos5mSwingHigh/Low and bos15mSwingHigh/Low for BOS targets in Plan 02
- Added sessionHigh/sessionLow running tracker resetting at each session boundary, using [1] offset as sweep targets to prevent false reads
- Implemented full IDLE-PENDING-ACTIVE sweep state machine: wick-through sets PENDING, 1-3 candle close-back-through confirms ACTIVE with direction-coded sweep label drawn at wick extreme
- Key-level priority ordering (PDH/PDL/ONH/ONL/Sess Hi/Sess Lo before swing points) via keyLevelTriggered flag; Midday Chop gate applied to all new candidate detection; day rollover resets all state

## Task Commits

Each task was committed atomically:

1. **Task 1: Add 5M and 15M pivot security calls, session high/low tracker** - `7ed88a9` (feat)
2. **Task 2: Sweep state machine, detection logic, and label drawing** - `df96478` (feat)

**Plan metadata:** _(see final docs commit)_

## Files Created/Modified
- `NQ_SSR_Indicator.pine` - Added MTF pivot security calls, session tracker, 5M/15M swing state, and full sweep detection state machine with label drawing

## Decisions Made
- PIVOT_BARS=3 constant shared across both 5M and 15M security calls for consistent swing sensitivity; tunable after visual validation on NQ1! 5M
- sessionHigh[1]/sessionLow[1] used as sweep targets (not [0]) — same-bar value would cause false sweep read when new session high/low forms
- keyLevelTriggered bool flag for priority ordering across sequential if-not-triggered checks — avoids deeply nested else-if structure
- grayOutSweepLabel() mutates label color/textcolor to gray instead of deleting — preserves historical marker position for replay and review

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None. Pine Script has no CLI compile command so compile verification requires manual paste into TradingView editor. Code follows all established patterns (barstate.isconfirmed gating, FIFO pool push, lookahead_off).

## User Setup Required

**Pine Script compile verification required before Plan 02 execution.**
1. Open TradingView, navigate to NQ1! 5M chart
2. Open Pine Script editor, paste full contents of NQ_SSR_Indicator.pine
3. Confirm "Script loaded successfully" with zero compile errors
4. Visual check: if any PDH/PDL/ONH/ONL was swept in visible history, red/green arrow labels with level name + lightning bolt should appear at wick extreme of confirmation candle

## Next Phase Readiness

- Plan 02 (BOS detection) can proceed: sweepActive, sweepDirection, sweepExtremePrice, sweepCandleBar, sweepTimeMs are all populated and correctly typed for consumption
- bos5mSwingHigh/Low and bos15mSwingHigh/Low available as BOS swing targets
- MAX_LEVEL_LINES and MAX_LEVEL_LABELS constants should be raised to 30/35 as noted in Plan context (deferred to Plan 02 per plan spec)

---
*Phase: 03-sweep-and-bos-detection*
*Completed: 2026-03-16*
