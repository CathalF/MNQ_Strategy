# Feature Landscape

**Domain:** TradingView Pine Script — Buy/Sell Signal Layer + Strategy Tester Backtest (NQ SSR v1.1)
**Researched:** 2026-03-22
**Confidence:** MEDIUM-HIGH — Core Pine Script signal and strategy() patterns drawn from training data (cutoff Aug 2025) and direct audit of the existing v1.0 indicator source. Web verification unavailable. Recommend verifying Pine Script v6 strategy() API specifics against current TradingView docs before implementation.

**Scope note:** This file covers ONLY the new v1.1 features: signal visual layer, alertcondition(), and companion strategy() script. The v1.0 visual features (FVG, OB, BOS, sweeps, HTF bias, SSR panel, toggles) are already shipped and are not re-researched here.

---

## Layer Separation (Critical Architectural Clarity)

Before feature taxonomy: v1.1 adds two distinct layers with different Pine Script compilation contexts.

| Layer | Pine Declaration | File | Consumes |
|-------|-----------------|------|----------|
| Signal layer | `indicator()` (existing script) | `NQ_SSR_Indicator.pine` | Existing `ssrConfStatus`, `zoneSweepDirection`, `zoneMidpoint`, `sweepExtremePrice` vars already declared |
| Strategy layer | `strategy()` (new script) | `NQ_SSR_Strategy.pine` | Must REPLICATE SSR detection logic — cannot reference indicator vars across scripts |

This distinction drives every complexity and dependency call below.

---

## Table Stakes

Features users expect from any buy/sell signal indicator or price action backtest script. Missing = product feels amateur or untrustworthy.

### Signal Layer (indicator() additions)

