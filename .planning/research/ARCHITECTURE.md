# Architecture Patterns

**Domain:** TradingView Pine Script v6 — Signal Layer + Companion Strategy
**Project:** NQ SSR TradingView Indicator — v1.1 Signals & Backtest Milestone
**Researched:** 2026-03-22
**Confidence:** HIGH — derived directly from reading the full source of NQ_SSR_Indicator.pine (1505 lines) and NQ_Strategy_ClaudeCode.md

---

## Context: What Already Exists

The v1.0 indicator file (`NQ_SSR_Indicator.pine`) is a fully working 1505-line Pine Script v6
`indicator()` script. The v1.1 milestone adds two things:

1. **Signal layer inside the existing file** — buy/sell arrows + labels + `alertcondition()` calls
2. **New companion file** (`NQ_SSR_Strategy.pine`) — a `strategy()` script that replicates the SSR
   detection logic from scratch for the Strategy Tester

This document describes integration points, new vs. modified code, and the build order.

---

## Existing State Machine — What the Signal Hooks Into

The indicator implements a four-phase SSR state machine. Understanding the exact variable
names and their lifecycle is required before touching the code.

### Key State Variables (already declared, do not redeclare)

```
// Declared at top of script scope (lines 563–597 in v1.0):

var string ssrSweepStatus = "PENDING"    // "PENDING" | "ACTIVE" | "CONFIRMED" | "INVALID"
var string ssrBosStatus   = "PENDING"    // "PENDING" | "CONFIRMED" | "INVALID"
var string ssrZoneStatus  = "PENDING"    // "PENDING" | "CONFIRMED" | "INVALID"
var string ssrConfStatus  = "PENDING"    // "PENDING" | "CONFIRMED" | "INVALID"

var bool   sweepActive       = false     // true while sweep awaiting BOS
var string sweepDirection    = na        // "BULLISH" | "BEARISH" (direction of SETUP, not sweep candle)
var float  sweepExtremePrice = na        // wick extreme of the sweep candle (stop loss anchor)
var int    sweepCandleBar    = na        // bar_index of sweep candle

var bool   bosConfirmed = false          // single-bar TRUE pulse on the bar BOS fires
var float  bosPrice     = na             // swing level that was broken
var int    bosBar       = na             // bar_index of BOS candle

var string zoneSweepDirection = na       // preserved sweep direction for zone scan (set in BOS block)
var float  zoneHigh     = na             // union top of all found zones
var float  zoneLow      = na             // union min bottom of all found zones
var float  zoneMidpoint = na             // midpoint of primary zone (FVG first, else OB)
var bool   zoneActive   = false          // true if >= 1 zone found for this setup
var string zoneType     = "NONE"         // "FVG" | "OB" | "FVG+OB" | "NONE"
var bool   fvgActive    = false
var bool   obActive     = false
var float  fibSweepExtreme = na          // sweep wick preserved before sweepExtremePrice := na

// HTF bias (already computed, available as locals):
var string bias4h       = "NEUTRAL"      // "BULLISH" | "BEARISH" | "NEUTRAL"
var string bos1h        = "NEUTRAL"      // "BULLISH" | "BEARISH" | "NEUTRAL"
var string overallBias  = "MIXED"        // "BULLISH" | "BEARISH" | "MIXED"
```

### State Machine Lifecycle (the exact moment the signal fires)

The setup completes and the signal window opens on **the same bar that `bosConfirmed` fires**,
immediately after `ssrConfStatus` is written by the Confluence Scoring block.

The timeline within a single `barstate.isconfirmed` bar:

```
bosConfirmed = true  (set by BOS Detection block, line ~855)
        │
        ▼
Zone Scan runs (lines 951–1165)
  → zoneActive, zoneMidpoint, zoneHigh, zoneLow set
        │
        ▼
Confluence Scoring runs (lines 1167–1235)
  → ssrConfStatus := "CONFIRMED" or "INVALID"
  → setupValid bool is computed (local, not var)
        │
        ▼
bosConfirmed := false  (line 1239 — single-bar pulse reset)

<<<< SIGNAL FIRES HERE: the window between ssrConfStatus being written
                         and bosConfirmed being reset >>>>
```

