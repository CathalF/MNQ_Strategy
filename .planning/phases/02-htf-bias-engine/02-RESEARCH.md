# Phase 2: HTF Bias Engine - Research

**Researched:** 2026-03-16
**Domain:** Pine Script v6 — Multi-timeframe pivot detection, Table API, ATR volatility regime
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Dashboard table layout**
- Position: bottom-right corner of the chart
- 5 rows total: Overall Bias (row 1, top) + 4H Bias / 1H BOS / VWAP Bias / Volatility (rows 2–5)
- Value column uses cell background color coding — green cell for BULLISH, red for BEARISH, gray for NEUTRAL/MIXED
- Conflict row: a 5th additional row labeled CONFLICT with amber background appears when 4H bias disagrees with 1H BOS direction (BIAS-04)

**Overall daily bias (BIAS-05, row 1)**
- Strictest composite: shows BULLISH only when 4H + 1H BOS + VWAP all three agree on BULLISH
- Shows BEARISH only when all three agree on BEARISH
- When any signal disagrees: shows MIXED with gray/neutral background
- CONFLICT amber row appears separately when 4H and 1H specifically disagree (independent of MIXED)

**4H structural bias calculation (BIAS-01)**
- Method: detect last 2 confirmed 4H swing highs and 2 swing lows using `ta.pivothigh()` / `ta.pivotlow()` built-ins
- Pivot parameters: left=2, right=2 (confirmed when 2 bars each side are lower/higher)
- BULLISH: recent swing high > prior swing high AND recent swing low > prior swing low (HH + HL)
- BEARISH: recent swing high < prior swing high AND recent swing low < prior swing low (LH + LL)
- NEUTRAL: mixed signals (e.g., HH but LL = expanding range) — no bias until structure clarifies
- All pivot detection gated on `barstate.isconfirmed` (no repainting)
- Uses existing `htf4h_high`, `htf4h_low`, `htf4h_close` tuple from the Phase 1 `request.security()` call

**1H BOS direction (BIAS-02)**
- BOS confirmed when a 1H candle CLOSES beyond the most recent opposing 1H swing point (same rule as BOS-02 for 5M)
- Close required — wick-through alone does not count
- Uses existing `htf1h_high`, `htf1h_low`, `htf1h_close` tuple from Phase 1
- 1H swing points detected via `ta.pivothigh()` / `ta.pivotlow()` on the 1H data

**VWAP positioning bias (BIAS-03)**
- BULLISH: price > vwapValue + 5 points
- BEARISH: price < vwapValue − 5 points
- NEUTRAL: price within ±5 points of vwapValue
- Uses `vwapValue` already computed in Phase 1 (RTH-anchored, purple line)
- 5-point threshold is locked — do not change

**Volatility regime (VOLT-01, VOLT-02, VOLT-03)**
- ATR period: 14 bars on the 1H chart via `request.security()` (new tuple element on 1H call)
- Average: 20-day moving average of that 1H ATR
- HIGH: current ATR > 150% of 20-day average
- LOW: current ATR < 70% of 20-day average
- NORMAL: ATR between 70%–150% of average
- Color coding in table: HIGH = red cell, LOW = blue cell, NORMAL = gray cell

**Conflict flag (BIAS-04)**
- Triggered when 4H structural bias ≠ 1H BOS direction (e.g., 4H = BULLISH, 1H BOS = BEARISH)
- When triggered: an additional CONFLICT row with amber background appears at the bottom of the dashboard table
- Does NOT affect the individual signal rows' colors — they still show their own green/red/gray

