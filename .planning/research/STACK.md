# Technology Stack

**Project:** NQ SSR TradingView Indicator
**Researched:** 2026-03-15
**Confidence:** MEDIUM — Pine Script v6 is confirmed as target from PROJECT.md; drawing limits and MTF patterns are drawn from well-established Pine Script v5/v6 documentation knowledge (training data cutoff August 2025). Verify specific limits against current TradingView docs before implementation.

---

## Recommended Stack

### Core Language

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Pine Script | v6 | Entire indicator | Only language TradingView supports. v6 is the current production version, adds `type` declarations, `method` syntax, improved UDTs (user-defined types), and better performance than v5. PROJECT.md explicitly targets v6. |

**Why not v5:** v5 still works but v6 is the future-safe choice. v6 adds first-class UDTs (`type` keyword), methods on types, and cleaner matrix/array APIs. The SSR state machine (sweep → BOS → zone → entry) maps naturally to UDTs in v6.

**Why not Pine Script Strategy (vs Indicator):** PROJECT.md explicitly rules out auto-execution and strategy tester. Use `indicator()` declaration with `overlay=true`. Strategies add overhead and show a different UI (P&L panels). Indicator is correct.

---

### Drawing APIs

| API | Purpose | Limit | Notes |
|-----|---------|-------|-------|
| `box.new()` | FVG zones, OB zones, sweep zones | 500 per script | PRIMARY drawing primitive for all zone rectangles |
| `line.new()` | BOS lines, PDH/PDL/ONH/ONL horizontal levels, VWAP | 500 per script | Use `extend.right` for ongoing reference levels |
| `label.new()` | Zone annotations, bias display, level names | 500 per script | Use `style=label.style_label_left` for readability |
| `table.new()` | HTF bias dashboard (4H/1H/VWAP summary) | No hard limit (1 recommended) | Single persistent table in corner for all bias state |
| `polyline.new()` | Not needed | — | Avoid — overkill for this use case |

**Confidence:** MEDIUM — 500 drawing limit per type is well-documented community knowledge. Verify current exact limits in TradingView docs before optimizing draw management strategy.

**Critical constraint:** TradingView enforces the drawing limit by deleting the oldest drawing when the limit is exceeded. The indicator MUST implement a FIFO queue (array of box/line IDs) and explicitly delete old drawings to prevent visual corruption. Do not rely on TradingView's auto-deletion behavior.

**Recommended draw budget allocation for SSR indicator:**
- FVG boxes: ~50 (keep last N sessions)
- OB boxes: ~50
- Sweep markers (lines/labels): ~30
- BOS lines: ~30
- Reference levels (PDH/PDL/ONH/ONL/VWAP): ~10 (fixed, updated not recreated)
- HTF structure labels: ~20
- Total: ~190 — well within 500 limit per type

---

### Multi-Timeframe Data Access

| Function | Purpose | When to Use |
|----------|---------|-------------|
| `request.security()` | Pull HTF OHLC and indicator values | 4H bias, 1H BOS detection, 15M swing points |
| `request.security_lower_tf()` | Pull LTF intrabar data | NOT needed — this indicator works at chart timeframe or above |
| `timeframe.period` | Current chart timeframe string | Use to guard MTF calls and prevent double-requests |

**MTF pattern for this project:**

```pine
// Pull 4H close for structure analysis
[h4_high, h4_low, h4_close] = request.security(syminfo.tickerid, "240",
    [high, low, close], lookahead=barmerge.lookahead_off)

// Pull 1H for BOS detection
[h1_high, h1_low, h1_close] = request.security(syminfo.tickerid, "60",
    [high, low, close], lookahead=barmerge.lookahead_off)
```

**CRITICAL — `lookahead` parameter:**
- Always use `barmerge.lookahead_off` (default since Pine v4)
- `lookahead_on` causes future-leak — it looks ahead into the bar, producing accurate-looking but unrealistic signals in historical replay
- This is the single most common MTF pitfall in Pine Script

**CRITICAL — MTF on lower timeframe charts:**
- If trader views a 1M chart, calling `request.security(..., "5", ...)` will work but the 5M data will have many duplicate values (same 5M bar repeated across 5 x 1M bars)
- Guard all HTF calls: only execute HTF logic on `timeframe.change("60")` equivalent conditions or accept the repetition as benign

