# Phase 7: Signal Layer - Research

**Researched:** 2026-03-22
**Domain:** Pine Script v6 — label drawing, alertcondition(), FIFO pool patterns
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Label style:**
- Buy signal: `label.style_label_up` — label box sits BELOW the bar with upward-pointing chevron (green)
- Sell signal: `label.style_label_down` — label box sits ABOVE the bar with downward-pointing chevron (red)
- One combined label per signal (arrow style + text in same `label.new()` call) — not separate arrow + text objects
- Label text format (SIGNAL-03 locked): `"SSR BUY | 19875.50 | Conf:2"` / `"SSR SELL | 19875.50 | Conf:2"`
- Price formatted to 2 decimal places: `str.tostring(price, "#.##")`
- Colors: hardcode `color.green` for buy, `color.red` for sell — no user color input

**Signal position offset:**
- Buy arrow y-position: `low - 0.5 * ta.atr(14)` (below the bar)
- Sell arrow y-position: `high + 0.5 * ta.atr(14)` (above the bar)
- ATR period: `ta.atr(14)` — reusing existing codebase call, no new ATR computation

**Alert message format:**
- Full buy example: `"SSR Buy Signal | MNQH25 | 2026-03-22 09:47 | Mid:19875.50 | Stop:19842.75 | Conf:2"`
- Field separator: ` | ` (pipe-separated)
- Timestamp: human-readable ET — `str.format_time(time, "yyyy-MM-dd HH:mm", "America/New_York")`
- Stop reference: `fibSweepExtreme` raw value (no buffer added)
- Alert titles: `"SSR Buy Signal"` and `"SSR Sell Signal"` exactly (these are the wirable condition names)

**showSignals toggle:**
- Placed in `GRP_DETECT` group (after the 4 existing Detection toggles)
- Toggle label: `"Signal Arrows"`
- Controls arrow/label visibility only; `alertcondition()` registrations are unconditional

**Drawing pool:**
- Separate `signalLabelPool` array, `cap=20` — NOT shared with `labelPool`
- Same FIFO cleanup pattern as other pools

**confluenceCount promotion:**
- `int confluenceCount = 0` (currently local inside `if zoneActive`) → promoted to `var int ssrConfluenceCount = 0` at script scope
- Reset: `ssrConfluenceCount := 0` at top of `if zoneActive` block (replaces local declaration)
- All `confluenceCount +=` references inside updated to `ssrConfluenceCount +=`

**Exactly-once firing guarantee:**
- Signal label creation placed INSIDE `if barstate.isconfirmed and bosConfirmed`, after `ssrConfStatus` is set
- `bosConfirmed := false` resets at end of this block — provides single-fire guarantee
- No additional `signalFired` flag needed

**Integration points:**
- Signal label creation: INSIDE `if barstate.isconfirmed and bosConfirmed`, after `ssrConfStatus := setupValid ? "CONFIRMED" : "INVALID"`, before `bosConfirmed := false`
- `alertcondition()` calls: at SCRIPT SCOPE (top level, outside any if blocks)
- `var int ssrConfluenceCount`: declare in SSR STATE block (near `ssrSweepStatus`, `ssrBosStatus`)
- `showSignals` input: declare in `GRP_DETECT` input group, after the 4 existing Detection toggles

### Claude's Discretion
- Exact Pine Script variable name for the signal label pool (e.g., `signalLabelPool`)
- Whether `signalLabelPool` declaration belongs in the drawing pool section (near `labelPool`, `linePool`, `boxPool`) or near the Phase 7 signal state block
- Exact placement of `var int ssrConfluenceCount` declaration relative to other SSR state vars

### Deferred Ideas (OUT OF SCOPE)