### Claude's Discretion
- Exact table cell dimensions, font size, and padding
- Label text width and column sizing
- Whether to include a header row ("SSR Bias" title above the table)
- Exact amber color value for conflict row (must visually match Midday Chop amber already on chart)

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within Phase 2 scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| BIAS-01 | 4H structural bias via `request.security()` with `lookahead_off`, HH/HL vs LH/LL | Pivot detection on HTF data — confirmed pattern via tuple expansion on existing 4H call; `ta.pivothigh(source, 2, 2)` on `htf4h_high` |
| BIAS-02 | 1H BOS direction — most recent break of 1H swing point direction | 1H pivot detection via `ta.pivothigh(htf1h_high, 2, 2)` on expanded 1H tuple; BOS = close beyond swing level |
| BIAS-03 | VWAP positioning bias (bullish if >VWAP+5, bearish if <VWAP−5, neutral within ±5) | `vwapValue` already available from Phase 1; simple comparison at `barstate.isconfirmed` |
| BIAS-04 | Conflict flag when HTF bias disagrees with LTF BOS direction | Conditional table row; amber color matched to Midday Chop `color.new(color.orange, 68)` |
| BIAS-05 | On-chart HTF bias dashboard table — 4H, 1H BOS, VWAP bias, overall daily bias | `table.new()` with `position.bottom_right`; `var` declaration + `barstate.islast` update pattern |
| VOLT-01 | 14-period ATR on 1H chart via `request.security()` | `ta.atr(14)` passes as expression inside existing 1H tuple — verified pattern |
| VOLT-02 | 20-day moving average of 1H ATR for comparison baseline | `ta.sma(htf1h_atr, 20)` on the returned ATR series on the chart timeframe |
| VOLT-03 | Volatility regime label (NORMAL / HIGH / LOW) in dashboard table | Table cell with color-coded bgcolor; thresholds 70%/150% of average |
</phase_requirements>

---

## Summary

Phase 2 adds a glanceable bias dashboard to the existing indicator using Pine Script v6's Table API. All data sources are already partially scaffolded in Phase 1 — the work is (1) expanding the two existing `request.security()` tuples to return pivot data and ATR, (2) computing bias logic on the chart timeframe using confirmed-bar gating, and (3) rendering a `table.new()` dashboard at `position.bottom_right`.

The critical constraint is the MTF-03 budget: **no new `request.security()` calls may be added**. All new data (pivot-based swing detection, 1H ATR) must arrive via expansion of the two existing tuple calls. This is achievable because `ta.pivothigh()`, `ta.pivotlow()`, and `ta.atr()` all work as expressions inside `request.security()`.

The biggest gotcha in this phase is the repainting trap with HTF pivot detection. The `barstate.isconfirmed` variable **cannot be used inside a `request.security()` expression** — its value is unpredictable in that context. The correct pattern is to either (a) use `expression[1]` with `lookahead_on` so the returned series is always the last confirmed HTF value, or (b) track pivot state on the chart timeframe using the returned pivot series gated by `barstate.isconfirmed` locally. For the 4H pivot bias calc, approach (b) is necessary because pivot tracking requires persistent `var` state.

**Primary recommendation:** Expand existing HTF tuples with pivot highs/lows and ATR; track swing state via `var float` accumulators on the chart timeframe gated by `barstate.isconfirmed`; render the dashboard table with `var table` + `barstate.islast` update pattern.

---

## Standard Stack

### Core

| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| Pine Script built-in: `ta.pivothigh()` / `ta.pivotlow()` | v6 | Detect confirmed swing highs and lows | Only native pivot detection in Pine Script; universally used for structure analysis |
| Pine Script built-in: `ta.atr()` | v6 | Average True Range for volatility regime | Standard volatility metric; works cleanly as security expression |
| Pine Script built-in: `ta.sma()` | v6 | 20-day average of ATR for baseline | Simplest moving average; appropriate for smoothing ATR baseline |
| Pine Script built-in: `table.new()` / `table.cell()` | v6 | Dashboard panel rendering | Only native table API in Pine Script; does not consume line/label budget |
| Pine Script built-in: `request.security()` | v6 | HTF data access | Already established in Phase 1; expanding existing tuples |

### Supporting

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `table.cell_set_bgcolor()` | v6 | Update cell background color dynamically | When updating existing cells rather than recreating them each bar |
| `table.cell_set_text()` | v6 | Update cell text dynamically | Efficient update of live bar changes without full table recreation |
| `barstate.isconfirmed` | v6 | Gate all state mutations | All `var` pivot tracking updates must be gated by this |
| `barstate.islast` | v6 | Gate table rendering | All `table.cell()` calls must be inside `if barstate.islast` |

