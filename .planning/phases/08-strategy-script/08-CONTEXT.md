# Phase 8: Strategy Script - Context

**Gathered:** 2026-03-23
**Status:** Ready for planning

<domain>
## Phase Boundary

Create a companion `NQ_SSR_Strategy.pine` file that replicates the full SSR detection pipeline (session booleans, HTF bias engine, sweep/BOS state machine, zone detection, confluence scoring, signal variables) in a `strategy()` compilation context. Add strategy-specific entry/exit/gate logic on top of the replicated pipeline. The output enables Strategy Tester to report P&L, win rate, profit factor, and max drawdown for the SSR setup over historical NQ/MNQ data. No changes to the existing indicator file in this phase.

</domain>

<decisions>
## Implementation Decisions

### Entry order type
- `strategy.entry()` with `limit=zoneMidpoint` — limit order at zone midpoint
- Limit valid for the **current bar only** — if zoneMidpoint is not reached on the signal bar, the order is cancelled via `strategy.cancel()` on the next bar
- No multi-bar waiting for fill; unfilled signals are skipped entirely

### Stop and target calculation
- Stop: **direction-aware ± 2 pt buffer**
  - Buy setup: `stop = fibSweepExtreme - 2`
  - Sell setup: `stop = fibSweepExtreme + 2`
- R = `math.abs(zoneMidpoint - stop)` (distance from entry to stop)
- Take profit: `target = zoneMidpoint + 2 * R` (buy) / `zoneMidpoint - 2 * R` (sell)
- Both placed via a single `strategy.exit()` call with `stop=` and `limit=` parameters

### Gate reset conditions (STRAT-06 + STRAT-07)
- **Daily trade count** resets at `isRthOpen` (9:30am ET) — same boolean used for VWAP anchor and ONH/ONL freeze; no new time logic
- **Consecutive loss counter** resets to 0 on the first winning trade (`strategy.closedtrades.profit(0) > 0`)
- **Gate behavior**: gates block NEW entries only — any open position continues to its `strategy.exit()` stop/target uninterrupted

### EOD hard close
- `strategy.close_all()` fires when `time >= timeOfDay(16, 0, "America/New_York")` (already specified in STRAT-05)
- Covers both daily-limit and consecutive-loss scenarios: if somehow open at 16:00, position closes regardless

### Replication scope
- **Strip all visual code**: no drawing pools, no `label.new()`, `line.new()`, `box.new()`, `bgcolor()`, table panels, `alertcondition()`, `plot()` exports — these are irrelevant in strategy context
- **Keep detection logic verbatim**: session booleans, HTF bias via `request.security()` (4H + 1H tuple calls), sweep state machine, BOS state machine, zone detection (FVG + OB scan), confluence scoring, `ssrConfluenceCount`, `buySignalBar`/`sellSignalBar` variables
- HTF bias **must** be replicated — it feeds `ssrConfluenceCount` which gates whether `ssrConfStatus == "CONFIRMED"` fires; omitting it changes the signal set and breaks STRAT-02 bar-for-bar alignment
- `alertcondition()` and `plot(..., display=display.none)` exports from Phase 7 are dropped — not needed in strategy context

### Input parameters
- **No visual toggles** — no `showX` inputs; nothing to show/hide without drawing code
- Strategy file exposes **risk/parameter inputs only**:
  - `initial_capital` (hardcoded in `strategy()` declaration: 50000)
  - `commission_type = strategy.commission.cash_per_contract`, `commission_value` (default 4.20 — researcher to verify current CME MNQ rate)
  - `slippage = 2`, `pyramiding = 0` (in `strategy()` declaration)
  - `stopBuffer` — user input, default 2.0 pts (allows experimentation without code edits)
  - `maxDailyTrades` — user input, default 3
  - `maxConsecLosses` — user input, default 2

### strategy() declaration parameters
- `calc_on_every_tick = false` — confirmed bars only; prevents intrabar order manipulation
- `process_orders_on_close = true` (researcher to verify exact parameter name against Pine v6 docs)
- All detection logic runs on `barstate.isconfirmed` blocks, same as indicator

### Claude's Discretion
- Exact file section ordering within `NQ_SSR_Strategy.pine` (recommend: declaration → inputs → MTF plumbing → session/day logic → key levels → HTF bias → sweep/BOS → zone detection → confluence → signal → strategy entry/exit/gates)
- Whether `stopBuffer`, `maxDailyTrades`, `maxConsecLosses` belong in a dedicated `"● Risk Parameters"` input group
- Exact variable names for gate counters (e.g., `var int dailyTradeCount`, `var int consecLossCount`)
- Whether to add a single `plot(strategy.equity)` for visual equity curve reference

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `buySignalBar` / `sellSignalBar` (var bool): already defined at script scope; reset each bar; directly usable as `strategy.entry()` condition
- `zoneMidpoint` (var float): persistent zone midpoint — use directly as `limit=` in `strategy.entry()`
- `fibSweepExtreme` (var float): preserved sweep wick extreme — use as stop base before ± buffer
- `zoneSweepDirection` (var string): "BULLISH" or "BEARISH" — determines stop buffer direction and entry direction
- `ssrConfluenceCount` (var int): confluence score — already promoted to script scope in Phase 7
- `isRthOpen` (bool): RTH open flag — reuse for daily trade count reset
- `inMiddayChop` (bool): already defined — use to suppress entries (STRAT-03)
- `request.security()` tuple pattern (4H + 1H): existing two calls — replicate verbatim for HTF bias confluence

### Established Patterns
- `barstate.isconfirmed` gates on all detection logic — maintain in strategy for no-repaint guarantee
- `strategy.entry()` must be placed **BEFORE** `bosConfirmed := false` reset (STATE.md locked decision) — single-bar window
- `strategy.cancel("Buy")` / `strategy.cancel("Sell")` on next bar to expire unfilled limit orders
- All `var` state variables replicated with same names to minimize diff from indicator (aids verification)

### Integration Points
- Strategy file is a **new file** `NQ_SSR_Strategy.pine` — no modifications to `NQ_SSR_Indicator.pine`
- Entry block location: inside `if barstate.isconfirmed and bosConfirmed`, after `ssrConfStatus := setupValid ? "CONFIRMED" : "INVALID"`, before `bosConfirmed := false` — exact same slot as Phase 7 signal label creation
- Gate counters update in a `strategy.on_trade_close` equivalent: check `strategy.closedtrades.size() != strategy.closedtrades.size()[1]` pattern to detect new closed trade, then update `consecLossCount` and `dailyTradeCount`
- `strategy.close_all()` placed in EOD block alongside or replacing the existing `if barstate.isconfirmed and time >= timeOfDay(16, 0, ...)` pattern

</code_context>

<specifics>
## Specific Ideas

- Strategy should load cleanly alongside the indicator on the same chart so entry triangles from Strategy Tester can be compared bar-for-bar with signal arrows from the indicator (STRAT-02 success criterion)
- `stopBuffer` as a user input (default 2.0) allows the user to experiment with tighter/wider stops directly in TradingView without editing code
- Researcher should verify: `process_orders_on_close`, `calc_on_every_tick`, `commission_type`, `commission_value` exact parameter names and accepted values against Pine Script v6 `strategy()` docs before plan generation
- Researcher should verify: current CME MNQ commission rate for round-trip (to confirm or adjust the 4.20 default)

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 08-strategy-script*
*Context gathered: 2026-03-23*
