---
phase: 4
slug: zone-detection
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-16
---

# Phase 4 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — Pine Script indicators are validated visually on TradingView chart |
| **Config file** | N/A |
| **Quick run command** | Load indicator on NQ1! 5M in TradingView; compile zero errors; inspect most recent zone box if present |
| **Full suite command** | TradingView replay mode — scroll to 3+ known historical SSR setups and verify zone boxes appear on correct candles |
| **Estimated runtime** | ~5 minutes manual |

---

## Sampling Rate

- **After every task commit:** Compile zero errors; load on NQ1! 5M; confirm at least one zone box renders on a recent setup if one is visible
- **After every plan wave:** TradingView replay through 3+ historical setups: at least one with FVG only, one with OB, one invalidation (no zone)
- **Before `/gsd:verify-work`:** All 4 ROADMAP.md success criteria verified visually on chart

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 4-01-01 | 01 | 1 | ZONE-01 | Manual visual | Scroll to known NQ1! setup; confirm FVG box appears over gap candles | N/A | ⬜ pending |
| 4-01-02 | 01 | 1 | ZONE-02 | Manual visual | Inspect box appearance; verify fill transparency, border color, dashed midpoint line, "FVG" text | N/A | ⬜ pending |
| 4-02-01 | 02 | 1 | ZONE-03 | Manual visual | Identify last bearish candle in range; confirm OB box top/bottom match that candle's high/low | N/A | ⬜ pending |
| 4-02-02 | 02 | 1 | ZONE-04 | Manual visual | Inspect OB box on chart; verify styling and "OB" label | N/A | ⬜ pending |
| 4-02-02 | 02 | 2 | ZONE-05 | Manual visual | Find setup with no FVG/OB in range; confirm gray sweep label, no box drawn, state resets | N/A | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

None — Pine Script has no automated test infrastructure; all validation is manual visual inspection on TradingView.

*Existing infrastructure covers all phase requirements.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| FVG 3-candle gap detected in sweep-to-BOS range | ZONE-01 | Pine Script indicator; no unit test framework | Scroll to known NQ1! 5M setup where impulse gap is visible; confirm box appears over gap candles |
| FVG box visual styling (fill, border, midpoint, label) | ZONE-02 | Visual chart rendering | Inspect box fill transparency ~80%, solid border, dashed midpoint line, "FVG" center label |
| OB last opposing-color candle identification | ZONE-03 | Price action logic requires chart context | Identify last bearish candle before BOS; confirm OB box high/low match exactly |
| OB box visual styling | ZONE-04 | Visual chart rendering | Inspect OB box styling matches CONTEXT.md spec; "OB" label centered |
| Invalidation: no zone found | ZONE-05 | State machine behavior; visual output | Find historical bar with sweep→BOS but no FVG/OB; confirm gray sweep label, no box, state reset |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 300s (5 min manual inspection)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
