# Phase 8: Strategy Script - Research

**Researched:** 2026-03-23
**Domain:** Pine Script v6 strategy() compilation context — order management, commission modeling, risk gating
**Confidence:** HIGH

## Summary

Phase 8 creates a standalone `NQ_SSR_Strategy.pine` file that replicates the full SSR detection pipeline in a `strategy()` context. The pipeline code (session booleans, HTF bias, sweep/BOS state machine, zone detection, confluence scoring, signal variables) is copied verbatim from the indicator with all visual/drawing code stripped. Strategy-specific entry/exit/gate logic is layered on top.

The Pine Script v6 strategy() API is well-documented. All key parameter names have been confirmed against TradingView official documentation: `process_orders_on_close`, `calc_on_every_tick`, `commission_type`, `commission_value`, `slippage` (unit: ticks). The `strategy.commission.cash_per_contract` constant is valid in v6. The critical v6 change affecting this phase is the removal of the `when=` parameter from `strategy.entry()` — entries must use explicit `if` blocks, which the CONTEXT.md already mandates.

MNQ round-trip all-in commission research shows broker-dependent variation. Realistic range is $1.34–$1.42/contract/round-trip (Tradovate/Rithmic data from Topstep, which includes NFA, clearing, and broker fees). The proposed `commission_value = 4.20` (as a cash_per_contract value) is deliberately conservative — it is higher than most brokers' actual rates to provide a margin-of-safety buffer in the backtest. Slippage of 2 ticks (= 0.50 NQ points) for MNQ limit-to-fill is also conservative and realistic.

**Primary recommendation:** Use the exact parameter set from CONTEXT.md decisions. All names have been verified. No changes needed to the proposed commission or slippage defaults.

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**Entry order type**
- `strategy.entry()` with `limit=zoneMidpoint` — limit order at zone midpoint
- Limit valid for the **current bar only** — if zoneMidpoint is not reached on the signal bar, the order is cancelled via `strategy.cancel()` on the next bar
- No multi-bar waiting for fill; unfilled signals are skipped entirely

**Stop and target calculation**
- Stop: direction-aware ± 2 pt buffer
  - Buy setup: `stop = fibSweepExtreme - 2`
  - Sell setup: `stop = fibSweepExtreme + 2`
- R = `math.abs(zoneMidpoint - stop)` (distance from entry to stop)
- Take profit: `target = zoneMidpoint + 2 * R` (buy) / `zoneMidpoint - 2 * R` (sell)
- Both placed via a single `strategy.exit()` call with `stop=` and `limit=` parameters

**Gate reset conditions (STRAT-06 + STRAT-07)**
- **Daily trade count** resets at `isRthOpen` (9:30am ET)
- **Consecutive loss counter** resets to 0 on the first winning trade (`strategy.closedtrades.profit(strategy.closedtrades - 1) > 0`)
- **Gate behavior**: gates block NEW entries only — any open position continues to its `strategy.exit()` stop/target uninterrupted

**EOD hard close**
- `strategy.close_all()` fires when current bar is in session "1600-1601:America/New_York" (using `not na(time(...))` pattern consistent with indicator)
- Covers both daily-limit and consecutive-loss scenarios

**Replication scope**
- Strip all visual code: no drawing pools, no `label.new()`, `line.new()`, `box.new()`, `bgcolor()`, table panels, `alertcondition()`, `plot()` exports
- Keep detection logic verbatim: session booleans, HTF bias via `request.security()` (4H + 1H tuple calls), sweep state machine, BOS state machine, zone detection (FVG + OB scan), confluence scoring, `ssrConfluenceCount`, `buySignalBar`/`sellSignalBar` variables
- HTF bias MUST be replicated — it feeds `ssrConfluenceCount`
- `alertcondition()` and `plot(..., display=display.none)` exports from Phase 7 are dropped

