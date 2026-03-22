# Technology Stack

**Project:** NQ SSR TradingView Indicator — v1.1 Signals & Backtest
**Researched:** 2026-03-22
**Confidence:** MEDIUM-HIGH — Pine Script v6 API signatures (`alertcondition`, `strategy`, `strategy.entry`, `strategy.exit`) are drawn from training data (cutoff August 2025). The v6 API was stable and released well before that date. Verify exact parameter names against https://www.tradingview.com/pine-script-reference/v6/ before writing code.

---

## Scope

This document covers ONLY the NEW API additions needed for v1.1. The v1.0 stack (drawing APIs, MTF, UDTs, session handling, VWAP, FIFO pools) is validated and documented in the prior version of this file. Do not re-research those.

New capabilities required:
1. `alertcondition()` — wirable TradingView push/email notifications
2. Buy/sell signal markers — visual arrows and labels on the chart
3. Companion `strategy()` script — separate file for Strategy Tester backtesting

---

## Recommended Stack — New Additions Only

### 1. alertcondition() — Alert Wiring

| Function | Signature | Purpose |
|----------|-----------|---------|
| `alertcondition()` | `alertcondition(condition, title, message)` | Registers a named alert that the trader can subscribe to in TradingView's alert dialog |

**Full parameter set:**

```pine
alertcondition(
    condition = buy_signal,          // bool — fires once when true on bar close
    title     = "SSR Buy Signal",    // string — name shown in alert dialog dropdown
    message   = "SSR BUY {{ticker}} @ {{close}} — confluence score: {{plot_0}}"
)
```

**Key behaviors (HIGH confidence):**

- `alertcondition()` does NOT fire an alert by itself. It registers a condition. The trader must open TradingView's alert dialog, pick the indicator, and select the named condition. This is different from `alert()`.
- One `alertcondition()` call per signal type. Create two: one for buy, one for sell. They appear as separate selectable options in the alert dialog, which is what the trader wants.
- `condition` evaluates on every bar close (in bar-close alert mode). For signals that should only fire once per setup, the condition must be a one-bar pulse — not a persistent state. Use `ta.change()` or a one-bar flag.
- The `message` string supports TradingView placeholder tokens: `{{ticker}}`, `{{exchange}}`, `{{close}}`, `{{time}}`, `{{open}}`, `{{high}}`, `{{low}}`. Use these for informative notifications.
- `alertcondition()` is only valid inside `indicator()` scripts (not `strategy()`). The companion strategy script does NOT get alerts — alerts live in the indicator.

**Correct one-bar pulse pattern:**

```pine
// SSR signal fires when all 4 phases confirm. Without a pulse guard,
// the condition would be true for multiple bars while price stays in zone.
bool ssr_buy_raw  = phase_confirmed and direction == "LONG"  and confluence_count >= 1
bool ssr_sell_raw = phase_confirmed and direction == "SHORT" and confluence_count >= 1

// One-bar pulse: fires exactly on the bar where condition becomes true
bool buy_signal  = ssr_buy_raw  and not ssr_buy_raw[1]
bool sell_signal = ssr_sell_raw and not ssr_sell_raw[1]

alertcondition(buy_signal,  "SSR Buy Signal",  "SSR BUY  {{ticker}} bar {{time}}")
alertcondition(sell_signal, "SSR Sell Signal", "SSR SELL {{ticker}} bar {{time}}")
```

**Why not `alert()` instead:** `alert()` fires programmatically on every execution and is harder to wire to specific named conditions in the alert dialog. `alertcondition()` is the correct API for "let the trader subscribe to this named event."

---

### 2. Signal Markers — Visual Arrows and Labels

Signal markers in the indicator use `label.new()` — the same API already in use. No new API needed. The addition is new drawing calls for the signal event.

**Buy signal marker pattern:**

```pine
if buy_signal and showSignals
    lbl = label.new(
        x     = bar_index,
        y     = low - ta.atr(14) * 0.5,   // below bar, offset by half-ATR for readability
        text  = "BUY",
        style = label.style_label_up,       // upward-pointing arrow shape
        color = color.new(color.green, 0),
        textcolor = color.white,
        size  = size.normal
    )
    array.push(labelPool, lbl)
    if array.size(labelPool) > MAX_LABEL_OBJECTS
        label.delete(array.shift(labelPool))
```

**Sell signal marker pattern:**

```pine
if sell_signal and showSignals
    lbl = label.new(
        x     = bar_index,
        y     = high + ta.atr(14) * 0.5,  // above bar
        text  = "SELL",
        style = label.style_label_down,    // downward-pointing arrow shape
        color = color.new(color.red, 0),
        textcolor = color.white,
        size  = size.normal
    )
    array.push(labelPool, lbl)
    if array.size(labelPool) > MAX_LABEL_OBJECTS
        label.delete(array.shift(labelPool))
```

