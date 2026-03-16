---
phase: 02-htf-bias-engine
verified: 2026-03-16T00:00:00Z
status: human_needed
score: 14/14 automated must-haves verified
re_verification: false
human_verification:
  - test: "Paste NQ_SSR_Indicator.pine into TradingView Pine Editor on CME_MINI:NQ1! 5M chart"
    expected: "Zero compile errors. Dashboard table visible at bottom-right with 6 visible rows: header SSR BIAS, then Overall / 4H Bias / 1H BOS / VWAP / Volatility."
    why_human: "Pine Script compiles only in the TradingView browser environment — no offline compiler exists. Dashboard table rendering requires a live chart."
  - test: "On a clearly trending bullish day, confirm 4H Bias shows BULLISH (green), Overall shows BULLISH when all three agree."
    expected: "4H Bias cell green/BULLISH. Overall cell green/BULLISH. 1H BOS and VWAP Bias also green/BULLISH."
    why_human: "Color-coded cell rendering and live signal correctness requires visual inspection on real NQ data."
  - test: "Find a period where 4H structure and 1H BOS disagree. Confirm amber CONFLICT row appears at row 6."
    expected: "Row 6 shows CONFLICT label with amber background (matching Midday Chop shading). Conflict row clears (transparent) when signals realign."
    why_human: "Conflict row conditional rendering and ghost-cell prevention require live chart inspection."
  - test: "Note current dashboard values, close TradingView entirely, reopen and re-add the indicator."
    expected: "Historical bias values at the same bars are identical — no repainting."
    why_human: "Repainting can only be confirmed by human comparison of pre/post-reload historical bar values."
  - test: "Confirm Phase 1 visuals are unaffected: PDH/PDL lines, ONH/ONL lines, VWAP purple line, session shading all intact."
    expected: "All Phase 1 drawings render normally. No regression introduced by Phase 2 additions."
    why_human: "Visual regression check requires a live chart across multiple sessions."
---

# Phase 2: HTF Bias Engine Verification Report

**Phase Goal:** The indicator displays a glanceable bias dashboard panel showing 4H structural bias, 1H BOS direction, VWAP positioning, and a volatility regime label — all derived from confirmed bars with no repainting.
**Verified:** 2026-03-16
**Status:** HUMAN_NEEDED — all automated checks pass; 5 visual/compile items require human confirmation.
**Re-verification:** No — initial verification.

---

## Goal Achievement

### Observable Truths — Plan 01 (Computation Layer)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | 4H structural bias computed from confirmed HH/HL vs LH/LL using two saved 4H pivot highs and pivot lows | VERIFIED | Lines 488–511: `var float htf4h_ph1/ph2/pl1/pl2` accumulator inside `if barstate.isconfirmed` + `not na(htf4h_ph/pl)` guard; HH/HL/LH/LL comparisons compute `bias4h` |
| 2 | 1H BOS direction computed from confirmed 1H close beyond last 1H swing point — close required, not wick | VERIFIED | Lines 514–526: `last1hSwingHigh/Low` updated inside `barstate.isconfirmed`; BOS tests `htf1h_close > last1hSwingHigh` (close variable, not high) |
| 3 | VWAP bias: BULLISH when close > vwapValue + 5, BEARISH when close < vwapValue - 5, NEUTRAL within ±5 | VERIFIED | Lines 530–537: `vwapBias` uses literal `5.0`; `vwapValue` (RTH-anchored, declared line 325) is in scope |
| 4 | Volatility regime: HIGH when 1H ATR > 150% of 20-bar 1H ATR SMA, LOW when < 70%, NORMAL otherwise | VERIFIED | Lines 542–549: `htf1h_atr > htf1h_atrAvg * 1.5` and `htf1h_atr < htf1h_atrAvg * 0.7` inside `barstate.isconfirmed` + `not na()` guards |
| 5 | No new request.security() calls added — all data from expanded existing two calls | VERIFIED | Lines 33 and 44: exactly 2 `request.security()` calls. Line 28 is a comment; grep count 3 is a false positive. 4H tuple: 5 vars = 5 elements. 1H tuple: 7 vars = 7 elements. |
| 6 | All var state mutations gated on barstate.isconfirmed — no live-bar mutations | VERIFIED | All six state blocks (lines 494, 518, 531, 543, 560) are inside `if barstate.isconfirmed` gates |
| 7 | Indicator compiles with zero errors after Plan 01 additions | HUMAN_NEEDED | Cannot verify without TradingView Pine Editor |