**The signal insertion point is immediately after line 1235 (end of confluence block),
before line 1239 (`bosConfirmed := false`).**

The signal condition in plain terms:
```pine
// Signal fires when:
ssrConfStatus == "CONFIRMED"
// which means: zoneActive == true AND confluenceCount >= 1
// Direction determined by zoneSweepDirection:
//   "BEARISH" sweep (highs taken) → bullish BOS → LONG signal
//   "BULLISH" sweep (lows taken)  → bearish BOS → SHORT signal
```

---

## Component Boundaries — New vs Modified

### New Components (add to existing indicator file)

| Component | What It Is | Where in File |
|-----------|-----------|---------------|
| **Signal variables** | `var bool buySignal`, `var bool sellSignal`, `showSignals` toggle | After confluence var declarations (after line 1235 region) |
| **Signal drawing** | `label.new()` for buy/sell arrow, pushed into `labelPool` | Inside the `if ssrConfStatus == "CONFIRMED"` block |
| **alertcondition() calls** | Two unconditional `alertcondition()` calls at script scope | After signal detection logic, before the dashboard table |

### Modified Components (change existing code in indicator file)

| Component | What Changes | Risk |
|-----------|-------------|------|
| **INPUTS section** | Add `showSignals = input.bool(true, "Signal Arrows", group=GRP_DETECT)` | Low — adding one line |
| **Confluence Scoring block** | Insert signal fire logic (label + alertcondition variable) after `ssrConfStatus` is written, before `bosConfirmed := false` | Medium — touching the most complex block |
| **`indicator()` call** | No change needed — `max_labels_count=500` is already set | None |

### New File (companion strategy)

`NQ_SSR_Strategy.pine` — entirely new file. No modification to the indicator file is needed
for the strategy; it is a full rewrite of SSR logic using `strategy()` semantics.

---

## Data Flow: Indicator Signal Layer

### Signal Decision Variables

The signal requires these variables, all already computed before line 1239:

| Variable | Source | Value at Signal Fire |
|----------|--------|----------------------|
| `ssrConfStatus` | Phase 5 confluence scoring | `"CONFIRMED"` |
| `zoneSweepDirection` | Preserved in BOS block | `"BEARISH"` or `"BULLISH"` |
| `zoneMidpoint` | Zone scan accumulator | float — entry price reference |
| `zoneHigh` / `zoneLow` | Zone scan union bounds | floats — zone boundary for stop calc |
| `fibSweepExtreme` | Preserved pre-clear in BOS block | float — stop loss anchor |
| `inSession` | existing session vars | `inLondonNY or inNYOpen or inNYAfternoon or inPowerHour` |

### Signal Fire Logic (new code to insert)

```pine
// ── SIGNAL FIRE (new Section 14) ───────────────────────────────────────────
// Fires on the same bar as bosConfirmed, after confluence scoring completes.
// ssrConfStatus == "CONFIRMED" guarantees: zoneActive + confluenceCount >= 1.
// Gated on session: signal only fires during valid trading windows.

var bool buySignal  = false
var bool sellSignal = false

// Reset pulses on each confirmed bar (signals are single-bar pulses like bosConfirmed)
if barstate.isconfirmed
    buySignal  := false
    sellSignal := false

if barstate.isconfirmed and ssrConfStatus == "CONFIRMED"
    bool inValidSession = inLondonNY or inNYOpen or inNYAfternoon or inPowerHour

    if inValidSession
        if zoneSweepDirection == "BEARISH"   // bearish sweep of highs → bullish BOS → BUY
            buySignal := true
        else if zoneSweepDirection == "BULLISH"  // bullish sweep of lows → bearish BOS → SELL
            sellSignal := true

        if showSignals
            if buySignal
                label.new(
                    x         = bar_index,
                    y         = low - syminfo.mintick * 10,
                    text      = "BUY\n" + str.tostring(zoneMidpoint, format.mintick),
                    xloc      = xloc.bar_index,
                    yloc      = yloc.price,
                    style     = label.style_arrowup,
                    color     = color.new(color.lime, 0),
                    textcolor = color.black,
                    size      = size.normal
                )
            if sellSignal
                label.new(
                    x         = bar_index,
                    y         = high + syminfo.mintick * 10,
                    text      = "SELL\n" + str.tostring(zoneMidpoint, format.mintick),
                    xloc      = xloc.bar_index,
                    yloc      = yloc.price,
                    style     = label.style_arrowdown,
                    color     = color.new(color.red, 0),
                    textcolor = color.white,
                    size      = size.normal
                )
            // Note: signal labels are NOT pushed into labelPool because they are
            // one-time event markers. They use the indicator()'s 500-label budget
            // directly. With typical signal frequency (1-3/day) they are negligible.

// alertcondition() calls MUST be at top level (unconditional), not inside if blocks.
// The condition argument is evaluated; the calls themselves are always present.
// Two separate conditions so TradingView lets the user wire them independently.
alertcondition(buySignal,  title="SSR Buy Signal",  message="SSR BUY — zone: {{plot_0}} sweep: {{plot_1}}")
alertcondition(sellSignal, title="SSR Sell Signal", message="SSR SELL — zone: {{plot_0}} sweep: {{plot_1}}")
```

