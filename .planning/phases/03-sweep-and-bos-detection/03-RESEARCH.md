# Phase 3: Sweep and BOS Detection - Research

**Researched:** 2026-03-16
**Domain:** Pine Script v6 — liquidity sweep detection, break of structure state machine, pivot-based swing detection, drawing object mutation
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Sweep marker visuals**
- Style: `label.style_arrow_up` / `label.style_arrow_down` pointing at the swept candle — no horizontal line added for the sweep itself
- Text: level name + lightning bolt — e.g. `"PDH ⚡"`, `"ONL ⚡"`, `"5M SW ⚡"`
- Position: at the wick extreme of the confirmation candle, direction-coded (bearish sweep = red label above bar; bullish sweep = green label below bar)
- Persistence: sweep marker stays visible through the entire setup lifecycle; grays out (muted neutral color) when the setup is invalidated (30-min timeout or replaced by a new sweep)

**Multiple sweeps / state replacement**
- One active sweep at a time (matches strategy rule)
- If a new sweep fires while BOS is pending: new sweep replaces the old — old sweep marker grays out immediately, state resets, new sweep starts fresh
- After a complete setup (BOS confirmed), state machine resets immediately — new sweeps can be detected without any cooldown
- No cooldown period between setups

**BOS drawing**
- LINE: horizontal line at the broken swing point price, extending right indefinitely (`extend.right`) using `linePool`
- ARROW: label at the BOS candle using `label.style_arrow_up` (bullish BOS) or `label.style_arrow_down` (bearish BOS); text = `"BOS ↑"` or `"BOS ↓"`
- Color: green for bullish BOS, red for bearish BOS (consistent with Phase 1 color scheme)
- Both the label and the horizontal line are drawn when BOS fires

**Session gating for sweep detection**
- Sweeps are detected in ALL sessions EXCEPT Midday Chop (11:00–13:30 ET) — so Asia, London, London-NY, NY Open, NY Afternoon, Power Hour, and overnight are all active
- The 30-minute BOS timeout window runs on wall-clock time continuously — it does not pause if the window crosses into Midday Chop
- Level priority: key levels (PDH, PDL, ONH, ONL) take priority. Swing-point sweeps (5M/15M) are only detected and drawn if no key level was swept on the same bar. This reduces false-signal noise on busy NQ price action.

### Claude's Discretion
- Exact pivot left/right bar parameters for 5M swing point detection (likely `ta.pivothigh(high, 3, 3)` or similar — researcher should evaluate sensitivity on NQ 5M)
- Whether "session high/low" for the current active session is tracked as a running max/min (similar to the CDH/CDL pattern) or derived from a fixed window
- Gray-out color value for invalidated sweep markers (neutral/muted, must not conflict with active green/red)
- Exact `linePool` FIFO cap values for BOS lines (within the established 500-object budget)

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within Phase 3 scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| SWEP-01 | Indicator detects when price wicks through a key level (PDH, PDL, ONH, ONL, session highs/lows, 5M/15M swing points) | Sweep detection logic: wick pierces level, confirmed candle close reverses back inside; `barstate.isconfirmed` gates all detection |
| SWEP-02 | Sweep confirmation requires price to reverse back through the level within 1-3 candles | 1-3 candle window stored as `sweepPendingBars` counter; reversal = close back on origin side of swept level |
| SWEP-03 | Sweep direction and extreme price are stored for downstream SSR phases | `sweepActive`, `sweepDirection`, `sweepExtremePrice`, `sweepCandleBar` exported as module-level vars |
| SWEP-04 | Sweep markers drawn on chart with labels showing which level was swept | `label.style_arrow_up/down` at wick extreme; gray-out via `label.set_color()` + `label.set_textcolor()` on invalidation |
| BOS-01 | After a confirmed sweep, indicator scans for price breaking the most recent opposing 5M swing point | `ta.pivothigh`/`ta.pivotlow` with `(high/low, 3, 3)` inside `request.security("", "5")` context |
| BOS-02 | BOS requires candle CLOSE beyond the swing point (not just wick) | Check `close > bosTargetLevel` (not `high`), all inside `barstate.isconfirmed` block |
| BOS-03 | BOS lines drawn on chart with directional arrows (bullish/bearish) | Horizontal `line.new(extend=extend.right)` into `linePool`; arrow label into `labelPool` |
| BOS-04 | If 30+ minutes pass after sweep with no BOS, the setup is automatically invalidated | Use `(time - sweepTime) >= 30 * 60 * 1000` (millisecond comparison) — timeframe-agnostic wall-clock check |
</phase_requirements>

---

## Summary

Phase 3 adds the first active detection layer to the SSR indicator: liquidity sweep identification followed by a 5M break of structure. The core challenge is implementing a two-stage state machine — (1) detect sweep, (2) watch for BOS or timeout — using Pine Script's confirmed-bar model, while keeping all drawing objects mutable (gray-out on invalidation) rather than creating new objects.