**Plan 01 automated score: 6/6 verified, 1 human-needed**

---

### Observable Truths — Plan 02 (Dashboard Layer)

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | Dashboard table visible at bottom-right with 5 data rows plus header row | HUMAN_NEEDED | `var table biasTable = table.new(position.bottom_right, 2, 7, ...)` at line 567–574; 7 rows defined (0=header, 1–5=data, 6=conflict); visual rendering requires live chart |
| 2 | Row order top-to-bottom: Overall → 4H Bias → 1H BOS → VWAP Bias → Volatility | VERIFIED | Lines 612, 620, 628, 636, 644: `table.cell()` calls at rows 1–5 exactly match specified order |
| 3 | Cell backgrounds: green=BULLISH, red=BEARISH, gray=NEUTRAL/MIXED, blue=LOW volatility, red=HIGH volatility | VERIFIED | Lines 578–602: pre-computed color vars `bgBull` (green,20), `bgBear` (red,20), `bgNeut` (gray,40), `bgBlue` (blue,30); `voltColor` maps HIGH→bgBear, LOW→bgBlue, NORMAL→bgNeut |
| 4 | Overall Bias = BULLISH only when all three agree BULLISH; BEARISH only when all agree BEARISH; MIXED otherwise | VERIFIED | Lines 561–563: ternary chain checks `bias4h == "BULLISH" and bos1h == "BULLISH" and vwapBias == "BULLISH"` for BULLISH; same three-way check for BEARISH; falls through to "MIXED" |
| 5 | CONFLICT row with amber background when bias4h ≠ bos1h; clears when they agree | VERIFIED | Lines 564, 653–664: `conflictFlag` condition requires both non-NEUTRAL AND disagree; both branches write to row 6 — amber `bgAmber = color.new(color.orange, 68)` when true, transparent `color.new(color.black, 100)` when false (ghost-cell prevention) |
| 6 | Closing and reopening TradingView shows same historical bias values — no repainting | HUMAN_NEEDED | No-repaint guarantee comes from `barstate.isconfirmed` gating (verified in code), but actual historical value stability requires a human reload test |
| 7 | Phase 1 visuals unaffected | HUMAN_NEEDED | Phase 2 code appended after line 483 with no modifications to Phase 1 blocks; visual regression requires live chart confirmation |

**Plan 02 automated score: 4/5 verified (row order, cell colors, overall logic, conflict flag), 3 human-needed**

---

## Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `NQ_SSR_Indicator.pine` — 4H tuple | `htf4h_ph, htf4h_pl` in tuple | VERIFIED | Line 33: 5-element tuple with `ta.pivothigh(high, 2, 2)` and `ta.pivotlow(low, 2, 2)` |
| `NQ_SSR_Indicator.pine` — 1H tuple | `htf1h_atr, htf1h_atrAvg, htf1h_ph, htf1h_pl` in tuple | VERIFIED | Line 44: 7-element tuple with `ta.atr(14)`, `ta.sma(ta.atr(14), 480)`, pivot high/low |
| `NQ_SSR_Indicator.pine` — bias4h | `var string bias4h` pivot accumulator | VERIFIED | Line 492: `var string bias4h = "NEUTRAL"`; updated by full HH/HL/LH/LL state machine |
| `NQ_SSR_Indicator.pine` — bos1h | `var string bos1h` 1H close-beyond-swing | VERIFIED | Line 516: `var string bos1h = "NEUTRAL"`; updated by `htf1h_close` vs swing level comparisons |
| `NQ_SSR_Indicator.pine` — vwapBias | `var string vwapBias` vs vwapValue ±5 | VERIFIED | Line 530: `var string vwapBias = "NEUTRAL"`; ±5.0 literal threshold confirmed |
| `NQ_SSR_Indicator.pine` — voltRegime | `var string voltRegime` ATR vs threshold | VERIFIED | Line 542: `var string voltRegime = "NORMAL"`; 1.5x and 0.7x multiplier thresholds confirmed |
| `NQ_SSR_Indicator.pine` — biasTable | `var table biasTable` at position.bottom_right | VERIFIED | Line 567: `var table biasTable = table.new(position.bottom_right, 2, 7, ...)` |
| `NQ_SSR_Indicator.pine` — conflictFlag | `conflictFlag` bool from bias4h != bos1h | VERIFIED | Line 558: `var bool conflictFlag = false`; line 564: condition requires both non-NEUTRAL and disagree |
| `NQ_SSR_Indicator.pine` — overallBias | `overallBias` three-way agreement check | VERIFIED | Line 557: `var string overallBias = "MIXED"`; lines 561–563: three-signal ternary chain |
| `NQ_SSR_Indicator.pine` — if barstate.islast block | All table.cell() calls inside barstate.islast | VERIFIED | Line 576: `if barstate.islast` block contains all 14 `table.cell()` calls at lines 605–663 |

---

## Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| `htf4h_ph / htf4h_pl` (security return) | `htf4h_ph1/ph2/pl1/pl2` var accumulators | `barstate.isconfirmed` gate + `not na()` check | WIRED | Lines 494–500: confirmed gate present; `not na(htf4h_ph)` check present before assignments |
| `htf1h_ph / htf1h_pl` (security return) | `last1hSwingHigh / last1hSwingLow` var floats | `barstate.isconfirmed` gate + `not na()` check | WIRED | Lines 518–522: `not na(htf1h_ph/pl)` guards present; both var floats updated |
| `htf1h_atr` (security return) | `voltRegime` var string | `htf1h_atrAvg` threshold comparisons at 1.5x and 0.7x | WIRED | Lines 543–549: `htf1h_atr > htf1h_atrAvg * 1.5` and `htf1h_atr < htf1h_atrAvg * 0.7` |
| `bias4h, bos1h, vwapBias, voltRegime` (var strings from Plan 01) | `table.cell()` value and bgcolor arguments | `overallBias` composite + `conflictFlag` logic inside `barstate.islast` | WIRED | Line 576 `if barstate.islast`; lines 615, 623, 631, 639, 647 display all four strings; overallColor/bias4hColor/etc feed bgcolor |
| `conflictFlag` | CONFLICT row cells (row index 6) | Both branches — amber when true, transparent when false | WIRED | Lines 653–664: `if conflictFlag` writes amber to row 6; `else` branch writes `color.new(color.black, 100)` to both cells — ghost-cell prevention confirmed |

---

## Requirements Coverage