**Critical placement rule:** `alertcondition()` calls must appear at script scope (not inside
any `if` block). The calls must reference variables that are already assigned. Placing them
after the signal fire block (which sets `buySignal` / `sellSignal`) satisfies this.

---

## Data Flow: Companion Strategy Script

### Why No Import Is Possible

Pine Script v6 has no module system for private scripts. `import` only works with publicly
published Pine Script libraries (using `library()` declaration). The indicator and strategy
are separate compilation units — they share nothing at runtime.

**Consequence:** The strategy file must fully reimplement the SSR detection pipeline.
This is not a copy-paste risk if done correctly; the strategy's implementation can be
slightly simplified because it does not need drawing management.

### Strategy Script Architecture

```
//@version=6
strategy("NQ SSR Strategy", overlay=true, ...)

// SECTION 1: INPUTS (mirror indicator inputs relevant to detection)
// SECTION 2: MTF DATA REQUESTS (identical tuple calls to indicator)
// SECTION 3: SESSION & KEY LEVELS (identical logic)
// SECTION 4: SWING POINT STATE (identical bos5mSwingHigh/Low logic)
// SECTION 5: SWEEP DETECTION (identical state machine)
// SECTION 6: BOS DETECTION (identical state machine)
// SECTION 7: ZONE SCAN (FVG + OB, identical logic)
// SECTION 8: CONFLUENCE SCORING (identical logic)
// SECTION 9: STRATEGY ENTRY/EXIT (NEW — strategy() specific)
```

Sections 1–8 are direct line-for-line reuse of the indicator's detection logic, stripped of
all drawing management (`label.new`, `box.new`, `line.new`, `table.new` calls). Section 9
is entirely new and uses `strategy.entry()` / `strategy.exit()`.

### Strategy Entry/Exit Data Flow

All entry parameters are derived from the same variables the signal fires on:

| Parameter | Source Variable | Computation |
|-----------|----------------|-------------|
| Entry price | `zoneMidpoint` | Direct — strategy enters at zone midpoint on signal bar |
| Stop loss | `fibSweepExtreme` | `fibSweepExtreme - 2` (longs) / `fibSweepExtreme + 2` (shorts) |
| Stop distance | Derived | `math.abs(zoneMidpoint - stopPrice)` |
| Take profit (2R) | Derived | `zoneMidpoint + 2 * stopDistance` (longs) / `zoneMidpoint - 2 * stopDistance` (shorts) |
| Session gate | Session bools | `inLondonNY or inNYOpen or inNYAfternoon or inPowerHour` |

```pine
// Strategy entry/exit pattern (Section 9 of strategy file):
if barstate.isconfirmed and ssrConfStatus == "CONFIRMED"
    bool inValidSession = inLondonNY or inNYOpen or inNYAfternoon or inPowerHour
    if inValidSession
        if zoneSweepDirection == "BEARISH"   // BUY setup
            float stopPrice  = fibSweepExtreme - 2.0
            float stopDist   = zoneMidpoint - stopPrice
            float tpPrice    = zoneMidpoint + (2.0 * stopDist)
            strategy.entry("SSR Long", strategy.long)
            strategy.exit("SSR Long Exit", "SSR Long",
                stop  = stopPrice,
                limit = tpPrice)

        else if zoneSweepDirection == "BULLISH"   // SELL setup
            float stopPrice  = fibSweepExtreme + 2.0
            float stopDist   = stopPrice - zoneMidpoint
            float tpPrice    = zoneMidpoint - (2.0 * stopDist)
            strategy.entry("SSR Short", strategy.short)
            strategy.exit("SSR Short Exit", "SSR Short",
                stop  = stopPrice,
                limit = tpPrice)
```

