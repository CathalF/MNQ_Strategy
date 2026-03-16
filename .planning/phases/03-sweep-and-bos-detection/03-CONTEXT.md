# Phase 3: Sweep and BOS Detection - Context

**Gathered:** 2026-03-16
**Status:** Ready for planning

<domain>
## Phase Boundary

Detect confirmed liquidity sweeps at key tracked levels and watch for a 5M break of structure, advancing the SSR state machine through phases 1 and 2 (sweep → BOS). Auto-invalidate if no BOS occurs within 30 minutes of the sweep. Draw sweep markers and BOS visuals on chart. Zone detection and confluence scoring are Phase 4 and 5 respectively.

</domain>

<decisions>
## Implementation Decisions

### Sweep marker visuals
- Style: arrow label (`label.style_arrow_up` / `label.style_arrow_down`) pointing at the swept candle — no horizontal line added for the sweep itself
- Text: level name + lightning bolt — e.g. `"PDH ⚡"`, `"ONL ⚡"`, `"5M SW ⚡"`
- Position: at the wick extreme of the confirmation candle, direction-coded (bearish sweep = red label above bar; bullish sweep = green label below bar)
- Persistence: sweep marker stays visible through the entire setup lifecycle; grays out (muted neutral color) when the setup is invalidated (30-min timeout or replaced by a new sweep)

### Multiple sweeps / state replacement
- One active sweep at a time (matches strategy rule)
- If a new sweep fires while BOS is pending: new sweep replaces the old — old sweep marker grays out immediately, state resets, new sweep starts fresh
- After a complete setup (BOS confirmed), state machine resets immediately — new sweeps can be detected without any cooldown
- No cooldown period between setups

### BOS drawing
- LINE: horizontal line at the broken swing point price, extending right indefinitely (`extend.right`) using `linePool`
- ARROW: label at the BOS candle using `label.style_arrow_up` (bullish BOS) or `label.style_arrow_down` (bearish BOS); text = `"BOS ↑"` or `"BOS ↓"`
- Color: green for bullish BOS, red for bearish BOS (consistent with Phase 1 color scheme)
- Both the label and the horizontal line are drawn when BOS fires

### Session gating for sweep detection
- Sweeps are detected in ALL sessions EXCEPT Midday Chop (11:00–13:30 ET) — so Asia, London, London-NY, NY Open, NY Afternoon, Power Hour, and overnight are all active
- The 30-minute BOS timeout window runs on wall-clock time continuously — it does not pause if the window crosses into Midday Chop
- Level priority: key levels (PDH, PDL, ONH, ONL) take priority. Swing-point sweeps (5M/15M) are only detected and drawn if no key level was swept on the same bar. This reduces false-signal noise on busy NQ price action.

### Claude's Discretion
- Exact pivot left/right bar parameters for 5M swing point detection (likely `ta.pivothigh(high, 3, 3)` or similar — researcher should evaluate sensitivity on NQ 5M)
- Whether "session high/low" for the current active session is tracked as a running max/min (similar to the CDH/CDL pattern) or derived from a fixed window
- Gray-out color value for invalidated sweep markers (neutral/muted, must not conflict with active green/red)
- Exact `linePool` FIFO cap values for BOS lines (within the established 500-object budget)

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `prevDayHigh`, `prevDayLow`: locked PDH/PDL values — direct sweep level targets
- `prevDayLow`, `onHigh`, `onLow`: PDL, ONH, ONL sweep targets
- `linePool`, `labelPool`: shared FIFO drawing pools — BOS lines go into `linePool`, sweep/BOS labels into `labelPool`
- `MAX_LEVEL_LINES`, `MAX_LEVEL_LABELS`: pool size constants, may need increase for Phase 3 drawing budget
- `barstate.isconfirmed` pattern: already established and MANDATORY for all state updates
- `inMiddayChop`: boolean already computed — use directly as sweep gate exclusion (`not inMiddayChop`)
- `isNewTradingDay`: use to reset sweep state at day rollover

### Established Patterns
- Green = bullish direction, red = bearish direction (Phase 1)
- `label.style_arrow_up` / `label.style_arrow_down` style not yet used — establishes a new visual layer for detection events
- All `var` state updates inside `if barstate.isconfirmed` blocks
- Floating labels at `barstate.islast` for right-edge anchored labels; detection event labels are placed at the event bar (not floating)

### Integration Points
- Phase 3 must expose: `sweepActive` (bool), `sweepDirection` (string), `sweepExtremePrice` (float), `sweepCandleBar` (int), `bosConfirmed` (bool), `bosPrice` (float), `bosBar` (int) — these feed Phase 4 zone detection
- BOS price level stored as `bosPrice` — Phase 5 confluence uses this as the impulse leg endpoint for Fibonacci calculation
- Session detection booleans (`inAsia`, `inLondon`, `inMiddayChop`, etc.) already computed — Phase 3 gates on `not inMiddayChop`

</code_context>

<specifics>
## Specific Ideas

- The key-level priority rule (suppress swing sweeps when a key level was also swept) prevents the chart from showing two overlapping sweep labels on the same bar — cleaner readout
- The gray-out on invalidation is important for replay review: you can see the sweep happened and then understand why no BOS followed
- "Wall-clock time" for the 30-min timeout means counting bars from sweep confirmation: on 5M chart = 6 bars; on 1M chart = 30 bars. Researcher should clarify how to make this timeframe-agnostic.

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within Phase 3 scope.

</deferred>

---

*Phase: 03-sweep-and-bos-detection*
*Context gathered: 2026-03-16*
