# Domain Pitfalls: TradingView Pine Script ICT/SMC Indicator Development

**Domain:** Pine Script v6 visual indicator — ICT/SMC concepts (SSR, FVG, OB, BOS, liquidity sweeps)
**Project:** NQ SSR TradingView Indicator
**Researched:** 2026-03-15
**Confidence:** MEDIUM-HIGH (training data through Aug 2025; web verification blocked)

---

## Critical Pitfalls

Mistakes that cause rewrites, broken visuals, or indicators that silently lie to the trader.

---

### Pitfall 1: Repainting via request.security() with Non-Confirmed Bars

**What goes wrong:** `request.security()` called on a higher timeframe without `barstate.isconfirmed` or `lookahead=barmerge.lookahead_off` returns the *current, still-forming* HTF bar value. This means a 4H bias signal or 1H BOS direction that fires mid-bar will *disappear or flip* when that HTF bar closes differently. The indicator looks correct in hindsight on historical bars but lies in real-time.

**Why it happens:** Pine Script's default `request.security()` behavior uses the current value of the expression on the higher timeframe, including the still-open bar. Developers test on chart replay or historical bars (all "confirmed") and never see the repaint.

**Consequences:**
- HTF bias (4H HH/HL structure) flips and un-flips mid-session
- 1H BOS direction signal triggers entry logic that evaporates 15 minutes later
- Trader takes a trade based on bias that the indicator then retracts — no audit trail
- Backtesting appears valid; live trading is unpredictable

**Prevention:**
```pine
// WRONG — repaints
htf_high = request.security(syminfo.tickerid, "60", high)

// CORRECT — only uses confirmed (closed) HTF bars
htf_high = request.security(syminfo.tickerid, "60", high[1], lookahead=barmerge.lookahead_on)
// OR use barstate.isconfirmed pattern:
htf_close = request.security(syminfo.tickerid, "240", close[barstate.isrealtime ? 1 : 0])
```
For the SSR indicator: all HTF bias reads (4H structure, 1H BOS) must use confirmed bars only. Accept the one-bar lag — it's correct behavior.

**Detection (warning signs):**
- HTF bias label changes color during live market hours without a new HTF bar closing
- A BOS arrow appears, then disappears, on the same candle
- Indicator behaves "perfectly" on history but gives confusing signals live

**Phase that must address this:** Phase where `request.security()` is first introduced (MTF bias module). Establish the confirmed-bar pattern once and enforce it everywhere.

---

### Pitfall 2: Drawing Object Accumulation — Hitting the 500-Object Hard Limit

**What goes wrong:** Pine Script enforces hard limits per object type: boxes max 500, lines max 500, labels max 500 (as of Pine Script v5/v6). An indicator that creates FVG boxes, OB boxes, BOS lines, sweep labels, reference level lines, and confluence markers across a full chart history will silently stop drawing new objects once the limit is hit. Old objects persist; new ones simply don't appear. There is no runtime error.

**Why it happens:** Developers create objects unconditionally inside the main bar loop without a deletion strategy. Each new FVG creates a box; 500 candles in, the chart fills up and new FVGs stop appearing without any indication.

**Consequences:**
- New FVGs, OBs, or BOS lines stop drawing on recent bars — looks like the indicator stopped working
- The chart is cluttered with stale historical drawings that have already been mitigated/invalidated
- Performance degrades as Pine Script tracks hundreds of invisible or irrelevant objects

**Prevention:**
- Maintain arrays of drawing object IDs and delete old ones as new ones are created
- Set explicit `max_boxes_count`, `max_lines_count`, `max_labels_count` in the `indicator()` call
- Use a configurable lookback window — only draw objects for the last N bars (e.g., 100 bars)
- Delete FVG/OB boxes when price mitigates them (price trades through the zone)
- For reference levels (PDH/PDL/ONH/ONL), delete the previous day's line when a new day starts

```pine
indicator("NQ SSR", max_boxes_count=200, max_lines_count=200, max_labels_count=100)

// Pattern: rolling array deletion
var box[] fvg_boxes = array.new_box()
if array.size(fvg_boxes) >= 50
    box.delete(array.shift(fvg_boxes))
array.push(fvg_boxes, box.new(...))
```