The sweep detection algorithm is straightforward: a bar whose wick crosses a tracked level, followed by a close back through that level within 1–3 candles. The BOS detection watches for a close beyond the most recent opposing 5M swing point. Both use `barstate.isconfirmed` gating to prevent repainting. The 30-minute timeout is computed as a wall-clock millisecond comparison (`time - sweepTime >= 1_800_000`) which is inherently timeframe-agnostic and avoids bar-count arithmetic.

The state machine exposes six downstream variables (`sweepActive`, `sweepDirection`, `sweepExtremePrice`, `sweepCandleBar`, `bosConfirmed`, `bosPrice`, `bosBar`) that Phase 4 consumes for zone detection. Drawing budget is the primary accounting risk: Phase 3 adds sweep labels + BOS labels + BOS lines on top of Phase 1–2 objects, so pool cap values must be sized to stay within the 500-per-type global limit.

**Primary recommendation:** Use wall-clock timestamp comparison for the 30-min timeout, `ta.pivothigh(high, 3, 3)` inside a 5M `request.security()` call for swing point detection, and `label.set_color()` + `label.set_textcolor()` to mutate the sweep label to gray on invalidation rather than deleting and recreating it.

---

## Standard Stack

### Core
| Library / Built-in | Version | Purpose | Why Standard |
|---------------------|---------|---------|--------------|
| `ta.pivothigh` / `ta.pivotlow` | Pine v6 built-in | Swing high/low detection | Official built-in; confirms only at closed bars; no lookahead; works inside `request.security()` |
| `barstate.isconfirmed` | Pine v6 built-in | Repaint prevention gate | MANDATORY per project — all state updates inside this guard |
| `label.set_color()` / `label.set_textcolor()` / `label.set_text()` | Pine v6 built-in | Mutate existing label appearance | Avoids creating new label objects on invalidation; preserves bar_index position |
| `time` (UNIX ms) | Pine v6 built-in | Wall-clock elapsed time for 30-min timeout | Timeframe-agnostic; subtract `sweepTime` from current `time` and compare to 1,800,000 ms |
| `request.security()` (5M) | Pine v6 built-in | 5M pivot data when chart is not 5M | Existing pattern in codebase; tuple return to avoid extra call budget |

### Supporting
| Library / Built-in | Version | Purpose | When to Use |
|---------------------|---------|---------|-------------|
| `timeframe.in_seconds()` | Pine v6 built-in | Convert timeframe string to seconds | Optional: can derive chart bar duration to validate pivot lag vs. session time constraints |
| `math.max` / `math.min` | Pine v6 built-in | Session high/low running accumulator | Same CDH/CDL pattern already in codebase |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| Wall-clock `time` comparison for timeout | Bar-count arithmetic (`bar_index - sweepBar >= N`) | Bar count requires knowing chart TF; breaks on non-5M charts; wall-clock is always correct |
| Mutating existing sweep label via `label.set_color()` | Delete + recreate label on gray-out | Recreating changes bar_index; mutation is cleaner and preserves exact candle position |
| `ta.pivothigh(high, 3, 3)` inside 5M security context | Chart-native `ta.pivothigh` on non-5M chart | Chart-native pivots on 1M would be too noisy; 5M security context gives consistent pivot granularity |

**Installation:** No new packages — all functionality is Pine Script v6 built-ins.

---

## Architecture Patterns

### Recommended Structure for Phase 3 Code Block

```
// ── SWEEP DETECTION STATE ─────────────────────────────────────────────────────
// vars: sweepActive, sweepDirection, sweepLevelName, sweepExtremePrice,
//       sweepCandleBar, sweepTime, sweepLabel (label ID for mutation)
//       pendingBars (1-3 candle reversal window counter)

// ── SESSION HIGH/LOW TRACKERS ─────────────────────────────────────────────────
// vars: sessionHigh, sessionLow (running max/min, reset at session boundaries)

// ── 5M PIVOT DATA ─────────────────────────────────────────────────────────────
// Expand existing 5M security call (or add pivot tuple to 1H call if already at limit)
// vars: p5m_ph, p5m_pl (most recent confirmed 5M swing high/low)

// ── SWEEP DETECTION LOGIC ─────────────────────────────────────────────────────
// Inside barstate.isconfirmed, not inMiddayChop
// Priority: key level sweep first; swing sweep only if no key sweep

// ── BOS DETECTION LOGIC ───────────────────────────────────────────────────────
// Inside barstate.isconfirmed, when sweepActive
// Timeout check: (time - sweepTime) >= 1_800_000

// ── SWEEP/BOS DRAWINGS ────────────────────────────────────────────────────────
// Sweep label: label.new at event bar; store ID for later mutation
// BOS line: line.new(extend=extend.right) → linePool
// BOS label: label.new → labelPool
```

