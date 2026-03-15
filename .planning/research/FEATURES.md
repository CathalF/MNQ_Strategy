# Feature Landscape

**Domain:** ICT/SMC TradingView Pine Script Indicators (NQ Futures SSR Setup)
**Researched:** 2026-03-15
**Confidence:** MEDIUM — Core ICT/SMC feature taxonomy drawn from known ecosystem indicators (Luxalgo SMC, ICT Concepts by LuxAlgo, community ICT tools) and the project's own strategy document. WebSearch unavailable during research session; ecosystem knowledge from training data (cutoff Aug 2025). Flag for validation if building beyond v1.

---

## Table Stakes

Features users expect from any ICT/SMC indicator. Missing = product feels incomplete or untrustworthy.

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Fair Value Gap (FVG) visualization | Core ICT concept; every SMC indicator draws FVGs. Users leave if absent. | Medium | 3-candle pattern detection; needs directional color-coding (bullish = green, bearish = red); shade the gap zone as a box |
| Order Block (OB) identification | Second most expected ICT element after FVG. Without it the "re-entry zone" is incomplete. | Medium | Must mark the last opposing-color candle before BOS; draw zone box with midpoint line |
| Break of Structure (BOS) lines | BOS is the shift-confirmation step every ICT trader watches for. | Medium | Horizontal line at swing point with directional arrow label; must be 5M close-confirmed (no wick-only BOS) |
| Liquidity sweep detection | The "Sweep" in SSR is the entire trigger for the setup. | High | Wick-through detection at named levels; reversal-within-N-candles confirmation logic |
| Key reference level overlays (PDH/PDL/ONH/ONL/VWAP) | These are the sweep targets. Without them the sweep detector has nothing to sweep. | Medium | Horizontal lines with text labels; computed from prior session and overnight session data; ET timezone required for NQ futures |
| Directional color-coding across all zones | Users visually scan; consistent bull=green / bear=red coloring is universal convention | Low | Apply to FVG boxes, OB boxes, BOS lines, sweep markers |
| Session time boundary display | ICT methodology is session-driven. London-NY Overlap and NY Open are primary setups windows. | Medium | Vertical lines or shaded background regions; configurable on/off |
| Visual on/off toggles per component | Every production SMC indicator provides input toggles. Users hide components they don't use. | Low | Boolean inputs in Pine Script settings for each major element |

---

## Differentiators

Features that set this indicator apart from generic SMC tools. Not expected by default, but high value once present.

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| SSR setup status panel (full sequence tracker) | Displays which phase of the 4-step SSR is currently active or invalidated. No generic SMC indicator does sequential-setup tracking. | High | On-chart table showing: Sweep detected (Y/N), BOS confirmed (Y/N), Zone found (Y/N), Confluence count. State machine with invalidation conditions and 30-min timeout. |
| HTF bias dashboard (4H structure + 1H BOS + VWAP) | Aggregates the 3-signal bias check into one glanceable panel. Eliminates the need to flip timeframes. | High | request.security() calls for 4H swing structure (HH/HL vs LH/LL) and 1H most recent BOS; VWAP positioning; BULLISH/BEARISH/CONFLICTED output |
| Sweep confirmation logic (wick-through + reversal filter) | Generic indicators flag any touch of a level. The reversal-within-1-3-candle rule dramatically reduces false sweep signals. | High | Requires state tracking across candles; not present in off-the-shelf SMC indicators |
| Zone confluence scoring | Counts how many confluence factors align with the FVG/OB zone (VWAP proximity, Fibonacci 50-79%, HTF OB overlap). Only marks "valid" when count >= 1. | High | Fib calculation requires knowing the impulse leg (sweep extreme to BOS candle); VWAP distance check; 15M/1H OB alignment check |
| BOS timeout / setup invalidation logic | Auto-clears a detected sweep if BOS doesn't confirm within 30 minutes. Prevents stale signals cluttering the chart. | Medium | Timer-based invalidation keyed to sweep candle timestamp |
| Breaker Block identification | Third-priority re-entry zone type (former S/R flip). Rarely implemented in free indicators. | Medium | Detect prior swing high/low that was broken, then retested from opposite side; marks flip zone |
| Volatility regime label (ATR-based) | Shows current vol state (NORMAL / HIGH / LOW) to inform position sizing decisions. Pairs well with the strategy's risk adjustment rules. | Medium | 14-period ATR on 1H vs 20-day ATR average; three-state output |
| News event no-trade zone marker | Shades the chart ±30 min around high-impact events. Prevents entries in the restricted window. | Medium | Requires economic calendar data — Pine Script has no native calendar feed; must use manual input or a custom session-based workaround |
| Multi-timeframe adaptive design | Works correctly regardless of current chart timeframe; HTF data always pulled from 1H and 4H. | Medium | Standard request.security() pattern; chart-timeframe-aware FVG/OB lookback windows |
| Swing point labeling (H, L, HH, HL, LH, LL) | Helps the trader see the structural context that feeds the HTF bias calculation. | Medium | ZigZag-style swing detection with classification labels |

---

## Anti-Features

