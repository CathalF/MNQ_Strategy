# Milestones: NQ SSR TradingView Indicator

## v1.0 — Full SSR Detection Indicator

**Shipped:** 2026-03-22
**Phases:** 1–6 (last phase: 6)

### What shipped

- **Phase 1 — Foundation:** indicator() scaffold, FIFO drawing pools, session shading (5 windows: London-NY Overlap, NY Open Drive, Midday Chop, NY Afternoon, Power Hour), PDH/PDL/ONH/ONL reference levels, RTH-anchored VWAP
- **Phase 2 — HTF Bias Engine:** 4H structural bias (HH/HL vs LH/LL), 1H BOS direction, VWAP positioning, volatility regime (ATR-based), on-chart bias dashboard panel
- **Phase 3 — Sweep and BOS Detection:** wick-reversal sweep detection at all key levels, 5M close-confirmed BOS state machine, 30-min wall-clock timeout invalidation
- **Phase 4 — Zone Detection:** FVG identification (3-candle no-overlap) and Order Block identification (last opposing candle before BOS) in sweep-to-BOS range; invalidation when no zone found
- **Phase 5 — Confluence and SSR Status Panel:** VWAP proximity scoring, Fib 50-79% range check, HTF OB overlap; SSR four-phase status panel (top-right); zone border mutation on confluence
- **Phase 6 — Polish and Toggles:** 8 input.bool() toggles for all visual components; toggle gates wired to all drawing creation sites; color audit; MTF validation

### Requirements covered

FNDN-01 through FNDN-05, LVLS-01 through LVLS-05, SESS-01 through SESS-04, MTF-01 through MTF-03, BIAS-01 through BIAS-05, VOLT-01 through VOLT-03, SWEP-01 through SWEP-04, BOS-01 through BOS-04, ZONE-01 through ZONE-05, CONF-01 through CONF-04, SSRP-01 through SSRP-04