### Alternatives Considered

| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `table.new()` dashboard | `label.new()` text overlay | Labels consume max_labels_count budget; table is the correct tool for static info panels |
| Expand existing tuples | New `request.security()` calls | New calls violate MTF-03 budget constraint — never do this |
| `ta.pivothigh()` in security expression | Manual pivot detection on chart TF | Native function is simpler and tested; manual detection adds complexity without benefit |

**Installation:** No packages — all Pine Script v6 built-ins, no external libraries required.

---

## Architecture Patterns

### Recommended Code Structure

```
NQ_SSR_Indicator.pine (existing file, continue adding sections):
│
├── MTF PLUMBING (expand existing tuples)    ← expand 4H and 1H tuples
├── BIAS STATE (var accumulators)            ← new section: pivot tracking
├── VWAP BIAS                                ← new section: VWAP threshold check
├── VOLATILITY REGIME                        ← new section: ATR regime computation
├── BIAS DASHBOARD TABLE                     ← new section: table rendering
│
└── (existing sections unchanged below)
```

### Pattern 1: Expanding Existing HTF Tuples

**What:** Add `ta.pivothigh()`, `ta.pivotlow()`, and `ta.atr()` expressions to the two existing `request.security()` tuple calls.

**When to use:** Any time new HTF-derived data is needed — never open a new security call.

**Example:**
```pine
// BEFORE (Phase 1):
[htf4h_high, htf4h_low, htf4h_close] = request.security(
    syminfo.tickerid, "240",
    [high, low, close],
    lookahead = barmerge.lookahead_off
)

// AFTER (Phase 2 expansion):
[htf4h_high, htf4h_low, htf4h_close, htf4h_ph, htf4h_pl] = request.security(
    syminfo.tickerid, "240",
    [high, low, close,
     ta.pivothigh(high, 2, 2),
     ta.pivotlow(low, 2, 2)],
    lookahead = barmerge.lookahead_off
)

// 1H tuple expansion — adds ATR and pivot detection:
[htf1h_high, htf1h_low, htf1h_close, htf1h_atr, htf1h_ph, htf1h_pl] = request.security(
    syminfo.tickerid, "60",
    [high, low, close,
     ta.atr(14),
     ta.pivothigh(high, 2, 2),
     ta.pivotlow(low, 2, 2)],
    lookahead = barmerge.lookahead_off
)
```

**Confidence:** HIGH — tuple expansion with `ta.` functions inside `request.security()` is verified in official docs.

### Pattern 2: Tracking Last Two Pivots with var Accumulators

**What:** On the chart timeframe, use `var float` variables to track the two most recent confirmed pivot levels returned from HTF security calls. Because `barstate.isconfirmed` cannot be used inside security expressions, pivot state tracking happens locally.

**When to use:** Any time you need to compare the current pivot to the prior pivot (HH/HL/LH/LL structure analysis).

**Example:**
```pine
// Track last two 4H swing highs and lows (BIAS-01)
var float htf4h_ph1 = na   // most recent 4H swing high
var float htf4h_ph2 = na   // prior 4H swing high
var float htf4h_pl1 = na   // most recent 4H swing low
var float htf4h_pl2 = na   // prior 4H swing low

if barstate.isconfirmed
    if not na(htf4h_ph)
        htf4h_ph2 := htf4h_ph1
        htf4h_ph1 := htf4h_ph
    if not na(htf4h_pl)
        htf4h_pl2 := htf4h_pl1
        htf4h_pl1 := htf4h_pl

// Compute 4H structural bias
var string bias4h = "NEUTRAL"
if barstate.isconfirmed
    if not na(htf4h_ph1) and not na(htf4h_ph2) and not na(htf4h_pl1) and not na(htf4h_pl2)
        bool isHH = htf4h_ph1 > htf4h_ph2
        bool isHL = htf4h_pl1 > htf4h_pl2
        bool isLH = htf4h_ph1 < htf4h_ph2
        bool isLL = htf4h_pl1 < htf4h_pl2
        if isHH and isHL
            bias4h := "BULLISH"
        else if isLH and isLL
            bias4h := "BEARISH"
        else
            bias4h := "NEUTRAL"
```