**Detection (warning signs):**
- FVG boxes appear on early chart history but not on recent candles
- Adding a new session causes existing drawings to stop updating
- Script runs fine on a 1-hour chart but stops drawing on a 1-minute chart (more bars = limit hit faster)

**Phase that must address this:** Phase 1 (core drawing infrastructure). Establish the array-managed deletion pattern before building any visual features. Retrofitting this into an existing indicator is painful.

---

### Pitfall 3: Session Time Handling for NQ Futures — ET vs UTC Confusion

**What goes wrong:** NQ/MNQ is a CME futures product. Its "previous day" (PDH/PDL) and "overnight" (ONH/ONL) session boundaries are defined in US Eastern Time. TradingView stores all bar timestamps in UTC. Using `hour` and `minute` built-ins without explicit timezone context produces incorrect session boundaries — particularly dangerous around DST transitions (March and November) where ET shifts by one hour.

**Why it happens:** Developers use `hour >= 9 and hour <= 16` assuming the chart displays local time, but Pine Script's `hour` variable returns the hour in the chart's exchange timezone — which for CME futures (GLBX) may be Chicago time (CT), not ET. Additionally, the overnight session for NQ spans midnight, making range detection logic that assumes "start < end" break silently.

**Consequences:**
- PDH/PDL calculated from wrong bar range (off by 1 hour, or capturing wrong session entirely)
- ONH/ONL includes or excludes bars it shouldn't
- Session-aware sweep logic fires at wrong times (e.g., "NY Open" sweep check runs an hour early)
- During DST transition weeks, the indicator produces visibly wrong levels

**Prevention:**
```pine
// Use explicit timezone for session string functions
london_open  = time("1D", "0300-0800", "America/New_York")
ny_open      = time("1D", "0930-1030", "America/New_York")
rth_session  = time("1D", "0930-1600", "America/New_York")
overnight    = time("1D", "1800-0930", "America/New_York")  // note: spans midnight

// For PDH/PDL: track the prior RTH session high/low
is_new_rth_day = ta.change(time("1D", "0930-1600", "America/New_York")) != 0
```
Always pass `"America/New_York"` as the timezone argument. Never rely on `hour`/`minute` alone for session detection with futures instruments.

**Detection (warning signs):**
- PDH/PDL lines appear at wrong price levels vs. what you see manually on the chart
- Levels shift by exactly 1 hour during DST weeks (mid-March and early November)
- ONH/ONL range looks correct in summer but wrong in winter (or vice versa)
- "Overnight" session box starts or ends one candle off from the actual 6pm ET open

**Phase that must address this:** Phase 1 (reference levels — PDH/PDL/ONH/ONL). Write a dedicated session-time utility function, test it across a DST boundary before building anything on top of it.

---

### Pitfall 4: FVG and OB Logic Using Current-Bar Values (Lookahead Bias)

**What goes wrong:** Fair Value Gaps require three completed candles to confirm (candle N-2, N-1, N). Order blocks require identifying the last bearish/bullish candle before a move. If detection logic runs on `bar_index` using the current forming candle's values, FVGs and OBs will appear to form earlier than they actually can be known. Historical backtesting looks "perfect" because all bars are confirmed, but live the pattern fires one bar too early.

**Why it happens:** Pine executes on every bar including the forming (unconfirmed) bar. `high[0]`, `low[0]` reference the live tick value, not a closed value. The pattern `high[0] < low[2]` evaluates true mid-bar even if the candle will close differently.

**Consequences:**
- FVG boxes appear on bars that don't actually form a valid FVG once the candle closes
- OB zones mark the wrong candle
- Sweep confirmation within "1-3 candles" logic triggers prematurely

**Prevention:**
```pine
// Only mark confirmed patterns — check on bar close
// Option A: Use barstate.isconfirmed
if barstate.isconfirmed
    // FVG detection logic here uses high[1], low[1] as the "just closed" bar

// Option B: Use [1] offset so logic runs on the previous confirmed bar
fvg_bull = low[1] > high[3]   // gap between candle 3 and candle 1 (candle 2 is the "gap" bar)
```
For the SSR pattern specifically: all four phases (sweep, BOS, FVG/OB, confluence) should be detected only on confirmed bars to prevent phantom signals.

