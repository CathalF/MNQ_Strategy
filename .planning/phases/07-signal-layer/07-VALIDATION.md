---
phase: 7
slug: signal-layer
status: draft
nyquist_compliant: false
wave_0_complete: true
created: 2026-03-23
---

# Phase 7 — Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | Manual visual validation — TradingView Pine Editor + chart replay |
| **Config file** | none — Pine Script; no automated test runner |
| **Quick run command** | Paste updated `.pine` file into TradingView Pine Editor → click "Add to chart" (compile check) |
| **Full suite command** | Enable Bar Replay on chart with known SSR setups → step through 3+ confirmation bars, inspect arrows and alert dialog |
| **Estimated runtime** | ~2 minutes per full validation pass |

---

## Sampling Rate

- **After every task commit:** Paste updated `.pine` into TradingView Pine Editor → confirm "Added to chart" (no compile error)
- **After every plan wave:** Full replay session — step through 3+ SSR confirmation bars, verify label fires once, inspect label text, open Create Alert dialog
- **Before `/gsd:verify-work`:** Full suite must pass: arrows visible, labels readable, both alert conditions wirable, toggle works
- **Max feedback latency:** ~2 minutes

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 7-01-01 | 01 | 1 | SIGNAL-04 | manual | n/a — TradingView Pine Editor compile check | N/A | ⬜ pending |
| 7-01-02 | 01 | 1 | SIGNAL-01, SIGNAL-02, SIGNAL-03 | manual | n/a — TradingView Pine Editor compile check | N/A | ⬜ pending |
| 7-01-03 | 01 | 1 | SIGNAL-01, SIGNAL-02, SIGNAL-03 | manual | n/a — chart replay, inspect label fires once | N/A | ⬜ pending |
| 7-02-01 | 02 | 1 | ALRT-01, ALRT-02, ALRT-03 | manual | n/a — TradingView Pine Editor compile check | N/A | ⬜ pending |
| 7-02-02 | 02 | 1 | ALRT-01, ALRT-02 | manual | n/a — open Create Alert dialog, verify both conditions wirable | N/A | ⬜ pending |
| 7-02-03 | 02 | 1 | ALRT-03 | manual | n/a — trigger test alert, inspect notification message fields | N/A | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

Existing infrastructure covers all phase requirements.

Pine Script indicator files require no test infrastructure — there are no test files to create, no frameworks to install, and no automated runners. All validation is performed directly in TradingView's chart environment.

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| Green arrowup label appears once below bullish confirmation bar | SIGNAL-01 | Pine Script visual output; no automated assertion framework | Chart replay → step to a bullish SSR confirmation bar → verify single green label below bar |
| Red arrowdown label appears once above bearish confirmation bar | SIGNAL-02 | Pine Script visual output; no automated assertion framework | Chart replay → step to a bearish SSR confirmation bar → verify single red label above bar |
| Label text format: `"SSR BUY | 19875.50 | Conf:2"` | SIGNAL-03 | Label text is runtime-generated; cannot be unit tested | Hover label in chart → inspect tooltip text matches format |
| Toggle off hides arrows; toggle on restores them | SIGNAL-04 | UI interaction only | Open indicator settings → toggle "Signal Arrows" off → confirm arrows hidden → toggle on → confirm restored |
| "SSR Buy Signal" in TradingView alert Condition dropdown | ALRT-01 | TradingView dialog is external UI | Open Create Alert dialog → confirm "SSR Buy Signal" appears in Condition dropdown |
| "SSR Sell Signal" in TradingView alert Condition dropdown | ALRT-02 | TradingView dialog is external UI | Open Create Alert dialog → confirm "SSR Sell Signal" appears in Condition dropdown |
| Alert message contains ticker, time, mid price, stop price | ALRT-03 | Alert fires via TradingView notification system | Create alert with each condition → trigger on replay bar → inspect notification message for required fields |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 2 minutes
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
