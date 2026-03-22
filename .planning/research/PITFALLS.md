# Domain Pitfalls: Signals + Strategy() Addition to NQ SSR Pine Script v6 Indicator

**Domain:** Pine Script v6 — Adding alertcondition() signals and companion strategy() to existing SSR state machine indicator
**Project:** NQ SSR TradingView Indicator v1.1
**Researched:** 2026-03-22
**Confidence:** HIGH (training data through Aug 2025; web verification unavailable — findings derived from Pine Script v6 documentation knowledge and direct analysis of the existing NQ_SSR_Indicator.pine source)

**Scope of this document:** Pitfalls specific to v1.1 milestone work — adding buy/sell signal arrows, alertcondition(), and a companion strategy() script to the existing indicator. Generic Pine Script pitfalls are in the original PITFALLS.md dated 2026-03-15. This document supersedes and extends that file for the signals/strategy phase.

---

## Critical Pitfalls

Mistakes that silently lie to the trader, corrupt backtest results, or cause alerts to misbehave in live trading.

---

### Pitfall 1: alertcondition() Fires on Every Bar the Condition is True (Not Just the First Bar)

**What goes wrong:** `alertcondition()` is a declaration, not a trigger. The actual alert fires whenever TradingView evaluates the condition as `true` — which is every single bar during script execution, including every historical bar the script replays. If the signal condition (`setupValid`) remains `true` across multiple bars (e.g., the setup validated on bar N and the zone is still active on bar N+1, N+2, ...), TradingView will fire the alert on every one of those bars when the alert is "Once Per Bar Close" mode, or continuously in "Once Per Bar" mode.

**Why it happens:** The existing SSR state machine sets `ssrConfStatus := "CONFIRMED"` once at the BOS bar and that status stays confirmed until a day rollover or new sweep replaces it. If the signal condition is written as `ssrConfStatus == "CONFIRMED"`, it evaluates true on potentially dozens of subsequent bars.

**Consequences:**
- Trader receives 10-20 push notifications for a single SSR setup
- Alert log floods with duplicates, making it impossible to audit when actual setups occurred
- In strategy() mode, duplicate signal = multiple entries on the same setup (position overrides or pyramiding)

**Prevention:**
```pine
// WRONG — remains true for every bar after setup validates
bool buySignal = ssrConfStatus == "CONFIRMED" and zoneSweepDirection == "BEARISH"

// CORRECT — edge-trigger: only true on the ONE bar the condition first becomes true
var bool prevConfirmed = false
bool confJustConfirmed = ssrConfStatus == "CONFIRMED" and not prevConfirmed
if barstate.isconfirmed
    prevConfirmed := ssrConfStatus == "CONFIRMED"
bool buySignal = confJustConfirmed and zoneSweepDirection == "BEARISH"
alertcondition(buySignal, title="SSR Buy Signal", message="SSR bullish setup confirmed")
```

The existing `bosConfirmed` single-bar pulse pattern in the codebase is the right model. The signal derivation from `ssrConfStatus` must use the same edge-trigger discipline.

**Detection (warning signs):**
- Setting up a test alert fires immediately on historical chart load, generating dozens of notifications
- Alert log shows multiple entries within the same 5-minute window for "SSR Buy Signal"
- Signal arrow draws on the same setup across consecutive bars

**Phase that must address this:** Signal generation phase (first task of v1.1). Must establish edge-trigger pattern before wiring alertcondition().

---

### Pitfall 2: strategy() Enters on the Forming (Unconfirmed) Bar — Lookahead Bias in Backtests

**What goes wrong:** In a strategy() script, `strategy.entry()` called without any bar-state gating executes on the current forming bar using the bar's *intrabar* values. The entry price will be filled at whatever the `close` is at the moment Pine evaluates the bar — which includes mid-bar ticks. In backtesting, Pine has access to the full bar, so this effectively fills at a price that was only visible *after* the candle completed. This produces entries at prices impossible to achieve in real execution.