**Confidence:** HIGH — `barstate.isconfirmed` gating of `var` state on the chart TF is the established Phase 1 pattern; `not na()` check on pivot return is standard.

### Pattern 3: 1H BOS Direction Detection

**What:** Track the last confirmed 1H swing level on each side; BOS fires when a 1H bar closes beyond the opposing swing level.

**When to use:** BIAS-02 requirement — 1H BOS direction for dashboard.

**Example:**
```pine
// Track last 1H swing levels
var float last1hSwingHigh = na
var float last1hSwingLow  = na
var string bos1h = "NEUTRAL"

if barstate.isconfirmed
    if not na(htf1h_ph)
        last1hSwingHigh := htf1h_ph
    if not na(htf1h_pl)
        last1hSwingLow  := htf1h_pl
    // BOS: 1H close beyond last opposing swing
    if not na(last1hSwingHigh) and htf1h_close > last1hSwingHigh
        bos1h := "BULLISH"
    else if not na(last1hSwingLow) and htf1h_close < last1hSwingLow
        bos1h := "BEARISH"
```

**Confidence:** MEDIUM — close-beyond-swing logic is standard; exact pivot lookback behavior on HTF data needs TradingView compile verification.

### Pattern 4: Table Dashboard Rendering

**What:** Declare table once with `var`, populate/update cells inside `if barstate.islast`.

**When to use:** All table rendering in Pine Script — the only correct pattern.

**Example:**
```pine
// Source: https://www.tradingview.com/pine-script-docs/visuals/tables/
var table biasTable = table.new(
    position.bottom_right, 2, 6,   // 2 cols (label + value), 6 rows max (5 + optional conflict)
    bgcolor      = color.new(color.black, 30),
    border_color = color.gray,
    border_width = 1
)

if barstate.islast
    // Header row
    table.cell(biasTable, 0, 0, "SSR BIAS",
        text_color = color.white, text_size = size.small,
        bgcolor = color.new(color.gray, 50))
    table.cell(biasTable, 1, 0, "",
        bgcolor = color.new(color.gray, 50))

    // Row 1: Overall Bias
    color overallColor = overallBias == "BULLISH" ? color.new(color.green, 20)
                       : overallBias == "BEARISH" ? color.new(color.red,   20)
                       : color.new(color.gray, 40)
    table.cell(biasTable, 0, 1, "Overall",
        text_color = color.white, text_size = size.small,
        bgcolor = color.new(color.gray, 50))
    table.cell(biasTable, 1, 1, overallBias,
        text_color = color.white, text_size = size.small,
        bgcolor = overallColor)

    // ... rows for 4H, 1H BOS, VWAP, Volatility ...

    // Conflict row — only rendered when conflict is active
    if conflictFlag
        table.cell(biasTable, 0, 5, "CONFLICT",
            text_color = color.white, text_size = size.small,
            bgcolor = color.new(color.orange, 68))   // matches Midday Chop amber
        table.cell(biasTable, 1, 5, "4H vs 1H",
            text_color = color.white, text_size = size.small,
            bgcolor = color.new(color.orange, 68))
    else
        table.cell(biasTable, 0, 5, "", bgcolor = color.new(color.black, 100))
        table.cell(biasTable, 1, 5, "", bgcolor = color.new(color.black, 100))
```

**Confidence:** HIGH — `var table` + `barstate.islast` is the official documented pattern.

### Anti-Patterns to Avoid