---

## Anti-Patterns to Avoid in v1.1

### Anti-Pattern 1: Inserting Signal After `bosConfirmed := false`

**What:** Placing the signal fire block after line 1239 (`bosConfirmed := false`).
**Why bad:** `bosConfirmed` has already been reset to false. The signal condition that reads
`ssrConfStatus == "CONFIRMED"` would still fire, but any downstream logic reading
`bosConfirmed` to confirm the same-bar context would read `false`, causing subtle ordering
bugs on the first bar of a new setup.
**Instead:** Insert signal logic between line 1235 (end of confluence block body) and
line 1239 (`bosConfirmed := false`).

### Anti-Pattern 2: Conditional `alertcondition()` Calls

**What:** Wrapping `alertcondition()` inside `if showSignals` or any other conditional.
**Why bad:** Pine Script requires `alertcondition()` at unconditional top-level scope.
Conditional calls cause a compile error in Pine v6.
**Instead:** `alertcondition()` always fires; the condition argument (`buySignal`) is
the gate. The user can toggle signal arrows off via `showSignals` without affecting alerts.

### Anti-Pattern 3: Signal Labels Outside the Drawing Pool

**What:** Assuming signal labels are lightweight and skip pool management.
**Why bad:** Over a full backtest history (months of bars), 1-3 signals per day becomes
hundreds of labels. TradingView's 500-label hard limit applies to the total across all
label types in the script.
**Instead:** Push signal labels into `labelPool` with the existing FIFO cap. Because signal
labels are more important than session start labels, use a dedicated `signalLabelPool` with
its own small cap (e.g., 50) and keep session labels separate.

### Anti-Pattern 4: Redeclaring State Variables in the Strategy File

**What:** Reusing the exact same variable names (e.g., `var bool bosConfirmed`) in both
indicator and strategy and then trying to reference one from the other.
**Why bad:** They are different files, different compilation contexts. There is no sharing.
The strategy's `bosConfirmed` is a completely independent variable that must be maintained
independently.
**Instead:** Accept that the strategy duplicates detection logic. Comment clearly that a
given block is "replicated from indicator, kept in sync manually."

### Anti-Pattern 5: Using `strategy.entry()` with `when=` Instead of an `if` Gate

**What:** Using `strategy.entry("SSR Long", strategy.long, when=buySignal)` and calling
it unconditionally every bar.
**Why bad:** When `buySignal` is false, `when=false` means no entry fires, but Pine still
evaluates the call context. In practice this is fine, but the session gate (no entries
during Midday Chop) must still be an explicit `if` to prevent "no session" phantom entries
on historical bars where session booleans may have edge-case timing.
**Instead:** Gate with `if inValidSession` explicitly before `strategy.entry()`.

### Anti-Pattern 6: `ssrConfStatus` Reset Timing Mismatch

**What:** The strategy reads `ssrConfStatus == "CONFIRMED"` but the indicator resets
`ssrConfStatus` to `"PENDING"` at the start of a new sweep cycle (when sweep becomes active
again). If the strategy file does not replicate this same reset logic, it can fire a stale
signal on the wrong bar.
**Why bad:** The strategy will enter a second trade when a new sweep fires, using the old
zone data from the previous setup.
**Instead:** Replicate the exact reset block from the indicator:
```pine
// In strategy, at sweep promotion to ACTIVE:
ssrSweepStatus := "ACTIVE"
ssrBosStatus   := "PENDING"
ssrZoneStatus  := "PENDING"
ssrConfStatus  := "PENDING"
```

---

## Component Build Order for v1.1

Dependencies determine sequencing. The signal layer in the indicator file is simpler than
the companion strategy file because the indicator already has all prerequisite state.

### Phase A: Signal Layer (indicator file modifications)