**Why it matters for the SSR strategy:** The entry requirement is "enter at zone midpoint (`zoneMidpoint`) on the BOS confirmation bar." The BOS bar is detected on `barstate.isconfirmed`. If the strategy() script does not gate entries the same way, it can enter mid-bar before the BOS candle has actually closed.

**Consequences:**
- Backtest entries at prices that are only visible in hindsight (lookahead bias)
- Win rate and profit factor in Strategy Tester are inflated vs. real execution
- Stop loss placement at `sweepExtremePrice` (also a `barstate.isconfirmed` value) may reference a stale or partially-formed bar's extreme

**Prevention:**
```pine
// WRONG — enters on live tick, uses intrabar close
if buySignal
    strategy.entry("SSR Long", strategy.long)

// CORRECT — gates on bar close confirmation only
if buySignal and barstate.isconfirmed
    strategy.entry("SSR Long", strategy.long, limit=zoneMidpoint)
```

Additionally: in the strategy() companion script, replicate ALL the `barstate.isconfirmed` gates from the indicator exactly. Every `if barstate.isconfirmed` block in NQ_SSR_Indicator.pine that feeds into detection state must be present in the strategy script with identical structure.

**Detection (warning signs):**
- Strategy Tester shows entry fills that appear to be at the *low* of the BOS candle for longs (impossible without lookahead)
- Removing `barstate.isconfirmed` gate changes the backtest result noticeably
- "Open" price executions on signal candles rather than "Close" executions

**Phase that must address this:** Strategy script construction. Gate every `strategy.entry()` call with `barstate.isconfirmed`.

---

### Pitfall 3: strategy() vs indicator() Scope — bosConfirmed is a Single-Bar Pulse That Resets Immediately

**What goes wrong:** The existing indicator relies on `bosConfirmed` as a single-bar true pulse that gets reset to `false` at the end of the same bar (`bosConfirmed := false` at line 1239). A companion strategy() script that copies this pattern and adds `strategy.entry()` inside the same block will work correctly. BUT: if the developer writes the strategy() as a separate, independent file and adds `strategy.entry()` AFTER the `bosConfirmed := false` reset line (even one line later in execution order), the entry will never fire because `bosConfirmed` is already `false` by that point.

**Why it happens:** The strategy script must duplicate the exact ordering of the detection blocks. The sequence `bosConfirmed := true` → `[read bosConfirmed]` → `bosConfirmed := false` all happens within a single `if barstate.isconfirmed` block. The entry must be captured before the reset.

**Consequences:**
- strategy() never enters any trades — zero entries in Strategy Tester
- Developer adds debug prints, sees the condition was true "somewhere" but not where the entry check is
- Time wasted chasing a logic error that is actually a sequencing error

**Prevention:**
- Read the existing indicator source and map the exact execution order of all phase blocks
- Place `strategy.entry()` INSIDE the same `if bosConfirmed and barstate.isconfirmed` block, BEFORE the `bosConfirmed := false` reset
- Use a named intermediate variable (`bool signalFired = false`) to carry the signal out of the block if needed

```pine
// Correct pattern — entry inside the confirmed-pulse block, before reset
if bosConfirmed and barstate.isconfirmed and not na(zoneSearchFromBar)
    // ... (zone scan, confluence scoring) ...
    if setupValid
        strategy.entry("SSR Long", strategy.long, limit=zoneMidpoint)
        strategy.exit("SSR Long Exit", "SSR Long",
            stop=sweepExtremePrice - 2.0,
            limit=zoneMidpoint + 2.0 * (zoneMidpoint - (sweepExtremePrice - 2.0)))
    bosConfirmed := false   // reset AFTER entry is placed
```

**Detection (warning signs):**
- Strategy Tester shows 0 total closed trades despite visible signal arrows on chart
- Signal arrows appear on chart but no entry triangles

**Phase that must address this:** Strategy script construction. Document the execution order explicitly in code comments before writing any entry logic.

---

### Pitfall 4: Drawing Limit Exhaustion from Signal Arrows Added to Existing Drawing Pools