**Input parameters**
- No visual toggles
- Strategy exposes risk/parameter inputs only:
  - `initial_capital` = 50000 (in strategy() declaration)
  - `commission_type = strategy.commission.cash_per_contract`, `commission_value` default 4.20
  - `slippage = 2`, `pyramiding = 0` (in strategy() declaration)
  - `stopBuffer` — user input, default 2.0 pts
  - `maxDailyTrades` — user input, default 3
  - `maxConsecLosses` — user input, default 2

**strategy() declaration parameters**
- `calc_on_every_tick = false`
- `process_orders_on_close = true`
- All detection logic runs on `barstate.isconfirmed` blocks

### Claude's Discretion
- Exact file section ordering within `NQ_SSR_Strategy.pine` (recommend: declaration → inputs → MTF plumbing → session/day logic → key levels → HTF bias → sweep/BOS → zone detection → confluence → signal → strategy entry/exit/gates)
- Whether `stopBuffer`, `maxDailyTrades`, `maxConsecLosses` belong in a dedicated `"● Risk Parameters"` input group
- Exact variable names for gate counters (e.g., `var int dailyTradeCount`, `var int consecLossCount`)
- Whether to add a single `plot(strategy.equity)` for visual equity curve reference

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| STRAT-01 | Companion strategy() script file configured for MNQ: initial_capital=50000, commission per contract, slippage, pyramiding=0 | Verified: all strategy() parameter names confirmed. commission_type=strategy.commission.cash_per_contract is valid v6 constant. slippage=2 ticks = 0.50 NQ points. |
| STRAT-02 | Full SSR detection pipeline replicated verbatim so entry triangles match indicator signal arrows | Replication scope locked in CONTEXT.md. Same var names, same barstate.isconfirmed gates. HTF bias security() calls must be included. |
| STRAT-03 | Strategy respects session gates — no entries during Midday Chop (11:00–13:30 ET) or overnight | `inMiddayChop` bool already defined. Apply as entry gate alongside `buySignalBar`/`sellSignalBar`. |
| STRAT-04 | Strategy enters at zone midpoint (limit order), stops out at sweep extreme (fibSweepExtreme ± stopBuffer pts), takes profit at 2R | strategy.entry() with limit=, strategy.exit() with stop= and limit= in single call. stopBuffer as user input. |
| STRAT-05 | Strategy flattens all positions at 16:00 ET via strategy.close_all() | Use `not na(time("", "1600-1601", "America/New_York"))` pattern consistent with indicator time() calls. |
| STRAT-06 | Daily trade count gate: stop new entries after 3 per day | `var int dailyTradeCount`, reset at isRthOpen, increment on new closed trade detection via `ta.change(strategy.closedtrades) > 0`. |
| STRAT-07 | Consecutive loss gate: pause entries after 2 consecutive losses | `var int consecLossCount`, increment/reset on new closed trade. Check `strategy.closedtrades.profit(strategy.closedtrades - 1)`. |
</phase_requirements>

---

## Standard Stack

### Core
| Library / Function | Version | Purpose | Why Standard |
|-------------------|---------|---------|--------------|
| `strategy()` declaration | Pine v6 | Enables Strategy Tester — P&L, win rate, drawdown | Required top-level declaration for backtest context |
| `strategy.entry()` | Pine v6 | Submit limit orders | Replaces indicator's signal booleans with broker emulator actions |
| `strategy.exit()` | Pine v6 | Set stop + target on a single call | One call covers both stop and limit (2R) exit levels |
| `strategy.cancel()` | Pine v6 | Cancel unfilled limit order on next bar | Implements single-bar limit validity rule |
| `strategy.close_all()` | Pine v6 | EOD hard close at 16:00 ET | Flattens all positions regardless of open P&L |
| `strategy.closedtrades` | Pine v6 | Count closed trades; detect new closes | Counter for daily/consecutive loss gating |
| `strategy.closedtrades.profit()` | Pine v6 | Access most recent trade P&L | Determines win/loss for consecLossCount update |
| `ta.change()` | Pine v6 | Detect bar-over-bar change in closedtrades count | Cleanest new-trade-close detection pattern |