**`label.style_label_up` / `label.style_label_down`:** These render as arrow-tipped callout shapes pointing up/down. They are the correct visual metaphor for buy/sell arrows. They are part of the existing `label.new()` API; no new imports needed.

**Integration note:** Push signal labels into the existing shared `labelPool` FIFO queue. Do not create a separate pool. Adjust `MAX_LABEL_OBJECTS` budget upward if needed (current budget is 35; signal labels will consume a small additional count).

**Signal toggle input (new input to add to existing toggle group):**

```pine
string GRP_SIGNALS = "● Signals"
bool showSignals = input.bool(true, "Buy/Sell Signal Arrows", group = GRP_SIGNALS)
```

---

### 3. Companion strategy() Script — New File

**Critical architectural decision (confirmed in PROJECT.md):** The companion strategy lives in a **separate .pine file**. Reasons:

- `strategy()` and `indicator()` cannot share the same script. TradingView requires one declaration per script.
- Strategy scripts render a P&L panel below the chart, which is undesirable in the visual indicator.
- Strategy compilation context differs: strategies have order execution tracking overhead not present in indicators.
- Keeping them separate means the indicator (with `alertcondition`) and the backtest script can be loaded independently.

#### strategy() Declaration

```pine
//@version=6
strategy(
    title                = "NQ SSR Backtest",
    shorttitle           = "SSR-BT",
    overlay              = true,
    pyramiding           = 0,            // no adding to open positions
    initial_capital      = 50000,        // matches prop firm account size
    default_qty_type     = strategy.fixed,
    default_qty_value    = 1,            // 1 contract; position sizing is manual
    commission_type      = strategy.commission.cash_per_contract,
    commission_value     = 4.20,         // NQ/MNQ round-trip commission (see below)
    slippage             = 2,            // 2 ticks slippage per fill (see below)
    calc_on_order_fills  = false,        // evaluate on bar close, not intrabar fill
    calc_on_every_tick   = false         // bar close evaluation matches signal logic
)
```

**Parameter rationale — each field:**

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `overlay = true` | `true` | Strategy must draw on price chart to replicate indicator visuals |
| `pyramiding = 0` | `0` | SSR trades one position at a time; no pyramiding |
| `initial_capital` | `50000` | Matches the prop firm evaluation account size from PROJECT.md |
| `default_qty_type` | `strategy.fixed` | Fixed 1-contract default; real sizing is computed per-trade from stop distance |
| `default_qty_value` | `1` | Placeholder; actual qty passed in `strategy.entry()` qty parameter |
| `commission_type` | `strategy.commission.cash_per_contract` | Per-contract commission is standard for futures |
| `commission_value` | `4.20` | See commission section below |
| `slippage` | `2` | See slippage section below |
| `calc_on_order_fills` | `false` | Prevents intrabar recalculation; consistent with bar-close signal logic |
| `calc_on_every_tick` | `false` | Match indicator's bar-close evaluation model |

---

#### Commission Settings for NQ/MNQ Futures Backtesting

**Instrument context:** MNQ (Micro Nasdaq-100 E-mini), $2/point, traded at CME via retail broker (NinjaTrader, TradeStation, Tradovate, Apex Futures, etc.).

**Commission breakdown (MNQ, typical retail prop-firm account):**

| Component | Per Side | Round Trip |
|-----------|----------|------------|
| Exchange fee (CME MNQ) | ~$0.37 | ~$0.74 |
| NFA regulatory fee | ~$0.02 | ~$0.04 |
| Broker commission (range) | $0.50 – $1.50 | $1.00 – $3.00 |
| **Total (mid estimate)** | **~$1.00 – $2.10** | **~$2.00 – $4.20** |

**Recommended value: `commission_value = 4.20`**

Use the high end of the range ($4.20 round trip per MNQ contract). Reasons:
- Backtests should be conservative — underestimating costs produces unrealistic results
- Retail prop firm traders typically pay higher broker commissions than institutional desks
- The $4.20 figure represents a broker at $1.50/side + exchange fees. If actual broker costs are lower, the real performance will be better than the backtest — which is the safe direction to err

For NQ (full contract, $20/point): commission_value would be ~$4.20 as well since exchange fees scale roughly proportionally. NQ contracts are typically quoted per-contract not per-point.

**MEDIUM confidence — exchange fee schedule changes periodically. Verify current CME MNQ fees at https://www.cmegroup.com/trading/fees.html before finalizing.**

---

#### Slippage Settings for NQ/MNQ Futures Backtesting

TradingView `slippage` parameter is in **ticks** (not points, not dollars).