**What goes wrong:** The existing indicator already uses `labelPool` with `MAX_LEVEL_LABELS = 35` and has sweep labels, BOS labels, and SSR panel labels. Adding buy/sell signal arrows as new `label` objects pushes the pool over its configured cap, causing older labels (sweep markers, BOS arrows) to be deleted prematurely via the FIFO `array.shift()` pattern.

**Why it happens:** The signal arrow is another label object. If it's pushed into the shared `labelPool`, the cap enforcement (`if array.size(labelPool) > MAX_LEVEL_LABELS`) will start deleting sweep and BOS labels that are still needed for visual context.

**Consequences:**
- Sweep marker labels disappear from chart when signal arrows are added (pool overflow)
- BOS arrow labels disappear near signal bars
- Visual context for understanding why a signal fired is lost

**Prevention:**
- Create a DEDICATED drawing pool for signal arrows: `var label[] signalLabelPool = array.new<label>(0)`
- Set a separate cap: `var int MAX_SIGNAL_LABELS = 20`
- Never push signal labels into the shared `labelPool`
- Update `max_labels_count` in the `indicator()` call to account for the added pool

```pine
var label[] signalLabelPool = array.new<label>(0)
var int MAX_SIGNAL_LABELS   = 20

// When firing signal:
if buySignal and showSignals
    sigLabel = label.new(
        x=bar_index, y=low,
        text="SSR BUY", style=label.style_arrowup,
        color=color.green, textcolor=color.white, size=size.normal
    )
    array.push(signalLabelPool, sigLabel)
    if array.size(signalLabelPool) > MAX_SIGNAL_LABELS
        label.delete(array.shift(signalLabelPool))
```

**Detection (warning signs):**
- Sweep labels disappear around bars where signal arrows appear
- BOS arrows stop appearing after a few signals
- Visible drawing artifacts on chart (gaps where labels should be)

**Phase that must address this:** Signal drawing implementation. Separate pool must be created before the first signal label is drawn.

---

### Pitfall 5: strategy() Ignores Session Gates — Backtest Enters Trades During No-Trade Zones

**What goes wrong:** The existing indicator has `inMiddayChop`, `inAsia`, and session boundary logic. The indicator uses these gates to suppress sweep detection (e.g., `else if not inMiddayChop and not pendingSweep`). A companion strategy() script that replicates the SSR detection but omits the session gates will generate entries during Midday Chop (11:00-13:30 ET) and overnight — exactly the conditions the strategy document says to avoid.

**Why it matters:** The project requirement states "Strategy respects session windows (no entries outside valid trading sessions)." A strategy() that allows Midday Chop entries will show an artificially inflated win rate in backtesting relative to live trading performance if the trader actually avoids those sessions.

**Consequences:**
- Backtest win rate includes Midday Chop trades that won't be taken live
- Historical performance figures are not comparable to live trading results
- Prop firm pass analysis based on inflated backtest metrics

**Prevention:**
```pine
// Replicate session gates exactly from indicator — they must match
bool inValidSession = inLondonNY or inNYOpen or inNYAfternoon or inPowerHour
bool notInMiddayChop = not inMiddayChop
bool notInAsia = not inAsia

// Gate entry on session validity
if setupValid and inValidSession and barstate.isconfirmed
    strategy.entry(...)
```

The session string constants and timezone ("America/New_York") must be copied verbatim from the indicator, not rewritten from memory.

**Detection (warning signs):**
- Strategy Tester shows entries at 12:00-13:00 ET or overnight hours
- Backtest entry timestamps cluster outside the expected 08:00-11:00 and 13:30-16:00 windows
- Higher trade count than expected given session restrictions

**Phase that must address this:** Strategy script construction. Add session gates before any `strategy.entry()` calls.

---

### Pitfall 6: strategy() Commission and Slippage Misconfiguration for NQ/MNQ Futures

**What goes wrong:** Pine Script's `strategy()` function accepts `commission_type` and `commission_value` parameters, and `slippage` (in ticks). The default values are `commission_type=strategy.commission.percent` with 0% commission and 0 slippage. For NQ/MNQ futures, commission is per-contract (not percent of trade value), and slippage on NQ during NY Open can be 1-4 ticks. Using zero commission and zero slippage produces a backtest that ignores real friction costs.