### Pattern 1: Sweep Detection — Wick-Reversal on Confirmed Bar

**What:** Detect a swept level by checking if the current bar's wick exceeded the level AND the close reversed back through it, all on a confirmed bar.

**When to use:** Every confirmed bar when not in Midday Chop and no active sweep is pending confirmation.

**Example:**
```pine
// Source: barstate.isconfirmed pattern (established in project Phase 1)
// Bearish sweep of PDH: wick above, close back below
bool bearishSweepPDH = barstate.isconfirmed
    and not inMiddayChop
    and not na(prevDayHigh)
    and high > prevDayHigh   // wick pierces
    and close < prevDayHigh  // close reverses back below

// Bullish sweep of PDL: wick below, close back above
bool bullishSweepPDL = barstate.isconfirmed
    and not inMiddayChop
    and not na(prevDayLow)
    and low < prevDayLow     // wick pierces
    and close > prevDayLow   // close reverses back above
```

**Note:** This is single-candle confirmation (close of same bar reversed). The CONTEXT.md allows 1-3 candles for reversal. Single-candle is strictest and least noisy; the 1-3 candle window is an extension requiring a `pendingBars` counter (see Pattern 3).

### Pattern 2: Wall-Clock 30-Minute Timeout

**What:** Use UNIX millisecond timestamps to measure elapsed wall-clock time since sweep — inherently timeframe-agnostic.

**When to use:** Every confirmed bar after a sweep fires, inside the sweep-active state.

**Example:**
```pine
// Source: Pine Script Concepts/Time docs — time variable holds UNIX ms of bar open
var int sweepTimeMs = na  // capture time (UNIX ms) when sweep fired

// On timeout check (every confirmed bar while sweep is active):
if sweepActive and barstate.isconfirmed
    int elapsed = time - sweepTimeMs  // milliseconds elapsed since sweep
    if elapsed >= 30 * 60 * 1000     // 1,800,000 ms = 30 minutes
        // Invalidate: gray out sweep label, reset state
        label.set_color(sweepLabel, color.new(color.gray, 50))
        label.set_textcolor(sweepLabel, color.gray)
        sweepActive := false
```

**Why this works on all timeframes:** On a 1M chart, 30 bars = 30 minutes. On a 15M chart, 2 bars = 30 minutes. The ms comparison `time - sweepTimeMs` counts the same 30 real-world minutes regardless of chart TF.

### Pattern 3: 1-3 Candle Reversal Window with Pending Counter

**What:** Track a sweep candidate (wick crossed level) and look for close-back-through within 1-3 candles.