None — discussion stayed within phase scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| SIGNAL-01 | Buy signal arrow (green `label.style_label_up`) appears below the signal bar when all 4 SSR phases confirm a bullish setup | `label.new()` with `style=label.style_label_up`, `y=low - 0.5 * ta.atr(14)`, `color=color.green` inside `if barstate.isconfirmed and bosConfirmed and ssrConfStatus == "CONFIRMED"` |
| SIGNAL-02 | Sell signal arrow (red `label.style_label_down`) appears above the signal bar when all 4 SSR phases confirm a bearish setup | Same block, direction-branched on `zoneSweepDirection == "BEARISH"`, `y=high + 0.5 * ta.atr(14)`, `color=color.red` |
| SIGNAL-03 | Signal label displays zone midpoint price and confluence count: `"SSR BUY | 19875.50 | Conf:2"` | Label `text` built with string concatenation using `str.tostring(zoneMidpoint, "#.##")` and `str.tostring(ssrConfluenceCount)` — requires confluenceCount promotion |
| SIGNAL-04 | User can show/hide signal arrows/labels via `showSignals` toggle (9th toggle, GRP_DETECT group) | `input.bool(true, "Signal Arrows", group = GRP_DETECT)` — declared after 4 existing Detection toggles; gates `label.new()` call only |
| ALRT-01 | `alertcondition()` fires for buy signals as separately wirable condition in TradingView alert dialog | `alertcondition(buySignal, title="SSR Buy Signal", message="...")` at script scope; `buySignal` bool set inside the confirmed block |
| ALRT-02 | `alertcondition()` fires for sell signals as separately wirable condition | `alertcondition(sellSignal, title="SSR Sell Signal", message="...")` at script scope |
| ALRT-03 | Alert message includes ticker symbol, bar time, zone midpoint price, and stop reference price | **CRITICAL**: `alertcondition()` message is `const string` — use `{{ticker}}`, `{{time}}`, `{{plot("zoneMidpoint")}}`, `{{plot("fibSweepExtreme")}}`, `{{plot("ssrConfluenceCount")}}` placeholders, backed by hidden `plot()` calls |
</phase_requirements>

---

## Summary

Phase 7 adds four targeted insertions to the existing `NQ_SSR_Indicator.pine` file. The work is surgical: no new structural blocks are needed beyond a new drawing pool array and a scope promotion for `confluenceCount`. The confirmed SSR detection pipeline from Phase 5 is the trigger source — Phase 7 only surfaces what is already confirmed.

The single most important technical finding is that `alertcondition()` messages must be `const string` values known at compile time. The CONTEXT.md alert format specifies dynamic values (`str.format_time(time, ...)`, `zoneMidpoint`, `fibSweepExtreme`, `ssrConfluenceCount`) — these CANNOT be embedded directly in the message string. They must be injected via TradingView's placeholder system: `{{ticker}}`, `{{time}}` (UTC), and `{{plot("name")}}` tokens backed by hidden `plot()` calls with `display=display.none`. This changes the alert implementation approach from the one assumed in CONTEXT.md.

The on-chart label is unrestricted — dynamic string concatenation using `str.tostring()` works normally inside `label.new(text=...)` since `text` accepts a `series string`.

**Primary recommendation:** Implement signal labels using `label.new()` with `style=label.style_label_up/down` and dynamic `text` concatenation. For `alertcondition()`, expose `zoneMidpoint`, `fibSweepExtreme`, and `ssrConfluenceCount` as hidden `plot()` calls and reference them via `{{plot("name")}}` tokens in the const string message. Use `{{ticker}}` and `{{time}}` built-in tokens for ticker and timestamp.

---

## Standard Stack

### Core
| API | Version | Purpose | Why Standard |
|-----|---------|---------|--------------|
| `label.new()` | Pine v6 | Create styled arrow+text label at price | Combined arrow-and-text in one call; `style_label_up/down` is the standard signal arrow style |
| `alertcondition()` | Pine v6 | Register wirable alert condition in TradingView dialog | Only mechanism for creating separately selectable alert conditions in an indicator script |
| `plot()` with `display=display.none` | Pine v6 | Expose series float values for `{{plot("name")}}` in alertcondition messages | Standard TradingView workaround for dynamic values in const string messages |
| `array<label>` FIFO pool | Pine v6 | Cap label count, FIFO eviction of oldest | Established codebase pattern; prevents label exhaustion under 500-label global limit |