| Requirement | Source Plan | Description | Status | Evidence |
|-------------|------------|-------------|--------|----------|
| BIAS-01 | 02-01 | 4H structural bias via HH/HL vs LH/LL from request.security() with lookahead_off | SATISFIED | Lines 33–38: 4H security call with `lookahead_off`; lines 488–511: full pivot accumulator + HH/HL/LH/LL state machine |
| BIAS-02 | 02-01 | 1H BOS direction from most recent break of structure direction | SATISFIED | Lines 44–52: 1H security call; lines 514–526: `htf1h_close` vs swing high/low; close-only (not wick) BOS confirmed |
| BIAS-03 | 02-01 | VWAP positioning bias: bullish if price > VWAP, bearish if below, neutral within 5 pts | SATISFIED | Lines 530–537: `vwapBias` with ±5.0 literal vs `vwapValue` (RTH-anchored) |
| BIAS-04 | 02-02 | Conflict flag when HTF bias disagrees with LTF BOS direction | SATISFIED | Lines 558, 564, 653–664: `conflictFlag` fires when both non-NEUTRAL and disagree; amber row rendered; both branches written |
| BIAS-05 | 02-02 | On-chart dashboard panel: 4H bias, 1H BOS, VWAP bias, overall daily bias | SATISFIED | Lines 567–664: `biasTable` at `position.bottom_right`; all four rows rendered with color-coded cells; header row present |
| VOLT-01 | 02-01 | 14-period ATR on 1H chart via request.security() | SATISFIED | Lines 44–52: `ta.atr(14)` inside 1H security tuple; `htf1h_atr` destructured |
| VOLT-02 | 02-01 | 20-day moving average of ATR for comparison | SATISFIED | Lines 48: `ta.sma(ta.atr(14), 480)` inside 1H security context (480 = 24 bars/day × 20 days); `htf1h_atrAvg` destructured |
| VOLT-03 | 02-01, 02-02 | Volatility regime label (NORMAL / HIGH / LOW) based on ATR vs average thresholds | SATISFIED | Lines 542–549: regime computed; lines 644–649: "Volatility" row rendered with `voltRegime` string and color-coded cell |

**Requirements orphan check:** REQUIREMENTS.md maps BIAS-01 through BIAS-05 and VOLT-01 through VOLT-03 to Phase 2. All 8 are claimed in plan frontmatter (BIAS-01/02/03/VOLT-01/02 in 02-01; BIAS-04/05/VOLT-03 in 02-02). No orphaned requirements. VOLT-03 claimed by both plans — plan 01 computes the string, plan 02 renders it. This is intentional and correct.

---

## Tuple Integrity Check

A mismatch between left-side variable count and right-side array element count causes a Pine Script compile error. Verified:

- **4H tuple:** Left side has 5 variables (`htf4h_high, htf4h_low, htf4h_close, htf4h_ph, htf4h_pl`). Right side has 5 elements (`high, low, close, ta.pivothigh(high, 2, 2), ta.pivotlow(low, 2, 2)`). MATCH.
- **1H tuple:** Left side has 7 variables (`htf1h_high, htf1h_low, htf1h_close, htf1h_atr, htf1h_atrAvg, htf1h_ph, htf1h_pl`). Right side has 7 elements (`high, low, close, ta.atr(14), ta.sma(ta.atr(14), 480), ta.pivothigh(high, 2, 2), ta.pivotlow(low, 2, 2)`). MATCH.

---

## Anti-Patterns Scan

Files modified in Phase 2: `NQ_SSR_Indicator.pine` (lines 33–52 replaced, lines 484–664 added).

| File | Pattern | Severity | Result |
|------|---------|----------|--------|
| `NQ_SSR_Indicator.pine` | TODO/FIXME/PLACEHOLDER | Blocker | NONE FOUND |
| `NQ_SSR_Indicator.pine` | Placeholder implementations (return null, empty blocks) | Blocker | NONE FOUND |
| `NQ_SSR_Indicator.pine` | Missing else branch on conflict row (ghost-cell risk) | Blocker | NONE — both branches present at lines 653–664 |
| `NQ_SSR_Indicator.pine` | bos1h false else-NEUTRAL reset | Warning | NONE — no `else bos1h := "NEUTRAL"` branch added (correct; persistence pattern) |
| `NQ_SSR_Indicator.pine` | Extra request.security() call | Blocker | NONE — exactly 2 calls (lines 33, 44); line 28 is a comment |

---

## Git Commit Verification

All commits referenced in SUMMARYs confirmed present in repository:

| Commit | Task | Status |
|--------|------|--------|
| `2393601` | feat(02-01): expand MTF security tuples | CONFIRMED |
| `58c01ef` | feat(02-01): add 4H structural bias and 1H BOS direction state machines | CONFIRMED |
| `62909e9` | feat(02-01): add VWAP bias and volatility regime computation | CONFIRMED |
| `9a8c568` | feat(02-02): overall bias composite and conflict flag | CONFIRMED |
| `a58964d` | feat(02-02): dashboard table rendering with all rows and conflict row | CONFIRMED |