### Supporting
| Function | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `strategy.commission.cash_per_contract` | Pine v6 | Commission type constant | Passed as commission_type in strategy() declaration |
| `not na(time("", "1600-1601", "America/New_York"))` | Pine v6 | EOD 16:00 ET detection | Consistent with indicator session detection pattern |
| `plot(strategy.equity)` | Pine v6 | Equity curve overlay | Optional — Claude's Discretion; aids visual validation |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `ta.change(strategy.closedtrades) > 0` | `strategy.closedtrades != strategy.closedtrades[1]` | Equivalent; CONTEXT.md named the != pattern. Both work. `ta.change()` is idiomatic v6. |
| `not na(time("", "1600-1601", ...))` | `hour == 16 and minute == 0` | hour/minute are chart-timezone-dependent; the time() IANA approach is DST-safe per existing project decision (01-01 decision: America/New_York IANA on all time() calls) |
| `strategy.commission.cash_per_contract` | `strategy.commission.percent` | cash_per_contract matches how futures commissions are actually charged; percent would require knowing notional value |

**Installation:** No external libraries. Pine Script built-ins only.

---

## Architecture Patterns

### Recommended File Section Ordering

```
NQ_SSR_Strategy.pine
├── //@version=6
├── strategy() declaration
├── ── RISK PARAMETER INPUTS (stopBuffer, maxDailyTrades, maxConsecLosses)
├── ── MTF PLUMBING (request.security 4H + 1H + 5M + 15M — verbatim from indicator)
├── ── SESSION & DAY LOGIC (isRthOpen, isNewTradingDay, inMiddayChop — verbatim)
├── ── KEY LEVELS (PDH/PDL/ONH/ONL state vars — verbatim, no drawing calls)
├── ── VWAP (vwapValue = ta.vwap — verbatim, no plot())
├── ── HTF BIAS ENGINE (bias4h, bias1h, vwapBias — verbatim)
├── ── SWEEP STATE MACHINE (verbatim detection logic, strip label.new() calls)
├── ── BOS STATE MACHINE (verbatim detection logic, strip line.new() calls)
├── ── ZONE DETECTION (verbatim FVG + OB scan, strip box.new() calls)
├── ── CONFLUENCE SCORING (verbatim ssrConfluenceCount, ssrConfStatus)
├── ── SIGNAL VARIABLES (buySignalBar/sellSignalBar — verbatim reset + assignment)
└── ── STRATEGY ENTRY/EXIT/GATES (new for Phase 8)
```

### Pattern 1: strategy() Declaration for MNQ Backtest

**What:** Top-level declaration with all backtest parameters baked in.
**When to use:** Always — this is the script header.

```pine
// Source: TradingView strategy() official docs — all parameter names verified
//@version=6
strategy(
    title                       = "NQ SSR Strategy",
    shorttitle                  = "SSR-S",
    overlay                     = true,
    initial_capital             = 50000,
    default_qty_type            = strategy.fixed,
    default_qty_value           = 1,
    commission_type             = strategy.commission.cash_per_contract,
    commission_value            = 4.20,
    slippage                    = 2,
    pyramiding                  = 0,
    calc_on_every_tick          = false,
    process_orders_on_close     = true
)
```

**Notes:**
- `process_orders_on_close = true`: enables "On bar close" processing — limit orders can fill on the same bar they are created, which is essential for the single-bar window design
- `calc_on_every_tick = false`: confirmed bars only; prevents intrabar repainting
- `pyramiding = 0`: no stacking of concurrent positions
- `default_qty_value = 1`: one MNQ contract per trade

### Pattern 2: Risk Parameter Inputs

**What:** User-editable risk controls, grouped for clarity.
**When to use:** Immediately after strategy() declaration, before any detection code.