### Supporting
| API | Version | Purpose | When to Use |
|-----|---------|---------|-------------|
| `str.tostring(value, "#.##")` | Pine v6 | Format float to 2 decimal places for label text | In `label.new(text=...)` — series string context, unrestricted |
| `ta.atr(14)` | Pine v6 | ATR-based y-offset for signal arrow positioning | Already computed in codebase — reuse the existing call |
| `input.bool()` | Pine v6 | Toggle for show/hide signal arrows | Consistent with 8 existing toggle inputs |

---

## Architecture Patterns

### Recommended Insertion Order (4 Changes)

```
NQ_SSR_Indicator.pine (existing file — 4 targeted insertions)
│
├── CHANGE 1: showSignals input — after line 25 (after showOB)
│     input.bool(true, "Signal Arrows", group = GRP_DETECT)
│
├── CHANGE 2: signalLabelPool array + ssrConfluenceCount var —
│     near existing pool declarations (lines 35-37) or
│     near SSR STATE vars (lines 563-566) [Claude's discretion]
│
├── CHANGE 3: confluenceCount promotion —
│     line 1179: replace `int confluenceCount = 0` with `ssrConfluenceCount := 0`
│     lines 1213-1218: replace `confluenceCount +=` with `ssrConfluenceCount +=`
│     line 1221: replace `confluenceCount >= 1` reference with `ssrConfluenceCount >= 1`
│
├── CHANGE 4: Signal label creation + alert booleans —
│     INSIDE `if bosConfirmed and barstate.isconfirmed` block
│     AFTER `ssrConfStatus := setupValid ? "CONFIRMED" : "INVALID"` (line ~1224)
│     BEFORE `bosConfirmed := false` (line 1239)
│
└── CHANGE 5: alertcondition() calls + hidden plot() calls —
      at SCRIPT SCOPE (after the SSR panel section, end of file)
```

### Pattern 1: Signal Label Creation (Inside Confirmed Block)

**What:** Create buy or sell label on the confirmation bar only
**When to use:** Inside `if barstate.isconfirmed and bosConfirmed`, after ssrConfStatus is set, before bosConfirmed := false

```pine
// Source: Official TradingView Pine Script v6 docs — label.new(), label.style_label_up/down
// Placed AFTER ssrConfStatus := ... and BEFORE bosConfirmed := false
if ssrConfStatus == "CONFIRMED"
    bool isBuySignal  = zoneSweepDirection == "BEARISH"  // bearish sweep → bullish BOS → BUY
    bool isSellSignal = zoneSweepDirection == "BULLISH"  // bullish sweep → bearish BOS → SELL

    buySignalBar  := isBuySignal
    sellSignalBar := isSellSignal

    if showSignals
        string signalText = isBuySignal
            ? "SSR BUY | "  + str.tostring(zoneMidpoint, "#.##") + " | Conf:" + str.tostring(ssrConfluenceCount)
            : "SSR SELL | " + str.tostring(zoneMidpoint, "#.##") + " | Conf:" + str.tostring(ssrConfluenceCount)

        label signalLbl = label.new(
            x         = bar_index,
            y         = isBuySignal ? low - 0.5 * ta.atr(14) : high + 0.5 * ta.atr(14),
            text      = signalText,
            style     = isBuySignal ? label.style_label_up : label.style_label_down,
            color     = isBuySignal ? color.green : color.red,
            textcolor = color.white,
            size      = size.small
        )
        array.push(signalLabelPool, signalLbl)
        if array.size(signalLabelPool) > 20
            label.delete(array.shift(signalLabelPool))
```

Note: `buySignalBar` and `sellSignalBar` are `var bool` declarations at script scope, reset to false each bar before the block runs (or they can be simple booleans set inside the block and read at script scope for alertcondition). See Pattern 2 for alertcondition scoping.

### Pattern 2: alertcondition() with Plot Placeholders

**What:** Register two wirable alert conditions using const string messages with dynamic placeholder tokens
**When to use:** At script scope, outside any if blocks, end of file