```
Step A1 — Add toggle input (INPUTS section, GRP_DETECT group)
  File: NQ_SSR_Indicator.pine
  Type: MODIFY (add 1 line after line 27)
  Dep: none
  Risk: zero — adding an input does not affect existing logic

Step A2 — Declare signal vars (after confluence var declarations)
  File: NQ_SSR_Indicator.pine
  Type: ADD (2 var declarations)
  Dep: A1 (showSignals input must exist before signal drawing references it)
  Risk: low — var declarations are inert until assigned

Step A3 — Insert signal fire block (after line 1235, before line 1239)
  File: NQ_SSR_Indicator.pine
  Type: ADD inside existing if-block (inside if bosConfirmed and barstate.isconfirmed)
  Dep: A2 (vars must exist), all Phase 5 state already computed
  Risk: medium — inserting inside the most complex block; test that bosConfirmed := false
        on line 1239 still fires correctly on the bar after signal fires

Step A4 — Add alertcondition() calls (after the signal fire block, still at top scope)
  File: NQ_SSR_Indicator.pine
  Type: ADD (2 lines, unconditional)
  Dep: A3 (buySignal / sellSignal vars must be assigned before alertcondition references them)
  Risk: low — alertcondition() is read-only; does not affect detection logic

Step A5 — Visual validation on chart
  Confirm: signals appear only when all 4 SSR phases confirm
  Confirm: buy = green up arrow, sell = red down arrow
  Confirm: no signal fires outside valid sessions
  Confirm: alert dialog shows both SSR Buy and SSR Sell as separate wirable options
```

### Phase B: Companion Strategy File (new file)

```
Step B1 — Scaffold strategy() declaration + inputs
  File: NQ_SSR_Strategy.pine (create new)
  Type: NEW
  Dep: none
  Note: strategy(default_qty_type=strategy.fixed, default_qty_value=1, ...)
        commission_value=2.0 (round-trip NQ commissions)
        slippage=2 (2-tick slippage)

Step B2 — Replicate MTF requests (identical to indicator lines 52–91)
  File: NQ_SSR_Strategy.pine
  Type: NEW (copy from indicator, strip comments referencing phase numbers)
  Dep: B1
  Risk: low — MTF calls are self-contained

Step B3 — Replicate session detection + key levels (identical to indicator lines 93–393)
  File: NQ_SSR_Strategy.pine
  Type: NEW (copy detection logic, remove all drawing/label calls)
  Dep: B2
  Risk: low — pure state computation with no drawing dependencies

Step B4 — Replicate sweep state machine (identical to indicator lines 569–814)
  File: NQ_SSR_Strategy.pine
  Type: NEW (copy detection logic, remove label.new() sweep marker calls)
  Dep: B3 (session bools, key level vars must exist)
  Risk: medium — sweep state machine is complex; must preserve ssrConfStatus reset logic

Step B5 — Replicate BOS detection (identical to indicator lines 816–915)
  File: NQ_SSR_Strategy.pine
  Type: NEW (copy detection logic, remove line.new() / label.new() BOS drawing calls)
  Dep: B4 (sweepActive must be set before BOS block runs)
  Risk: medium — zoneSearchFromBar / fibSweepExtreme preserve block must be copied exactly

Step B6 — Replicate zone scan + confluence scoring (identical to indicator lines 946–1240)
  File: NQ_SSR_Strategy.pine
  Type: NEW (copy logic, remove all box.new() / line.new() calls)
  Dep: B5 (bosConfirmed, zoneSearchFromBar must be set)
  Risk: medium — confluence scoring references HTF vars from B2; verify all vars in scope

Step B7 — Add strategy entry/exit block (Section 9, new code)
  File: NQ_SSR_Strategy.pine
  Type: NEW (no analog in indicator)
  Dep: B6 (ssrConfStatus, zoneMidpoint, fibSweepExtreme, zoneSweepDirection must be set)
  Risk: low — strategy.entry/exit is straightforward given pre-computed params

Step B8 — Backtest validation
  Run on 5M NQ1! chart, 2+ years of history
  Confirm: entries appear only after confirmed SSR sequences
  Confirm: stop = sweep extreme ± 2pts; TP = 2R from entry
  Confirm: no entries during Midday Chop (11:00–13:30 ET)
  Confirm: no overnight entries
  Confirm: trade count and direction match manual chart review of known setups
```

