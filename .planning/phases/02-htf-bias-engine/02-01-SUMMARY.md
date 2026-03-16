---
phase: 02-htf-bias-engine
plan: 01
subsystem: indicator
tags: [pine-script, mtf, request-security, pivots, atr, vwap, bias]

# Dependency graph
requires:
  - phase: 01-foundation
    provides: NQ_SSR_Indicator.pine scaffold with MTF stubs, vwapValue, barstate.isconfirmed patterns
provides:
  - 4H structural bias string (bias4h) computed from confirmed 4H pivot HH/HL vs LH/LL
  - 1H BOS direction string (bos1h) computed from confirmed 1H close beyond swing level
  - VWAP positioning bias string (vwapBias) from close vs vwapValue +-5 points
  - Volatility regime string (voltRegime) from 1H ATR vs 20-day ATR average
  - Expanded 4H and 1H security tuples with pivot and ATR series
affects:
  - 02-02 (dashboard rendering — reads all four bias strings)
  - 03-sweep-detection (gates on bias4h and bos1h)
  - 05-confluence (reads vwapBias for CONF-01)

# Tech tracking
tech-stack:
  added: []
  patterns:
    - var float pivot accumulator pattern (ph1/ph2/pl1/pl2) gated on barstate.isconfirmed
    - tuple expansion for request.security() — add elements to existing tuples, never new calls
    - ATR average computed inside security() context (480 1H bars = 20 trading days)
    - bias strings hold last confirmed value — no NEUTRAL reset unless contradicted

key-files:
  created: []
  modified:
    - NQ_SSR_Indicator.pine

key-decisions:
  - "ta.sma(ta.atr(14), 480) inside 1H security context = 20-day ATR baseline — NOT ta.sma(htf1h_atr, 20) on chart TF which would average 20 5M bars"
  - "bos1h does not reset to NEUTRAL in else branch — persists last confirmed direction until contradicted"
  - "4H pivot rightbars=2 lag (~96 5M bars) is acceptable for structural bias signal, not an entry signal"
  - "VWAP bias threshold locked at +-5.0 NQ points literal — not syminfo.mintick"

patterns-established:
  - "Pivot accumulator: var float ph1/ph2 updated inside barstate.isconfirmed + not na(pivot) gate"
  - "Bias string from confirmed pivots: two-pivot comparison (ph1 > ph2 = HH, etc) on every confirmed bar"
  - "ATR regime: compare current ATR vs ATR average with percentage thresholds inside isconfirmed gate"

requirements-completed: [BIAS-01, BIAS-02, BIAS-03, VOLT-01, VOLT-02]

# Metrics
duration: 4min
completed: 2026-03-16
---

# Phase 2 Plan 1: HTF Bias Engine Summary

**Four MTF bias strings wired via expanded security tuples: 4H structural bias from pivot HH/HL/LH/LL, 1H BOS from close-beyond-swing, VWAP positioning at +-5 points, and 1H ATR volatility regime at 70%/150% thresholds.**

## Performance

- **Duration:** 4 min
- **Started:** 2026-03-16T09:14:22Z
- **Completed:** 2026-03-16T09:15:57Z
- **Tasks:** 3
- **Files modified:** 1

## Accomplishments

- Expanded the 4H security tuple from 3 to 5 elements, adding ta.pivothigh/ta.pivotlow(2,2) for BIAS-01 pivot accumulator
- Expanded the 1H security tuple from 3 to 7 elements, adding ta.atr(14), ta.sma(ta.atr(14), 480), and pivot detection for VOLT-01/02/03 and BIAS-02
- Implemented all four bias var strings (bias4h, bos1h, vwapBias, voltRegime) using confirmed-bar-gated var accumulators, providing the input contracts for Plan 02 dashboard rendering

## Task Commits

Each task was committed atomically:

1. **Task 1: Expand MTF security tuples with pivot and ATR expressions** - `2393601` (feat)
2. **Task 2: 4H structural bias and 1H BOS direction state machines** - `58c01ef` (feat)
3. **Task 3: VWAP bias and volatility regime computation** - `62909e9` (feat)

## Files Created/Modified

- `NQ_SSR_Indicator.pine` — MTF tuples expanded; HTF BIAS STATE section appended with four bias state machines

## Decisions Made

- `ta.sma(ta.atr(14), 480)` computed inside the 1H security() context gives a true 20-trading-day ATR baseline. Computing `ta.sma(htf1h_atr, 20)` on the chart timeframe would only average 20 5M bars, which is meaningless for volatility regime.
- `bos1h` intentionally has no `else bos1h := "NEUTRAL"` branch — it holds the last confirmed break direction until a new break in the opposite direction occurs. This is a directional persistence pattern, not a bug.
- 4H pivot parameters left=2, right=2 confirm after 2 bars each side of the swing. The resulting ~96-bar lag on a 5M chart is acceptable for structural bias determination (not an entry trigger).
- VWAP bias threshold is the literal `5.0` NQ points as locked in CONTEXT.md. `syminfo.mintick` was explicitly rejected.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- All four bias strings (bias4h, bos1h, vwapBias, voltRegime) are declared as var strings with correct initial values and confirmed-bar update logic
- Plan 02-02 (dashboard table rendering) can read these strings directly at barstate.islast
- Phase 3 sweep detection integration points: `bias4h` and `bos1h` available in scope
- Manual verification still required: paste NQ_SSR_Indicator.pine into Pine Editor on TradingView NQ1! chart to confirm zero compile errors (Pine Script compiles in-browser only)

## Self-Check: PASSED

- FOUND: NQ_SSR_Indicator.pine
- FOUND: .planning/phases/02-htf-bias-engine/02-01-SUMMARY.md
- FOUND commit 2393601 (Task 1: MTF tuple expansion)
- FOUND commit 58c01ef (Task 2: 4H bias + 1H BOS state machines)
- FOUND commit 62909e9 (Task 3: VWAP bias + volatility regime)

---
*Phase: 02-htf-bias-engine*
*Completed: 2026-03-16*