**NQ/MNQ tick size:** 0.25 index points per tick ($0.50/tick for MNQ, $5.00/tick for NQ).

**Recommended value: `slippage = 2`**

This represents 0.5 points (2 × 0.25) of slippage per fill. Rationale:

| Market condition | Typical slippage (MNQ market order) |
|-----------------|--------------------------------------|
| Normal session, good liquidity | 0–1 tick |
| Fast market (BOS candle close) | 1–3 ticks |
| News event | 3–10 ticks |

The SSR strategy enters at zone midpoint on bar close (confirmation candle close). At 5M bars on NQ/MNQ during London-NY overlap and NY open sessions, liquidity is generally excellent. 2 ticks (~0.5 NQ points) is realistic for normal conditions. Using 2 ticks rather than 0 prevents the backtest from overstating performance due to perfect fills.

Do not use slippage = 0. It produces unrealistic P&L, especially for exit fills at stop and target.

**MEDIUM confidence — slippage is market-regime dependent. 2 ticks is conservative for normal sessions but may understate slippage on high-volatility news days.**

---

#### strategy.entry() — Order Placement

```pine
// Long entry — at zone midpoint on signal bar close
if buy_signal and in_valid_session
    entry_price = zone_mid         // from active SsrSetup UDT
    stop_price  = sweep_extreme - 2.0
    stop_dist   = entry_price - stop_price
    target_price = entry_price + (stop_dist * 2.0)   // 2R

    // Fixed 1-contract for backtest baseline
    strategy.entry(
        id        = "SSR Long",
        direction = strategy.long,
        qty       = 1,
        comment   = "SSR Long — zone_mid=" + str.tostring(entry_price, "#.##")
    )
```

**`strategy.entry()` parameter notes:**

| Parameter | Value | Why |
|-----------|-------|-----|
| `id` | `"SSR Long"` / `"SSR Short"` | String ID links entry to exit. Must be consistent between entry and exit calls |
| `direction` | `strategy.long` / `strategy.short` | Enum constant, not a string |
| `qty` | `1` | 1 contract for clean per-trade stats; real sizing beyond scope of backtest |
| `comment` | descriptive string | Shows on chart and in trade list |
| `limit` parameter | omit | Entering at bar close (market order model); do not specify limit price |
| `stop` parameter | omit | This is the entry order trigger, not the stop loss. Stop loss is set in `strategy.exit()` |

**When `strategy.entry()` is called:** It generates a fill at the next bar open (by default) or at the signal bar close (if `calc_on_order_fills = false` and entry is on close). Since the strategy uses `calc_on_every_tick = false`, the entry fills at the **open of the bar following the signal bar**. This is the realistic model for a confirmation-candle entry: trader sees the close, places market order, fills at next open.

---

#### strategy.exit() — Stop and Target

```pine
// Set stop and 2R target immediately after entry
// Called on same bar as entry (or next bar if needed)
strategy.exit(
    id          = "SSR Long Exit",
    from_entry  = "SSR Long",       // must match strategy.entry id exactly
    stop        = stop_price,        // sweep extreme - 2 points
    limit       = target_price,      // entry + 2 × stop_distance (2R)
    comment     = "SL=" + str.tostring(stop_price, "#.##") +
                  " TP=" + str.tostring(target_price, "#.##")
)
```

**`strategy.exit()` parameter notes:**

| Parameter | Value | Why |
|-----------|-------|-----|
| `id` | `"SSR Long Exit"` | Unique ID for this exit rule |
| `from_entry` | `"SSR Long"` | Must exactly match the `id` in `strategy.entry()` |
| `stop` | `sweep_extreme - 2.0` | Hard stop at structural invalidation level |
| `limit` | `entry + 2 * stop_dist` | 2R profit target |
| `qty_percent` | omit | Exit 100% of position at first target (simple model) |
| `trail_*` | omit | No trailing stop in v1.1 backtest |

**Why not `strategy.close()`:** `strategy.close()` closes at market on the next bar open. It does not honor price levels. Use `strategy.exit()` with explicit `stop` and `limit` prices to model the actual trade rules.

---

#### Session Gating in the Strategy Script

The strategy must replicate the indicator's session logic. Use the same session strings.

```pine
// Valid trading sessions (CT = exchange time for NQ CME)
// London-NY Overlap: 08:00-10:30 ET = 07:00-09:30 CT
// NY Open Drive: 09:30-11:00 ET = 08:30-10:00 CT
// NY Afternoon: 13:30-15:00 ET = 12:30-14:00 CT

primary_session   = "0700-0930"
ny_open_session   = "0830-1000"
afternoon_session = "1230-1400"

in_primary   = not na(time(timeframe.period, primary_session,   "America/Chicago"))
in_ny_open   = not na(time(timeframe.period, ny_open_session,   "America/Chicago"))
in_afternoon = not na(time(timeframe.period, afternoon_session, "America/Chicago"))

in_valid_session = in_primary or in_ny_open or in_afternoon

// Gate all entries
if buy_signal and not in_valid_session
    // do nothing — no entry outside valid sessions
```