**NQ/MNQ real costs (approximate, verify with broker):**
- MNQ commission: ~$0.35-$0.50 per side per contract (round trip ~$0.70-$1.00 per contract)
- NQ commission: ~$1.50-$2.50 per side per contract
- Slippage at NQ NY Open: 1-2 ticks typical, 3-4 ticks during news spikes (1 NQ tick = $5, 1 MNQ tick = $0.50)

**Consequences:**
- Backtest profit factor ignores ~$1.50-$3.00 per MNQ round trip (material on 40-contract positions)
- Breakeven threshold not correctly modeled — trades that appear profitable at zero cost may lose after commissions
- Prop firm pass projections overestimated

**Prevention:**
```pine
strategy(
    title           = "NQ SSR Strategy",
    overlay         = true,
    initial_capital = 50000,
    currency        = currency.USD,
    default_qty_type = strategy.fixed,
    default_qty_value = 1,
    commission_type  = strategy.commission.cash_per_contract,
    commission_value = 0.50,    // $0.50 per side per MNQ contract (verify with broker)
    slippage         = 2        // 2 ticks slippage per fill (1 tick = $0.50 for MNQ)
)
```

**Detection (warning signs):**
- Strategy Tester shows significantly better results than a live paper-trading session
- Profit factor > 2.0 on a strategy with 50% win rate and 2R target (mathematically suspicious with real costs)
- No commission deduction visible in Strategy Tester trade list

**Phase that must address this:** Initial strategy() script setup. Set commission/slippage before any backtest analysis is done.

---

### Pitfall 7: strategy() Entry at "Zone Midpoint" Uses a Variable That May Be na on the Entry Bar

**What goes wrong:** The entry target is `zoneMidpoint` — set inside the zone scan block that runs on the `bosConfirmed` bar. After that bar, `zoneMidpoint` persists as a `var` until the next setup. BUT: a `strategy.entry("SSR Long", strategy.long, limit=zoneMidpoint)` placed with a `limit` order requires `zoneMidpoint` to be non-`na` at the exact bar the entry is placed. If the signal fires before the zone scan completes (e.g., incorrect block ordering in the strategy script), `zoneMidpoint` will be `na` and the limit order will error or be ignored.

**Consequences:**
- Strategy Tester shows zero fills on limit entries despite correct signals
- "na" limit price causes silent order rejection in Pine strategy evaluation
- Switching to `strategy.entry()` without a `limit` (market order) bypasses the actual entry price requirement

**Prevention:**
- Place `strategy.entry()` AFTER `zoneMidpoint` and `sweepExtremePrice` have been computed in the same execution block
- Wrap with an explicit `not na(zoneMidpoint) and not na(sweepExtremePrice)` guard

```pine
if setupValid and not na(zoneMidpoint) and not na(sweepExtremePrice)
    float stopPrice   = sweepExtremePrice - (zoneSweepDirection == "BEARISH" ? 2.0 : -2.0)
    float riskDist    = math.abs(zoneMidpoint - stopPrice)
    float targetPrice = zoneSweepDirection == "BEARISH"
        ? zoneMidpoint + 2.0 * riskDist
        : zoneMidpoint - 2.0 * riskDist
    strategy.entry("SSR Long", strategy.long, limit=zoneMidpoint)
    strategy.exit("SSR Long Exit", "SSR Long", stop=stopPrice, limit=targetPrice)
```

**Detection (warning signs):**
- "strategy.entry: 'limit' argument is 'na'" error in Pine compiler output
- Zero fills in Strategy Tester with no error — Pine silently ignores na limit orders
- Entry occurs at market price despite limit order specification (Pine may fall back to market)

**Phase that must address this:** Strategy script construction.

---

### Pitfall 8: Signal Arrow Fires on the BOS Bar, Not the Optimal Entry Bar (Entry Timing Mismatch)