```pine
// Source: Official TradingView Pine Script v6 docs — alertcondition(), {{plot}} placeholders
// These plot() calls MUST be at script scope to be available as placeholders.
// They fire every bar; alertcondition reads their value only when condition is true.
plot(zoneMidpoint,        "zoneMidpoint",        display = display.none)
plot(fibSweepExtreme,     "fibSweepExtreme",      display = display.none)
plot(float(ssrConfluenceCount), "ssrConfluenceCount", display = display.none)

// Signal trigger booleans — set inside the bosConfirmed block, read here at script scope.
// These are var bool, set to true on the signal bar, false on all other bars.
alertcondition(
    buySignalBar,
    title   = "SSR Buy Signal",
    message = 'SSR Buy Signal | {{ticker}} | {{time}} | Mid:{{plot("zoneMidpoint")}} | Stop:{{plot("fibSweepExtreme")}} | Conf:{{plot("ssrConfluenceCount")}}'
)

alertcondition(
    sellSignalBar,
    title   = "SSR Sell Signal",
    message = 'SSR Sell Signal | {{ticker}} | {{time}} | Mid:{{plot("zoneMidpoint")}} | Stop:{{plot("fibSweepExtreme")}} | Conf:{{plot("ssrConfluenceCount")}}'
)
```

**Critical note on {{time}} format:** The built-in `{{time}}` token outputs UTC in ISO-8601 format (`2026-03-22T09:47:00Z`), not ET. The CONTEXT.md specifies ET via `str.format_time(time, "yyyy-MM-dd HH:mm", "America/New_York")` — this is a `series string` and CANNOT be used in a `alertcondition()` message. The `{{time}}` token is the only available timestamp mechanism. The planner must resolve this discrepancy. Options: (a) use `{{time}}` and accept UTC, (b) switch to `alert()` function for full dynamic string control.

### Pattern 3: confluenceCount Scope Promotion

**What:** Promote the locally-scoped `confluenceCount` to script-scope `var int ssrConfluenceCount`
**When to use:** Required before Pattern 1 to make confluence count available in signal text and at script scope for alert placeholder plot

```pine
// DECLARE at script scope (SSR STATE block, near ssrSweepStatus etc.):
var int ssrConfluenceCount = 0

// REPLACE inside `if zoneActive` block (was: int confluenceCount = 0):
ssrConfluenceCount := 0   // reset at top of if zoneActive block

// REPLACE all confluenceCount += 1 references:
ssrConfluenceCount += 1   // three occurrences (confVwap, confFib, conf1hOB)

// REPLACE setupValid evaluation:
bool setupValid = ssrConfluenceCount >= 1
```

### Anti-Patterns to Avoid

- **Dynamic string in alertcondition message:** `alertcondition(cond, title="X", message=str.format_time(...))` — compile error, message must be `const string`.
- **Sharing labelPool with signal labels:** Using `labelPool` for signal labels causes FIFO eviction of sweep/BOS labels. The existing cap of `MAX_LEVEL_LABELS = 35` is shared — adding 20+ signal labels would evict structural labels.
- **Placing alertcondition() inside a conditional block:** Pine Script v6 requires `alertcondition()` at script scope (column zero, not inside any `if` block). Placing it inside `if barstate.isconfirmed` or `if bosConfirmed` causes a compile error.
- **Placing alertcondition() before the signal booleans are declared:** `buySignalBar` and `sellSignalBar` must be declared as `var bool` at script scope before the `alertcondition()` calls reference them.
- **Using `yloc.abovebar`/`yloc.belowbar` instead of price offset:** These ignore the `y` argument. For ATR-based offset, use `yloc.price` (default) with `y = low - 0.5 * ta.atr(14)`.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Arrow + text label | Separate `label.new()` (arrow) + `label.new()` (text) | Single `label.new()` with `style=label.style_label_up/down` | Style constants combine visual arrow with text box in one object |
| Dynamic text in alert | String interpolation or str.format_time in alertcondition message | `plot()` + `{{plot("name")}}` placeholders | alertcondition message is const string; TradingView replaces placeholders at runtime |
| Signal pool management | Custom eviction logic | FIFO array.push + array.shift pattern (already in codebase) | Pattern proven across 4+ pool types in this indicator |
| ETZ timestamp in alert | Custom timezone offset math | Accept `{{time}}` UTC output OR switch to `alert()` | No ET timezone conversion available in alertcondition placeholder system |

**Key insight:** Pine Script's `alertcondition()` const string constraint is the dominant design constraint of this phase. All dynamic values must either come from TradingView's built-in tokens (`{{ticker}}`, `{{time}}`) or from hidden `plot()` calls. Nothing else can be used.