```pine
// Source: CONTEXT.md locked decisions — stopBuffer/maxDailyTrades/maxConsecLosses
string GRP_RISK = "● Risk Parameters"
float stopBuffer      = input.float(2.0, "Stop Buffer (pts)",       group = GRP_RISK, minval = 0.25, step = 0.25)
int   maxDailyTrades  = input.int(3,    "Max Daily Trades",          group = GRP_RISK, minval = 1)
int   maxConsecLosses = input.int(2,    "Max Consecutive Losses",    group = GRP_RISK, minval = 1)
```

### Pattern 3: Single-Bar Limit Entry with Cancel-on-Next-Bar

**What:** Limit order fires on the signal bar; if not filled, cancelled the following bar.
**When to use:** Inside `if barstate.isconfirmed and bosConfirmed` block, BEFORE `bosConfirmed := false`.

```pine
// Source: CONTEXT.md locked decisions + Pine v6 docs
// Gate conditions: no midday chop, not over daily trade limit, not over consec loss limit
bool entryAllowed = not inMiddayChop and dailyTradeCount < maxDailyTrades and consecLossCount < maxConsecLosses

if buySignalBar and entryAllowed
    float stopPrice   = fibSweepExtreme - stopBuffer
    float R           = math.abs(zoneMidpoint - stopPrice)
    float targetPrice = zoneMidpoint + 2.0 * R
    strategy.entry("Buy", strategy.long, limit = zoneMidpoint)
    strategy.exit("Buy Exit", "Buy", stop = stopPrice, limit = targetPrice)

if sellSignalBar and entryAllowed
    float stopPrice   = fibSweepExtreme + stopBuffer
    float R           = math.abs(zoneMidpoint - stopPrice)
    float targetPrice = zoneMidpoint - 2.0 * R
    strategy.entry("Sell", strategy.short, limit = zoneMidpoint)
    strategy.exit("Sell Exit", "Sell", stop = stopPrice, limit = targetPrice)

// Cancel unfilled limit orders on the following bar (single-bar validity)
// This runs unconditionally — if order was filled, cancel() is a no-op
if not buySignalBar
    strategy.cancel("Buy")
if not sellSignalBar
    strategy.cancel("Sell")
```

**Key ordering requirement (STATE.md locked decision):**
`strategy.entry()` MUST fire before `bosConfirmed := false`. Placing it after the reset means zero fills with no compiler error.

### Pattern 4: Gate Counter Updates on Trade Close

**What:** Detect new closed trades and update dailyTradeCount + consecLossCount.
**When to use:** Script scope, runs every bar.

```pine
// Source: TradingView strategy.closedtrades docs — ta.change() is cleanest detection
var int dailyTradeCount = 0
var int consecLossCount = 0

// Reset dailyTradeCount at RTH open
if isRthOpen and barstate.isconfirmed
    dailyTradeCount := 0

// Detect new trade close and update counters
if ta.change(strategy.closedtrades) > 0
    dailyTradeCount += 1
    float lastProfit = strategy.closedtrades.profit(strategy.closedtrades - 1)
    if lastProfit > 0
        consecLossCount := 0      // win resets streak
    else
        consecLossCount += 1      // loss increments streak
```

### Pattern 5: EOD Hard Close

**What:** `strategy.close_all()` fires when bar enters the 16:00 ET minute.
**When to use:** Script scope, runs every confirmed bar.

```pine
// Source: Existing indicator time() pattern (not na(time(...)) with IANA tz)
// "1600-1601" = 1 minute window starting at 16:00 ET — fires on the 16:00 bar only
if barstate.isconfirmed and not na(time("", "1600-1601", "America/New_York"))
    strategy.close_all(comment = "EOD")
```

### Anti-Patterns to Avoid

