---
phase: 1
slug: foundation
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-15
---

# Phase 1 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Manual — Pine Script has no automated test runner (TradingView executes in-browser only) |
| **Config file** | none — no test config needed |
| **Quick run command** | Load indicator on TradingView NQ 5M chart, confirm no script errors in Pine Editor |
| **Full suite command** | Full visual checklist — all 15 requirements verified on 5M and 1M timeframes |
| **Estimated runtime** | ~10 minutes (manual chart verification) |

---

## Sampling Rate

- **After every task commit:** Load on TradingView NQ 5M chart, confirm no script errors
- **After every plan wave:** Full visual checklist — all 15 requirements verified on 5M and 1M
- **Before `/gsd:verify-work`:** Full suite must pass on at least two timeframes
- **Max feedback latency:** ~10 minutes

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 1-01-01 | 01 | 1 | FNDN-01 | code-review | none — read source for `max_*_count=500` params | ❌ manual | ⬜ pending |
| 1-01-02 | 01 | 1 | FNDN-02 | integration | none — load on NQ 1M/5M, run through RTH | ❌ manual | ⬜ pending |
| 1-01-03 | 01 | 1 | FNDN-03 | behavioral | none — watch live bar, confirm level only changes on bar close | ❌ manual | ⬜ pending |
| 1-01-04 | 01 | 1 | LVLS-01 | visual | none — load on NQ chart, confirm dashed PDH/PDL lines + labels | ❌ manual | ⬜ pending |
| 1-01-05 | 01 | 1 | LVLS-02 | visual | none — load after overnight, confirm ONH/ONL persist at 10am | ❌ manual | ⬜ pending |
| 1-01-06 | 01 | 1 | LVLS-03 | visual | none — compare against TradingView built-in VWAP at RTH open | ❌ manual | ⬜ pending |
| 1-01-07 | 01 | 1 | LVLS-04 | behavioral | none — check DST transition dates (Mar/Nov) on chart | ❌ manual | ⬜ pending |
| 1-01-08 | 01 | 1 | LVLS-05 | visual | none — check 6:01pm ET, prior day values labeled as PDH/PDL | ❌ manual | ⬜ pending |
| 1-01-09 | 01 | 1 | SESS-01 | visual | none — confirm London-NY shade 08:00–10:30 ET on chart | ❌ manual | ⬜ pending |
| 1-01-10 | 01 | 1 | SESS-02 | visual | none — confirm NY Open Drive shade 09:30–11:00 ET | ❌ manual | ⬜ pending |
| 1-01-11 | 01 | 1 | SESS-03 | visual | none — confirm amber Midday Chop 11:00–13:30 ET, visually distinct | ❌ manual | ⬜ pending |
| 1-01-12 | 01 | 1 | SESS-04 | visual | none — confirm NY Afternoon + Power Hour shades present | ❌ manual | ⬜ pending |
| 1-01-13 | 01 | 1 | MTF-01 | compatibility | none — add to chart on 1M, 5M, 15M, 1H; confirm no Pine error | ❌ manual | ⬜ pending |
| 1-01-14 | 01 | 1 | MTF-02 | behavioral | none — check MTF values on historical bar replay for repainting | ❌ manual | ⬜ pending |
| 1-01-15 | 01 | 1 | MTF-03 | code-review | none — count unique request.security() calls in source | ❌ manual | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

None — Pine Script has no test infrastructure to install. All validation is chart-based and requires no scaffolding files. The "Wave 0" equivalent is ensuring the Pine Editor has no compile errors on load.

*Existing infrastructure covers all phase requirements (manual chart verification only).*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| indicator() max_*_count=500 params | FNDN-01 | Pine Script has no automated test runner | Read source file, confirm `max_lines_count=500`, `max_boxes_count=500`, `max_labels_count=500` in indicator() declaration |
| No "too many drawings" errors after RTH | FNDN-02 | Requires live chart runtime | Load on NQ 1M/5M, let run through a full RTH session (9:30–4:15 ET), check for no script errors |
| Levels only update on bar close | FNDN-03 | Requires live bar observation | Watch real-time: level lines must not flicker on partially-formed live bar; change only on `barstate.isconfirmed` |
| PDH/PDL dashed lines + labels | LVLS-01 | Visual chart output | Load on NQ chart; confirm dashed green/red lines with "PDH: X" and "PDL: X" floating labels at right edge |
| ONH/ONL persist after 9:30 ET | LVLS-02 | Time-dependent visual | Load after overnight session; confirm ONH/ONL lines and labels visible at 10am+ |
| VWAP resets at 9:30 ET (not 6pm) | LVLS-03 | Requires comparison | Compare indicator VWAP vs TradingView built-in VWAP anchored to RTH open — values must match |
| Session detection correct across DST | LVLS-04 | Calendar-dependent | Check chart on DST transition dates (Mar 2025, Nov 2025) — session shades must start/end at correct ET times |
| PDH/PDL rollover at new trading day | LVLS-05 | Time-dependent behavioral | Check at 6:01pm ET — prior day values now labeled PDH/PDL; new day's values tracked |
| London-NY shade 08:00–10:30 ET | SESS-01 | Visual chart output | Confirm shaded region visible; hover/inspect bars at 08:00 and 10:30 ET boundary |
| NY Open Drive shade 09:30–11:00 ET | SESS-02 | Visual chart output | Confirm overlap with London-NY 09:30–10:30 renders correctly |
| Midday Chop amber shade 11:00–13:30 ET | SESS-03 | Visual + color distinction | Amber must be visually distinct from tradeable session colors; check at 11:00 and 13:30 |
| NY Afternoon + Power Hour shades | SESS-04 | Visual chart output | Confirm both windows shaded with labels at left edge |
| Loads on 1M, 5M, 15M, 1H | MTF-01 | Requires chart + timeframe switching | Add indicator to chart; switch timeframes; confirm no Pine script error on any timeframe |
| No repainting on historical bars | MTF-02 | Requires historical bar replay | Use bar replay feature; confirm MTF values are stable (lookahead=barmerge.lookahead_off) |
| request.security() calls < 40 | MTF-03 | Code review | Count unique `request.security()` calls in source; must be < 40 for standard accounts |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 600s (10 min manual checks)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
