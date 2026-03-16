---
phase: 02
slug: htf-bias-engine
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-16
---

# Phase 02 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — Pine Script compiles and validates in TradingView Pine Editor only (browser-based) |
| **Config file** | none — Pine Editor is the only runtime |
| **Quick run command** | Paste into Pine Editor on TradingView NQ1! chart, check compile errors |
| **Full suite command** | Manual: compile + visual scan across 5M and 1H chart TFs for correct bias display |
| **Estimated runtime** | ~5 minutes (compile + visual check) |

---

## Sampling Rate

- **After every task commit:** Paste into Pine Editor — zero compile errors required
- **After every plan wave:** Visual scan across 5M and 1H chart for correct bias display
- **Before `/gsd:verify-work`:** All 8 requirements visually confirmed on chart
- **Max feedback latency:** ~5 minutes (manual paste + inspect)

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 02-01-01 | 01 | 1 | BIAS-01, BIAS-02 | manual-smoke | Pine Editor compile — zero errors | ❌ Wave 0 | ⬜ pending |
| 02-01-02 | 01 | 1 | BIAS-01 | manual-smoke | Visual: 4H bias row shows BULLISH/BEARISH/NEUTRAL | ❌ Wave 0 | ⬜ pending |
| 02-01-03 | 01 | 1 | BIAS-02 | manual-smoke | Visual: 1H BOS row updates as 1H swings break | ❌ Wave 0 | ⬜ pending |
| 02-02-01 | 02 | 1 | BIAS-03 | manual-smoke | Pine Editor compile — zero errors | ❌ Wave 0 | ⬜ pending |
| 02-02-02 | 02 | 1 | BIAS-03 | manual-smoke | Visual: VWAP bias row matches price/VWAP relationship | ❌ Wave 0 | ⬜ pending |
| 02-02-03 | 02 | 1 | VOLT-01, VOLT-02, VOLT-03 | manual-smoke | Visual: Volatility row shows NORMAL/HIGH/LOW regime | ❌ Wave 0 | ⬜ pending |
| 02-03-01 | 03 | 2 | BIAS-05 | manual-smoke | Pine Editor compile — zero errors | ❌ Wave 0 | ⬜ pending |
| 02-03-02 | 03 | 2 | BIAS-05 | manual-smoke | Visual: dashboard table at bottom-right, all rows readable | ❌ Wave 0 | ⬜ pending |
| 02-03-03 | 03 | 2 | BIAS-04 | manual-smoke | Visual: CONFLICT row appears when 4H ≠ 1H BOS, disappears when aligned | ❌ Wave 0 | ⬜ pending |
| 02-03-04 | 03 | 2 | BIAS-05 | manual-smoke | Repainting check: close TV, reopen chart, verify historical values unchanged | ❌ Wave 0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] No automated test framework needed — Pine Script is browser-only; all tests are manual
- [ ] Before Phase 2 work begins: paste `NQ_SSR_Indicator.pine` into Pine Editor and confirm zero compile errors (Phase 1 compile verification)
- [ ] Manual verification checklist must be executed before phase sign-off

*If none: "Existing infrastructure covers all phase requirements."*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| 4H bias shows BULLISH/BEARISH/NEUTRAL based on HH/HL vs LH/LL | BIAS-01 | Pine Script has no unit test framework; all validation is compile + visual | Compile in Pine Editor; compare 4H bias row to manual 4H chart structure read |
| 1H BOS direction updates as 1H swings break | BIAS-02 | Runtime-only — requires live chart data | Compare table 1H BOS row vs manually identifying 1H break of structure |
| VWAP Bias row shows correct bias relative to VWAP ±5 threshold | BIAS-03 | Requires live VWAP value and price context | Compare VWAP bias row vs price/VWAP relationship visible on chart |
| Conflict row appears when 4H ≠ 1H BOS, disappears when aligned | BIAS-04 | Conditional rendering; requires real historical divergence periods | Find historical bars where 4H bias and 1H BOS disagreed; confirm amber row shows |
| Dashboard table renders at bottom-right with all rows readable | BIAS-05 | Visual layout validation | Add to chart; confirm no overlap with price action; all rows visible |
| 1H ATR(14) non-zero and updating | VOLT-01 | Requires live 1H ATR data from security call | Check Volatility row is non-empty and shows a regime label |
| 20-day ATR average computed correctly | VOLT-02 | No reference implementation to diff against | Compare regime label against manually reading 1H ATR + SMA on 1H chart |
| Volatility regime switches during known high-vol events | VOLT-03 | Requires historical data context | Check FOMC day or CPI release in chart history; verify HIGH regime label |
| Historical bias values unchanged after chart reload | BIAS-05 (no-repaint) | Repainting can only be detected by close/reopen cycle | Save indicator, close TradingView, reopen chart, confirm historical values identical |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 5 minutes
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