---

## Common Pitfalls

### Pitfall 1: alertcondition() Message is const string, Not series string

**What goes wrong:** Writing `message = "SSR Buy Signal | " + syminfo.ticker + " | " + str.format_time(time, ...)` — compile error, type mismatch.
**Why it happens:** alertcondition() message parameter is typed `const string`, fixed at compile time. String concatenation with series variables produces `series string`.
**How to avoid:** Use only `{{ticker}}`, `{{time}}`, `{{plot("name")}}` placeholder tokens in the message string. Expose float series via hidden `plot()` calls.
**Warning signs:** Compile error "Cannot call 'alertcondition' with argument 'message'='...' (series string). An argument of 'const string' type is expected."

### Pitfall 2: alertcondition() Inside if Block

**What goes wrong:** Placing `alertcondition()` inside `if barstate.isconfirmed` or `if ssrConfStatus == "CONFIRMED"` — compile error.
**Why it happens:** Pine Script v6 requires alertcondition() at global scope (column 0). The condition argument (the bool) is what varies — the registration call itself must be unconditional.
**How to avoid:** Declare `var bool buySignalBar = false` at script scope. Inside the confirmed block, set `buySignalBar := true` when buy fires. Reset to false on the next bar. Reference `buySignalBar` as the condition argument in the script-scope `alertcondition()` call.
**Warning signs:** Compile error about alertcondition() scope or "cannot call in local scope."

### Pitfall 3: Signal bool Stays True Across Multiple Bars

**What goes wrong:** `buySignalBar` remains true on bars after the confirmation bar, causing repeated alert fires.
**Why it happens:** If `buySignalBar` is only set to true and never reset, it persists as true for all subsequent bars.
**How to avoid:** Reset the signal booleans at the top of each bar: `buySignalBar := false` and `sellSignalBar := false` on every bar execution, then set to true only inside the confirmation block. Alternatively, use a simple `bool` (non-`var`) that is false by default each bar — but since the assignment is inside a conditional block, `var bool` with explicit reset is safer.
**Warning signs:** Multiple alerts firing for a single setup; alertcondition trigger count increments on every bar after confirmation.

### Pitfall 4: signalFired at Wrong Position Inside Confirmation Block

**What goes wrong:** Creating the signal label AFTER `bosConfirmed := false` — the label runs on a bar where bosConfirmed is still true but the reset has fired, OR the label is skipped entirely.
**Why it happens:** Order of operations in the confirmation block matters. `bosConfirmed := false` must be the LAST operation.
**How to avoid:** Signal label creation goes: after `ssrConfStatus := ...`, before `bosConfirmed := false`. The CONTEXT.md integration point is locked.
**Warning signs:** Labels never appear, or label appears but alert does not, or vice versa.

### Pitfall 5: confluenceCount Local Scope Shadows Script Scope

**What goes wrong:** Leaving `int confluenceCount = 0` as a local declaration while also declaring `var int ssrConfluenceCount = 0` at script scope — the local `confluenceCount` accumulates correctly but `ssrConfluenceCount` stays 0.
**Why it happens:** Local block variable declarations shadow outer scope in Pine v6.
**How to avoid:** Delete the `int confluenceCount = 0` local declaration entirely. Replace all `confluenceCount` references inside the block with `ssrConfluenceCount`. Add `ssrConfluenceCount := 0` as the reset at the top of `if zoneActive` block.
**Warning signs:** Signal label shows "Conf:0" for every signal.

### Pitfall 6: {{time}} Token Outputs UTC, Not ET

**What goes wrong:** Alert messages show UTC time (`2026-03-22T14:47:00Z`) instead of ET (`2026-03-22 09:47`).
**Why it happens:** `{{time}}` is a built-in token outputting UTC ISO-8601 format. `str.format_time()` can produce ET but cannot be used in alertcondition() messages.
**How to avoid:** Decision required — either (a) accept UTC format for alert timestamp, (b) use `alert()` function instead which accepts `series string` and supports `str.format_time()`, or (c) document for the trader that alert time shown is UTC. This is a design choice, not fixable within alertcondition().
**Warning signs:** Alert messages show ISO-8601 UTC format instead of human-readable ET.

