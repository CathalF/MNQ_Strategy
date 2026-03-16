---
phase: 3
slug: sweep-and-bos-detection
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-16
---

# Phase 3 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | None — Pine Script indicators are validated visually on TradingView; no automated test framework exists |
| **Config file** | N/A |
| **Quick run command** | Load indicator on NQ1! 5M chart; confirm zero compile errors; inspect most recent visible sweep/BOS label |
| **Full suite command** | TradingView replay mode — advance through 2–3 known historical SSR setups (at least one sweep→BOS, one sweep→timeout) |
| **Estimated runtime** | ~10–15 minutes (manual replay) |

---

## Sampling Rate

- **After every task commit:** Load indicator on NQ1! 5M, compile zero errors, check most recent visible sweep if present
- **After every plan wave:** TradingView replay through 2–3 known historical setups: at least one successful sweep→BOS, at least one sweep→timeout
- **Before `/gsd:verify-work`:** All 4 success criteria in ROADMAP.md verified visually
- **Max feedback latency:** ~15 minutes (manual replay)

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 3-01-01 | 01 | 1 | SWEP-01 | Manual visual | Load on NQ1! 5M; scroll to known PDH/PDL/ONH/ONL sweep | N/A | ⬜ pending |
| 3-01-02 | 01 | 1 | SWEP-02 | Manual visual | Verify label does NOT appear on a mere touch without reversal | N/A | ⬜ pending |
| 3-01-03 | 01 | 1 | SWEP-03 | Manual visual | Debug labels confirm sweepActive=true, sweepDirection, sweepExtremePrice populated | N/A | ⬜ pending |
| 3-01-04 | 01 | 1 | SWEP-04 | Manual visual | Confirm sweep label at wick extreme, direction-coded color (red above / green below) | N/A | ⬜ pending |
| 3-02-01 | 02 | 2 | BOS-01 | Manual visual | Confirm bos5mSwingHigh/Low updates after confirmed sweep | N/A | ⬜ pending |
| 3-02-02 | 02 | 2 | BOS-02 | Manual visual | Find bar where high exceeded swing but closed below — no BOS label fires | N/A | ⬜ pending |
| 3-02-03 | 02 | 2 | BOS-03 | Manual visual | Inspect BOS line + arrow label color/direction after BOS bar | N/A | ⬜ pending |
| 3-02-04 | 02 | 2 | BOS-04 | Manual visual | TradingView replay: advance past 30 min after sweep with no BOS — label grays out, state resets | N/A | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

None — Pine Script has no automated test infrastructure. All validation is manual visual inspection on TradingView.

*Existing infrastructure covers all phase requirements (by manual protocol).*

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Sweep label fires on wick-reversal, not on touch | SWEP-01, SWEP-02 | Pine Script has no unit test framework | Scroll NQ1! 5M to a known PDH sweep bar; confirm label appears; find a touch-only bar and confirm no label |
| Sweep state vars exported correctly | SWEP-03 | Internal Pine vars require debug label inspection | Add temporary debug labels showing sweepActive/sweepDirection on the chart; verify after confirmed sweep |
| Sweep label grays out on 30-min timeout | BOS-04 | Requires real-time or replay elapsed time | TradingView replay: fire a sweep, advance >30 bars on 1M (or 6 bars on 5M) past the sweep with no BOS; confirm gray label |
| BOS line extends right indefinitely | BOS-03 | Visual inspection only | Confirm line.new with extend=extend.right renders correctly after BOS bar |
| No retroactive changes on replay | ROADMAP success criterion 4 | Requires replay comparison | Load indicator, note sweep/BOS bar positions; reload fresh; confirm same bars — no shifts |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or manual protocol documented
- [ ] Sampling continuity: no 3 consecutive tasks without at least a compile-check
- [ ] Wave 0 covers all MISSING references (N/A — no automated framework)
- [ ] No watch-mode flags
- [ ] Feedback latency < 15 minutes (manual replay)
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