- **`barstate.isconfirmed` inside `request.security()` expression:** Its value in that context is unpredictable — use `[1]` offset with `lookahead_on` OR track state locally on chart TF with `barstate.isconfirmed` gating.
- **Creating `table.new()` on every bar (no `var`):** Recreates the object every bar, causing visual flicker and consuming extra memory.
- **`table.cell()` calls outside `if barstate.islast`:** Executes on every bar update, causing unnecessary redraws and potential performance issues.
- **New `request.security()` call for ATR or pivots:** Violates MTF-03 budget — always expand existing tuples.
- **Tracking pivot history without `barstate.isconfirmed` gate:** Pivot values fire on the bar where the pivot is confirmed with a `rightbars` lag — without the gate, realtime bar updates will mutate var state prematurely.
- **Using `ta.pivothigh()` with `high` source on closed bars but forgetting offset:** With `lookahead_off`, the pivot value at bar N is confirmed only after N+rightbars — this creates a built-in `rightbars`-bar lag that is intentional and required for no-repainting.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Dashboard panel | Custom label cluster or box grid | `table.new()` / `table.cell()` | Table API has fixed positioning, no bar anchor needed; independent of max_labels_count budget |
| Swing high/low detection | Manual loop comparing bar highs | `ta.pivothigh()` / `ta.pivotlow()` | Built-in handles lookback correctly; manual approaches have subtle repainting bugs |
| ATR calculation | Custom true-range sum | `ta.atr(14)` | Built-in matches standard ATR formula exactly; passing as security expression is verified |
| SMA of ATR | Manual array-based rolling sum | `ta.sma(htf1h_atr, 20)` | One-liner; Pine Script handles series length automatically |
| VWAP bias band | Custom range check | Simple arithmetic on existing `vwapValue` | `vwapValue` is already computed; bias check is 2 comparisons |

**Key insight:** Pine Script's Table API has its own separate drawing budget (max 9 tables, by position slot) that is completely independent of `max_lines_count`, `max_labels_count`, and `max_boxes_count`. Never simulate a table with label arrays.

---

## Common Pitfalls

### Pitfall 1: barstate.isconfirmed in request.security() Expression
**What goes wrong:** Developer gates pivot detection with `barstate.isconfirmed` inside the security expression, producing unpredictable values.
**Why it happens:** Phase 1 patterns heavily use `barstate.isconfirmed` — it's natural to reach for it inside security calls too.
**How to avoid:** Never use `barstate.isconfirmed` inside `request.security()`. Track pivot state on the chart timeframe using local `var` variables gated by `barstate.isconfirmed` after the security call.
**Warning signs:** Pivots that flip on historical bars when chart reloads.

### Pitfall 2: Pivot Lookback Lag Surprise
**What goes wrong:** `ta.pivothigh(high, 2, 2)` inside a 4H security call confirms the pivot on the bar that is 2 bars AFTER the actual swing high. The returned value is non-`na` only at that confirmation bar, then `na` again.
**Why it happens:** The `rightbars=2` parameter requires 2 subsequent bars to confirm the pivot was a peak. This is the correct anti-repainting behavior — it is intentional.
**How to avoid:** Use the `var` accumulator pattern (Pattern 2 above) — update `ph1`/`ph2` only when `not na(htf4h_ph)` fires. The last seen pivot value persists in `var float`.
**Warning signs:** Bias showing `NEUTRAL` when structure is clearly established — likely means ph2 is still `na` (not enough history for two confirmed pivots yet).

### Pitfall 3: Table Cells Recreated Every Bar
**What goes wrong:** `table.cell()` is called on every bar execution, not just `barstate.islast`.
**Why it happens:** Forgetting the `if barstate.islast` wrapper.
**How to avoid:** All `table.cell()` and setter calls must be inside `if barstate.islast`.
**Warning signs:** Script runs slower than expected; values flicker on live bars.

### Pitfall 4: Expanding Tuple Without Matching Variable Count
**What goes wrong:** The left-hand side of the tuple destructuring does not have the same count as the right-hand side in the security call — Pine Script will throw a compile error.
**Why it happens:** Adding an expression to the security tuple but forgetting to add the corresponding variable to the destructuring line.
**How to avoid:** Count: if you add `ta.atr(14)` to the 1H tuple expression array, you must add `htf1h_atr` to the left-side destructuring. Verify counts match before saving.
**Warning signs:** Pine Editor compile error: "Tuple expression count mismatch."