- **Placing strategy.entry() AFTER bosConfirmed := false**: Zero fills, no error. The single-bar window closes before the order is registered.
- **Using `when=` parameter in strategy.entry()**: Removed in Pine v6. Use explicit `if` blocks.
- **Gating detection state variables with visual toggles**: State machine variables (sweepActive, bosConfirmed, etc.) must NEVER be gated by any toggle — only drawing creation is gated (and drawings are stripped entirely in this file).
- **Using `dayofmonth` for daily reset**: Misfires on overnight NQ futures bars (01-01 decision). Use `isRthOpen` for the RTH session reset.
- **Using `hour == 16 and minute == 0` for EOD**: Chart-timezone-dependent; use `time()` with explicit `"America/New_York"` per project DST-safety decision.
- **Replicating drawing pool arrays**: linePool, labelPool, boxPool, signalLabelPool are drawing infrastructure — strip entirely. Zone detection state vars (zoneActive, zoneHigh, etc.) are kept; their associated `box.new()` calls are stripped.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Commission accounting | Manual P&L deduction | `commission_type` + `commission_value` in strategy() | Broker emulator applies it correctly per fill; manual tracking diverges on partial fills |
| Slippage modeling | Manual price adjustment | `slippage=` in strategy() | Emulator applies slippage consistently to all market/stop fills; limit fills unaffected |
| Position state tracking | `var bool inPosition` counter | `strategy.position_size != 0` | Native — always accurate, handles forced closes |
| Trade count tracking | Rolling array of trade times | `strategy.closedtrades` + `ta.change()` | Native counter; handles edge cases (commission disqualified fills, etc.) |
| Closed trade P&L | Manual running sum | `strategy.closedtrades.profit(strategy.closedtrades - 1)` | Native — accounts for commission and slippage in the returned value |

**Key insight:** The broker emulator handles all order mechanics. The strategy script only needs to describe *when* and *at what price* to enter/exit. Let Pine's emulator calculate fills, commissions, slippage, and P&L.

---

## Common Pitfalls

### Pitfall 1: strategy.entry() After bosConfirmed Reset
**What goes wrong:** Zero fills in Strategy Tester. No compiler error. Silent failure.
**Why it happens:** `bosConfirmed` is the single-bar pulse gate for the entry block. If `bosConfirmed := false` runs first, the entry block's `if bosConfirmed` condition is false and `strategy.entry()` never executes.
**How to avoid:** Strictly place `strategy.entry()` + `strategy.exit()` BEFORE `bosConfirmed := false`. This is documented as a STATE.md locked decision.
**Warning signs:** Running Strategy Tester and seeing 0 trades despite signals appearing on indicator.

### Pitfall 2: process_orders_on_close Semantics Misunderstood
**What goes wrong:** Limit orders placed at bar close do not fill on that bar; they fill on the next bar's open at a market price instead of the limit price.
**Why it happens:** Without `process_orders_on_close = true`, TradingView processes limit orders on the next bar, potentially filling them at gap prices.
**How to avoid:** Confirm `process_orders_on_close = true` is in the strategy() declaration. With this enabled, limit orders created at close are evaluated against that bar's close price.
**Warning signs:** Fill prices in Strategy Tester trade list differ from `zoneMidpoint` values.

### Pitfall 3: Gate Counters Not Reset on Day Rollover
**What goes wrong:** `dailyTradeCount` carries over from the previous session, blocking all trades on the next day after a prior 3-trade day.
**Why it happens:** `var int` persists until explicitly reset.
**How to avoid:** Reset `dailyTradeCount := 0` inside `if isRthOpen and barstate.isconfirmed` block — the same `isRthOpen` pulse used for VWAP anchor and ONH/ONL freeze.
**Warning signs:** Strategy goes quiet for full trading days after active days.

### Pitfall 4: consecLossCount Increments on Commission-Only "Losses"
**What goes wrong:** A trade that fills and exits at break-even still counts as a loss because `strategy.closedtrades.profit()` returns a negative number (net of commission).
**Why it happens:** `.profit()` returns net P&L including commission deductions.
**How to avoid:** This is actually correct behavior — commission erosion is a real loss. The `maxConsecLosses` gate is intentionally conservative. Document this in code comments to avoid future confusion.
**Warning signs:** Gate activates more frequently than expected on close-to-break-even trades.