Features to explicitly NOT build in v1. These either contradict the project's design principles, create architectural problems in Pine Script, or dilute the single-setup focus.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Automated trade execution / strategy mode | Explicitly out of scope. Adds regulatory risk and Pine Script strategy overhead (commission modeling, slippage, repainting concerns). Muddies the indicator's visual purpose. | Keep as pure indicator overlay; trader executes manually |
| P&L tracker / trade journal overlay | Requires persistent state that Pine Script cannot maintain reliably across sessions. Out of scope per PROJECT.md. | Use a separate spreadsheet or journaling tool |
| Position sizing calculator on-chart | Useful in isolation but requires account balance input which Pine Script cannot securely store. Adds complexity that belongs in a separate tool. | Document the formula in the strategy doc; handle manually |
| Full backtesting / strategy tester integration | Pine Script strategy tester mode requires rewriting the entire script as a strategy rather than an indicator. Fundamentally different execution model. | Use chart replay mode manually for backtesting validation |
| Alert system (v1) | Listed as out-of-scope in PROJECT.md. TradingView alerts require careful condition design to avoid excessive firing; adds scope. | Defer to v2 after visual validation is complete |
| Multiple simultaneous SMC setups tracking | The SSR is the ONLY setup traded. Tracking multiple open setups adds state complexity and visual clutter. | One active SSR context at a time; invalidate on timeout |
| Generic Wyckoff / Elliott Wave overlays | Different methodology; not part of the SSR system. Would confuse the indicator's purpose. | Out of scope entirely |
| Fibonacci auto-drawing | Drawing full Fib retracements adds visual noise. Confluence check only needs to know if the zone falls in the 50-79% range of the impulse — a calculated comparison, not a drawn tool. | Compute Fib check internally; do not draw Fib levels on chart |
| Prop firm progress tracker on chart | Separate concern per PROJECT.md. Adds unrelated state management. | Handle in spreadsheet or prop firm dashboard |
| Real-time economic calendar data feed | Pine Script has no native calendar API. Attempting to fetch it via `request.security()` or external data would be unreliable and complex. | Provide manual input field for high-impact event time; trader fills it each morning |

---

## Feature Dependencies

```
PDH/PDL/ONH/ONL computation
  → Liquidity sweep detection (needs named levels as sweep targets)
  → Key reference level display (PDH/PDL lines are the artifact)

Liquidity sweep detection
  → SSR setup tracker Phase 1 (sweep is the trigger)
  → Sweep confirmation logic (wick-through + reversal filter)

Sweep detected (Phase 1 complete)
  → BOS detection (Phase 2 — only scan for BOS after sweep)
  → BOS timeout / invalidation (30-min timer starts at sweep candle)

BOS confirmed (Phase 2 complete)
  → FVG identification (Phase 3 — scan between sweep and BOS candles)
  → Order Block identification (Phase 3 — same scan window)
  → Breaker Block identification (Phase 3 — fallback if no FVG/OB)

FVG or OB zone identified (Phase 3 complete)
  → Zone confluence scoring (Phase 4 — VWAP, Fib, HTF OB checks)
  → SSR valid setup signal (Phase 4 complete → confluence_count >= 1)

HTF bias dashboard
  → request.security() for 4H structure (independent, always running)
  → request.security() for 1H BOS (independent, always running)
  → VWAP computation (independent, always running)

Session time boundaries
  → Sweep detection gating (only flag sweeps inside valid session windows)
  → SSR validity (no new entries outside session hours)

Volatility regime label
  → ATR computation on 1H (via request.security())
  → Independent display; does not gate other features in v1
```

---

## MVP Recommendation

Prioritize for v1 (all four SSR phases must work together as a system):

1. **Key reference levels** (PDH/PDL/ONH/ONL/VWAP) — sweep targets must exist before sweep detection is meaningful
2. **Session time boundaries** — gates when the system looks for setups
3. **Liquidity sweep detection with confirmation filter** — SSR Phase 1; the core trigger
4. **BOS detection with 30-min timeout** — SSR Phase 2; confirms the structural shift
5. **FVG visualization** (priority re-entry zone) — SSR Phase 3
6. **Order Block identification** (secondary re-entry zone) — SSR Phase 3 fallback
7. **Zone confluence scoring** (VWAP + Fib range + HTF OB) — SSR Phase 4 gate
8. **HTF bias dashboard** (4H + 1H + VWAP) — required pre-market analysis; missing it makes the indicator incomplete for the SSR workflow
9. **SSR setup status panel** — ties all phases together; the key differentiator

Defer:
- **Breaker Block** — low-priority Phase 3 fallback; only needed when FVG and OB both absent. Adds complexity; implement in v2
- **Volatility regime label** — useful but not required for setup detection; v2
- **News event no-trade zone** — manual workaround is acceptable for v1; defer until event input UX is designed
- **Alert system** — explicitly deferred per PROJECT.md
- **Swing point labeling (HH/HL/LH/LL)** — useful for context but the HTF bias result is what the trader acts on; can follow after v1 validation

---

## Ecosystem Notes

**Known comparable indicators (confidence: MEDIUM — from training data, verify on TradingView Public Library):**

- **ICT Concepts by LuxAlgo** — the dominant public SMC indicator; draws FVGs, OBs, BOS/CHoCH, liquidity levels. Does NOT do sequential SSR setup tracking or session-gated confirmation logic. Primary benchmark for visual conventions.
- **Smart Money Concepts (SMC) by LuxAlgo** — similar feature set, more automated signal generation. Does not implement the SSR phase-gate logic or the wick-reversal sweep confirmation rule used in this project.
- **Generic community ICT indicators** — typically implement individual ICT concepts (FVG only, OB only) without combining them into a validated sequential setup framework.

**What this project does differently:** The SSR setup tracker treats the four ICT phases as a sequential state machine with invalidation conditions. That is not a standard feature in any public ICT/SMC indicator. It is the primary differentiator.

---

## Sources

- Project strategy document: `NQ_Strategy_ClaudeCode.md` (HIGH confidence — primary source)
- Project requirements: `.planning/PROJECT.md` (HIGH confidence — primary source)
- ICT/SMC indicator ecosystem: Training data knowledge of TradingView public library indicators as of Aug 2025 (MEDIUM confidence — verify current state on TradingView)
- Pine Script v6 capabilities: Training data (MEDIUM confidence — verify against Pine Script v6 release notes for any changes post-Aug 2025)