**Detection (warning signs):**
- A FVG box appears mid-candle then disappears when that candle closes
- An OB highlight shifts by one candle between intrabar and bar-close
- Sweep confirmation triggers, then the sweep label moves or disappears on candle close

**Phase that must address this:** Establish `barstate.isconfirmed` discipline in Phase 1. Every detection function should have a note about whether it requires confirmed bars.

---

### Pitfall 5: Multi-Timeframe request.security() Call Count Limits

**What goes wrong:** Pine Script limits the number of `request.security()` calls in a single script. In practice the limit is around 40 unique calls (the exact limit varies by TradingView plan and Pine version). An indicator pulling 4H high/low, 4H close, 1H high/low, 1H close, 1H BOS state, VWAP from HTF, and session data can exhaust this budget quickly if calls are not consolidated.

**Why it happens:** Developers add one `request.security()` per variable they need, rather than using tuple returns or consolidating related data into a single call.

**Consequences:**
- Script throws a compile/runtime error: "Too many security calls"
- Refactoring to reduce calls requires restructuring significant portions of the indicator

**Prevention:**
```pine
// WRONG — 4 separate calls for the same timeframe
htf_h = request.security(sym, "240", high[1], ...)
htf_l = request.security(sym, "240", low[1], ...)
htf_c = request.security(sym, "240", close[1], ...)
htf_o = request.security(sym, "240", open[1], ...)

// CORRECT — one call with tuple return
[htf_h, htf_l, htf_c, htf_o] = request.security(sym, "240",
    [high[1], low[1], close[1], open[1]], ...)
```
Budget: plan for max 6-8 `request.security()` calls total. Consolidate every HTF timeframe into one tuple call.

**Detection (warning signs):**
- Script compiles fine with 8 timeframe queries, fails after adding one more
- "Script has too many security calls" error when adding HTF VWAP or Fibonacci levels

**Phase that must address this:** MTF architecture design (early). Map out all required HTF data pulls before writing code and consolidate them into tuples from the start.

---

## Moderate Pitfalls

---

### Pitfall 6: VWAP Calculation on Futures — Anchor Point Ambiguity

**What goes wrong:** Pine Script's built-in `ta.vwap` anchors to the chart session's start, which for CME futures (near 24-hour trading) may anchor at 6:00pm ET (the CME Globex open) rather than the 9:30am RTH open. The result is a VWAP that diverges significantly from what most futures traders use (RTH-anchored VWAP).

**Why it happens:** `ta.vwap` uses the exchange session definition, not the RTH-only session. For equities this is 9:30am; for futures it includes the overnight session.

**Consequences:**
- VWAP bias (bullish/bearish/neutral) classification is based on a different VWAP than the trader sees on their own chart if they use a third-party VWAP tool
- Confluence checks against VWAP produce misleading results

**Prevention:**
- Use `ta.vwap(source, anchor)` with a custom anchor that resets at 9:30am ET each day
- Or use the session-scoped `request.security()` VWAP pattern
- Document clearly which VWAP anchor the indicator uses so the trader can match it manually

**Detection (warning signs):**
- Indicator VWAP line doesn't match the VWAP line on TradingView's built-in VWAP tool
- The crossover point between price and VWAP appears at different candles than expected

---

### Pitfall 7: Lookback Depth vs. Chart Bar Count

**What goes wrong:** Detecting PDH/PDL requires looking back at yesterday's full session. On a 1-minute chart, "yesterday" can be 390+ bars ago for RTH-only, or 1380+ bars for a 24-hour session. Pine's `ta.highest()` / `ta.lowest()` with large lookback windows are O(n) per bar and slow execution. On low timeframes with long history, this can cause TradingView's "script timeout" error.

**Why it happens:** Developers write `ta.highest(high, 390)` and it works fine on a 5-minute chart (78 bars per day) but times out on a 1-minute chart during script load.