### Pitfall 5: Drawing Remnants from Copy-Paste
**What goes wrong:** Compiler error or visual noise from accidentally retaining `box.new()`, `line.new()`, `label.new()`, `bgcolor()`, `plot()` with display not none, or `alertcondition()` calls.
**Why it happens:** Incomplete stripping during indicator-to-strategy copy.
**How to avoid:** Systematic section-by-section strip pass. Drawing pool arrays (linePool, labelPool, boxPool, signalLabelPool) and their MAX_* constants should be removed entirely since nothing pushes to them.
**Warning signs:** Compiler error referencing drawing functions, or unexpected visual elements overlaid from the strategy.

### Pitfall 6: v6 `when=` Parameter Used
**What goes wrong:** Compile error: "No such parameter 'when' in function 'strategy.entry'."
**Why it happens:** Pine v6 removed the `when=` parameter from all strategy order functions.
**How to avoid:** All entries wrapped in explicit `if` blocks (already the correct pattern per CONTEXT.md).
**Warning signs:** Compile error on `strategy.entry(..., when=...)`.

---

## Code Examples

### strategy() Declaration (MNQ Configuration)
```pine
// Source: TradingView official docs — parameter names verified March 2026
//@version=6
strategy(
    title                   = "NQ SSR Strategy",
    shorttitle              = "SSR-S",
    overlay                 = true,
    initial_capital         = 50000,
    default_qty_type        = strategy.fixed,
    default_qty_value       = 1,
    commission_type         = strategy.commission.cash_per_contract,
    commission_value        = 4.20,
    slippage                = 2,
    pyramiding              = 0,
    calc_on_every_tick      = false,
    process_orders_on_close = true
)
```

### New Closed Trade Detection
```pine
// Source: TradingView strategy.closedtrades docs
// ta.change() returns nonzero when closedtrades count increases
if ta.change(strategy.closedtrades) > 0
    float lastProfit = strategy.closedtrades.profit(strategy.closedtrades - 1)
    dailyTradeCount += 1
    consecLossCount := lastProfit > 0 ? 0 : consecLossCount + 1
```

### EOD Close Using Session Time Pattern
```pine
// Source: Existing indicator time() pattern (01-01 decision: IANA tz on all time() calls)
if barstate.isconfirmed and not na(time("", "1600-1601", "America/New_York"))
    strategy.close_all(comment = "EOD")
```

### Full Entry Block (Buy Side)
```pine
// Source: CONTEXT.md locked decisions
// Placed INSIDE if barstate.isconfirmed and bosConfirmed block
// BEFORE bosConfirmed := false
bool entryAllowed = not inMiddayChop
                  and dailyTradeCount < maxDailyTrades
                  and consecLossCount < maxConsecLosses

if buySignalBar and entryAllowed
    float stopPrice   = fibSweepExtreme - stopBuffer
    float R           = math.abs(zoneMidpoint - stopPrice)
    float targetPrice = zoneMidpoint + 2.0 * R
    strategy.entry("Buy", strategy.long,  limit = zoneMidpoint)
    strategy.exit("Buy Exit", "Buy", stop = stopPrice, limit = targetPrice)

if sellSignalBar and entryAllowed
    float stopPrice   = fibSweepExtreme + stopBuffer
    float R           = math.abs(zoneMidpoint - stopPrice)
    float targetPrice = zoneMidpoint - 2.0 * R
    strategy.entry("Sell", strategy.short, limit = zoneMidpoint)
    strategy.exit("Sell Exit", "Sell", stop = stopPrice, limit = targetPrice)
```