---

## Human Verification Required

### 1. Zero-Error Compile Check

**Test:** Paste the full `NQ_SSR_Indicator.pine` into TradingView Pine Editor (Pine Script v6), apply to CME_MINI:NQ1! or MNQ1! on 5M timeframe.
**Expected:** Zero compile errors. No "Tuple expression count mismatch" error. Indicator loads and draws on the chart.
**Why human:** Pine Script compiles exclusively in the TradingView browser environment. No offline or CLI compiler exists for Pine Script v6.

### 2. Dashboard Table Visual Correctness

**Test:** Confirm table at bottom-right shows 6 visible rows: header "SSR BIAS", then Overall / 4H Bias / 1H BOS / VWAP / Volatility.
**Expected:** All rows visible. Cell text matches label (e.g., "BULLISH", "BEARISH", "NEUTRAL", "HIGH", "LOW", "NORMAL", "MIXED"). Colors match spec: green=BULLISH, red=BEARISH, gray=NEUTRAL/MIXED, blue=LOW, red=HIGH.
**Why human:** Table rendering requires a live TradingView chart. Cell visibility and color accuracy cannot be verified programmatically.

### 3. Conflict Row Behavior

**Test:** Find a period where 4H structural bias and 1H BOS direction disagree (both directional, opposite direction). Confirm amber row 6 appears. Then find a period where they agree. Confirm row 6 clears.
**Expected:** Row 6 shows "CONFLICT" / "4H vs 1H" with amber background when signals disagree. Row 6 is transparent/empty when signals agree.
**Why human:** Conditional row rendering and the absence of ghost cells after conflict resolves requires a live chart with real market data transitions.

### 4. No-Repaint Confirmation

**Test:** Note current bias values for a specific historical bar. Close TradingView entirely. Reopen and re-add the indicator. Compare bias values at the same historical bar.
**Expected:** Values are identical — no change between sessions.
**Why human:** Repainting can only be confirmed by a human comparing pre-reload and post-reload chart states.

### 5. Phase 1 Visual Regression

**Test:** With Phase 2 active, confirm PDH/PDL lines, ONH/ONL lines, VWAP purple line, and all session shading (Asia, London, NY Open, Midday Chop, NY Afternoon, Power Hour) are all present and correct.
**Expected:** All Phase 1 drawings intact. No missing lines, missing labels, or incorrect shading.
**Why human:** Visual regression of drawing objects requires live chart inspection across multiple session transitions.

**Note:** Per 02-02-SUMMARY.md, the human visual checkpoint (Plan 02, Task 3) was reportedly approved with all 7 checks passing. These items remain flagged for independent confirmation per the no-trust-summary policy.

---

## Gaps Summary

No automated gaps found. All 14 automated must-haves are verified:

- 4H pivot accumulator logic: correct and gated
- 1H BOS close-beyond-swing logic: correct and gated
- VWAP bias with ±5.0 literal: correct and in scope
- Volatility regime with 1.5x/0.7x thresholds: correct
- Exactly 2 request.security() calls (no bloat)
- All state mutations gated on barstate.isconfirmed
- All 4 var strings flow to table.cell() inside barstate.islast
- Conflict row both-branch pattern preventing ghost cells
- overallBias three-way consensus logic
- Tuple variable/element counts match on both calls
- All 8 requirements (BIAS-01–05, VOLT-01–03) have code evidence
- No orphaned requirements
- No placeholder or stub anti-patterns
- All 5 commits confirmed in git

Phase goal is achievable — the code structure correctly implements all required logic. Human sign-off on visual rendering and compile confirmation completes the phase.

---

_Verified: 2026-03-16_
_Verifier: Claude (gsd-verifier)_