### Pitfall 5: Pivot on Current Timeframe vs HTF Pivot Data
**What goes wrong:** Developer calls `ta.pivothigh(high, 2, 2)` directly on the chart (using chart-TF `high`) instead of on the returned `htf4h_high` series.
**Why it happens:** `ta.pivothigh` without a security call uses chart-TF bars — on a 5M chart this gives 5M pivots, not 4H pivots.
**How to avoid:** The pivot function must be inside the `request.security()` expression, operating on the `high`/`low` series within the HTF context, not on the chart-timeframe variables.
**Warning signs:** Pivots firing far too frequently (every few bars rather than every several 4H bars).

### Pitfall 6: VWAP Bias Threshold Applied to Wrong Comparison
**What goes wrong:** Comparing `close` (chart TF bar) against `vwapValue` when the table should use `close` at `barstate.islast` bar.
**Why it happens:** `close` is always the current bar's close — this is actually correct. The pitfall is computing bias inside `barstate.islast` where `close` is the chart's last confirmed bar.
**How to avoid:** Compute `vwapBias` string BEFORE the `barstate.islast` block (inside a `barstate.isconfirmed` gate), then reference the pre-computed string inside `barstate.islast` for table display only.
**Warning signs:** Table shows stale VWAP bias that doesn't update correctly on realtime bars.

### Pitfall 7: Conflict Row Leaving Ghost Cells
**What goes wrong:** When conflict flag is `false`, the conflict row cells from a prior `true` state remain visible with old content.
**Why it happens:** Pine Script tables persist across bars — if cells were drawn when conflict=true, they remain drawn when conflict=false unless explicitly overwritten.
**How to avoid:** Always write both branches: when `conflictFlag` is true, draw the amber row; when false, overwrite those cells with empty/transparent content (see Pattern 4 example above).
**Warning signs:** Amber "CONFLICT" row persisting even after 4H and 1H bias align.

---

## Code Examples

Verified patterns from official sources:

### ATR Inside request.security() Tuple
```pine
// Source: https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/
[htf1h_high, htf1h_low, htf1h_close, htf1h_atr] = request.security(
    syminfo.tickerid, "60",
    [high, low, close, ta.atr(14)],
    lookahead = barmerge.lookahead_off
)
```

### ta.pivothigh() and ta.pivotlow() Behavior
```pine
// ta.pivothigh(source, leftbars, rightbars) — returns na on all bars except the confirmation bar
// Confirmed when rightbars bars have passed, each lower than the pivot candidate
float ph = ta.pivothigh(high, 2, 2)   // fires on bar_index = pivot + 2 (2-bar lag)
float pl = ta.pivotlow(low, 2, 2)     // fires on bar_index = pivot + 2

// Correct: track with var, update on non-na
var float lastPh = na
var float prevPh = na
if not na(ph) and barstate.isconfirmed
    prevPh := lastPh
    lastPh := ph
```

### Table Initialization and Cell Update Pattern
```pine
// Source: https://www.tradingview.com/pine-script-docs/visuals/tables/
var table t = table.new(position.bottom_right, 2, 6,
    border_color = color.gray, border_width = 1)

if barstate.islast
    color bgBull = color.new(color.green, 20)
    color bgBear = color.new(color.red,   20)
    color bgNeut = color.new(color.gray,  40)

    string val4h = bias4h  // already computed at barstate.isconfirmed
    color  col4h = val4h == "BULLISH" ? bgBull : val4h == "BEARISH" ? bgBear : bgNeut

    table.cell(t, 0, 2, "4H Bias",
        text_color = color.white, text_size = size.small,
        bgcolor = color.new(color.gray, 50))
    table.cell(t, 1, 2, val4h,
        text_color = color.white, text_size = size.small,
        bgcolor = col4h)
```

### VWAP Bias Computation (pre-table)
```pine
// Compute before barstate.islast so string is ready for table rendering
var string vwapBias = "NEUTRAL"
if barstate.isconfirmed
    if close > vwapValue + 5.0
        vwapBias := "BULLISH"
    else if close < vwapValue - 5.0
        vwapBias := "BEARISH"
    else
        vwapBias := "NEUTRAL"
```