---

#### strategy.close_all() — End-of-Session Forced Flat

The strategy rules require all positions flat by 16:00 ET (15:00 CT).

```pine
// Hard close at 15:00 CT (= 16:00 ET)
hard_close_session = "1500-1501"  // 1-minute window at session end
is_hard_close_time = not na(time(timeframe.period, hard_close_session, "America/Chicago"))

if is_hard_close_time and strategy.position_size != 0
    strategy.close_all(comment = "EOD Hard Close")
```

**`strategy.close_all()`:** Closes all open positions at market on the current bar close. Correct for end-of-day flat rule. Does not require knowing which side is open.

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Alert API | `alertcondition()` | `alert()` | `alertcondition()` creates named, user-selectable conditions in the alert dialog; `alert()` fires programmatically and is harder to wire selectively |
| Signal marker style | `label.style_label_up/down` | `plotshape()` with `shape.arrowup/down` | Both work. `label.new()` is already in use and supports dynamic text (score, price). `plotshape()` is simpler but doesn't support per-label text customization |
| Companion script exit | `strategy.exit()` with stop+limit | `strategy.close()` on condition | `strategy.exit()` with price levels is the correct model; `strategy.close()` fires at market, not at the planned price |
| Commission model | `cash_per_contract` | `percent_of_equity` | Futures commissions are fixed per contract, not percentage of equity. `percent_of_equity` model is for stocks/ETFs |
| Commission direction | Err high ($4.20) | Use lowest broker rate | Conservative estimate produces trustworthy backtest results; optimistic estimate inflates performance |

---

## What NOT to Add

These items are explicitly out of scope for v1.1 and should not be added to either script:

| Item | Why to exclude |
|------|----------------|
| Partial exits (50/25/25 split) | Adds complexity without improving signal quality assessment. Single 2R target is sufficient for backtest validation |
| Position sizing formula in backtest | The strategy doc sizing formula requires runtime risk params (max_risk, stop_dist). For a clean backtest, fixed 1-contract entry isolates signal quality from sizing decisions |
| `alert()` function calls | Redundant with `alertcondition()`; would fire alerts on every bar evaluation rather than only on signal events |
| Trailing stops | Not in SSR rules for v1.1; adding them would make the strategy not represent the actual rules |
| `strategy.order()` | Lower-level primitive; `strategy.entry()` + `strategy.exit()` are the correct high-level API for this use case |
| `request.security()` inside strategy | The strategy script replicates detection logic directly (not by calling the indicator). This avoids cross-script dependencies. |

---

## Integration Notes — Indicator vs. Strategy Separation

The indicator and strategy scripts are independent but must share identical detection logic:

| Logic component | Indicator script | Strategy script |
|----------------|-----------------|-----------------|
| SSR detection (all 4 phases) | Full implementation | Full re-implementation (copy) |
| HTF bias via `request.security()` | Yes | Yes (identical calls) |
| Session gating | Yes | Yes (identical session strings) |
| `alertcondition()` | Yes | No — not allowed in strategy() |
| `strategy.entry/exit()` | No | Yes |
| Visual drawings (boxes, lines, labels) | Yes | Minimal (entry/exit markers only) |
| Signal arrows | Yes (showSignals toggle) | Not needed — Strategy Tester shows trade markers |

The duplication of detection logic between the two files is intentional and unavoidable given Pine Script's one-declaration-per-script constraint.

---

## Sources

- PROJECT.md — v1.1 milestone features, companion strategy requirements, prop firm account parameters (HIGH confidence)
- NQ_Strategy_ClaudeCode.md — Session windows, entry/stop/target rules, account risk parameters (HIGH confidence)
- Pine Script v6 reference — `alertcondition()`, `strategy()`, `strategy.entry()`, `strategy.exit()`, `strategy.close_all()` API signatures (MEDIUM confidence — training data August 2025; verify at https://www.tradingview.com/pine-script-reference/v6/)
- CME fee schedule — MNQ exchange fees (MEDIUM confidence — fee schedules change; verify at https://www.cmegroup.com/trading/fees.html)
- Pine Script v6 User Manual — strategy script commission and slippage parameters (MEDIUM confidence — verify current defaults)
- Community best practice — `alertcondition()` vs `alert()` distinction, one-bar pulse pattern (MEDIUM confidence — well-established but verify)