**When to use:** If single-bar reversal fires too infrequently on NQ (price wicks through and doesn't close back on same bar). This adds a short pending window.

**Example:**
```pine
// Source: pattern derived from barstate.isconfirmed + var counter
var bool  pendingSweep     = false
var int   pendingBars      = 0
var float pendingLevel     = na
var bool  pendingDirection = false  // true = bearish sweep candidate

if barstate.isconfirmed and not inMiddayChop
    if not pendingSweep and not sweepActive
        // Start pending: wick crossed a level but not yet reversed
        if not na(prevDayHigh) and high > prevDayHigh and close >= prevDayHigh
            pendingSweep     := true
            pendingBars      := 0
            pendingLevel     := prevDayHigh
            pendingDirection := true   // bearish (swept above)

    if pendingSweep
        pendingBars += 1
        if pendingDirection and close < pendingLevel
            // Confirmed bearish sweep — promote to active
            pendingSweep := false
            sweepActive  := true
            // ... draw label, store state
        else if not pendingDirection and close > pendingLevel
            // Confirmed bullish sweep
            pendingSweep := false
            sweepActive  := true
            // ...
        else if pendingBars >= 3
            // No reversal within 3 bars — cancel pending, not a sweep
            pendingSweep := false
```

### Pattern 4: 5M Swing Point via request.security()

**What:** Pull 5M pivot highs/lows into the chart script for BOS target identification.

**When to use:** Chart is not on 5M timeframe, or to ensure consistent BOS targets regardless of chart TF.

**Example:**
```pine
// Source: established MTF pattern in project (01-01) + Pine Script request.security() docs
// Expand existing 5M tuple OR add a new 5M call if budget allows
// Project budget: currently 2 calls (4H + 1H); one more is safe under the 40-call limit

[p5m_ph, p5m_pl] = request.security(
    syminfo.tickerid, "5",
    [ta.pivothigh(high, 3, 3), ta.pivotlow(low, 3, 3)],
    lookahead = barmerge.lookahead_off
)

// Track most recent 5M swing points
var float bos5mSwingHigh = na
var float bos5mSwingLow  = na

if barstate.isconfirmed
    if not na(p5m_ph)
        bos5mSwingHigh := p5m_ph
    if not na(p5m_pl)
        bos5mSwingLow := p5m_pl
```

**Why 3,3 for pivots:** `pivothigh(high, 3, 3)` means 3 bars to the left and 3 bars to the right must be lower. On 5M NQ this produces roughly 1–4 significant swings per hour — enough for BOS targets without excessive noise. Fewer bars (e.g., 2,2) will fire more frequently but on less significant swings. More bars (e.g., 5,5) will fire less often but with 25-minute confirmation lag. The 3,3 value is the recommended starting point; the planner should document this as a tunable constant.

**Pivot lag note:** `ta.pivothigh(high, 3, 3)` fires non-na 3 bars AFTER the actual swing high. On a 5M chart, this is a 15-minute lag. This is acceptable for BOS targets (structural, not entry-precise) but the planner should note that `bos5mSwingHigh` reflects a swing from ~15 minutes ago.

### Pattern 5: BOS Detection — Close-Only Trigger

**What:** Confirm BOS only when a candle CLOSES beyond the opposing swing point, not just wicks.

**When to use:** Every confirmed bar while `sweepActive == true`.

**Example:**
```pine
// Source: BOS-02 requirement — close-only, no wick trigger
// Bullish sweep → watch for bearish BOS (close below swing low)
// Bearish sweep → watch for bullish BOS (close above swing high)

if sweepActive and barstate.isconfirmed
    if sweepDirection == "BEARISH" and not na(bos5mSwingHigh)
        if close > bos5mSwingHigh  // CLOSE above swing high = bullish BOS
            bosConfirmed := true
            bosPrice     := bos5mSwingHigh
            bosBar       := bar_index
            sweepActive  := false
            // Draw BOS line + arrow label

    else if sweepDirection == "BULLISH" and not na(bos5mSwingLow)
        if close < bos5mSwingLow   // CLOSE below swing low = bearish BOS
            bosConfirmed := true
            bosPrice     := bos5mSwingLow
            bosBar       := bar_index
            sweepActive  := false
            // Draw BOS line + arrow label
```

### Pattern 6: Session High/Low Tracking (CDH/CDL Style)

**What:** Track the running high and low of the currently active session as sweep targets.

**When to use:** For the session high/low sweep targets required in SWEP-01.

**Example:**
```pine
// Source: identical to CDH/CDL pattern in existing codebase (Phase 1)
// Reset session highs/lows at the boundary of each active session
var float sessionHigh = na
var float sessionLow  = na

// Reset on any new session start (crude but effective)
if (isAsiaStart or isLondonStart or isLondonNYStart or isNYOpenStart
    or isNYAfternoonStart or isPowerHourStart) and barstate.isconfirmed
    sessionHigh := high
    sessionLow  := low
else if barstate.isconfirmed
    sessionHigh := na(sessionHigh) ? high : math.max(sessionHigh, high)
    sessionLow  := na(sessionLow)  ? low  : math.min(sessionLow, low)
```

**Design note:** Session high/low targets are the current-session extremes. A sweep of the session high means price wicked above the session's developing high and closed back below it — this requires the session high to be committed BEFORE the current bar's high (i.e., use the prior confirmed bar's session high value, `sessionHigh[1]`). Otherwise a new session high on the same bar could trigger a false sweep read.

### Pattern 7: Sweep Label Gray-Out on Invalidation

**What:** Mutate the active sweep label's color to gray without deleting and recreating it.

**When to use:** On 30-min timeout OR when a new sweep replaces the current one.

**Example:**
```pine
// Source: label.set_color() / label.set_textcolor() — Pine v6 label mutation functions
var label sweepLabelId = na

// On invalidation:
if not na(sweepLabelId)
    label.set_color(sweepLabelId,    color.new(color.gray, 50))
    label.set_textcolor(sweepLabelId, color.new(color.gray, 30))
```

**Gray-out color recommendation:** `color.new(color.gray, 50)` for the label background and `color.new(color.gray, 30)` for the text. This is neutral, does not conflict with the active green/red scheme, and has enough opacity to remain visible for replay review. (Claude's Discretion item from CONTEXT.md resolved here.)

### Anti-Patterns to Avoid

- **Deleting and recreating sweep label on gray-out:** Loses the exact bar_index position of the sweep event; use `label.set_color()` mutation instead.
- **Using `close[1]` inside `request.security()` without `lookahead_off`:** Causes lookahead repainting. All existing security calls already use `lookahead_off` — do not change this.
- **Bar-count-based timeout:** `bar_index - sweepBar >= 6` assumes 5M chart. On a 1M chart this fires in 6 minutes. Use wall-clock ms comparison exclusively.
- **Checking `high > level` for BOS trigger:** BOS requires close, not wick. Gate BOS strictly on `close > bos5mSwingHigh`.
- **Detecting sweep on unconfirmed bar:** `high` and `low` are live on unconfirmed bars; a sweep detected on an unconfirmed bar may repaint when the bar closes differently. All sweep detection must be inside `if barstate.isconfirmed`.
- **Using `ta.pivothigh()` directly on chart without 5M security context:** On a 1M chart, `ta.pivothigh(high, 3, 3)` produces pivots from 6-minute windows — too noisy for NQ BOS targets.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Pivot/swing high detection | Custom highest-bar loop | `ta.pivothigh(high, N, N)` | Built-in handles the rightbars lookahead lag correctly; custom loops either repaint or require complex bar-offset bookkeeping |
| Elapsed time calculation | Bar-count math per timeframe | `time - sweepTimeMs` (UNIX ms) | Bar count is TF-dependent; ms subtraction is always correct regardless of chart resolution |
| Label color mutation | Delete + new label | `label.set_color()`, `label.set_textcolor()` | Mutation preserves bar_index anchoring and saves label budget |
| VWAP bias threshold | Custom VWAP computation | `vwapBias` already computed in Phase 2 | Already in state; no new computation needed |

**Key insight:** Pine's built-in pivot functions are the only repaint-safe way to identify confirmed swing extremes. Any custom "rolling maximum" approach suffers from the classic Pine repainting trap on the rightbars confirmation lag.

---

## Common Pitfalls

### Pitfall 1: Session High/Low as Sweep Target Must Use Prior Bar Value

**What goes wrong:** If `sessionHigh` is updated on bar N (a new session high), and you check `high[0] > sessionHigh` on the same bar, the condition fires immediately on a new high — which is not a sweep, it's just the session high extending.

**Why it happens:** The running max is updated at the same confirmed bar where the wick check runs, so they race.

**How to avoid:** Use `sessionHigh[1]` (previous confirmed bar's session high) as the sweep target level. The current bar's wick must exceed yesterday's / prior-bar's session high, and its close must reverse back — only then is it a valid sweep.

**Warning signs:** Sweep labels firing on every new session high extension bar.

### Pitfall 2: Pivot Lag and BOS Target Staleness

**What goes wrong:** `ta.pivothigh(high, 3, 3)` fires 3 bars after the actual swing high. In a fast NQ move, the BOS target could be 15 minutes old. Price may have already traded far beyond it before `bos5mSwingHigh` is updated.

**Why it happens:** The rightbars parameter requires 3 confirmed bars after the pivot to verify it is a true local high.

**How to avoid:** This is acceptable for structural BOS targets — document the 15-minute lag as a known characteristic. For the sweep-to-BOS phase, the BOS target is the most-recently-confirmed swing, which is the correct structural level. Choosing fewer rightbars (e.g., 2) reduces the lag to 10 minutes but increases false pivot frequency.

**Warning signs:** BOS lines drawing significantly below the visible swing on the chart — indicates you are using chart-timeframe pivots on a 1M chart rather than the 5M security call.

### Pitfall 3: New Sweep Replacing Active Sweep — State Reset Order Matters

**What goes wrong:** If a new sweep fires before fully resetting the old state, `sweepLabelId` could be overwritten before the old label is grayed out.

**Why it happens:** Ordering of state mutation steps inside a single confirmed bar.

**How to avoid:** Process invalidation BEFORE processing new sweep detection within the same `barstate.isconfirmed` block:
1. Check for timeout → if yes, gray out, reset
2. Check for new sweep → if yes, gray out old (if any), then set up new sweep state
3. Check for BOS → only if `sweepActive`

**Warning signs:** Old sweep label disappears (deleted) instead of graying out when a new sweep fires.

### Pitfall 4: request.security() and barstate.isconfirmed

**What goes wrong:** `barstate.isconfirmed` is documented to NOT work inside `request.security()` calls. If you try to gate pivot updates inside security with `barstate.isconfirmed`, the behavior is undefined.

**Why it happens:** Security calls run in their own execution context; bar state variables from the main chart do not transfer.

**How to avoid:** Do NOT pass `barstate.isconfirmed` into security calls. Let the security call return raw pivot values (`na` on non-pivot bars), then handle confirmation gating in the main script body:
```pine
// CORRECT: gate outside security
if barstate.isconfirmed
    if not na(p5m_ph)
        bos5mSwingHigh := p5m_ph
```

**Warning signs:** Compile warning or unexpected behavior when `barstate.isconfirmed` appears inside a security expression.

### Pitfall 5: Drawing Budget Accounting

**What goes wrong:** Phase 3 adds sweep labels + BOS labels + BOS lines. If `MAX_LEVEL_LABELS` and `MAX_LEVEL_LINES` are not increased from Phase 1/2 values (10 each), Phase 3 drawings will immediately evict Phase 1/2 drawings from the pool.

**Why it happens:** The shared FIFO pools enforce a cap; adding Phase 3 drawings to the same pool without raising the cap evicts older Phase 1 drawings.

**How to avoid:** Separate pool caps per visual layer, or raise global caps. Recommended budget allocation:

| Drawing Type | Phase 1-2 | Phase 3 Additions | Recommended Cap |
|-------------|-----------|-------------------|-----------------|
| Lines (linePool) | 10 | ~20 BOS lines (historical replay) | 30 |
| Labels (labelPool) | 10 | ~20 sweep + BOS labels | 35 |
| Boxes (boxPool) | 0 | 0 (Phase 4) | 200 (unchanged) |

Total lines: ~30 of 500 limit = safe headroom for Phase 4+.

**Warning signs:** PDH/PDL lines disappearing when sweep/BOS lines accumulate during a replay.

### Pitfall 6: sweepDirection vs BOS Direction

**What goes wrong:** A bearish sweep (price wicked above a high and reversed down) means the FOLLOW-THROUGH BOS is bullish (price needs to break back up through a swing high to confirm the reversal). Confusing sweep direction with BOS direction produces inverted signals.

**Why it happens:** Naming intuition: "bearish sweep" sounds like a bearish signal, but the SSR model uses a bearish sweep as the setup for a bullish continuation (swept the highs, now expect price to rotate up through a BOS level).

**How to avoid:** Document and enforce the direction mapping explicitly:
- `sweepDirection = "BEARISH"` → swept highs → BOS target is a swing HIGH (close above `bos5mSwingHigh`)
- `sweepDirection = "BULLISH"` → swept lows → BOS target is a swing LOW (close below `bos5mSwingLow`)

**Warning signs:** BOS arrows pointing in the same direction as sweep arrows instead of the opposite.

---

## Code Examples

Verified patterns from official sources and established project conventions:

### Timeframe-Agnostic Timeout Check
```pine
// Source: Pine Script Concepts/Time — time is UNIX ms of bar open
// 30 minutes = 30 * 60 * 1000 = 1,800,000 ms
var int sweepTimeMs = na

// On sweep fire:
sweepTimeMs := time   // capture UNIX ms at event bar

// On each confirmed bar while active:
if sweepActive and barstate.isconfirmed
    if (time - sweepTimeMs) >= 1_800_000
        // Timeout reached — invalidate
```

### Label Gray-Out via Mutation
```pine
// Source: label.set_color() + label.set_textcolor() — Pine v6 label mutation
// label.set_color() changes background + border + arrow color
// label.set_textcolor() changes text color independently
var label sweepLabelId = na

// When invalidating:
if not na(sweepLabelId)
    label.set_color(sweepLabelId,    color.new(color.gray, 50))
    label.set_textcolor(sweepLabelId, color.new(color.gray, 30))
// Do NOT label.delete() — preserves position for replay review
```

### BOS Line Drawing Pattern
```pine
// Source: established linePool pattern (Phase 1) + extend.right locked decision (CONTEXT.md)
var int MAX_BOS_LINES = 30

if bosConfirmed and barstate.isconfirmed
    line bosLine = line.new(
        x1    = bar_index,
        y1    = bosPrice,
        x2    = bar_index + 1,
        y2    = bosPrice,
        extend = extend.right,
        style  = line.style_solid,
        color  = sweepDirection == "BEARISH" ? color.green : color.red,
        width  = 1
    )
    array.push(linePool, bosLine)
    if array.size(linePool) > MAX_BOS_LINES
        line.delete(array.shift(linePool))

    label bosLabel = label.new(
        x         = bar_index,
        y         = close,
        text      = sweepDirection == "BEARISH" ? "BOS ↑" : "BOS ↓",
        xloc      = xloc.bar_index,
        style     = sweepDirection == "BEARISH"
                    ? label.style_arrow_up
                    : label.style_arrow_down,
        color     = sweepDirection == "BEARISH" ? color.green : color.red,
        textcolor = color.white,
        size      = size.small
    )
    array.push(labelPool, bosLabel)
    if array.size(labelPool) > MAX_LEVEL_LABELS
        label.delete(array.shift(labelPool))
```

### 5M Swing Points via request.security()
```pine
// Source: existing MTF pattern (Phase 1 01-01) with lookahead_off
// Adds a third request.security() call — still well within 40-call budget
[p5m_ph, p5m_pl] = request.security(
    syminfo.tickerid, "5",
    [ta.pivothigh(high, 3, 3), ta.pivotlow(low, 3, 3)],
    lookahead = barmerge.lookahead_off
)

var float bos5mSwingHigh = na
var float bos5mSwingLow  = na

if barstate.isconfirmed
    if not na(p5m_ph)
        bos5mSwingHigh := p5m_ph
    if not na(p5m_pl)
        bos5mSwingLow  := p5m_pl
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Bar-count timeout | Wall-clock ms timeout via `time` variable | Pine v5+ | TF-agnostic; no per-timeframe magic numbers |
| Delete + recreate label on state change | Mutate via `label.set_color()` / `label.set_text()` | Pine v4+ | Preserves bar position, saves drawing budget |
| `request.security()` with lookahead enabled | `lookahead = barmerge.lookahead_off` | Pine v5 (enforced v6) | Prevents future-bar data leakage and repainting |

**Deprecated/outdated:**
- `security()` without lookahead param: Repaints on historical data. Replaced by `barmerge.lookahead_off` (already enforced in this project).
- `dayofmonth` for day boundaries: Misfires on overnight NQ futures (already documented in Phase 1 decisions — do not use).

---

## Claude's Discretion — Resolved Recommendations

### Pivot Parameters for 5M Swing Detection

**Recommendation:** `ta.pivothigh(high, 3, 3)` and `ta.pivotlow(low, 3, 3)` inside the 5M `request.security()` call.

**Rationale:** On NQ 5M, a 3-bar pivot window (15 minutes of lookback, 15 minutes of confirmation lag) produces swings that roughly correspond to intraday structural highs/lows traders visually identify. Tighter windows (2,2) fire on micro-noise pullbacks and generate BOS false-positives. Wider windows (5,5) add 25-minute confirmation lag — too slow for the 30-minute BOS window constraint.

**Confidence:** MEDIUM — this is a reasoned estimate; recommend documenting as a named constant `PIVOT_BARS = 3` for easy tuning after visual validation.

### Session High/Low Tracking Method

**Recommendation:** Running max/min (identical to CDH/CDL pattern already in the codebase), reset at each session boundary start. Use `sessionHigh[1]` (prior bar's value) as the sweep target, not the current bar's accumulator.

**Rationale:** Fixed-window approach would require `request.security()` with a session timeframe, adding complexity. The running accumulator pattern is already implemented and battle-tested in this project. The `[1]` offset ensures the sweep check always compares against a committed level.

**Confidence:** HIGH — direct extension of existing codebase pattern.

### Gray-Out Color

**Recommendation:** `color.new(color.gray, 50)` for label background, `color.new(color.gray, 30)` for text.

**Rationale:** At transparency 50, the gray label is dimmed but still visible for replay review (as specified in CONTEXT.md). It does not conflict with active green (`color.green`) or red (`color.red`) labels. The `color.gray` base is neutral and distinct from both active colors.

**Confidence:** HIGH — direct color value decision.

### linePool Cap for BOS Lines

**Recommendation:** Raise `MAX_LEVEL_LINES` from 10 to 30 (or introduce a separate `MAX_BOS_LINES = 20` constant alongside the existing `MAX_LEVEL_LINES = 10`).

**Rationale:** Each BOS event draws one line. At 2–4 setups per session and 5 days of history visible, approximately 10–20 BOS lines may be visible simultaneously. Raising the cap to 30 total (or using separate caps) prevents Phase 1 PDH/PDL/ONH/ONL lines from being evicted by BOS lines in the same pool. Total is 30 of the 500-line budget — leaves 470 for Phases 4–6.

**Confidence:** HIGH — straightforward budget arithmetic.

---

## Downstream Integration Points

Phase 3 MUST expose these variables for Phase 4 consumption:

```pine
// Exported state — Phase 4 reads these
var bool   sweepActive       = false   // true while sweep confirmed and BOS pending
var string sweepDirection    = na      // "BULLISH" or "BEARISH"
var float  sweepExtremePrice = na      // wick extreme of the sweep candle
var int    sweepCandleBar    = na      // bar_index of sweep confirmation candle
var bool   bosConfirmed      = false   // true on the bar BOS fires (single-bar pulse → stays true until next sweep cycle)
var float  bosPrice          = na      // swing point price that was broken
var int    bosBar            = na      // bar_index of BOS confirmation candle
```

**Reset timing:** `bosConfirmed` should reset on the next sweep detection (not immediately after BOS fires), so Phase 4 can reliably read it for zone detection.

---

## Open Questions

1. **Chart-native vs 5M-security pivots when chart IS already 5M**
   - What we know: The 5M security call `request.security(syminfo.tickerid, "5", ...)` returns the same data as the chart's native `ta.pivothigh` when the chart is 5M
   - What's unclear: Whether there is any behavioral difference or whether the security call introduces an unnecessary round-trip on a native 5M chart
   - Recommendation: Add the 5M security call regardless of chart TF; on 5M the data is identical and the code remains uniform across all timeframes

2. **15M swing points in SWEP-01**
   - What we know: SWEP-01 requires detection of 5M/15M swing point sweeps
   - What's unclear: Whether 15M swing points need a separate security call or whether 5M pivots with wider parameters can substitute
   - Recommendation: Add a second security pivot tuple at "15" resolution (`ta.pivothigh(high, 3, 3)` on 15M) OR expand the existing 1H call to include 15M. Given only 3 `request.security()` calls total (4H + 1H + 5M), add a 4th at "15" — still well within the 40-call budget

3. **`bosConfirmed` pulse vs latch behavior**
   - What we know: Phase 4 needs to read `bosConfirmed` to trigger zone detection
   - What's unclear: Whether Phase 4 needs a single-bar pulse (true only on BOS bar) or a persistent latch (true until reset)
   - Recommendation: Design as a single-bar pulse (`bosConfirmed` reset to false on the very next confirmed bar after it fires). Phase 4 must read it on the same bar it fires, which is the standard Pine pattern for inter-section communication

---

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — Pine Script indicators are validated visually on TradingView chart; no unit test framework exists for Pine Script |
| Config file | N/A |
| Quick run command | Load indicator on NQ1! 5M chart in TradingView; inspect sweep and BOS labels visually |
| Full suite command | TradingView replay mode — scroll back to 3+ known historical SSR setups and verify label positions and timing |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| SWEP-01 | Price wicks through tracked level and reversal fires | Manual visual | Scroll to known PDH sweep on NQ1! 5M | N/A |
| SWEP-02 | Reversal within 1-3 candles only; no label on mere touch | Manual visual | Verify label does NOT appear on a candle that touches and continues | N/A |
| SWEP-03 | State vars populated after confirmed sweep | Manual visual | Pine Script debugger labels showing `sweepActive=true`, `sweepDirection`, `sweepExtremePrice` | N/A |
| SWEP-04 | Sweep label appears at wick extreme, correct direction color | Manual visual | Inspect label position on chart vs wick | N/A |
| BOS-01 | Opposing 5M swing point identified after sweep | Manual visual | Confirm `bos5mSwingHigh`/`Low` updates correctly | N/A |
| BOS-02 | BOS arrow fires ONLY on candle close, not on wick | Manual visual | Find bar where high exceeded swing but closed below — no label | N/A |
| BOS-03 | BOS line + arrow label rendered, correct color/direction | Manual visual | Inspect chart drawing after BOS bar | N/A |
| BOS-04 | 30-min timeout grays out sweep label, resets state | Manual visual | TradingView replay: advance bars past 30 min after sweep with no BOS | N/A |

### Sampling Rate
- **Per task commit:** Load indicator on NQ1! 5M, compile zero errors, check most recent visible sweep if present
- **Per wave merge:** TradingView replay through 2-3 known historical setups: at least one successful sweep→BOS, at least one sweep→timeout
- **Phase gate:** All 4 success criteria in ROADMAP.md verified visually before `/gsd:verify-work`

### Wave 0 Gaps
None — Pine Script has no automated test infrastructure; all validation is manual visual inspection on TradingView.

---

## Sources

### Primary (HIGH confidence)
- Pine Script v6 official docs — bar states: https://www.tradingview.com/pine-script-docs/concepts/bar-states/
- Pine Script v6 official docs — time/timestamps: https://www.tradingview.com/pine-script-docs/concepts/time/
- Pine Script v6 official docs — timeframes: https://www.tradingview.com/pine-script-docs/concepts/timeframes/
- Pine Script v6 official docs — repainting: https://www.tradingview.com/pine-script-docs/concepts/repainting/
- Project Phase 1 codebase (NQ_SSR_Indicator.pine) — established patterns for `barstate.isconfirmed`, pool management, `request.security()` tuple returns

### Secondary (MEDIUM confidence)
- TradingCode label mutation docs: https://www.tradingcode.net/tradingview/set-label-colour/ — `label.set_color()` behavior verified against official reference
- PineWizards ta.pivothigh overview: https://pinewizards.com/technical-analysis-functions/ta-pivothigh-in-pine-script/ — function signature confirmed against reference manual pattern
- Pine Script official docs — faq/techniques: https://www.tradingview.com/pine-script-docs/faq/techniques/ — pivot pattern example

### Tertiary (LOW confidence)
- NQ-specific 3,3 pivot sensitivity recommendation is a reasoned estimate, not empirically validated against historical NQ data. Recommend visual validation in TradingView before treating as fixed.

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all built-ins verified against official Pine v6 docs and existing project patterns
- Architecture patterns: HIGH — direct extensions of Phase 1/2 patterns already in codebase
- Sweep/BOS algorithm: HIGH — logic is straightforward; barstate.isconfirmed gating is established project pattern
- Pivot parameters (3,3): MEDIUM — reasoned estimate; requires visual calibration
- Drawing budget caps: HIGH — simple arithmetic against known 500-object limits

**Research date:** 2026-03-16
**Valid until:** 2026-09-16 (Pine Script v6 API is stable; built-ins listed here are unlikely to change within 6 months)
