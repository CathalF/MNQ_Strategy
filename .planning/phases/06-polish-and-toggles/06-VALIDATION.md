---
phase: 6
slug: polish-and-toggles
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-22
---

# Phase 6 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Manual chart validation (TradingView web app) |
| **Config file** | None — Pine Script has no automated test harness |
| **Quick run command** | Load indicator on NQ1! 5M chart, inspect visually |
| **Full suite command** | Execute manual validation checklist (23 steps below) |
| **Estimated runtime** | ~15 minutes for full manual checklist |

---

## Sampling Rate

- **After every task commit:** Load indicator on TradingView, confirm no compile errors
- **After every plan wave:** Execute relevant sections of manual validation checklist
- **Before `/gsd:verify-work`:** Full 23-step checklist must pass
- **Max feedback latency:** ~5 minutes (TradingView chart load + visual inspection)

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 6-01-01 | 01 | 1 | FNDN-04 | manual | Load indicator, confirm 8 inputs visible in 4 groups | N/A — manual only | ⬜ pending |
| 6-01-02 | 01 | 1 | FNDN-04 | manual | Toggle each component off/on, confirm show/hide | N/A — manual only | ⬜ pending |
| 6-01-03 | 01 | 1 | FNDN-04 | manual | Toggle panels, confirm table.delete + re-create cycle | N/A — manual only | ⬜ pending |
| 6-01-04 | 01 | 1 | FNDN-05 | manual | Locate bullish/bearish setups, confirm color consistency | N/A — manual only | ⬜ pending |
| 6-01-05 | 01 | 1 | FNDN-04, FNDN-05 | manual | Load on 1M, 5M, 15M, 1H — confirm no errors | N/A — manual only | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

None — existing infrastructure not applicable. Pine Script indicators execute inside TradingView's proprietary runtime sandbox with no headless execution path, no Pine Script test harness, and no API to programmatically toggle inputs and inspect drawing state.

*All validation is manual chart inspection.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Toggle each component on/off — show/hide with no errors or leftover drawings | FNDN-04 | Pine Script runtime is TradingView's proprietary engine; no headless execution path exists | Steps 1–14 in checklist below |
| Bullish=green, bearish=red across all SSR directional elements | FNDN-05 | Color values only observable via chart visual inspection | Steps 15–18 in checklist below |
| Load on 1M, 5M, 15M, 1H without errors | FNDN-04 | Chart TF switch requires TradingView web app | Steps 19–22 in checklist below |
| DST boundary — session zones at correct ET windows | FNDN-04 | Requires navigating to specific historical date in TradingView | Step 23 in checklist below |

### Full Manual Validation Checklist (23 Steps)

**Toggle validation (FNDN-04):**
1. Load indicator on NQ1! 5M chart — confirm zero compile errors, all visuals render
2. Open Settings > Inputs — confirm 4 sections visible: `● Key Levels`, `● Session Zones`, `● Detection`, `● Panels`
3. Confirm 8 total toggle inputs: Key Levels, Session Zones, Sweep Markers, BOS Lines & Arrows, FVG Boxes, OB Boxes, HTF Bias Panel, SSR Panel
4. Uncheck "Key Levels" — PDH/PDL/ONH/ONL lines and labels disappear, VWAP plot disappears
5. Recheck "Key Levels" — all key level drawings reappear on next bar
6. Uncheck "Session Zones" — all bgcolor session shading disappears; session labels disappear
7. Recheck "Session Zones" — session shading and labels reappear
8. Uncheck "Sweep Markers" — no new sweep labels drawn; historical sweep labels remain
9. Uncheck "BOS Lines & Arrows" — no new BOS line/arrow/label drawings created
10. Uncheck "FVG Boxes" — no new FVG boxes drawn; historical FVG boxes remain
11. Uncheck "OB Boxes" — no new OB boxes drawn; historical OB boxes remain
12. Uncheck "HTF Bias Panel" — biasTable disappears from bottom-right corner
13. Recheck "HTF Bias Panel" — biasTable reappears with correct data
14. Uncheck "SSR Panel" — ssrTable disappears from top-right corner; recheck — ssrTable reappears

**Color consistency validation (FNDN-05):**
15. Locate a bullish sweep+BOS setup on chart — confirm sweep label is green, BOS line is green, BOS arrow is green
16. Locate a bearish sweep+BOS setup — confirm sweep label is red, BOS line is red, BOS arrow is red
17. Confirm FVG box for bullish BOS direction is green fill + green border; bearish BOS direction is red fill + red border
18. Confirm OB box colors match: bullish setup = green fill + border, bearish setup = red fill + border

**MTF validation:**
19. Load indicator on NQ1! 1M chart — confirm compiles with zero errors, key level lines visible, session shading visible
20. Load indicator on NQ1! 5M chart — baseline, confirm all visuals correct
21. Load indicator on NQ1! 15M chart — confirm compiles, all visuals render correctly
22. Load indicator on NQ1! 1H chart — confirm compiles, all visuals render correctly
23. On 1H chart, navigate to week of 2025-03-09 (US DST spring forward) — confirm Asia/London/NY session zone backgrounds appear at correct ET windows; confirm PDH/PDL roll at correct day boundary

---

## Validation Sign-Off

- [ ] All tasks have manual verification instructions mapped above
- [ ] Sampling continuity: visual inspection after each task commit
- [ ] Wave 0: not required (Pine Script manual validation only)
- [ ] No watch-mode flags (not applicable — manual-only)
- [ ] Feedback latency < 5 minutes per task (chart load + visual inspection)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