### ATR Regime Computation
```pine
// 20-day SMA of 1H ATR — computed on chart TF after security call
float atrAvg20 = ta.sma(htf1h_atr, 20)

var string voltRegime = "NORMAL"
if barstate.isconfirmed and not na(htf1h_atr) and not na(atrAvg20)
    if htf1h_atr > atrAvg20 * 1.5
        voltRegime := "HIGH"
    else if htf1h_atr < atrAvg20 * 0.7
        voltRegime := "LOW"
    else
        voltRegime := "NORMAL"
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `label.new()` grid as fake table | `table.new()` with cells | Pine Script v4 → v5 | Table API has position-anchored placement, no bar anchor; correct tool for dashboards |
| `request.security(... barstate.isconfirmed)` inside expression | `barstate.isconfirmed` gate OUTSIDE security call | Always a pitfall; documented in v5 docs | Prevents unpredictable bias flipping on reload |
| Global `ta.pivothigh()` on chart TF for "HTF" pivots | `ta.pivothigh()` inside security expression with tuple | Best practice since v5 | Correctly operates on HTF bar data, not chart-TF bars |
| `barmerge.lookahead_on` without `[1]` offset | `[1]` + `lookahead_on` paired together | v5 repainting documentation | Using lookahead_on alone with no offset introduces lookahead bias on historical bars |

**Deprecated/outdated:**
- Fake table panels using stacked `label.new()` calls: replaced by Table API — higher visual quality, zero drawing budget cost.
- `request.security()` with `barstate.isconfirmed` inside expression: documented anti-pattern — use chart-TF gating instead.

---

## Open Questions

1. **ta.pivothigh() rightbars lag on live chart TF**
   - What we know: `rightbars=2` on 4H data means the pivot fires 2 HTF bars late. On a 5M chart, one 4H bar = 48 5M bars, so the pivot fires ~96 5M bars after the actual swing peak.
   - What's unclear: Whether this lag matters for a bias dashboard (it should not — historical structural context, not entry signal). Confirmed by context: CONTEXT.md says "structural bias" not entry timing.
   - Recommendation: Accept the lag. Gate updates with `barstate.isconfirmed` and note in code comments that ph1/ph2 values represent confirmed historical structure.

2. **ATR average: ta.sma() on HTF ATR series bar count**
   - What we know: `ta.sma(htf1h_atr, 20)` on the chart TF uses 20 chart bars, not 20 days. On a 5M chart, 20 bars = 100 minutes.
   - What's unclear: The requirement says "20-day moving average of 1H ATR" — this means 20 1H ATR values. The correct implementation is `ta.sma(htf1h_atr, 480)` on a 5M chart (480 5M bars = 480 minutes = 8 hours × ... no, that's wrong too).
   - Recommendation: The cleanest solution is `ta.sma(htf1h_atr, 20 * 24)` only if the chart is known to be 1H. Instead, compute the 20-day SMA of ATR **inside** the 1H security call by passing `ta.sma(ta.atr(14), 480)` (480 1H bars = 20 days). This ensures the average is computed on 1H-context bars. Verify this approach in Pine Editor — adding a second ATR-derivative to the 1H tuple is within scope.

3. **Table cell count — is 6 rows × 2 cols = 12 cells within limits?**
   - What we know: Pine Script tables have a max of 9 tables by position slot. Cell count limit was not found in official docs during research.
   - What's unclear: The exact per-table cell count maximum.
   - Recommendation: 12 cells is extremely conservative. This is not a practical concern — only flag if compile error occurs.

---

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — Pine Script indicators compile and validate in TradingView Pine Editor only (browser-based) |
| Config file | none — Pine Editor is the only runtime |
| Quick run command | Paste into Pine Editor on TradingView NQ1! chart, check compile errors |
| Full suite command | Manual: compile + visual scan across 5M, 15M, 1H chart TFs for correct bias display |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| BIAS-01 | 4H bias shows BULLISH/BEARISH/NEUTRAL based on HH/HL vs LH/LL | manual-smoke | Pine Editor compile, then visual check on 4H chart | ❌ Wave 0 |
| BIAS-02 | 1H BOS direction updates as 1H swings break | manual-smoke | Visual check: compare table 1H BOS row vs manual 1H chart reading | ❌ Wave 0 |
| BIAS-03 | VWAP Bias row shows correct bias relative to VWAP line | manual-smoke | Visual check: compare VWAP bias row vs price/VWAP relationship on chart | ❌ Wave 0 |
| BIAS-04 | Conflict row appears when 4H ≠ 1H BOS, disappears when they agree | manual-smoke | Visual check: find historical bars where 4H and 1H diverge | ❌ Wave 0 |
| BIAS-05 | Dashboard table renders at bottom-right with all rows readable | manual-smoke | Visual check: all rows visible, no overlap with price action | ❌ Wave 0 |
| VOLT-01 | 1H ATR(14) value is present and non-zero | manual-smoke | Check table Volatility row shows non-zero regime | ❌ Wave 0 |
| VOLT-02 | 20-day ATR average computed correctly — verify against manual 1H chart ATR SMA | manual-smoke | Compare regime label against manually reading 1H ATR indicator | ❌ Wave 0 |
| VOLT-03 | Volatility regime switches between NORMAL/HIGH/LOW during known volatility events | manual-smoke | Check during a known high-vol period (e.g., FOMC day) in history | ❌ Wave 0 |

**Note:** Pine Script has no unit test framework. All validation is compile-time (zero errors in Pine Editor) plus visual inspection on chart. Repainting validation requires: save indicator, close TradingView, reopen chart, confirm historical bias values are identical.

### Sampling Rate
- **Per task commit:** Paste into Pine Editor — zero compile errors
- **Per wave merge:** Visual scan across 5M and 1H chart for correct bias display
- **Phase gate:** All 8 requirements visually confirmed before `/gsd:verify-work`

### Wave 0 Gaps
- [ ] No automated test infrastructure needed — Pine Script is browser-only; all tests are manual
- [ ] Manual verification checklist (see Sampling Rate above) must be executed before phase sign-off
- [ ] The pending TradingView compile verification from Phase 1 (paste NQ_SSR_Indicator.pine, confirm zero errors) should be completed before Phase 2 work begins

---

## Sources

### Primary (HIGH confidence)
- `https://www.tradingview.com/pine-script-docs/visuals/tables/` — table.new(), table.cell(), var + barstate.islast pattern, position constants
- `https://www.tradingview.com/pine-script-docs/concepts/other-timeframes-and-data/` — ta.atr() inside security expression, tuple return pattern, anti-repainting patterns
- `https://www.tradingview.com/pine-script-docs/concepts/repainting/` — barstate.isconfirmed cannot be used in security expression; [1]+lookahead_on approach

### Secondary (MEDIUM confidence)
- `https://www.tradingview.com/pine-script-docs/writing/limitations/` — max 9 tables per chart (one per position slot); tables have separate budget from lines/labels
- `https://pinewizards.com/technical-analysis-functions/ta-pivothigh-in-pine-script/` — ta.pivothigh() rightbars lag behavior, not-na pattern for tracking pivots

### Tertiary (LOW confidence)
- WebSearch aggregated findings on tracking last-two pivots with var float accumulators — standard community pattern, not directly from official docs page

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all built-in Pine Script v6 functions, verified in official docs
- Architecture patterns: HIGH — table + var + barstate.islast documented officially; pivot var accumulator is standard community pattern cross-verified
- Pitfalls: HIGH — barstate.isconfirmed-in-security confirmed in official repainting docs; pivot lag behavior confirmed in pinewizards; ghost-cell pitfall from direct table API behavior observation
- ATR SMA calculation scope: MEDIUM — the "20-day average" interpretation (compute inside 1H security vs on chart TF) is an open question requiring validation

**Research date:** 2026-03-16
**Valid until:** 2026-09-16 (Pine Script built-ins are stable; Table API unchanged since v5)