**Consequences:**
- Script loads and works on 5M but times out on 1M or ticks
- The "multi-timeframe adaptive" requirement means the indicator must work on multiple timeframes

**Prevention:**
- Use `var` persistent variables and track PDH/PDL incrementally by detecting session boundaries — O(1) per bar instead of O(n)
- Never use ta.highest/ta.lowest with large lookback windows for session-based ranges

```pine
// WRONG — recomputes full lookback every bar
pdh = ta.highest(high, 390)

// CORRECT — incremental tracking
var float pdh = na
var float session_high = na
is_new_session = /* session boundary detection */
if is_new_session
    pdh := session_high
    session_high := high
else
    session_high := math.max(session_high, high)
```

**Detection (warning signs):**
- "Script execution time limit exceeded" error on 1M chart
- Indicator loads fine on 15M but hangs on 5M

---

### Pitfall 8: Order Block Invalidation Logic — OBs That Never Disappear

**What goes wrong:** Order Blocks that have been mitigated (price traded through the full OB zone) continue to display on the chart because no deletion logic exists. The chart fills with stale OBs from days or weeks ago, making it visually unusable and hitting the drawing limits (Pitfall 2).

**Why it happens:** Creating an OB box is straightforward; tracking whether it's been traded through requires maintaining state across bars, which is more complex.

**Consequences:**
- Chart becomes cluttered and unusable after a full trading day
- New OBs stop appearing due to drawing limit exhaustion
- Trader mistakes old mitigated OBs for fresh ones

**Prevention:**
- On each bar, iterate through the OB array and check if `close` traded through the OB midpoint or breached the OB boundary
- Delete mitigated OBs immediately
- Additionally enforce a maximum age: delete OBs older than N bars regardless of mitigation status

**Detection (warning signs):**
- Order block boxes from two days ago still visible and highlighted
- More than 20-30 OB boxes visible on a typical intraday chart

---

### Pitfall 9: BOS Detection Giving Duplicate or Premature Signals

**What goes wrong:** Break of Structure detection triggers multiple times for the same structural break because the condition (`close > recent_swing_high`) remains true for several consecutive candles after the initial break. Every bar during the run-up generates a new BOS arrow/line.

**Why it happens:** The detection condition is level-based (price above X) rather than edge-triggered (price crossed X on this specific bar).

**Consequences:**
- 10 BOS arrows stacked on top of each other at the same structural point
- Drawing limit hit much faster than expected
- Confusing visual — trader can't tell which BOS is "the" BOS

**Prevention:**
```pine
// WRONG — fires on every bar while price is above the level
bos_bull = close > swing_high

// CORRECT — fires only once on the crossing bar
bos_bull = close > swing_high and close[1] <= swing_high
// Or use ta.crossover:
bos_bull = ta.crossover(close, swing_high)
```
After detecting a BOS, reset the swing_high reference to the new structure level so the next BOS is detected from the new baseline.

**Detection (warning signs):**
- Multiple BOS arrows visible at the same price level and timestamp
- Drawing limit hit unusually quickly (within one trading session)

---

### Pitfall 10: Pine Script v6 Array/Map API Differences from v5

**What goes wrong:** Pine Script v6 introduced changes to array and map APIs, type system, and some built-in function signatures. Code written from v5 examples (which dominate tutorials and GitHub repos) will generate deprecation warnings or compile errors in a v6 indicator.

**Why it happens:** Most ICT/Pine Script tutorials online as of 2025 were written for v5. Copy-pasting from these sources into a v6 script produces issues.

**Consequences:**
- Compile errors requiring non-trivial refactoring
- Subtle behavioral differences if v5 patterns compile under v6 with different semantics