**What goes wrong:** The SSR strategy document specifies entry on a "confirmation candle" that retraces INTO the FVG/OB zone AFTER the BOS. The indicator's current `setupValid` flag fires on the BOS bar — the moment all four SSR phases confirm. Drawing a signal arrow on the BOS bar is visually correct for "setup confirmed." BUT: if alertcondition() fires on the BOS bar and the trader interprets it as "enter now," they may enter at BOS price, not zone midpoint. These are different prices — the zone is typically 5-20 points behind (below for longs) the BOS price.

**Why this matters:** The companion strategy() will enter at `zoneMidpoint` via limit order. If the alert fires on the BOS bar but price moves directly to the take profit without retracing to the zone, the limit order never fills. The alert fired but no entry occurred. The trader may not understand this discrepancy.

**Consequences:**
- Trader receives alert, places market order at BOS price, takes a worse entry than the backtest assumed
- Gap between alert behavior (fires at BOS) and strategy() behavior (fills at zone midpoint) creates confusion
- Missed fills if market runs without retracing

**Prevention:**
- Alert message must explicitly state "WAIT FOR ZONE RETRACEMENT" not "ENTER NOW"
- Signal arrow should render at the zone midpoint price level, not at BOS bar high/low
- Documentation must clarify: alert = "setup confirmed, watch for zone entry," not "immediate entry"

```pine
alertcondition(buySignal,
    title   = "SSR Buy Setup",
    message = "NQ SSR BUY setup confirmed. WAIT for retracement to zone midpoint before entering.")
```

**Detection (warning signs):**
- Strategy Tester fill rate (actual fills / signals) is < 100% — many setups the zone is never retested
- Trader complains "I got the alert but the trade never set up" — they expected immediate entry

**Phase that must address this:** Signal design. Document the alert-to-entry workflow clearly.

---

### Pitfall 9: Signal Double-Fires When sweep → BOS Cycle Resets on the Same Day

**What goes wrong:** The SSR state machine resets `ssrConfStatus` back to `"PENDING"` on a new sweep (when `pendingSweep := true` and `sweepActive := true`). If a first setup completes (all 4 phases confirm, signal fires), and then a new sweep triggers on the same day, the machine resets and may progress through all 4 phases again within the same session — generating a second signal. This is correct behavior for the SSR setup (you CAN have multiple valid setups per session). BUT: if the edge-trigger for the signal alert uses `prevConfirmed` state from the first setup, it may not correctly reset to detect the second signal.

**Specific risk:** If `prevConfirmed` tracks `ssrConfStatus == "CONFIRMED"` and the state goes CONFIRMED → PENDING (on new sweep) → CONFIRMED (on second setup), the edge-trigger `confJustConfirmed = ssrConfStatus == "CONFIRMED" and not prevConfirmed` will correctly detect the second signal only if `prevConfirmed` was reset to `false` during the PENDING intermediate state.

**Consequences:**
- Second valid SSR setup on the same day silently fails to fire an alert
- OR: alert fires but signal arrow doesn't draw (if edge-trigger and drawing logic use different state paths)

**Prevention:**
```pine
// prevConfirmed must track the ACTUAL state each bar, not a latch
var bool prevSsrConfirmed = false
if barstate.isconfirmed
    bool confNow = (ssrConfStatus == "CONFIRMED")
    buySignal  := confNow and not prevSsrConfirmed and zoneSweepDirection == "BEARISH"
    sellSignal := confNow and not prevSsrConfirmed and zoneSweepDirection == "BULLISH"
    prevSsrConfirmed := confNow   // updates AFTER signal computation, so next bar sees the current state
```

With this pattern: when `ssrConfStatus` goes CONFIRMED → PENDING → CONFIRMED, `prevSsrConfirmed` correctly transitions false → true → false → true, and the second CONFIRMED fires a new signal.

**Detection (warning signs):**
- Second valid SSR setup on the same day produces no alert but the SSR panel shows CONFIRMED
- Signal arrow appears on only the first setup, not the second

**Phase that must address this:** Signal logic implementation, specifically when testing multi-setup days.

---

### Pitfall 10: Companion strategy() Cannot Use indicator() Scope Variables — Must Duplicate All Detection Logic