---

## Code Examples

### Signal Bool Declaration and Reset Pattern

```pine
// Source: Derived from existing codebase pattern + Pine v6 const rules
// Declare at script scope (near other SSR state vars)
var bool buySignalBar  = false
var bool sellSignalBar = false

// Reset at top of each bar (before any conditional assignments)
buySignalBar  := false
sellSignalBar := false
```

### Hidden Plot Declarations for Alert Placeholders

```pine
// Source: Official TradingView Pine Script v6 docs, Alerts section
// At script scope — these run every bar, providing current values to placeholders
plot(zoneMidpoint,              "zoneMidpoint",        display = display.none)
plot(fibSweepExtreme,           "fibSweepExtreme",      display = display.none)
plot(float(ssrConfluenceCount), "ssrConfluenceCount",   display = display.none)
```

### alertcondition() with Placeholder Tokens

```pine
// Source: Official TradingView Pine Script v6 docs, Alerts section
// Single quotes wrap message when using {{plot("name")}} syntax (inner double quotes)
alertcondition(
    buySignalBar,
    title   = "SSR Buy Signal",
    message = 'SSR Buy Signal | {{ticker}} | {{time}} | Mid:{{plot("zoneMidpoint")}} | Stop:{{plot("fibSweepExtreme")}} | Conf:{{plot("ssrConfluenceCount")}}'
)
alertcondition(
    sellSignalBar,
    title   = "SSR Sell Signal",
    message = 'SSR Sell Signal | {{ticker}} | {{time}} | Mid:{{plot("zoneMidpoint")}} | Stop:{{plot("fibSweepExtreme")}} | Conf:{{plot("ssrConfluenceCount")}}'
)
```

### label.new() Buy Signal

```pine
// Source: Official TradingView Pine Script v6 docs, label.new() reference
label signalLbl = label.new(
    x         = bar_index,
    y         = low - 0.5 * ta.atr(14),
    text      = "SSR BUY | " + str.tostring(zoneMidpoint, "#.##") + " | Conf:" + str.tostring(ssrConfluenceCount),
    style     = label.style_label_up,
    color     = color.green,
    textcolor = color.white,
    size      = size.small
)
```

### FIFO Pool Pattern (Replicate from labelPool)

