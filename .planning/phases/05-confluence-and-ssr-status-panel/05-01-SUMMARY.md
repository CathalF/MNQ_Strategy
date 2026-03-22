---
phase: 05-confluence-and-ssr-status-panel
plan: 01
subsystem: pine-script
tags: [pine-script, confluence, fibonacci, vwap, mtf, order-block, fvg, ssr-pipeline]

# Dependency graph
requires:
  - phase: 04-zone-detection
    provides: bosConfirmed bar gate, zoneActive/zoneHigh/zoneLow/zoneMidpoint/zoneSweepDirection, FVG/OB draw blocks with boxPool, bosPrice var
  - phase: 03-sweep-and-bos-detection
    provides: sweepExtremePrice, sweepCandleBar, sweepDirection, bosFired block, 30-min timeout block
  - phase: 01-foundation
    provides: vwapValue (ta.vwap RTH anchor), request.security 1H tuple stub
provides:
  - Confluence scoring logic CONF-01 through CONF-04 in NQ_SSR_Indicator.pine
  - htf1h_open (8th element added to 1H MTF tuple)
  - fibSweepExtreme preservation var (sweep wick price available post-BOS)
  - lastFvgBox and lastObBox box reference vars for border mutation
  - CONF-01: VWAP proximity check (5 pt threshold)
  - CONF-02: Fibonacci 50-79% retracement band overlap
  - CONF-03: 1H order block overlap (10-bar lookback)
  - CONF-04: setupValid gate (confluenceCount >= 1) with white thick border mutation
  - Four ssrSweepStatus/ssrBosStatus/ssrZoneStatus/ssrConfStatus state tracking vars
affects:
  - 05-02-PLAN (SSR status panel — reads ssrSweepStatus/ssrBosStatus/ssrZoneStatus/ssrConfStatus)
  - Future phases reading confluenceCount or box border state

# Tech tracking
tech-stack:
  added: []
  patterns:
    - Preservation-before-clear: assign fibSweepExtreme := sweepExtremePrice before sweepExtremePrice := na in BOS block
    - Box-reference tracking: var box lastFvgBox/lastObBox set at draw time for post-hoc mutation
    - Confluence scoring inside bosConfirmed gate before bosConfirmed := false reset
    - SSR pipeline state machine: PENDING -> ACTIVE (sweep) -> CONFIRMED/INVALID at each phase gate

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "fibSweepExtreme assigned before sweepExtremePrice := na in Phase 3 pre-clear block — ensures Fib leg is always available on bosConfirmed bar"
  - "lastFvgBox only tracks fvgCount == 0 (first FVG found) — ensures primary zone used for border mutation, not last in batch"
  - "Confluence scoring placed inside bosConfirmed gate, after zoneActive is set, before bosConfirmed := false — single-bar atomic execution"
  - "ssrSweepStatus := ACTIVE (not PENDING) on new sweep confirmation — differentiates active pipeline from idle"
  - "CONF-02 uses fibSweepExtreme (sweep wick) to bosPrice (broken swing) as Fib leg — sweep extreme to BOS level is the full retracement range"
  - "CONF-03 uses zoneSweepDirection to determine which color 1H candle qualifies as opposing OB — bearish sweep looks for bearish 1H candle"

patterns-established:
  - "State machine resets: each pipeline gate (sweep start, timeout, zone result, confluence result) updates all four SSR status strings atomically"
  - "Box mutation via stored reference: draw-time var box vars (lastFvgBox/lastObBox) enable post-hoc border mutation without box search"

requirements-completed: [CONF-01, CONF-02, CONF-03, CONF-04]

# Metrics
duration: 3min
completed: 2026-03-22
---

# Phase 5 Plan 01: Confluence Scoring Summary

**CONF-01/02/03/04 confluence scoring with VWAP proximity, Fib 50-79% overlap, 1H OB overlap, and white border mutation on valid NQ SSR zones**

## Performance

- **Duration:** ~3 min
- **Started:** 2026-03-22T18:15:47Z
- **Completed:** 2026-03-22T18:18:39Z
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments

- Expanded 1H MTF tuple from 7 to 8 elements (added `htf1h_open`) enabling 1H candle direction for CONF-03
- Added `fibSweepExtreme` preservation var assigned before `sweepExtremePrice` is cleared — Fib leg anchor always available on BOS bar
- Added `lastFvgBox` and `lastObBox` box reference vars, wired at draw time in Phase 4 blocks for efficient post-hoc border mutation
- Full confluence scoring block (CONF-01/02/03/04) runs atomically inside `bosConfirmed` gate: VWAP proximity, Fibonacci 50-79%, and 1H OB overlap tallied into 0-3 confluenceCount; white border + width 2 applied when confluenceCount >= 1
- Four SSR pipeline state strings updated on all paths: sweep start, BOS timeout, zone found/invalid, and confluence pass/fail

## Task Commits

Each task was committed atomically:

1. **Task 1: MTF pre-work — expand 1H tuple, declare fibSweepExtreme, add preservation assignment** - `c2a7687` (feat)
2. **Task 2: Box reference vars and confluence state — declare lastFvgBox, lastObBox, SSR state strings; wire box tracking** - `9006ec1` (feat)
3. **Task 3: Confluence scoring block — CONF-01/02/03/04 logic, box border mutation, SSR state var updates** - `dc877a4` (feat)

## Files Created/Modified

- `NQ_SSR_Indicator.pine` — All three tasks: MTF tuple expansion, state vars, scoring block, and resets

## Key Line Numbers After Edits

| Element | Line | Description |
|---------|------|-------------|
| 1H tuple LHS | 45 | `htf1h_open` added as 4th element |
| 1H tuple literal | 47 | `open` added as 4th element inside security() |
| `fibSweepExtreme := sweepExtremePrice` | 874 | In BOS pre-clear block, before sweepExtremePrice := na |
| `var float fibSweepExtreme` | 900 | Declaration in ZONE DETECTION STATE block |
| `var box lastFvgBox` | 892 | Declaration |
| `var box lastObBox` | 893 | Declaration |
| CONFLUENCE STATE block | 905-914 | Four ssrSweep/Bos/Zone/Conf status strings |
| `lastFvgBox := fvgBox` | 982 | In FVG draw block, guarded by `fvgCount == 0` |
| `lastObBox := obBox` | 1061 | In OB draw block |
| SSR reset (new sweep) | 602 | `ssrSweepStatus := "ACTIVE"` + three PENDING resets |
| SSR reset (timeout) | ~805 | All four SSR vars to PENDING |
| SSR reset (no zone) | ~1092 | ssrZoneStatus/ssrConfStatus to INVALID |
| CONFLUENCE SCORING block | ~1145-1210 | CONF-01/02/03, confluenceCount, border mutation |

## Decisions Made

- `fibSweepExtreme` assigned before `sweepExtremePrice := na` in the BOS block — ensures the sweep wick price is always available for Fib leg calculation on the bosConfirmed bar, regardless of subsequent state clearing.
- `lastFvgBox` guarded by `fvgCount == 0` check — the FVG scan can produce multiple boxes in one scan; only the first (primary) FVG is tracked for border mutation. `fvgCount` hasn't been incremented yet at push time so `== 0` correctly catches the first.
- Confluence block placed inside the existing `if bosConfirmed and barstate.isconfirmed and not na(zoneSearchFromBar)` outer gate — no additional gating needed; it runs on the same bar as the zone scan, after `zoneActive` is set.
- `ssrSweepStatus := "ACTIVE"` (not "PENDING") on new sweep — distinguishes a live sweep pipeline from the idle PENDING state, useful for the status panel to show "in progress" vs "waiting".
- Fibonacci leg defined as `fibSweepExtreme` to `bosPrice` — sweep extreme (wick) to the broken swing level (BOS price) is the full impulse leg; the 50-79% retracement of this range is where the zone should lie for institutional confluence.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None — no external service configuration required. Script changes take effect when pasted into TradingView Pine Script editor and saved.

## Next Phase Readiness

- All four SSR state string vars (`ssrSweepStatus`, `ssrBosStatus`, `ssrZoneStatus`, `ssrConfStatus`) are now declared and updated on all paths — ready for Phase 5-02 SSR status panel (table display)
- Confluence scoring is silent (no visual output yet other than box border mutation) — Phase 5-02 will add the visual panel
- Valid zone boxes now receive white thick border (color.white, width 2) when confluenceCount >= 1 — immediately visible in TradingView after script load

---
*Phase: 05-confluence-and-ssr-status-panel*
*Completed: 2026-03-22*