**What goes wrong:** The companion strategy() is a SEPARATE Pine Script file with `strategy(...)` as its declaration. Pine Script does not have a mechanism to import variables from another script at runtime. All the state variables (`sweepActive`, `bosConfirmed`, `zoneActive`, `zoneMidpoint`, `sweepExtremePrice`, `setupValid`, etc.) exist only in the indicator script. The strategy script must independently declare and compute ALL of these from scratch using the same OHLC data.

**Why it causes problems:** Developers sometimes attempt to work around this by writing a "lite" strategy that approximates the detection logic with simpler conditions ("close above swing high"), resulting in a strategy that backtests a different setup than the indicator actually shows. The backtest results then do NOT correspond to the visual signals on the chart.

**Consequences:**
- Backtest results test a different signal definition than the indicator produces
- Trader sees signals on chart but backtest tests something else — useless for validation
- Divergence between indicator arrows and strategy entry triangles on the chart

**Prevention:**
- Copy the ENTIRE detection pipeline from NQ_SSR_Indicator.pine into the strategy script verbatim
- The strategy script should be the indicator script with `indicator(...)` replaced by `strategy(...)` plus `strategy.entry()`/`strategy.exit()` calls added
- Do NOT simplify the detection logic "for the strategy version" — they must be identical
- Add a comment block at the top of the strategy file: "Detection logic must remain in sync with NQ_SSR_Indicator.pine"

**Detection (warning signs):**
- Entry triangles in Strategy Tester appear on different bars than signal arrows in indicator
- Adding the strategy to the same chart as the indicator shows mismatched signals
- Strategy Tester trade count differs significantly from manually counting signal arrows

**Phase that must address this:** Strategy script construction. Treat it as a "copy + extend" of the indicator, not a rewrite.

---

## Moderate Pitfalls

---

### Pitfall 11: alertcondition() Must Be Declared at Script Scope, Not Inside Conditionals

**What goes wrong:** `alertcondition()` is a Pine Script function that must be called unconditionally at script scope (like `request.security()`). Placing it inside an `if barstate.isconfirmed` block, an `if showSignals` block, or any conditional causes a Pine compile error or unexpected behavior.

**Prevention:**
```pine
// WRONG — inside a conditional
if showSignals
    alertcondition(buySignal, title="SSR Buy", message="...")

// CORRECT — unconditional at script scope
alertcondition(buySignal, title="SSR Buy Signal",   message="NQ SSR bullish setup confirmed")
alertcondition(sellSignal, title="SSR Sell Signal", message="NQ SSR bearish setup confirmed")
// The buySignal/sellSignal boolean variables ARE gated by barstate.isconfirmed internally
```

**Detection (warning signs):**
- "alertcondition() should be called at the top level of the script" compile error

---

### Pitfall 12: strategy() and indicator() Have Different Default Behavior for barstate.isrealtime

**What goes wrong:** In an `indicator()`, the chart displays both historical bars and the live forming bar. In a `strategy()`, by default, `process_bars_on_orders_results_only` is false and the strategy processes every bar including the forming bar. This means the strategy may generate a "signal" on the forming bar (where the SSR state machine has partially evaluated) that would not appear in the indicator.

**Prevention:**
- Set `calc_on_every_tick = false` in the `strategy()` declaration to prevent evaluation on live ticks
- This makes the strategy behave like `barstate.isconfirmed` for all calculations

```pine
strategy(
    title               = "NQ SSR Strategy",
    overlay             = true,
    calc_on_every_tick  = false,   // CRITICAL: only evaluate on bar close
    ...
)
```

**Detection (warning signs):**
- Extra entry signals appear in real-time that are not visible on historical bars
- Strategy Tester shows entries that disappear after bar close (phantom trades)

---

### Pitfall 13: Stop Loss at sweepExtremePrice May Reference a Stale Value After Multiple Setups

