---
phase: 8
slug: strategy-script
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-23
---

# Phase 8 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — Pine Script has no automated test framework |
| **Config file** | N/A |
| **Quick run command** | Paste into TradingView Pine Script editor, compile (0 errors) |
| **Full suite command** | Load on NQ1!/MNQ1! 5M chart → run Strategy Tester |
| **Estimated runtime** | ~5 minutes (manual inspection) |

---

## Sampling Rate

- **After every task commit:** Compile in TradingView Pine Script editor — 0 errors required
- **After every plan wave:** Load on NQ/MNQ 5M chart; Strategy Tester must show an equity curve with trades
- **Before `/gsd:verify-work`:** All STRAT-01 through STRAT-07 manually verified via Strategy Tester and visual chart comparison
- **Max feedback latency:** ~5 minutes per compile cycle

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 8-01-01 | 01 | 1 | STRAT-01 | smoke | Compile in TradingView editor | ❌ W0 | ⬜ pending |
| 8-01-02 | 01 | 1 | STRAT-02 | manual | Load both scripts on same NQ 5M chart — compare entry triangles vs arrows | ❌ W0 | ⬜ pending |
| 8-01-03 | 01 | 1 | STRAT-03 | manual | Scroll midday bars (11:00–13:30 ET) in Strategy Tester trade list — 0 entries | ❌ W0 | ⬜ pending |
| 8-01-04 | 01 | 1 | STRAT-04 | manual | Inspect trade entries/exits: entry ≈ zoneMidpoint, stop ≈ fibSweepExtreme ± 2 pts, TP = 2R | ❌ W0 | ⬜ pending |
| 8-01-05 | 01 | 1 | STRAT-05 | manual | Check Strategy Tester exit times — all positions closed at 16:00 ET bar | ❌ W0 | ⬜ pending |
| 8-01-06 | 01 | 1 | STRAT-06 | manual | Find a day with ≥3 signals — confirm no 4th entry that RTH session | ❌ W0 | ⬜ pending |
| 8-01-07 | 01 | 1 | STRAT-07 | manual | Find consecutive loss sequence — confirm entries pause until a winning trade | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `NQ_SSR_Strategy.pine` — the file does not yet exist; all requirements pend on its creation

*No external test harness exists for Pine Script. TradingView's built-in Strategy Tester and visual chart overlay are the only verification paths.*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| strategy() compiles cleanly; equity curve appears | STRAT-01 | Pine Script has no external test runner | Paste into TV editor, compile, open Strategy Tester — check Overview tab |
| Entry triangles align bar-for-bar with indicator arrows | STRAT-02 | Requires visual chart overlay | Add both scripts to same NQ 5M chart; zoom in and compare signal bars |
| No entries during 11:00–13:30 ET or overnight | STRAT-03 | Requires time-filtered trade list inspection | Scroll Strategy Tester trade list; verify no entry timestamps fall in restricted windows |
| Entry at zoneMidpoint, stop ± 2 pts, TP at 2R | STRAT-04 | Requires numeric inspection of individual trade rows | Click individual trades in Strategy Tester; confirm entry/stop/exit prices match formula |
| All positions closed at 16:00 ET | STRAT-05 | Requires exit time verification | Check exit timestamps in trade list for any position open past 15:59 |
| 3-entry daily cap enforced | STRAT-06 | Requires counting entries per session across multiple days | Find a high-signal RTH session in backtest; count entries — must stop at 3 |
| 2 consecutive loss gate enforced | STRAT-07 | Requires sequential loss detection across trade list | Find consecutive L-L sequence; confirm following bar has no entry until a win resets the counter |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 300s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