```pine
// Source: Existing codebase pattern — lines 289-291, 303-305, etc.
var array<label> signalLabelPool = array.new<label>(0)

// After label.new():
array.push(signalLabelPool, signalLbl)
if array.size(signalLabelPool) > 20
    label.delete(array.shift(signalLabelPool))
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `alert()` with series string for dynamic messages | `alertcondition()` with const string + `{{plot}}` placeholders for wirable conditions | Always in Pine v6 | alertcondition() is the only mechanism for separately wirable conditions; alert() supports dynamics but is not separately wirable |
| Hardcoded y-position for arrows | ATR-based offset (`low - 0.5 * ta.atr(14)`) | Codebase decision | Adapts to volatility; prevents arrows from overlapping sweep markers |

**Deprecated/outdated:**
- Direct string interpolation in alertcondition() message: never worked, always const string constraint
- `style_arrowup`/`style_arrowdown` without text: these styles show only a small arrow with no text box — `label.style_label_up/down` is the correct style for combined arrow + readable text label

---

## Open Questions

1. **Alert timestamp timezone: UTC vs ET**
   - What we know: `{{time}}` token outputs UTC ISO-8601 (`2026-03-22T14:47:00Z`). `str.format_time(time, "yyyy-MM-dd HH:mm", "America/New_York")` produces ET but is a series string incompatible with alertcondition().
   - What's unclear: CONTEXT.md specifies ET format. Whether the trader accepts UTC in push notifications, or whether `alert()` should be used instead for full string control.
   - Recommendation: Planner should default to `{{time}}` UTC (simpler, no workaround needed) and document in a code comment that alert timestamps are UTC. If ET is required, the implementation must switch `alertcondition()` to `alert()` called inside `if barstate.isconfirmed and bosConfirmed` — this changes the wiring model (alert fires immediately, not user-configurable frequency from the dialog).

2. **Signal bool reset timing**
   - What we know: `buySignalBar` and `sellSignalBar` must be false on all non-confirmation bars for alertcondition to fire exactly once.
   - What's unclear: Best reset location — either explicit `buySignalBar := false` on every bar (top of main execution), or rely on them being set only inside the one-time bosConfirmed block.
   - Recommendation: Explicit reset at top of each bar (before any conditionals) is safest. The bosConfirmed block itself is gated by `barstate.isconfirmed and bosConfirmed` — which is false on most bars — so without an explicit reset, the bool would remain true from the prior confirmation bar until the next sweep-BOS cycle. Explicit reset is required.

---

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | Manual visual validation in TradingView chart replay |
| Config file | None — Pine Script; no automated test runner |
| Quick run command | Paste updated script into TradingView Pine Editor, click Add to chart |
| Full suite command | Enable Bar Replay on chart with known SSR setups; step through confirmation bars |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| SIGNAL-01 | Green arrowup label appears once below bullish confirmation bar | manual visual | n/a — TradingView chart replay | N/A |
| SIGNAL-02 | Red arrowdown label appears once above bearish confirmation bar | manual visual | n/a — TradingView chart replay | N/A |
| SIGNAL-03 | Label text format: `"SSR BUY | 19875.50 | Conf:2"` | manual visual | n/a — inspect label text in chart | N/A |
| SIGNAL-04 | Toggle off hides arrows; toggle on shows them | manual visual | n/a — toggle in indicator settings | N/A |
| ALRT-01 | "SSR Buy Signal" appears in TradingView alert Condition dropdown | manual | n/a — open Create Alert dialog | N/A |
| ALRT-02 | "SSR Sell Signal" appears in TradingView alert Condition dropdown | manual | n/a — open Create Alert dialog | N/A |
| ALRT-03 | Alert message contains ticker, time, mid price, stop price | manual | n/a — trigger test alert, inspect notification | N/A |

### Sampling Rate

- **Per task commit:** Load updated .pine file in TradingView, visual check for compile errors (green "Added to chart")
- **Per wave merge:** Full replay session — step through 3+ known SSR setups, verify arrow fires once, verify label text, open Create Alert dialog to confirm both conditions are wirable
- **Phase gate:** Both alertcondition() titles visible in alert dialog; arrows visible on historical confirmed bars; toggle on/off works; before `/gsd:verify-work`

### Wave 0 Gaps

None — Pine Script indicator files require no test infrastructure. Validation is entirely visual/manual via TradingView's chart UI and alert dialog.

---

## Sources

### Primary (HIGH confidence)
- Official TradingView Pine Script v6 docs, Alerts section — `alertcondition()` function signature, const string constraint, `{{plot}}` placeholder system, `{{ticker}}` and `{{time}}` built-in tokens
- Official TradingView Pine Script v6 docs, Text and Shapes section — `label.new()` function signature, `label.style_label_up`, `label.style_label_down`, `yloc.price` parameter
- Existing `NQ_SSR_Indicator.pine` codebase — FIFO pool pattern, variable names, integration points, exact line numbers

### Secondary (MEDIUM confidence)
- [TradeSage Pine Script Labels Guide](https://tradesage.co/blogs/chart-annotations-made-easy-the-definitive-pine-script-labels-guide) — label style constants confirmed
- [Pineify Pine Script v6 Alerts Guide](https://pineify.app/resources/blog/understanding-pine-script-v6-alerts) — alertcondition() vs alert() distinction verified
- [Pine Script v6 Alerts Guide — pinescripter.app](https://www.pinescripter.app/blogs/pine-script-v6-alerts-guide-alertcondition-alert) — alertcondition scope rules

### Tertiary (LOW confidence)
- None

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all APIs verified against official TradingView v6 docs
- Architecture: HIGH — integration points locked in CONTEXT.md, existing code read directly
- Pitfalls: HIGH — alertcondition const string constraint verified against official docs; all other pitfalls derive from existing codebase inspection

**Research date:** 2026-03-22
**Valid until:** 2026-09-22 (Pine Script v6 stable; alertcondition API unlikely to change in 6 months)