**What goes wrong:** `sweepExtremePrice` is cleared to `na` when the BOS is detected (`sweepExtremePrice := na` in the existing code at line 911). The strategy uses `fibSweepExtreme` as the preserved copy for the confluence scoring (line 907). The stop loss for strategy() must use `fibSweepExtreme` (preserved before the reset), not `sweepExtremePrice` (cleared to `na`).

**Consequences:**
- `strategy.exit()` with `stop=sweepExtremePrice` evaluates to `stop=na` and Pine either ignores the stop or uses a fallback
- No stop loss is placed — strategy holds losing trades indefinitely
- Unrealistic drawdown in backtests (or crashes the simulation)

**Prevention:**
```pine
// fibSweepExtreme is preserved at line 907 BEFORE sweepExtremePrice is cleared
// Use fibSweepExtreme as the stop reference in strategy()
float stopPrice = zoneSweepDirection == "BEARISH"
    ? fibSweepExtreme - 2.0   // buy setup: stop below sweep low
    : fibSweepExtreme + 2.0   // sell setup: stop above sweep high
strategy.exit("Exit", stop=stopPrice, limit=targetPrice)
```

**Detection (warning signs):**
- Strategy Tester shows "no exit" for many trades — they run to end of data without closing
- `strategy.exit()` warnings in Pine console about `na` stop price

---

### Pitfall 14: Signal Toggle Input (showSignals) Cannot Gate alertcondition()

**What goes wrong:** The indicator has input toggles for each visual component (`showBOS`, `showFVG`, etc.). A natural instinct is to gate `alertcondition()` with a `showSignals` toggle so alerts only fire when signals are enabled. This is impossible — `alertcondition()` must be unconditional. The toggle can only control whether signal ARROWS are drawn; it cannot prevent alertcondition() from existing.

**Consequence:** If a user adds an alert in TradingView and then turns off the `showSignals` toggle, the alert continues to fire. This is non-obvious and may confuse users.

**Prevention:**
- Document in the input tooltip: "This toggle hides signal arrows on chart. It does NOT disable TradingView alerts — manage alerts in the TradingView Alerts panel."
- The `alertcondition()` conditions (`buySignal`, `sellSignal`) are computed from state variables that are independent of the display toggle
- Drawing of signal arrows IS gated on `showSignals`; `alertcondition()` is not

---

### Pitfall 15: strategy() Pyramiding — Multiple Entries on Overlapping Signals Without pyramid Setting

**What goes wrong:** If two SSR setups confirm within close temporal proximity (a second sweep + BOS while the first limit order is still pending fill), the strategy will attempt a second `strategy.entry()` call. Without `pyramiding=1` in the strategy declaration, Pine rejects the second entry silently (or throws a warning). With `pyramiding=1`, both entries stack, which is not the intended behavior.

**Prevention:**
```pine
strategy(
    ...
    pyramiding = 0   // default: no pyramiding — second entry call cancels/ignores if already in position
)

// Additionally: guard entry with a "not already in position" check
if setupValid and strategy.position_size == 0 and barstate.isconfirmed
    strategy.entry(...)
```

---

## Minor Pitfalls

---

### Pitfall 16: Signal Arrow Y-Position for Sell Signals (Above Bar vs. Below Bar)

**What goes wrong:** Signal arrows use `label.style_arrowup` for buy (below bar, pointing up) and `label.style_arrowdown` for sell (above bar, pointing down). The Y position for `label.style_arrowup` is the bottom of the arrow — so `y=low` places it correctly. For `label.style_arrowdown`, `y=high` places it at the top. Getting this backwards (using `y=low` for arrowdown) embeds the arrow below the candle pointing down, which is visually confusing.

**Prevention:** `y=low` for buy arrow (arrowup), `y=high` for sell arrow (arrowdown). Match the existing BOS and sweep label style in the indicator (review lines 889-898 of NQ_SSR_Indicator.pine for reference implementation).

---

### Pitfall 17: strategy.exit() Risk Distance Calculation — Handling Both Long and Short

**What goes wrong:** The 2R target calculation `targetPrice = entry + 2 * riskDist` must handle both long (add) and short (subtract) correctly. A single formula without directional branching produces wrong targets for one side.