**Recommended MTF wrapper pattern:**

```pine
// Avoid recalculating on every tick of a lower-TF bar
f_htf_bias() =>
    // All logic inside request.security is computed at HTF resolution
    // Return value is repeated on current TF until HTF bar closes
    var float last_high = na
    var float last_low = na
    // ... structure logic
    [last_high, last_low]

[htf_h, htf_l] = request.security(syminfo.tickerid, "240", f_htf_bias())
```

---

### Session and Timezone Handling

| Approach | Purpose | Why |
|----------|---------|-----|
| `syminfo.timezone` | Detect instrument's native timezone | NQ/MNQ on CME reports in "America/Chicago" — must offset to ET for session windows |
| `timestamp()` function | Build session boundary timestamps in ET | Correct way to handle session start/end in Pine |
| `session.ismarket` | Detect regular market hours | Use to gate reference level calculations |
| `time()` function with session string | Define custom session windows | Format: `"HHMM-HHMM:DDDDD"` in exchange timezone |

**NQ/MNQ-specific timezone notes:**

NQ futures on TradingView report bar times in the exchange timezone (America/Chicago / CT). ET = CT + 1 hour. All session windows in the strategy document use ET:

```pine
// ET session boundaries as CT timestamps (NQ exchange time)
// London-NY Overlap: 08:00-10:30 ET = 07:00-09:30 CT
london_ny_session = "0700-0930"

// NY Open: 09:30-11:00 ET = 08:30-10:00 CT
ny_open_session = "0830-1000"

// Define session check
in_primary_session = not na(time(timeframe.period, london_ny_session, "America/Chicago"))
```

**PDH/PDL/ONH/ONL calculation pattern:**

```pine
// Previous day high/low — use session string for regular session
// NQ RTH session: 08:30-15:00 CT (= 09:30-16:00 ET)
rth_session = "0830-1500:23456"  // Mon-Fri
is_new_day = ta.change(time("D")) != 0

var float pdh = na
var float pdl = na
var float day_high = high
var float day_low = low

if is_new_day
    pdh := day_high[1]  // yesterday's high
    pdl := day_low[1]
    day_high := high
    day_low := low
else
    day_high := math.max(day_high, high)
    day_low := math.min(day_low, low)
```

**Overnight session (ONH/ONL):**
- NQ overnight = 15:00 CT previous day to 08:30 CT current day (= 16:00 ET to 09:30 ET)
- Detect with a session string for the globex/overnight window and reset on RTH open

---

### VWAP

| Approach | Purpose | Why |
|----------|---------|-----|
| Built-in `ta.vwap` | Session VWAP | TradingView's native VWAP resets daily and handles futures sessions correctly. Use this, do not reimplement. |
| Custom VWAP | Only if anchor point control needed | If the strategy ever needs RTH-only VWAP anchored to 09:30 ET open, implement manually using cumsum(volume * typical_price) / cumsum(volume) with a session reset condition |

```pine
// Built-in session VWAP (simplest, resets at session open)
vwap_value = ta.vwap(hlc3)

// VWAP bias logic
vwap_bias = close > vwap_value + 5 ? "BULL" :
            close < vwap_value - 5 ? "BEAR" : "NEUTRAL"
```

---

### State Management (UDTs — Pine Script v6)

This is where v6 shines over v5. The SSR four-phase state machine should use UDTs:

```pine
// v6 UDT for SSR setup state
type SsrSetup
    int     phase           // 1=sweep, 2=BOS, 3=zone, 4=confluence
    string  direction       // "LONG" | "SHORT"
    float   sweep_extreme
    int     sweep_bar
    float   bos_price
    int     bos_bar
    float   zone_high
    float   zone_low
    float   zone_mid
    string  zone_type       // "FVG" | "OB" | "BREAKER"
    int     confluence_count
    bool    valid

var SsrSetup active_setup = SsrSetup.new()
```

Using `var` for persistence across bars is the correct Pine pattern for stateful tracking.

---

### Indicator Declaration