| Feature | Why Expected | Complexity | Dependency on Existing Indicator |
|---------|--------------|------------|----------------------------------|
| Buy arrow on chart at signal bar | Universal convention: green up-arrow below bar when long condition fires. Every signal indicator uses this. | Low | Reads `ssrConfStatus == "CONFIRMED"` and `zoneSweepDirection == "BEARISH"` (bearish sweep → bullish setup) — both vars already exist |
| Sell arrow on chart at signal bar | Same convention for short: red down-arrow above bar. | Low | Reads `zoneSweepDirection == "BULLISH"` (bullish sweep → bearish setup) — var already exists |
| Signal bar-only firing (no repainting) | Signal must appear on the bar the condition FIRST becomes true and never retroactively appear on earlier bars. Non-repainting is the minimum credibility bar. | Medium | Gate on `barstate.isconfirmed` — same discipline already established for all v1.0 detections |
| alertcondition() for buy signal | TradingView alerts are the primary notification mechanism. Without alertcondition(), users cannot wire push/email alerts. | Low | Condition expression mirrors the signal arrow condition exactly |
| alertcondition() for sell signal | Separate wirable condition for shorts. TradingView requires separate alertcondition() calls — one condition cannot emit "BUY" and "SELL" to the same webhook. | Low | Same as above; separate call |
| Signal toggle (show/hide arrows) | Consistent with the existing 8-toggle pattern already in the indicator. Users expect toggles for every visual layer. | Low | New bool input in existing GRP_DETECT or new GRP_SIGNALS group |
| Arrow size appropriate for chart | Arrow must be readable at normal chart zoom without obscuring price candles. Default TradingView label sizes (size.small or size.normal) are the convention. | Low | label.new() with size parameter; no new dependency |
| Arrow color matches direction convention | Bullish = green (#26a69a / color.teal or color.lime), bearish = red (#ef5350 / color.red) — matches the existing FVG/OB color scheme in this indicator | Low | Inherit colors already used for bullish/bearish zones in v1.0 |

### Strategy Layer (new strategy() script)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| strategy() declaration with initial capital | TradingView Strategy Tester requires strategy() instead of indicator(). Initial capital must be declared for realistic P&L math. | Low | `strategy("NQ SSR Backtest", overlay=true, initial_capital=50000, ...)` — $50k matches the prop account in PROJECT.md |
| Commission per trade | Without commission, backtest results are unrealistically optimistic for a futures strategy. Prop traders know this. | Low | NQ/MNQ via TopStep-style prop: approx $0.50-$2.00/side on MNQ. Declare in strategy() call via `commission_type=strategy.commission.cash_per_contract, commission_value=1.0` |
| Slippage declaration | Entry at exact signal bar close is unrealistic. Slippage models realistic market order fill behavior. | Low | `slippage=2` in strategy() call (2 ticks = 0.5 points on NQ = conservative estimate for MNQ market orders) |
| Entry at zone midpoint | PROJECT.md requirement: "entry at zone midpoint." Strategy Tester must use `strategy.entry()` with a limit order at `zoneMidpoint`, or market entry at signal close with documented assumptions. | Medium | Pine Script strategy() limit orders use `strategy.order()` or `strategy.entry()` with `limit=` parameter. Requires the zone midpoint value to be computed inside the strategy script |
| Stop loss at sweep extreme | PROJECT.md requirement: "stop at sweep extreme." strategy.exit() with `stop=sweepExtremePrice - 2` for longs (matches strategy document's "sweep_extreme_price - 2 points" rule). | Medium | Requires `sweepExtremePrice` equivalent to be tracked inside the strategy script |
| 2R take profit | PROJECT.md requirement: "2R target." `stop_distance = entry - stop`, `tp = entry + 2 * stop_distance`. | Low | Computed from entry and stop values already needed above |
| Session filter — no entries outside valid windows | PROJECT.md requirement. The strategy must not enter during Midday Chop or Overnight. | Medium | Replicate `inLondonNY`, `inNYOpen`, `inNYAfternoon`, `inPowerHour` session gates from existing indicator — same `time()` pattern |
| Pyramiding = 0 (one trade at a time) | The SSR strategy trades one setup at a time. Pyramiding into positions is explicitly not part of the strategy. Backtest must match. | Low | `pyramiding=0` in strategy() declaration |

---

## Differentiators

Features beyond the minimum that significantly improve signal quality or backtest usefulness. Not expected by users unfamiliar with SSR specifics, but highly valued once present.

### Signal Layer

| Feature | Value Proposition | Complexity | Dependency |
|---------|-------------------|------------|------------|
| Signal label with setup summary text | Arrow alone does not communicate WHY the signal fired. A small text label ("SSR Long | Conf:2 | Zone:FVG") communicates setup quality at a glance without opening the SSR panel. | Medium | Reads `ssrConfStatus`, `zoneType`, `confluenceCount` — `confluenceCount` is currently a local variable inside the confluence block; must be promoted to a `var` so the signal label can read it |
| Alert message with structured data | A plain "BUY signal" alert message is less useful than a structured message with price context. Format: `"SSR BUY | {{ticker}} | Bar: {{time}} | Entry: {{close}} | Zone: {zoneMidpoint} | Stop: {sweepExtremePrice}"` allows webhook integration with trade journals. | Low | Uses TradingView's built-in `{{ticker}}`, `{{time}}`, `{{close}}` template variables in the `message` param of alertcondition(); static values via str.tostring() |
| Signal fires only during primary sessions (configurable) | Reduces noise by default. Many ICT traders only want signals during London-NY Overlap and NY Open, not secondary sessions. Make the session gate configurable via input. | Low | New bool input: `filterSignalsBySession`. When true, gate on `inLondonNY or inNYOpen`. When false, gate on all non-Midday, non-Overnight windows (matches existing sweep detection gate) |
| Signal label positioned to not obscure price | Arrow placed below the low (for longs) or above the high (for shorts) using yloc.belowbar / yloc.abovebar rather than a fixed y-offset. Prevents arrow from covering the signal candle's body. | Low | Use `label.new(..., yloc=yloc.belowbar)` or `yloc.abovebar` — standard Pine pattern |
| Confluence count in label | Showing "Conf: 2" vs "Conf: 1" helps the trader quickly assess signal strength. Signals with higher confluence scores are higher conviction entries. | Low | Requires promoting `confluenceCount` to `var int` scope (see above) |

### Strategy Layer

| Feature | Value Proposition | Complexity | Dependency |
|---------|-------------------|------------|------------|
| Break-even stop move at 1R | Standard risk management: once trade reaches 1R profit, move stop to breakeven. Most professional strategy testers implement this. Without it, backtest win rate and expectancy overstate risk-adjusted returns. | Medium | Requires tracking `strategy.position_avg_price`, `strategy.position_size`, computing 1R price, then calling `strategy.exit()` with updated stop |
| strategy.close() on session end (hard close at 16:00 ET) | The strategy document specifies "all positions flat by 16:00 ET." Without this, the backtest may hold positions overnight, significantly distorting P&L. | Medium | Replicate the `isRthOpen` close signal — add a hard close condition at the RTH close time |
| Input: initial capital, commission, slippage as editable inputs | Allows the trader to model different prop account tiers ($25k vs $50k) or different brokers (different commission structures) without editing code. | Low | Replace hardcoded values in strategy() call with `input.float()` or `input.int()` for commission and slippage |
| Max trades per day (3) filter | The strategy document limits to 3 trades per day. Without this filter, the backtest may show unrealistically high trade counts. | Medium | Requires `var int daily_trade_count = 0` with reset on `isNewTradingDay`; gate `strategy.entry()` on `daily_trade_count < 3` |
| Consecutive loss stop (2) filter | Strategy doc: stop trading after 2 consecutive losses. Without it, backtest drawdowns are understated. | Medium | Requires `var int consec_losses = 0`; increment on losing trade, reset on winning trade; gate entry on `consec_losses < 2` |
| Net profit and win rate visible in Strategy Tester | Built-in to TradingView's Strategy Tester — no work required. TradingView automatically shows these once `strategy.entry()` and `strategy.exit()` are called correctly. | None | Automatic |
| Trades table in comment block | Pine Script strategies cannot add custom metric tables beyond the built-in Strategy Tester panel. However, adding a `table.new()` with custom metrics (e.g., avg R-multiple per session type) gives insight not shown in the default panel. | High | Requires tracking per-trade R-multiple across bars — significant state management overhead. DEFER unless specifically needed. |

---

## Anti-Features

Features that would degrade quality, create false signals, or introduce architectural problems. Explicitly avoid.

### Signal Layer Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Repainting signals (drawing on non-confirmed bars) | A signal that appears mid-bar and then vanishes is worse than no signal — it trains the trader to ignore alerts. The v1.0 indicator gates ALL detection on `barstate.isconfirmed`; the signal layer must continue this discipline. | Gate `label.new()` and `alertcondition()` trigger conditions on `barstate.isconfirmed`. Never evaluate signal condition on open/forming bar. |
| alertcondition() firing every bar the condition is true | If the alert condition (`ssrConfStatus == "CONFIRMED"`) remains true for multiple bars, the alert fires repeatedly for the same setup. The trader receives 5 identical "BUY" pushes. | Use an edge-trigger: `ssrConfStatus == "CONFIRMED" and ssrConfStatus[1] != "CONFIRMED"`. Alert fires exactly once when status transitions to CONFIRMED. |
| Combining buy and sell into one alertcondition() | Some developers write `if buy_cond or sell_cond` and try to embed direction in the message. TradingView alert dialogs are wired per alertcondition() call. Mixing them makes it impossible to set different alert sounds or webhook targets for buys vs sells. | Separate alertcondition() for buy and sell, registered with distinct titles ("SSR Buy Signal", "SSR Sell Signal"). |
| Arrow on every confirmed bar (not just new signals) | A common bug: the signal condition is evaluated as a persistent state check rather than a one-shot transition. Result is an arrow drawn on every bar while the setup remains valid. | See edge-trigger pattern above. Same fix applies to both arrows and alerts. |
| Using plotshape() instead of label.new() for signal markers | plotshape() cannot carry text or be conditionally sized by confluence count. label.new() with yloc.belowbar/abovebar provides the same visual result with more flexibility. | label.new() for all signal markers. plotshape() only if label budget is tight. |
| Drawing signal arrows in a separate pane | Arrows on price chart = instant glanceable signal. A pane plot requires the trader to look at a second panel. | overlay=true in indicator() call (already set in v1.0); all signal drawings on price chart. |

### Strategy Layer Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| strategy() and indicator() in the same file | Pine Script does not allow both declarations in one script. The indicator() and strategy() are fundamentally different execution modes — different P&L panels, different compilation context, different runtime behavior. Attempting to merge them produces a compile error. | Two separate .pine files: `NQ_SSR_Indicator.pine` (existing) and `NQ_SSR_Strategy.pine` (new). PROJECT.md already calls this out as a key decision. |
| Referencing indicator() variables from the strategy() script | Pine Script scripts are independent; a strategy() script cannot read `var` variables from an indicator() script loaded on the same chart. This is a fundamental Pine isolation constraint. | Replicate all SSR detection logic inside the strategy() script. This means duplicating the sweep detection, BOS detection, zone scan, and confluence scoring. Accept the duplication — it is unavoidable in Pine. |
| Entry at exact signal candle close without slippage | Entering at the exact close of the signal candle is an optimistic assumption — in live trading, a market order on NQ fills several ticks off. Showing unrealistically good fills misleads the backtest quality assessment. | Declare `slippage` in strategy() call. Consider `strategy.entry()` with a limit order at `zoneMidpoint` rather than a market order at close — this more accurately models the actual entry method. |
| pyramiding > 0 | SSR trades one setup at a time. Pyramiding produces unrealistic compounding in the backtest. | `pyramiding=0` (already listed as table stakes). Do not override this for "extended" tests. |
| Omitting commission from strategy() | Zero-commission backtest for a futures prop account is unrealistic. NQ/MNQ has both exchange fees and broker commissions. A strategy that looks like 65% win rate at zero commission may be marginal at realistic commission. | Always declare commission. $2/contract round-trip per MNQ is a conservative but realistic figure for most prop firm + broker combinations. |
| Backtesting on a symbol other than NQ/MNQ | The SSR setup relies on NQ-specific session structures (PDH/PDL from CME RTH session, ET timezone, NQ volatility character). Running the strategy on SPY or BTC will produce nonsense results with the same logic. | Lock the strategy script to NQ1! / MNQ1!. Add a syminfo.ticker assertion or a visible warning label if the symbol is wrong. |
| Using lookahead_on in any request.security() call inside the strategy | Same repainting risk as in the indicator. Strategy backtests are even more susceptible — lookahead_on produces "perfect" backtest results that are impossible in live trading. | `lookahead=barmerge.lookahead_off` on every request.security() call. This is already established discipline in the indicator. |

---

## Feature Dependencies

```
[Indicator Signal Layer — additions to NQ_SSR_Indicator.pine]

ssrConfStatus == "CONFIRMED" (already set in Phase 5 confluence block)
  → buy/sell signal condition (new: edge-trigger on CONFIRMED transition)
  → alertcondition() for buy/sell (new: one per direction)
  → Signal arrow label (new: label.new() at signal bar)

zoneSweepDirection (already declared as var string)
  → Determines arrow direction: "BEARISH" sweep → buy arrow (bullish setup)
                                "BULLISH" sweep → sell arrow (bearish setup)

zoneMidpoint (already declared as var float)
  → Signal label text (entry reference price)
  → Strategy layer: limit order price

sweepExtremePrice (already set during sweep detection, cleared after BOS)
  → Signal label text (stop reference price)
  → Strategy layer: stop loss level
  [NOTE: sweepExtremePrice is cleared to na after BOS confirms (line ~910 in indicator).
   fibSweepExtreme is the preserved copy used for Fib calc. A separate var must preserve
   the sweep extreme for the signal label at the time the signal fires.]

confluenceCount (currently a LOCAL int inside the if-block at line ~1179)
  → Must be promoted to: var int ssrConfluenceCount = 0
  → Signal label text: "Conf: N"
  → Strategy layer: optional entry quality filter

inLondonNY, inNYOpen, inNYAfternoon, inPowerHour (already declared bools)
  → Signal session filter (new input: filterSignalsBySession)


[Strategy Layer — NQ_SSR_Strategy.pine (new file, independent logic)]

REPLICATED from indicator (no shared vars — separate Pine script):
  Sweep detection (SWEP-01/02/03/04)
    → Replicated sweepActive, sweepDirection, sweepExtremePrice
    → Replicated zoneSweepDirection, fibSweepExtreme

  BOS detection (Phase 3)
    → Replicated bosConfirmed, bosPrice, bosBar

  Zone scan — FVG + OB (Phase 4)
    → Replicated zoneActive, zoneHigh, zoneLow, zoneMidpoint

  Confluence scoring (Phase 5 / CONF-01/02/03/04)
    → Replicated confluenceCount, setupValid

  Session gates (from existing indicator)
    → Replicated inLondonNY, inNYOpen, inNYAfternoon, inPowerHour, inMiddayChop

STRATEGY-SPECIFIC (new, not in indicator):
  strategy.entry() at zoneMidpoint (limit order) or signal close (market order)
    → Depends on: setupValid, zoneSweepDirection, zoneMidpoint

  strategy.exit() with stop and take profit
    → stop = sweepExtremePrice ± 2 points (per strategy doc)
    → tp   = entry + 2 * (entry - stop)  ← 2R target

  Break-even at 1R (strategy.exit() update)
    → Depends on: strategy.position_avg_price, live close vs 1R price

  Hard close at RTH close (16:00 ET)
    → Depends on: replicated isRthOpen or dedicated close-time flag

  Daily trade count gate (max 3)
    → var int dailyTradeCount, reset on isNewTradingDay

  Consecutive loss gate (max 2)
    → var int consecLosses, updated via strategy.closedtrades built-ins
```

---

## MVP Recommendation

Prioritize in this order for v1.1:

**Signal layer (high priority — visual validation comes first):**

1. Buy/sell arrow labels (`label.new()` with `yloc.belowbar`/`yloc.abovebar`) — one-shot edge-trigger on `ssrConfStatus == "CONFIRMED"` transition
2. Signal toggle input — consistent with existing toggle pattern
3. alertcondition() for buy and alertcondition() for sell — separate, edge-triggered
4. Promote `confluenceCount` to `var int ssrConfluenceCount` — needed for label text; also useful for future phase-specific research
5. Alert message with structured data (ticker, price, zone, stop reference) — low effort, high value for journal integration

**Strategy layer (second, after signal layer is visually validated):**

6. `NQ_SSR_Strategy.pine` with replicated SSR detection logic — accept duplication as a Pine constraint
7. strategy() declaration: `initial_capital=50000`, `commission_type=cash_per_contract`, `commission_value=1.0`, `slippage=2`, `pyramiding=0`
8. Entry at `zoneMidpoint` via limit order; fallback to market at signal close if zone not reached within N bars
9. Stop at `sweepExtremePrice ± 2`; TP at 2R
10. Session filter (no entries in `inMiddayChop` or outside primary/secondary sessions)
11. Daily trade count gate (max 3) and consecutive loss gate (max 2) — matches strategy document limits

**Defer:**

- Break-even stop move at 1R — complexity vs value unclear until base backtest results are seen; add in v1.2 if win rate warrants
- Custom metrics table (table.new() in strategy) — the built-in Strategy Tester panel provides net profit, win rate, avg R without any custom code; custom table only if specific metrics are missing
- Trades table / per-session breakdown — post-validation analysis; defer until backtest shows where edge is strongest

---

## Complexity and Effort Notes

| Feature | Effort | Primary Complexity Driver |
|---------|--------|--------------------------|
| Signal arrows (label.new) | 1-2h | Edge-trigger pattern; arrow positioning |
| Signal toggle | 0.5h | Copy pattern from existing 8 toggles |
| alertcondition() x2 | 0.5h | Message format design; edge-trigger |
| Promote confluenceCount to var | 0.5h | Requires auditing all references to local confluenceCount in Phase 5 block |
| strategy() file scaffold | 2-3h | New file; strategy() vs indicator() API differences |
| SSR logic replication in strategy | 4-8h | Largest effort item: sweep + BOS + zone + confluence, all re-implemented |
| Entry/stop/TP wiring | 1-2h | strategy.entry() / strategy.exit() API; limit order mechanics |
| Session filter in strategy | 1h | Copy time() patterns from indicator |
| Daily/consecutive trade gates | 2-3h | State tracking across bars; closedtrades API lookup |
| Break-even at 1R | 2-4h | strategy.exit() mutation; live position tracking |

**Total estimated effort:** 14-25 hours depending on how faithfully the strategy logic replication is implemented and how much manual backtest validation is required.

---

## Ecosystem Notes

**TradingView Strategy Tester conventions for price action backtests (training data, MEDIUM confidence):**

- The standard approach for ICT/SMC backtests is to signal on confirmed bar close and enter at next bar open or at a limit at the zone midpoint. Market-at-close entries are the simplest to implement but introduce slight entry price optimism.
- Most public Pine Script ICT backtests use `strategy.entry("Long", strategy.long)` without limit orders for simplicity; the PROJECT.md explicitly specifies limit entry at zone midpoint, which is more complex but more accurate to how the trade is actually executed.
- The Strategy Tester's "Percent Profitable" and "Profit Factor" are the primary metrics prop traders watch. "Max Drawdown" relative to the $2,000 limit in PROJECT.md is the key risk metric.
- TradingView's built-in "Deep Backtesting" feature (where available) extends history further than default chart bars. For NQ intraday signals on 5M, default bar history may only cover ~3-6 months; "Deep Backtesting" extends to 2-3 years for a more statistically meaningful sample.

**Known comparable public strategies:**
- Public ICT/SMC strategy scripts on TradingView typically implement simplified entry logic (BOS entry, not zone re-entry) and do not implement the full 4-phase SSR sequence. The SSR sequential gate logic is the differentiating factor that makes this backtest more conservative (fewer signals) but higher quality per signal.

---

## Sources

- `NQ_SSR_Indicator.pine` — direct code audit (HIGH confidence — primary source; exact variable names verified)
- `.planning/PROJECT.md` — feature requirements for v1.1 (HIGH confidence — authoritative)
- `NQ_Strategy_ClaudeCode.md` — entry/stop/TP rules, session windows, daily limits (HIGH confidence — authoritative)
- `.planning/research/FEATURES.md` (v1.0 version, 2026-03-15) — baseline feature landscape (HIGH confidence for context)
- `.planning/research/PITFALLS.md` — repainting, edge-trigger, lookahead discipline (MEDIUM-HIGH confidence)
- Pine Script v6 strategy() API — training data through Aug 2025 (MEDIUM confidence — verify commission_type, slippage parameter names against current TradingView docs before implementing)
