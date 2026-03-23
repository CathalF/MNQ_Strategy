---
phase: 07-signal-layer
plan: 01
subsystem: ui
tags: [pine-script, signals, labels, fifo-pool, confluence]

# Dependency graph
requires:
  - phase: 05-confluence-and-ssr-status-panel
    provides: ssrConfStatus, zoneActive, zoneMidpoint, zoneSweepDirection, ssrConfluenceCount (local)
  - phase: 03-sweep-and-bos-detection
    provides: bosConfirmed gate, barstate.isconfirmed single-bar window
provides:
  - showSignals toggle (9th toggle, GRP_DETECT, "Signal Arrows")
  - signalLabelPool var array<label> cap=20, separate from labelPool
  - ssrConfluenceCount at script scope (promoted from local int)
  - buySignalBar / sellSignalBar script-scope bools reset each bar
  - Signal label creation block: fires once per confirmed SSR setup
affects: [08-strategy-backtest, Phase 7 Plan 02 alertcondition()]

# Tech tracking
tech-stack:
  added: []
  patterns:
    - Signal FIFO pool separate from shared labelPool to prevent eviction of sweep/BOS labels
    - Unconditional signal bool resets at script scope (before all if blocks) for exact-once alertcondition semantics
    - bosConfirmed + barstate.isconfirmed = single-bar window guarantees no signal re-fire

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "signalLabelPool is separate from labelPool (cap=20) — adding signals to shared pool causes FIFO eviction of sweep/BOS labels"
  - "buySignalBar/sellSignalBar reset unconditionally every bar at script scope — not inside barstate.isconfirmed — ensures alertcondition() in Plan 02 fires exactly once"
  - "isBuySignal = zoneSweepDirection == BEARISH (bearish sweep = price swept lows = bullish reversal expected) — direction logic follows SSR sweep-reversal pattern"
  - "Signal block placed after ssrConfStatus assignment, before bosConfirmed := false, inside if zoneActive — single-bar window with no re-fire risk"

patterns-established:
  - "Phase 7 signal pattern: script-scope bool flags reset every bar + bosConfirmed single-bar gate = exactly-once signal semantics"
  - "Signal label y-position: low - 0.5*atr(14) for buy, high + 0.5*atr(14) for sell — consistent ATR-scaled offset"

requirements-completed: [SIGNAL-01, SIGNAL-02, SIGNAL-03, SIGNAL-04]

# Metrics
duration: 2min
completed: 2026-03-23
---

# Phase 7 Plan 01: Signal Layer Summary

**SSR BUY/SELL arrow labels with FIFO pool, showSignals toggle, and promoted ssrConfluenceCount — signal fires exactly once per confirmed setup via bosConfirmed + barstate.isconfirmed single-bar window**

## Performance

- **Duration:** 2 min
- **Started:** 2026-03-23T00:14:53Z
- **Completed:** 2026-03-23T00:16:53Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments

- Added `showSignals` as the 9th toggle input (`GRP_DETECT`, label "Signal Arrows") controlling arrow label visibility
- Promoted `confluenceCount` from local-scope int to script-scope `ssrConfluenceCount` — accessible for label text and future alertcondition() calls
- Added `signalLabelPool` (separate `var array<label>`, cap=20) and `buySignalBar`/`sellSignalBar` script-scope bools with unconditional bar resets
- Added signal label creation block inside `if ssrConfStatus == "CONFIRMED"`: green `label.style_label_up` below bar for buy, red `label.style_label_down` above bar for sell, with "SSR BUY|SELL | XXXXX.XX | Conf:N" text format

## Task Commits

Each task was committed atomically:

1. **Task 1: Add showSignals toggle, signalLabelPool, and script-scope signal vars** - `45153b0` (feat)
2. **Task 2: Promote confluenceCount to ssrConfluenceCount and add signal label creation block** - `07b5c4e` (feat)

## Files Created/Modified

- `NQ_SSR_Indicator.pine` - Added showSignals toggle, signalLabelPool, ssrConfluenceCount, buySignalBar/sellSignalBar, signal label creation block

## Decisions Made

- Separate `signalLabelPool` from shared `labelPool` — signals added to shared pool would trigger FIFO eviction of sweep/BOS labels (STATE.md decision)
- Unconditional `buySignalBar := false` / `sellSignalBar := false` resets placed at script scope before `if barstate.isconfirmed` — guarantees exactly-once semantics for Plan 02 `alertcondition()`
- `isBuySignal = zoneSweepDirection == "BEARISH"`: bearish sweep (highs swept) precedes bullish reversal (BUY); bullish sweep (lows swept) precedes bearish reversal (SELL) — follows SSR pipeline directional logic
- Signal block inserted after `ssrConfStatus` assignment but before `bosConfirmed := false` reset — ensures single-bar execution window, no re-fire on subsequent bars

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None. Compile verification deferred to TradingView Pine Editor (no CLI compiler for Pine Script v6). All structural landmarks (confluenceCount references, bosConfirmed placement) verified via grep before and after edits.

## User Setup Required

**TradingView compile verification required.** After plan execution:
1. Copy `NQ_SSR_Indicator.pine` contents into TradingView Pine Editor
2. Click "Add to chart" — confirm green "Added to chart" banner (no red error)
3. Open indicator settings: confirm "Signal Arrows" toggle appears as 9th item in Detection group
4. Use Bar Replay on NQ1!/MNQ1! 5M chart, step to a bar where SSR panel shows CONFIRMED
5. Verify single green (buy) or red (sell) arrow label appears with text "SSR BUY | XXXXX.XX | Conf:N"
6. Toggle "Signal Arrows" off — labels disappear; toggle on — labels reappear

## Next Phase Readiness

- Signal layer complete; `buySignalBar` and `sellSignalBar` booleans are at script scope and ready for `alertcondition()` calls in Plan 07-02
- `ssrConfluenceCount` is at script scope for inclusion in alert messages
- Phase 8 (strategy backtest) can read `buySignalBar`/`sellSignalBar` for `strategy.entry()` calls

## Self-Check: PASSED

- NQ_SSR_Indicator.pine: FOUND
- .planning/phases/07-signal-layer/07-01-SUMMARY.md: FOUND
- Commit 45153b0 (Task 1): FOUND
- Commit 07b5c4e (Task 2): FOUND
- ssrConfluenceCount: 6 references in file (1 declaration, 1 reset, 3 increments, 1 comparison) — no orphan confluenceCount references remain

---
*Phase: 07-signal-layer*
*Completed: 2026-03-23*
