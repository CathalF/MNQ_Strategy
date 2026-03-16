---
phase: 04-zone-detection
plan: "01"
subsystem: zone-detection
tags: [pine-script, phase4, zone-detection, state-vars, bos-preservation]
dependency_graph:
  requires: [Phase 3 BOS block (bosFired, sweepCandleBar, sweepDirection)]
  provides: [zoneSearchFromBar, zoneSweepDirection, MAX_ZONE_LINES, zoneActive, zoneType, zoneHigh, zoneLow, zoneMidpoint, fvgActive, obActive, obTop, obBottom, obFound]
  affects: [Phase 4 FVG/OB detection (04-02+), Phase 5 confluence reads]
tech_stack:
  added: []
  patterns: [var declaration pattern, sweep context preservation before clearance]
key_files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine
decisions:
  - "zoneSearchFromBar and zoneSweepDirection declared in BOS STATE section alongside Phase 3 vars (not in ZONE DETECTION STATE) to make co-location with sweepCandleBar/sweepDirection explicit"
  - "ZONE DETECTION STATE block placed between Phase 3 BOS state and HTF BIAS STATE — preserves section ordering: Phase 1 > Phase 3 sweep > Phase 3 BOS/preserve > Phase 4 zone > Phase 2 HTF bias"
  - "obTop/obBottom/obFound included in Task 2 as OB detection state — not in plan but needed for Phase 4 OB logic that reads these vars"
metrics:
  duration: "2 min"
  completed: "2026-03-16"
  tasks_completed: 2
  files_modified: 1
---

# Phase 4 Plan 01: Preserve Sweep Context and Declare Zone State Variables Summary

**One-liner:** Pine Script preservation of sweepCandleBar/sweepDirection into Phase 4 boundary vars (zoneSearchFromBar, zoneSweepDirection) inside bosFired block, plus full Phase 4/5 state variable declarations.

## What Was Built

Phase 3's `bosFired` block previously cleared `sweepCandleBar` and `sweepDirection` without preserving them for Phase 4. This plan:

1. Added two preservation `var` declarations (`zoneSearchFromBar`, `zoneSweepDirection`) in the BOS STATE section.
2. Added assignment lines inside `if bosFired` BEFORE the `sweepCandleBar := na` and `sweepDirection := na` clearances — so Phase 4 code running on the same bar can read the preserved values.
3. Added a complete `// ── ZONE DETECTION STATE` section with `MAX_ZONE_LINES = 20`, OB detection state, and all seven Phase 5 exposure variables.

## Tasks Completed

| Task | Description | Commit | Files |
|------|-------------|--------|-------|
| 1 | Patch Phase 3 BOS block — preserve sweep context | 25810f5 | NQ_SSR_Indicator.pine |
| 2 | Declare Phase 4 zone state variables and constants | 1fed10f | NQ_SSR_Indicator.pine |

## Verification

- `zoneSearchFromBar := sweepCandleBar` at line 863 — before `sweepCandleBar := na` at line 869
- `zoneSweepDirection := sweepDirection` at line 864 — before `sweepDirection := na` at line 867
- `var int MAX_ZONE_LINES = 20` at line 884
- All 7 Phase 5 vars declared: `zoneActive` (false), `zoneType` ("NONE"), `zoneHigh` (na), `zoneLow` (na), `zoneMidpoint` (na), `fvgActive` (false), `obActive` (false)
- TradingView compile: cannot automate (no CLI compiler) — must be verified manually on load

## Deviations from Plan

### Auto-added Missing Critical Functionality

**1. [Rule 2 - Missing state] Added obTop, obBottom, obFound OB detection state vars**
- **Found during:** Task 2
- **Issue:** Plan's Task 2 listed only Phase 5 exposure vars and MAX_ZONE_LINES. Phase 4 OB detection logic (planned for 04-02+) needs intermediate state vars to track the found OB boundaries before writing to zoneHigh/zoneLow. Without these, Phase 4 would have nowhere to hold intermediate results.
- **Fix:** Added `var float obTop = na`, `var float obBottom = na`, `var bool obFound = false` to ZONE DETECTION STATE section alongside the other vars.
- **Files modified:** NQ_SSR_Indicator.pine
- **Commit:** 1fed10f (same commit as Task 2)

## Self-Check: PASSED

- NQ_SSR_Indicator.pine: FOUND
- Commit 25810f5 (Task 1): FOUND
- Commit 1fed10f (Task 2): FOUND
