# Phase 7: Signal Layer - Context

**Gathered:** 2026-03-22
**Status:** Ready for planning

<domain>
## Phase Boundary

Surface confirmed SSR setups as actionable buy/sell signals on the existing indicator. When all 4 SSR phases confirm (ssrConfStatus == "CONFIRMED"), fire one arrow+label per signal, and register two separately wirable alertcondition() calls. No new SSR detection logic — this phase draws and alerts on what Phase 5 already confirms.

</domain>

<decisions>
## Implementation Decisions

### Label style
- Buy signal: `label.style_label_up` — label box sits BELOW the bar with upward-pointing chevron (green)
- Sell signal: `label.style_label_down` — label box sits ABOVE the bar with downward-pointing chevron (red)
- One combined label per signal (arrow style + text in same label.new() call) — not separate arrow + text objects
- Label text format (SIGNAL-03 locked): `"SSR BUY | 19875.50 | Conf:2"` / `"SSR SELL | 19875.50 | Conf:2"`
- Price formatted to 2 decimal places: `str.tostring(price, "#.##")`
- Colors: hardcode green (`color.green`) for buy, red (`color.red`) for sell — no user color input (consistent with Phase 6 decision)

### Signal position offset
- Buy arrow y-position: `low - 0.5 * ta.atr(14)` (below the bar)
- Sell arrow y-position: `high + 0.5 * ta.atr(14)` (above the bar)
- ATR period: `ta.atr(14)` — already used in the codebase for volatility regime; reusing avoids extra computation
- 0.5x multiplier: close enough to link to the bar, far enough to clear sweep markers which sit AT the sweep wick

### Alert message format
- Full message (buy example): `"SSR Buy Signal | MNQH25 | 2026-03-22 09:47 | Mid:19875.50 | Stop:19842.75 | Conf:2"`
- Field separator: ` | ` (pipe-separated, consistent with on-chart label format)
- Timestamp: human-readable ET — `str.format_time(time, "yyyy-MM-dd HH:mm", "America/New_York")` (DST-safe, readable in push notifications)
- Stop reference: `fibSweepExtreme` raw value (the preserved sweep wick extreme, no buffer added — buffer is Phase 8's concern)
- Includes confluence count (Conf:N) — shows signal quality directly in notification without opening TradingView
- Alert title: `"SSR Buy Signal"` / `"SSR Sell Signal"` (the two separately wirable alertcondition() titles)

### showSignals toggle
- Placed in GRP_DETECT group (alongside sweep markers, BOS lines, FVG boxes, OB boxes) — no new group needed
- Toggle label: `"Signal Arrows"` — consistent naming style with existing toggles
- Toggle controls arrow/label visibility only; `alertcondition()` registrations are unconditional (fire regardless of toggle state)
- Variable name: `showSignals` (matches STATE.md decision)

### Drawing pool
- Separate `signalLabelPool` array, cap=20 — NOT shared with `labelPool`
- Sharing labelPool would cause FIFO eviction of sweep/BOS labels (STATE.md decision)
- Signal labels pushed to `signalLabelPool` with same FIFO cleanup pattern as other pools

### confluenceCount promotion
- `int confluenceCount = 0` (currently local inside `if zoneActive`) → promoted to `var int ssrConfluenceCount = 0` at script scope
- Enables access to confluence count outside the bosConfirmed block for use in signal label text
- All `confluenceCount +=` references inside the if zoneActive block updated to `ssrConfluenceCount +=`
- Reset: `ssrConfluenceCount := 0` at the top of the `if zoneActive` block (replaces the local declaration)

### Exactly-once firing guarantee
- Signal label creation placed INSIDE the `if barstate.isconfirmed and bosConfirmed` block, after `ssrConfStatus` is set
- `bosConfirmed := false` resets at the end of this block (already in code) — naturally ensures signal fires on exactly the one confirmation bar
- No additional `signalFired` flag needed; the existing bosConfirmed gate provides the single-fire guarantee

### Claude's Discretion
- Exact Pine Script variable name for the signal label pool (e.g., `signalLabelPool`)
- Whether `signalLabelPool` declaration belongs in the drawing pool section (near `labelPool`, `linePool`, `boxPool`) or near the Phase 7 signal state block
- Exact placement of `var int ssrConfluenceCount` declaration relative to other SSR state vars

</decisions>

<code_context>
## Existing Code Insights

### Reusable Assets
- `zoneMidpoint` (var float): persistent, available at signal-fire point — use directly in label text and alert message
- `fibSweepExtreme` (var float): persistent sweep wick preserved before reset — use as stop reference in alert
- `zoneSweepDirection` (var string): "BULLISH" or "BEARISH" — determines buy vs sell signal type
- `ssrConfStatus` (var string): "CONFIRMED" when all 4 phases pass — the trigger condition
- `labelPool`: existing FIFO pool pattern to replicate for `signalLabelPool`
- `ta.atr(14)`: already computed in codebase — reuse for offset, no new ATR call needed
- `showSweeps`, `showBOS`, `showFVG`, `showOB`: existing toggle pattern to replicate for `showSignals`

### Established Patterns
- Drawing pool: `var array<label> pool = array.new<label>(0)` + `array.push(pool, obj)` + FIFO cap check
- Toggle gate: `if showXxx and someCondition then label.new(...)`
- Color convention (Phase 6 locked): `color.green` = bullish, `color.red` = bearish
- Label creation inside `if barstate.isconfirmed` block

### Integration Points
- Signal label creation: INSIDE `if barstate.isconfirmed and bosConfirmed`, after `ssrConfStatus := setupValid ? "CONFIRMED" : "INVALID"`, before `bosConfirmed := false`
- `alertcondition()` calls: at SCRIPT SCOPE (top level, outside any if blocks) — Pine Script requirement
- `var int ssrConfluenceCount`: declare in SSR STATE block (near `ssrSweepStatus`, `ssrBosStatus`, etc.)
- `showSignals` input: declare in GRP_DETECT input group, after the 4 existing Detection toggles

</code_context>

<specifics>
## Specific Ideas

- Alert format example (buy): `"SSR Buy Signal | MNQH25 | 2026-03-22 09:47 | Mid:19875.50 | Stop:19842.75 | Conf:2"`
- Alert format example (sell): `"SSR Sell Signal | MNQH25 | 2026-03-22 09:47 | Mid:19875.50 | Stop:19842.75 | Conf:1"`
- On-chart label text: `"SSR BUY | " + str.tostring(zoneMidpoint, "#.##") + " | Conf:" + str.tostring(ssrConfluenceCount)`
- The two alertcondition() titles must be exactly `"SSR Buy Signal"` and `"SSR Sell Signal"` — these appear in TradingView's alert dialog as the wirable condition names

</specifics>

<deferred>
## Deferred Ideas

None — discussion stayed within phase scope.

</deferred>

---

*Phase: 07-signal-layer*
*Context gathered: 2026-03-22*