---

## Drawing Budget Impact (v1.1 additions)

The indicator currently uses approximately 65 lines, 80 labels, 80 boxes (well under 500 each).
Signal arrows are labels; they add modest load.

| New Drawing Type | Object Type | Added Count | Pool Strategy |
|-----------------|-------------|-------------|---------------|
| Buy signal arrow | `label` | ~1-3 per day | Dedicated `signalLabelPool`, cap=50 |
| Sell signal arrow | `label` | ~1-3 per day | Same `signalLabelPool` |
| **Total new labels** | | ~50 max on chart | Within 500 limit |

No new lines or boxes are added by the signal layer.

The strategy file has zero drawing budget concerns — `strategy()` scripts do not inherit
the same drawing limit interaction as `indicator()` scripts during backtesting.

---

## Synchronization Risk: Indicator vs Strategy

Because the strategy replicates the indicator's detection logic as a copy, any future change
to SSR detection rules (e.g., adjusting the Fibonacci range from 50-79% to 50-65%) must be
applied to both files manually. There is no mechanism to enforce this in Pine Script.

**Mitigation:** Version-comment both files with a shared version string. When editing either:
```pine
// SSR detection logic v1.1 — keep in sync with NQ_SSR_Indicator.pine / NQ_SSR_Strategy.pine
```

This is the accepted cost of Pine Script's lack of module imports for private scripts.

---

## Scalability Considerations

| Concern | v1.1 Scope | Future Consideration |
|---------|------------|----------------------|
| Signal frequency | 1-3 per day max; pool cap=50 handles months of history | None needed |
| `alertcondition` limit | Pine v6 allows up to 100 alertcondition calls; 2 used | Headroom for future alert types |
| Strategy computation | SSR detection adds ~20% computation vs indicator alone | Monitor for "Script too slow" error on 1M charts |
| Sync maintenance | 2 files to update on logic changes | Consider extracting to a public Pine library in v2 if logic stabilizes |

---

## Key Architectural Decisions for v1.1

| Decision | Rationale |
|----------|-----------|
| Signal fires at same bar as bosConfirmed / ssrConfStatus = CONFIRMED | Single-bar pulse model is consistent with existing booleans (bosConfirmed, sweepActive). No delayed-bar complexity. |
| Signal gated on session booleans (not just ssrConfStatus) | Strategy rules prohibit entries during Midday Chop. The indicator must reflect this. Midday signals would mislead the trader. |
| `alertcondition()` at top scope, not inside `if showSignals` | Pine v6 compile requirement — conditional alertcondition() causes errors. Toggle only controls visual arrows. |
| Separate `signalLabelPool` from shared `labelPool` | Protects signal labels from being FIFO-evicted by high-frequency session labels. Signals are more important to retain. |
| Strategy uses `zoneMidpoint` as entry price | Matches the strategy document's "Entry Method 2: Limit Order at zone midpoint." Provides consistent, backtestable entry. |
| Stop at `fibSweepExtreme ± 2` | `fibSweepExtreme` is already preserved by the indicator's Phase 3 pre-clear block (line 907). Direct reuse. |
| Strategy file copies detection logic verbatim | Pine Script has no private module system. Full copy is the only option. Version comments enforce sync discipline. |
| No drawing code in strategy file | `strategy()` scripts don't need drawings for backtesting. Removing them makes the file 30-40% smaller and easier to audit. |

---

## Sources

- `NQ_SSR_Indicator.pine` — full source read, lines 1–1505 (HIGH confidence, primary source)
- `NQ_Strategy_ClaudeCode.md` — strategy rules for entry/stop/target parameters (HIGH confidence)
- `.planning/PROJECT.md` — v1.1 milestone requirements (HIGH confidence)
- `.planning/REQUIREMENTS.md` — ALRT-01/02, ENTR-01/02 requirement definitions (HIGH confidence)
- Pine Script v6 Language Reference — `alertcondition()` top-level requirement, `strategy.entry()` / `strategy.exit()` API (HIGH confidence, training knowledge through August 2025)
- Pine Script v6 User Manual — confirmed: no module/import system for private scripts (HIGH confidence)