```pine
//@version=6
indicator(
    title       = "NQ SSR — Sweep Shift Retest",
    shorttitle  = "SSR",
    overlay     = true,          // draws on price chart, not separate pane
    max_boxes_count   = 500,     // explicit declaration; default is 50 in older versions
    max_lines_count   = 500,
    max_labels_count  = 500,
    max_bars_back     = 500      // lookback depth for array/series access
)
```

**`max_boxes_count`, `max_lines_count`, `max_labels_count`:** These must be declared explicitly in the `indicator()` call to get the maximum (500). The default is 50 boxes/lines and 50 labels. Failing to declare these is a common pitfall that causes drawings to disappear.

**`max_bars_back`:** The default (typically 300) can cause `na` returns on deep lookbacks. For swing point detection looking back 50+ bars, set this to 500.

---

### Supporting Built-ins

| Function | Purpose |
|----------|---------|
| `ta.pivothigh()` / `ta.pivotlow()` | Swing high/low detection for BOS identification |
| `ta.crossover()` / `ta.crossunder()` | Price crossing level detection for sweep confirmation |
| `array.new<type>()` | FIFO queues for drawing object management |
| `math.max()` / `math.min()` | PDH/PDL/ONH/ONL running calculations |
| `ta.atr()` | Volatility regime detection |
| `color.new()` with alpha | Transparent zone fill colors |

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Platform | TradingView Pine Script v6 | ThinkScript (ThinkorSwim) | Project explicitly targets TradingView; TOS does not support NQ futures as cleanly |
| Platform | TradingView Pine Script v6 | Python + broker API | Out of scope — visual indicator only, no execution |
| Script type | `indicator()` | `strategy()` | Strategy adds P&L panel, requires order logic, heavier execution; indicator is sufficient for visualization |
| VWAP | `ta.vwap` built-in | Manual cumsum | Built-in is tested, session-aware, and simpler. Manual only if anchor control required |
| State machine | v6 UDTs | Parallel `var` arrays | UDTs are more readable, maintainable, and less error-prone than 10+ parallel `var float` declarations |
| MTF | `request.security()` | Separate indicator + `input.source()` | Keeping MTF logic in one script reduces setup friction for the trader |

---

## Drawing Object Management Pattern

The most critical non-obvious implementation concern. Pine Script silently deletes old drawings when the limit is hit. Implement explicit FIFO queues:

```pine
var box[] fvg_boxes = array.new<box>()
var int   MAX_FVG_BOXES = 30

f_add_fvg_box(float top, float bot, color c) =>
    b = box.new(bar_index, top, bar_index + 50, bot,
                border_color=c, bgcolor=color.new(c, 85))
    array.push(fvg_boxes, b)
    if array.size(fvg_boxes) > MAX_FVG_BOXES
        box.delete(array.shift(fvg_boxes))
```

Apply same pattern to `line[]` and `label[]` arrays.

---

## Installation

Pine Script requires no installation. The indicator is written in TradingView's Pine Script editor and published/saved directly on the platform.

**Development workflow:**
1. Open TradingView chart on NQ1! or MNQ1! (continuous futures contract)
2. Open Pine Script editor (bottom panel)
3. Paste/write indicator code
4. Click "Add to chart" — compiles and renders immediately
5. Use "Publish" for private save or sharing

**Recommended chart setup for development:**
- Symbol: `CME_MINI:NQ1!` (continuous NQ front month) or `CME_MINI:MNQ1!`
- Timezone: Set chart timezone to "America/New_York" for ET display alignment
- Timeframe: 5M primary (this is the execution timeframe per the strategy)

---

## Sources

- PROJECT.md — Pine Script v6 target confirmed, session window requirements defined
- NQ_Strategy_ClaudeCode.md — Session times (ET), all four SSR phases, key level definitions
- TradingView Pine Script v6 documentation (training knowledge, cutoff August 2025) — MEDIUM confidence
  - Verify at: https://www.tradingview.com/pine-script-docs/
  - Reference: https://www.tradingview.com/pine-script-reference/v6/
- Drawing limits (500 per type) — MEDIUM confidence; well-established community knowledge but verify current limits
- `lookahead_off` MTF guidance — HIGH confidence; this has been standard since Pine v4 and is unambiguous in official docs
- UDT (`type` keyword) syntax — HIGH confidence for v6; this is a core v6 feature