**Prevention:**
```pine
float riskDist = math.abs(zoneMidpoint - stopPrice)
float targetPrice = zoneSweepDirection == "BEARISH"
    ? zoneMidpoint + 2.0 * riskDist   // long: target above entry
    : zoneMidpoint - 2.0 * riskDist   // short: target below entry
```

---

### Pitfall 18: NQ vs MNQ Point Value in strategy() — commission_value Scale

**What goes wrong:** NQ futures have a point value of $20; MNQ is $2. TradingView's `strategy()` uses the syminfo of the chart it's applied to. Applying the strategy to NQ (not MNQ) without adjusting `commission_value` will understate commission as a percentage of trade value by 10x.

**Prevention:** Test the strategy on MNQ (MNQH2025 or continuous MNQH2026) where the project's actual trading will occur. `commission_value = 0.50` applies correctly to MNQ per-contract; for NQ, use `commission_value = 2.00` (approximate).

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Signal edge-trigger logic | alertcondition() fires on every true bar | Use `prevConfirmed` edge-trigger pattern; do not derive signal from persistent `ssrConfStatus` directly |
| Signal drawing | Signal arrows share labelPool, deplete sweep/BOS labels | Separate `signalLabelPool` array with its own cap |
| alertcondition() placement | Placed inside if-block causing compile error | Always declare at script scope; only the condition variable is gated |
| strategy() entry gating | Lookahead bias from intrabar entry | Gate ALL `strategy.entry()` with `barstate.isconfirmed` |
| strategy() construction | Variables like `bosConfirmed` reset before entry fires | Place `strategy.entry()` BEFORE `bosConfirmed := false` reset |
| strategy() session gates | Midday Chop entries inflate backtest win rate | Replicate `inMiddayChop`, `inAsia` session gates exactly |
| strategy() commission | Zero friction produces inflated profit factor | Set `commission_type=cash_per_contract`, `commission_value=0.50` for MNQ |
| strategy() stop loss | `sweepExtremePrice` is na at entry time (already cleared) | Use `fibSweepExtreme` (preserved var) for stop placement |
| strategy() vs indicator() | Detection logic diverges — signals mismatch | Start strategy as verbatim copy of indicator, not a rewrite |
| Multi-setup days | Second setup signal silently fails | Ensure `prevSsrConfirmed` resets through the PENDING intermediate state |
| Alert-to-entry workflow | Trader enters at BOS price instead of zone midpoint | Alert message must say "wait for zone retracement," not "enter now" |
| strategy() calc_on_every_tick | Extra phantom signals on live ticks | Set `calc_on_every_tick = false` in strategy() declaration |
| strategy() pyramiding | Double entry on back-to-back setups | Set `pyramiding=0`; guard with `strategy.position_size == 0` check |

---

## Sources

- Pine Script v6 Language Reference Manual — alertcondition(), strategy(), barstate.isconfirmed, barmerge.lookahead_off (training knowledge through August 2025, HIGH confidence)
- Direct analysis of NQ_SSR_Indicator.pine — execution order of bosConfirmed pulse, zone scan, sweepExtremePrice/fibSweepExtreme lifecycle (HIGH confidence — from source code)
- Pine Script v6 strategy() commission_type and commission_value parameters (HIGH confidence — well-documented Pine behavior)
- NQ/MNQ futures commission rates (MEDIUM confidence — rates vary by broker; verify with actual broker before using as backtest parameters)
- alertcondition() top-level scope requirement (HIGH confidence — documented Pine Script behavior; confirmed by known "should be called at top level" compiler error)
- calc_on_every_tick parameter behavior (HIGH confidence — standard Pine Script strategy() parameter)
- Signal double-fire and edge-trigger patterns (HIGH confidence — direct consequence of Pine's bar-by-bar execution model)

**Note:** Web search was unavailable during this research session. All findings are based on training data and direct source code analysis. Commission rates should be verified with the broker before finalizing strategy() parameters. The `alertcondition()` top-level scope requirement and `calc_on_every_tick = false` behavior should be spot-checked against current TradingView Pine Script v6 documentation.