### Limit Order Cancel (Next Bar)
```pine
// Cancel pending unfilled orders on bars where no signal fired
// cancel() is a no-op if the order was already filled — safe to call unconditionally
if not buySignalBar
    strategy.cancel("Buy")
if not sellSignalBar
    strategy.cancel("Sell")
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `strategy.entry(..., when = condition)` | `if condition \n    strategy.entry(...)` | Pine v6 | Required change — `when=` param removed in v6 |
| `strategy.closedtrades.size()` (v5 function) | `strategy.closedtrades` (built-in series) | Pine v5→v6 | `strategy.closedtrades` is the counter; `.size()` no longer exists as a separate function |
| Single relative OR absolute exit | Both evaluated; earliest triggers | Pine v6 strategy.exit() | v6 evaluates both stop= and limit= and exits at whichever fires first |

**Deprecated/outdated:**
- `when=` parameter in strategy.entry/exit/close/order: removed in v6
- `strategy.closedtrades.size()` as a function call: use `strategy.closedtrades` directly

---

## Commission Rate Research

### MNQ Round-Trip Commission (Verified)

| Source | Rate | Notes |
|--------|------|-------|
| Topstep (TopstepX platform) | $0.74/contract round-trip | Includes NFA, clearing, commission |
| Topstep (Tradovate platform) | $1.34/contract round-trip | Includes NFA, clearing, commission |
| Topstep (Rithmic platform) | $1.42/contract round-trip | Includes NFA, clearing, commission |
| Interactive Brokers (exchange fee only) | $0.353/side = $0.706 round-trip | Exchange fee passthrough only; broker commission additional |
| General market range | $0.50–$1.00/side broker commission | Broker-dependent; excludes exchange fees |

### Conclusion on commission_value = 4.20

The `4.20` default is intentionally conservative. Real all-in costs run $0.74–$2.00+ round-trip. Setting `commission_value = 4.20` means: the backtest assumes $4.20 per contract per fill (both entry and exit separately, since `cash_per_contract` charges per contract per fill side). Wait — this needs clarification.

**Critical: How Pine charges commission_value with cash_per_contract**

`strategy.commission.cash_per_contract` charges `commission_value` dollars per contract **per fill event** (entry fill = one charge, exit fill = another charge). For a single MNQ contract trade:
- Entry fill: $4.20
- Exit fill: $4.20
- Total round-trip cost in backtest: **$8.40 per trade**

Real round-trip costs are $0.74–$2.00. At $8.40, the backtest is approximately 4–11x more conservative than reality. This is appropriate for initial validation — a strategy that survives $8.40 round-trip friction will certainly survive real costs. The `stopBuffer` and `commission_value` inputs allow the user to adjust down after initial validation.

**Recommendation:** Keep `commission_value = 4.20` default. Document the per-fill semantics in code comments so the user understands why the default appears high relative to broker quotes.

---

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — Pine Script has no automated test framework |
| Config file | N/A |
| Quick run command | Paste into TradingView Pine Script editor, compile |
| Full suite command | Load on NQ/MNQ 5M chart, run Strategy Tester |

### Phase Requirements → Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| STRAT-01 | strategy() compiles cleanly; Strategy Tester shows initial capital $50,000 | smoke | Compile in TradingView editor | ❌ Wave 0 |
| STRAT-02 | Entry triangles on strategy chart align bar-for-bar with signal arrows on indicator | manual | Load both scripts on same NQ 5M chart | ❌ Wave 0 |
| STRAT-03 | No entries during 11:00–13:30 ET window | manual | Scroll through midday bars in Strategy Tester trade list | ❌ Wave 0 |
| STRAT-04 | Trade list shows entries near zoneMidpoint, stops near fibSweepExtreme ± stopBuffer | manual | Inspect trade entries/exits in Strategy Tester | ❌ Wave 0 |
| STRAT-05 | Positions closed at 16:00 ET bars | manual | Check Strategy Tester trade exit times | ❌ Wave 0 |
| STRAT-06 | After 3 entries in one RTH session, no more entries that day | manual | Find a day with ≥3 signals in Strategy Tester | ❌ Wave 0 |
| STRAT-07 | After 2 consecutive losses, entries pause until a win | manual | Find consecutive loss sequence in Strategy Tester | ❌ Wave 0 |

**Note:** Pine Script strategy() scripts are verified by TradingView's built-in Strategy Tester — there is no external automated test runner. All verification is manual inspection of the Strategy Tester output and visual chart comparison with the indicator.

### Sampling Rate
- **Per task commit:** Compile in TradingView editor — 0 errors required
- **Per wave merge:** Load on NQ 5M chart, Strategy Tester shows trades
- **Phase gate:** All STRAT-01 through STRAT-07 manually verified before `/gsd:verify-work`

### Wave 0 Gaps
- [ ] `NQ_SSR_Strategy.pine` — the entire file does not yet exist; all requirements pend on its creation
- [ ] No automated test harness exists for Pine Script — manual TradingView verification is the only path

---

## Open Questions

1. **commission_value per-fill vs. per-round-trip semantics**
   - What we know: `strategy.commission.cash_per_contract` charges per contract per fill event (confirmed by TradingView docs). Proposed default 4.20 results in $8.40 round-trip.
   - What's unclear: Whether the CONTEXT.md author intended 4.20 to be the round-trip total or the per-fill charge.
   - Recommendation: Clarify with a code comment. The conservative stance ($8.40 round-trip) is appropriate for initial backtest validation; the user can lower it once strategy behavior is confirmed.

2. **`process_orders_on_close` interaction with limit fills on the signal bar**
   - What we know: With `process_orders_on_close = true`, limit orders created at close are processed at that close — meaning if the close price = zoneMidpoint or lower (for buy), the order fills immediately.
   - What's unclear: For 5M bars: if the closing price of the signal bar never touches `zoneMidpoint`, the order stays open until cancelled the next bar (desired behavior). If the signal bar's close IS at or below zoneMidpoint (buy), it fills on the signal bar itself. Both behaviors are correct given the design.
   - Recommendation: No action needed. Document the expected behavior in code comments.

3. **`backtest_fill_limits_assumption` parameter**
   - What we know: This optional parameter requires price to move X ticks past the limit before filling. Default = 0 (fill at touch).
   - What's unclear: CONTEXT.md doesn't mention it. At default 0, fill-at-touch may slightly overstate fill rate for limit orders.
   - Recommendation: Leave at default (0) for initial backtest. Can be adjusted by user in TradingView Strategy Properties UI without code changes.

---

## Sources

### Primary (HIGH confidence)
- TradingView official docs — strategy() function parameters: `process_orders_on_close`, `calc_on_every_tick`, `commission_type`, `commission_value` (units/semantics), `slippage` (ticks) — verified via TradingView strategy properties support article
- TradingView official docs — `strategy.closedtrades`, `ta.change()` pattern, `strategy.closedtrades.profit()` index semantics — verified via TradingView concepts/strategies docs
- `NQ_SSR_Indicator.pine` (codebase) — existing variable names, session detection patterns, barstate.isconfirmed gate structure, HTF security() tuple calls

### Secondary (MEDIUM confidence)
- Topstep Help Center — MNQ all-in round-trip commissions by platform ($0.74–$1.42) — broker-specific but verified via official help article
- TradersPost blog — Pine v6 strategy changes: `when=` removal, default margin change, trade trimming behavior — corroborated by TradingView release notes
- TradingView strategy properties support article — commission_type valid constants, slippage units (ticks), backtest_fill_limits_assumption behavior

### Tertiary (LOW confidence)
- Pineify blog — EOD close patterns (hour==16 approach) — provides alternative but IANA time() approach preferred per project convention
- AMP Futures fee page — CME MNQ fee unchanged since Feb 2025 — confirmed no increases to equity micro products

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all strategy() API names verified against official TradingView docs
- Architecture patterns: HIGH — based on existing indicator code structure + verified API
- Commission values: MEDIUM — real broker rates verified; per-fill semantics of cash_per_contract require code comment clarification
- Pitfalls: HIGH — derived from v6 migration notes (official) and verified code ordering requirements (STATE.md)

**Research date:** 2026-03-23
**Valid until:** 2026-09-23 (stable Pine v6 API; commission rates may shift but $4.20 default is conservative buffer)