**Prevention:**
- Declare `// @version=6` at the top of every file
- Reference only the v6 Pine Script Manual (https://www.tradingview.com/pine-script-docs/) when implementing
- Avoid copying code from tutorials without verifying the Pine version

**Detection (warning signs):**
- Compiler warning: "The 'array.new_TYPE()' syntax is deprecated"
- Unexpected behavior in type coercion (v6 has stricter typing)

---

## Minor Pitfalls

---

### Pitfall 11: Label Text Concatenation Performance

**What goes wrong:** Building label text with many string concatenations (`str.tostring()` calls, `+` operators) on every bar is surprisingly expensive in Pine Script. An indicator with 5 labels updating every tick on a 1M chart can noticeably slow execution.

**Prevention:** Only update label text when values actually change (use `var` state tracking). Avoid building label strings from scratch every bar.

---

### Pitfall 12: Fibonacci Level Calculation Using Incorrect Swing Points

**What goes wrong:** Auto-calculating Fibonacci 50-79% retracement for confluence requires correctly identifying the most recent swing high and low of the move. Using the wrong lookback period or an incorrect swing detection algorithm produces Fib levels that don't match what the trader sees when manually drawing Fibs.

**Prevention:** Match the Fibonacci swing definition exactly to the SSR strategy rules (the move from the structural low to the structural high for bullish, or high to low for bearish). Document which swing points are used and verify manually on 2-3 setups before trusting the automation.

---

### Pitfall 13: indicator() overlay Parameter

**What goes wrong:** If `overlay=true` is not set in the `indicator()` call, all drawings render in a separate pane rather than on the price chart. This is usually caught immediately but is a common first-run mistake.

**Prevention:** `indicator("NQ SSR", overlay=true)` — always set explicitly.

---

### Pitfall 14: Sweep Confirmation Candle Count Off-By-One

**What goes wrong:** The SSR sweep confirmation rule is "price wicks through level and reverses within 1-3 candles." Translating "within 3 candles" to Pine Script indexing: the sweep candle is `bar_index[N]`, the reversal check looks at `bar_index[N-1]`, `bar_index[N-2]`, `bar_index[N-3]`. Getting the index math wrong by 1 means the confirmation window is actually 0-2 or 2-4 candles.

**Prevention:** Write the sweep confirmation logic with explicit inline comments stating which candle is the sweep candle and counting from there. Test manually against 5 known valid sweep setups before trusting the logic.

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Reference Levels (PDH/PDL/ONH/ONL) | Session timezone (ET vs UTC), DST errors | Use `"America/New_York"` in all `time()` calls; test across a DST transition date |
| Reference Levels (PDH/PDL) | ta.highest() timeout on low timeframes | Use incremental var-based tracking, not lookback functions |
| Drawing Infrastructure | Hitting 500-object limits | Establish array-deletion pattern in Phase 1, before any feature work |
| HTF Bias (4H/1H) | Repainting from unconfirmed HTF bars | Enforce `lookahead_off` / confirmed-bar pattern from the first MTF call |
| HTF Bias | request.security() call count exhaustion | Consolidate all HTF pulls into tuple returns; budget 6-8 calls total |
| FVG Detection | Premature FVG from unconfirmed current bar | All pattern detection gated by `barstate.isconfirmed` |
| OB Detection | OBs never deleted after mitigation | Build OB invalidation check into the same phase as OB creation |
| BOS Detection | Duplicate BOS signals on same structural level | Use edge-trigger pattern (`crossover` or `close > X and close[1] <= X`) |
| VWAP Confluence | Wrong VWAP anchor for futures | Use RTH-anchored VWAP explicitly; document which anchor is used |
| Sweep Confirmation | Off-by-one in "1-3 candle" reversal window | Manual verification against known setups before completing phase |
| All Drawing Features | Pine Script v5 tutorials as reference | Only use v6 docs; declare `// @version=6` immediately |

---

## Sources

- Pine Script v6 documentation (TradingView) — web verification blocked; findings based on training data through August 2025 (MEDIUM confidence)
- Pine Script community known patterns for repainting, drawing limits, and MTF — MEDIUM confidence
- ICT/SMC Pine Script implementation patterns from public GitHub repositories — LOW-MEDIUM confidence
- CME Globex session timing and ET/UTC handling for futures — HIGH confidence (stable, well-documented)
- DST impact on session-based indicators — HIGH confidence (reproducible behavior)

**Note:** Web search and WebFetch were unavailable during this research session. All findings are based on training data. The drawing limits (500 per type), `request.security()` call limits (~40), and Pine v6 API changes should be verified against current TradingView documentation before committing to architectural decisions that depend on exact limit values.
