# Phase 4: Zone Detection - Research

**Researched:** 2026-03-16
**Domain:** Pine Script v6 — FVG detection, Order Block detection, box.new() drawing, state machine integration after BOS
**Confidence:** HIGH

---

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

**FVG vs OB — when both exist**
- Draw BOTH boxes when both are found in the sweep-to-BOS range — gives full zone stack for the trader
- Each box is labeled: "FVG" or "OB" as text inside/above the box
- Visual style: semi-transparent fill (green for bullish, red for bearish), solid border, dashed midpoint line through center
- No price label on the midpoint line — the FVG/OB text label inside the box is sufficient identification

**Multiple zones in range**
- All FVGs in the sweep-to-BOS range get drawn (typically 1-2 on NQ 5M)
- Only one OB per setup: the last opposing-color candle before BOS (strategy definition is singular)
- Old zone boxes stay on chart when a new setup forms — no active-zone vs historical differentiation (FIFO eviction only)
- Drawing pool: use the 200-slot `boxPool` already reserved; default FIFO eviction when full

**Zone box geometry**
- Box spans from sweep candle bar (left edge) to BOS candle bar (right edge) — fixed width at formation
- No right extension beyond BOS candle bar
- No price labels on box edges — visual marker only

**Invalidation feedback**
- When no FVG or OB is found: gray out the sweep marker using the same mute-color pattern established in Phase 3
- BOS line and arrow drawn by Phase 3 remain on chart unchanged — Phase 4 does not remove Phase 3 drawings
- State machine resets immediately after invalidation — no cooldown, new sweeps can start fresh right away
- All zone boxes look the same regardless of state (no "active zone" visual distinction)

### Claude's Discretion
- Exact opacity value for the semi-transparent box fill (in range of 70-85% transparency)
- Whether "FVG"/"OB" label sits inside the box or as a small label above the box top edge
- Gray-out color value for sweep marker on zone invalidation (should match Phase 3 timeout gray)
- Exact `boxPool` FIFO cap values within the established 200-object budget

### Deferred Ideas (OUT OF SCOPE)
None — discussion stayed within phase scope.
</user_constraints>

---

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|-----------------|
| ZONE-01 | Fair Value Gaps (FVGs) detected between sweep candle and BOS candle — 3-candle pattern where candle 1 and candle 3 wicks don't overlap | FVG algorithm: scan bars from `zoneSearchFromBar` to `bosBar`; check `low[i] > high[i+2]` (bullish) or `high[i] < low[i+2]` (bearish); all candles confirmed by construction since scan happens only after BOS fires |
| ZONE-02 | FVG zones drawn as shaded boxes, color-coded by direction, with midpoint line | `box.new(left, top, right, bottom, bgcolor=color.new(..., 80), border_color=..., text="FVG")` + `line.new` for dashed midpoint; pushed to `boxPool` / `linePool` with FIFO eviction |
| ZONE-03 | Order Blocks (OBs) detected — last opposing-color candle before BOS | Walk backward from `bosBar - 1` to `zoneSearchFromBar`; first candle whose body direction opposes the BOS direction is the OB; one OB per setup |
| ZONE-04 | OB zones drawn as highlighted boxes with midpoint entry reference line | Same `box.new` / `line.new` pattern as FVG; text="OB"; same pool and FIFO eviction |
| ZONE-05 | If no FVG or OB is found, setup is invalidated (breaker blocks deferred to v2) | If fvgCount == 0 and obFound == false after scan: call `grayOutSweepLabel()`, reset zone state vars to na/false, state machine returns to idle immediately |
</phase_requirements>

---

## Summary

Phase 4 adds the zone detection layer: after `bosConfirmed` fires, the script scans the candles between the sweep bar and the BOS bar for Fair Value Gaps (3-candle gap patterns) and an Order Block (last opposing-color candle before BOS). Each found zone is drawn as a semi-transparent box with a dashed midpoint line. If neither zone type exists, the setup is invalidated with a gray-out and the state machine resets.

The central implementation challenge is a **state preservation problem**: Phase 3 clears `sweepCandleBar` and `sweepDirection` in the same `bosFired` block that sets `bosConfirmed = true`. Since Pine Script executes sequentially within a bar, Phase 4 code runs after the BOS block on the same bar — those variables are already `na` when Phase 4 reads them. The solution is to add two new `var` variables (`zoneSearchFromBar`, `zoneSweepDirection`) that Phase 3 sets from `sweepCandleBar` / `sweepDirection` immediately before clearing them. Phase 4 then reads these preserved copies.

The scan algorithm itself is a backward-looking historical loop over confirmed closed bars, using `high[]` and `low[]` offset references — all data is already committed when the scan runs on the BOS bar, so there is no repainting risk. `box.new()` in Pine Script v6 accepts a `text` parameter directly, so FVG/OB labels can sit inside the box without consuming a separate label pool slot.

**Primary recommendation:** Add `var int zoneSearchFromBar` and `var string zoneSweepDirection` to the BOS block in Phase 3. These are set from sweep vars before those vars are cleared, giving Phase 4 stable inputs. Then scan backward from `bosBar - 1` to `zoneSearchFromBar` for FVG patterns, and scan the same range backward for the OB.

---

## Standard Stack

### Core
| Built-in | Version | Purpose | Why Standard |
|----------|---------|---------|--------------|
| `box.new(left, top, right, bottom, ...)` | Pine v6 built-in | Draw FVG and OB zone boxes | Official built-in; supports inline `text`, `bgcolor`, `border_color`, `border_style`; no additional dependencies |
| `line.new(x1, y1, x2, y2, style=line.style_dashed)` | Pine v6 built-in | Draw midpoint dashed line through zone box | Existing `linePool` pattern; `line.style_dashed` gives the dashed appearance specified in CONTEXT.md |
| `color.new(baseColor, transparency)` | Pine v6 built-in | Semi-transparent box fill | Standard for transparent fills; transparency 0=opaque, 100=invisible; target range 70-85 per CONTEXT.md |
| `barstate.isconfirmed` | Pine v6 built-in | Gate all zone state changes | MANDATORY per project — all detection and drawing inside this guard |
| `high[]` / `low[]` / `close[]` / `open[]` offsets | Pine v6 built-in | Historical bar access for FVG/OB scan | Array-style offset is the standard Pine pattern for looking back at closed bars |

### Supporting
| Built-in | Version | Purpose | When to Use |
|----------|---------|---------|-------------|
| `math.avg(a, b)` | Pine v6 built-in | Compute midpoint price for zone midpoint line | Use instead of `(a + b) / 2` for clarity |
| `array.push` / `array.shift` / `array.size` | Pine v6 built-in | FIFO pool management | Same pattern as `linePool` and `labelPool` — already established in codebase |
| `box.delete()` | Pine v6 built-in | Evict oldest box from FIFO pool | Called when `array.size(boxPool) > MAX_BOX_OBJECTS` |
| `line.delete()` | Pine v6 built-in | Evict oldest midpoint line from linePool | Midpoint lines share `linePool` with BOS lines; budget must account for this |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `box.new(..., text="FVG")` inline text | Separate `label.new()` on box | Inline text costs zero label budget; separate label more flexible but wastes a slot |
| `line.new` for midpoint | `box.new` with 1-pixel height at midpoint | Second tiny box is harder to maintain; line is cleaner and uses established `linePool` pattern |
| Backward scan loop for OB | Forward scan storing last opposing candle | Forward scan requires remembering state through multiple bars; backward scan finds the answer immediately on the BOS bar |

**Installation:** No new packages — all functionality is Pine Script v6 built-ins.

---

## Architecture Patterns

### Recommended Project Structure Addition

```
// ── ZONE DETECTION STATE ───────────────────────────────────────────────────────
// vars: zoneSearchFromBar (preserved sweep bar), zoneSweepDirection (preserved direction)
//       zoneActive, zoneType, zoneHigh, zoneLow, zoneMidpoint  ← exposed for Phase 5

// ── ZONE SCAN (runs on bosConfirmed bar) ──────────────────────────────────────
// if bosConfirmed and barstate.isconfirmed:
//   1. Scan zoneSearchFromBar..bosBar-1 for FVGs
//   2. Scan same range backward for OB
//   3. If any found: draw boxes + midpoint lines, set zone state vars
//   4. If none: grayOutSweepLabel(), reset state

// ── ZONE DRAWINGS ─────────────────────────────────────────────────────────────
// FVG/OB boxes → boxPool (FIFO, MAX_BOX_OBJECTS = 200)
// Midpoint lines → linePool (shared with BOS lines; budget must accommodate)
```

### Pattern 1: State Preservation — zoneSearchFromBar and zoneSweepDirection

**What:** Two new `var` variables set by Phase 3 BOS block from sweep vars BEFORE they are cleared.

**When to use:** Required — without these, Phase 4 has no sweep bar or direction data on the BOS bar.

**Why this is necessary (confirmed from code):** Looking at the actual Phase 3 code (NQ_SSR_Indicator.pine lines 856-864), the `bosFired` block sets `bosConfirmed := true` at line 809/815, then immediately sets `sweepCandleBar := na` and `sweepDirection := na` at lines 861-862. Pine Script executes sequentially — the Phase 4 section runs after this entire block on the same bar. `sweepCandleBar` and `sweepDirection` are already `na` when Phase 4 reads them.

**Example:**
```pine
// Source: required fix based on actual Phase 3 code inspection
// In Phase 3 BOS block, BEFORE sweepCandleBar and sweepDirection are cleared:

var int    zoneSearchFromBar = na   // preserved sweep bar for Phase 4 scan left edge
var string zoneSweepDirection = na  // preserved sweep direction for Phase 4 zone type

if bosFired
    // Preserve sweep context for Phase 4 BEFORE clearing sweep vars
    zoneSearchFromBar  := sweepCandleBar   // capture before := na below
    zoneSweepDirection := sweepDirection   // capture before := na below

    // ... existing BOS drawings ...

    // Advance state machine: reset sweep vars (existing code)
    sweepActive       := false
    sweepDirection    := na   // already captured above
    sweepExtremePrice := na
    sweepCandleBar    := na   // already captured above
    sweepTimeMs       := na
```

**Confidence:** HIGH — this fix is definitively required by the existing code structure.

### Pattern 2: FVG Detection — Backward Historical Scan

**What:** Scan confirmed closed bars between `zoneSearchFromBar` and `bosBar` for 3-candle FVG patterns.

**When to use:** On the bar where `bosConfirmed == true`, inside `barstate.isconfirmed`.

**FVG Definition:**
- **Bullish FVG** (forms during upward move): `low[i] > high[i+2]` — candle 3's low is above candle 1's high; the gap between them is the zone (zone top = `low[i]`, zone bottom = `high[i+2]`). This matches bullish momentum, so occurs during a `zoneSweepDirection == "BEARISH"` setup (swept highs, expecting bullish BOS).
- **Bearish FVG** (forms during downward move): `high[i] < low[i+2]` — candle 3's high is below candle 1's low; zone top = `low[i+2]`, zone bottom = `high[i]`. Occurs during `zoneSweepDirection == "BULLISH"` setup.

**Example:**
```pine
// Source: standard FVG 3-candle pattern (MEDIUM confidence — industry standard, verified across multiple sources)
// Runs on bosConfirmed bar, scanning historical bars from zoneSearchFromBar to bosBar

if bosConfirmed and barstate.isconfirmed and not na(zoneSearchFromBar)
    int scanFrom = zoneSearchFromBar
    int scanTo   = bosBar  // inclusive right edge
    int rangeLen = scanTo - scanFrom

    // Bullish FVG scan (bearish sweep setup → bullish BOS → look for bullish FVGs)
    if zoneSweepDirection == "BEARISH"
        for i = 0 to rangeLen - 2  // need at least 3 candles (i, i-1, i-2)
            int offset = scanTo - i  // bar offset from current bar
            // candle[offset] = candle i, candle[offset+1] = candle i-1, candle[offset+2] = candle i-2
            // Bullish FVG: low of candle[offset] > high of candle[offset+2]
            if low[offset] > high[offset + 2]
                float fvgTop    = low[offset]
                float fvgBottom = high[offset + 2]
                float fvgMid    = math.avg(fvgTop, fvgBottom)
                // Draw FVG box ...
```

**Candle indexing note:** Pine Script bar offsets count backward from the current bar. `high[0]` = current bar, `high[1]` = 1 bar ago, `high[N]` = N bars ago. When scanning from `bosBar` (the current bar), offset = `bosBar - targetBarIndex`.

**Confidence:** HIGH for the 3-candle gap condition (`low[i] > high[i+2]`); MEDIUM for exact offset arithmetic (requires careful verification during implementation).

### Pattern 3: Order Block Detection — Last Opposing Candle Before BOS

**What:** Walk backward from `bosBar - 1` to `zoneSearchFromBar` and find the first candle whose body direction opposes the BOS direction.

**Body direction:** Bullish candle = `close > open`. Bearish candle = `close < open`. Doji (`close == open`) is ignored (skip and continue backward).

**Opposing candle rule:**
- BOS is bullish (bearish sweep setup) → look for last **bearish** candle in range (a candle that moved down before the explosive up move)
- BOS is bearish (bullish sweep setup) → look for last **bullish** candle in range

**When to use:** Same bar as FVG scan — both run on `bosConfirmed` bar.

**Example:**
```pine
// Source: standard OB definition (last opposing candle before BOS)
// Runs alongside FVG scan on bosConfirmed bar

var float obTop    = na
var float obBottom = na
var bool  obFound  = false

if bosConfirmed and barstate.isconfirmed and not na(zoneSearchFromBar)
    int scanTo   = bosBar
    int rangeLen = scanTo - zoneSearchFromBar

    obFound = false

    // For bullish BOS (bearish sweep): find last bearish candle before BOS
    if zoneSweepDirection == "BEARISH"
        for i = 1 to rangeLen  // start 1 bar before BOS bar, walk backward
            int offset = i     // offset from current (BOS) bar
            if not obFound
                bool isBearishCandle = close[offset] < open[offset]
                if isBearishCandle
                    obTop    := high[offset]
                    obBottom := low[offset]
                    obFound  := true
                    break
```

**Note on `break` in Pine Script v6:** Pine Script v6 supports `break` inside `for` loops. This is the correct way to exit the loop early once the OB is found.

### Pattern 4: box.new() Zone Box Drawing

**What:** Draw FVG and OB zones as semi-transparent boxes with inline text labels.

**When to use:** After FVG / OB detection, on the same `bosConfirmed` bar.

**Example:**
```pine
// Source: Pine Script v6 official docs — lines-and-boxes
// box.new signature (overload 2): box.new(left, top, right, bottom, border_color, border_width,
//   border_style, extend, xloc, bgcolor, text, text_size, text_color, text_halign, text_valign, ...)

// Bullish FVG box:
box fvgBox = box.new(
    left         = bar_index - (bosBar - fvgBarIndex),  // absolute bar index of FVG candle 1
    top          = fvgTop,
    right        = bosBar,                               // locked at BOS bar (no extend)
    bottom       = fvgBottom,
    border_color = color.green,
    border_width = 1,
    border_style = line.style_solid,
    extend       = extend.none,     // CRITICAL: no right extension per CONTEXT.md
    xloc         = xloc.bar_index,
    bgcolor      = color.new(color.green, 80),   // 80% transparent = subtle fill
    text         = "FVG",
    text_size    = size.small,
    text_color   = color.white,
    text_halign  = text.align_center,
    text_valign  = text.align_center
)
array.push(boxPool, fvgBox)
if array.size(boxPool) > MAX_BOX_OBJECTS
    box.delete(array.shift(boxPool))
```

**OB box:** Same pattern with `text = "OB"` and matching direction color.

**Transparency recommendation (Claude's Discretion):** Use `color.new(color.green, 80)` / `color.new(color.red, 80)` for box fill. Transparency 80 (80% transparent) is in the 70-85% range specified in CONTEXT.md, leaves boxes visible but subtle, and matches the visual weight of Phase 1 session background shading (`bgcolor` alpha ~88). The border at full opacity (`color.green` / `color.red`) provides the crisp outer frame.

**Label placement recommendation (Claude's Discretion):** Place text inside the box (`text_valign = text.align_center`, `text_halign = text.align_center`). This is simpler — no separate label object needed, zero label pool cost, and visually cleaner. The `box.new` `text` parameter handles this natively in Pine Script v6.

### Pattern 5: Midpoint Line Drawing

**What:** Draw a dashed horizontal line through the vertical center of each zone box.

**When to use:** Immediately after drawing each zone box.

**Example:**
```pine
// Source: established linePool pattern (Phase 1/3) + line.style_dashed
float midpointPrice = math.avg(zoneTop, zoneBottom)

line midLine = line.new(
    x1    = zoneLeftBar,    // same left bar as the box
    y1    = midpointPrice,
    x2    = bosBar,         // same right bar as the box
    y2    = midpointPrice,
    xloc  = xloc.bar_index,
    style = line.style_dashed,
    color = color.white,    // white dashed line visible against colored fill
    width = 1
)
array.push(linePool, midLine)
if array.size(linePool) > MAX_ZONE_LINES     // separate cap or shared with BOS lines
    line.delete(array.shift(linePool))
```

**Pool budget note:** Midpoint lines share `linePool` with BOS lines and reference level lines. Current `MAX_LEVEL_LINES = 30`, `MAX_BOS_LINES = 20` (separate cap). Phase 4 adds approximately 2-4 midpoint lines per setup (1-2 FVGs + 1 OB). Raise `MAX_ZONE_LINES` to 15-20 or track zone midpoint lines in a separate `var int` cap constant. Total line budget: 30 + 20 + 20 = 70 of 500 — well within limits.

### Pattern 6: Invalidation on No Zone Found

**What:** When neither FVG nor OB is found, gray out the sweep label and reset state immediately.

**When to use:** After completing both FVG and OB scans on `bosConfirmed` bar, if both returned nothing.

**Example:**
```pine
// Source: established grayOutSweepLabel() pattern from Phase 3
if bosConfirmed and barstate.isconfirmed
    bool anyZoneFound = (fvgCount > 0) or obFound

    if not anyZoneFound
        // ZONE-05: no zone → invalidate setup
        grayOutSweepLabel()   // same Phase 3 gray-out pattern
        // Reset zone state
        zoneActive    := false
        zoneType      := "NONE"
        zoneHigh      := na
        zoneLow       := na
        zoneMidpoint  := na
        // Reset search state
        zoneSearchFromBar  := na
        zoneSweepDirection := na
    else
        // Set zone state for Phase 5 consumption
        zoneActive   := true
        // zoneType, zoneHigh, zoneLow, zoneMidpoint set during scan
```

**Gray-out color (Claude's Discretion):** Reuse the same gray-out call as Phase 3 timeout: `color.new(color.gray, 50)` for label background, `color.new(color.gray, 30)` for text. This is the `grayOutSweepLabel()` helper already established — Phase 4 simply calls the same function. The visual treatment is identical intentionally per CONTEXT.md specifics section.

### Anti-Patterns to Avoid

- **Reading `sweepCandleBar` or `sweepDirection` in Phase 4 directly:** These are `na` by the time Phase 4 runs on the BOS bar. Must use the preserved `zoneSearchFromBar` / `zoneSweepDirection` variables set earlier in the BOS block.
- **Using `extend.right` on zone boxes:** CONTEXT.md explicitly locks boxes to no right extension beyond BOS bar. Use `extend = extend.none`.
- **Scanning forward from `zoneSearchFromBar`:** Forward scanning requires tracking state across multiple bars. Run the full scan on the single `bosConfirmed` bar using offset arithmetic — all historical bars are already confirmed.
- **Running zone scan on every bar while `bosConfirmed` is true:** `bosConfirmed` is a single-bar pulse (resets at next sweep cycle start). Gate the scan strictly on `bosConfirmed and barstate.isconfirmed` — it fires exactly once per setup.
- **Mixing FVG and OB boxes in the same `boxPool` push sequence without accounting for double-count:** Each FVG and the OB each consume one `boxPool` slot. With MAX_BOX_OBJECTS = 200 and ~3 boxes per setup, approximately 66 historical setups can be visible before FIFO eviction begins. This is acceptable.
- **Using `bar_index` directly as left edge instead of the actual historical bar index:** On the `bosConfirmed` bar, `bar_index` is the current bar (= `bosBar`). The left edge for boxes must be computed as `bar_index - (bosBar - zoneSearchFromBar)` or passed as the absolute index. Use `xloc.bar_index` and provide the absolute bar index values.

---

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Zone box drawing | Custom rectangle from multiple lines | `box.new()` with `text` param | Native box supports inline labels, fill, border style; no label pool cost; single object |
| Inline zone label | Separate `label.new()` on box top/center | `box.new(..., text="FVG")` | Zero extra drawing budget; `text_halign`/`text_valign` handle placement |
| Historical bar access for scan | `request.security()` or custom arrays | `high[]` / `low[]` bar offsets | Offset notation is the standard Pine method; all data already in memory; no extra calls |
| FVG zone midpoint | Custom midpoint algorithm | `math.avg(top, bottom)` | One line; correct; readable |

**Key insight:** Pine Script's `box.new()` with the `text` parameter eliminates the need for a separate label for zone identification. This is a v5/v6 feature that avoids consuming label pool budget for zone labels.

---

## Common Pitfalls

### Pitfall 1: sweepCandleBar and sweepDirection Are na on the BOS Bar

**What goes wrong:** Phase 4 reads `na` for both sweep context variables because Phase 3's `bosFired` block clears them before Phase 4's code section runs.

**Why it happens:** Pine Script executes code blocks sequentially. The BOS detection block (which clears sweep vars) runs before the zone detection block (which needs those vars) in the same bar's execution cycle.

**How to avoid:** Add `var int zoneSearchFromBar` and `var string zoneSweepDirection` to Phase 3. Assign them from `sweepCandleBar` and `sweepDirection` inside the `bosFired` block, immediately before those vars are cleared. Phase 4 reads the preserved copies.

**Warning signs:** Zone scan range is `na` to `na`; no zones ever detected; or Pine runtime error on `na` used in arithmetic.

### Pitfall 2: Bar Index Offset Arithmetic for Historical Scan

**What goes wrong:** When scanning with a `for` loop on the `bosConfirmed` bar, the offset `i` must map correctly to historical bars. Using `bar_index - i` as the absolute bar index is wrong if `bar_index` has advanced past `bosBar`.

**Why it happens:** On the `bosConfirmed` bar, `bar_index == bosBar`. The relationship holds on that single bar. But the scan references bars at `high[offset]` where `offset = bosBar - targetBar`. Since the scan runs exactly on the BOS bar, `bar_index - offset` gives the correct absolute bar index for box coordinates.

**How to avoid:** Run the scan only on the `bosConfirmed` bar. The formula `absoluteBarIndex = bar_index - offset` is correct on that bar. Store the absolute left bar index (`fvgLeftBar = bar_index - offset`) before drawing the box.

**Warning signs:** FVG boxes drawn at wrong horizontal positions on chart; boxes misaligned from the candles they represent.

### Pitfall 3: FVG Scan Candle Indexing — Which Candle Is Candle 1

**What goes wrong:** Confusion about which candle is [1], [2], [3] in a 3-candle FVG when scanning backward with Pine offsets.

**Why it happens:** In the FVG definition, "candle 1" is the first (oldest) of the three, "candle 3" is the last (newest). In Pine offsets, larger numbers are older. So in a backward scan at offset `i` from `bosBar`:
- Candle 3 (newest of the three) = `high[i]`, `low[i]`
- Candle 2 (middle) = `high[i+1]`, `low[i+1]`
- Candle 1 (oldest) = `high[i+2]`, `low[i+2]`

**Bullish FVG condition:** `low[i] > high[i+2]` — newest candle's low is above oldest candle's high.
**Bearish FVG condition:** `high[i] < low[i+2]` — newest candle's high is below oldest candle's low.

**How to avoid:** Document this orientation explicitly in code comments. The FVG zone is the gap: for bullish, `top = low[i]`, `bottom = high[i+2]`.

**Warning signs:** FVG boxes drawn where there is clearly no gap, or missed where a visible gap exists.

### Pitfall 4: Drawing Budget for Midpoint Lines

**What goes wrong:** Midpoint lines are pushed into `linePool` which also holds BOS lines and reference level lines. Without raising the line pool cap, zone midpoint lines evict BOS or key level lines.

**Why it happens:** The shared `linePool` has a single `MAX_LEVEL_LINES` cap (currently 30). Each setup adds 2-4 midpoint lines; over time they dominate the pool.

**How to avoid:** Add a separate `MAX_ZONE_LINES` constant (recommend 20) for zone midpoint lines, OR raise `MAX_LEVEL_LINES` from 30 to 50. Given only 70 lines total out of 500 budget, there is headroom to raise. Recommend introducing `var int MAX_ZONE_LINES = 20` as a named constant, using the same `linePool` but tracking against this separate cap.

**Warning signs:** PDH/PDL reference lines disappearing during sessions with multiple setups.

### Pitfall 5: extend.none on Boxes — Historical Display Stability

**What goes wrong:** If `extend.right` is used on boxes, they grow rightward as time advances and visually interfere with current price action. ZONE-04 and success criterion 4 require that zone boxes are stable and tied to confirmed candle data.

**Why it happens:** Forgetting to set `extend = extend.none`; this defaults to `extend.none` in some Pine versions but explicitly setting it is safer.

**How to avoid:** Always pass `extend = extend.none` explicitly. The box should span exactly from `zoneSearchFromBar` (left) to `bosBar` (right) with no extension.

**Warning signs:** Zone box right edge moves as new bars form; box appears to extend beyond the BOS candle.

### Pitfall 6: Phase 5 Downstream Variables Must Be Set on zone-found AND zone-not-found Bars

**What goes wrong:** If `zoneActive`, `zoneHigh`, `zoneLow`, `zoneMidpoint` are only set when a zone is found and never reset on invalidation, Phase 5 reads stale values from the previous setup.

**Why it happens:** Omitting the reset branch in the no-zone-found path.

**How to avoid:** In both branches (zone found and zone not found), explicitly set all Phase 5 state variables. On invalidation: `zoneActive := false`, `zoneType := "NONE"`, `zoneHigh := na`, `zoneLow := na`, `zoneMidpoint := na`.

**Warning signs:** Phase 5 confluence scoring fires on a setup that was invalidated.

---

## Code Examples

Verified patterns from official sources and project conventions:

### box.new() with Inline Text (Bullish FVG)
```pine
// Source: Pine Script v6 official docs — visuals/lines-and-boxes
// https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/
box fvgBox = box.new(
    left         = fvgLeftBar,           // absolute bar index of the 3-candle pattern start
    top          = fvgTop,               // low[i] for bullish FVG
    right        = bosBar,               // BOS bar — fixed right edge per CONTEXT.md
    bottom       = fvgBottom,            // high[i+2] for bullish FVG
    border_color = color.green,
    border_width = 1,
    border_style = line.style_solid,
    extend       = extend.none,          // CRITICAL: no right extension
    xloc         = xloc.bar_index,
    bgcolor      = color.new(color.green, 80),
    text         = "FVG",
    text_size    = size.small,
    text_color   = color.white,
    text_halign  = text.align_center,
    text_valign  = text.align_center
)
array.push(boxPool, fvgBox)
if array.size(boxPool) > MAX_BOX_OBJECTS
    box.delete(array.shift(boxPool))
```

### FIFO Pool Pattern for boxPool
```pine
// Source: established project pattern (Phase 1 linePool / labelPool)
// Identical structure — just uses box.delete() instead of line.delete()
array.push(boxPool, newBox)
if array.size(boxPool) > MAX_BOX_OBJECTS
    box.delete(array.shift(boxPool))
```

### color.new() Transparency Reference
```pine
// Source: Pine Script v6 official docs — visuals/colors
// Second parameter: 0 = fully opaque, 100 = fully invisible
// 80 = 80% transparent (subtle fill, border still crisp)
color bullishFill  = color.new(color.green, 80)   // for FVG/OB in bullish setup
color bearishFill  = color.new(color.red,   80)   // for FVG/OB in bearish setup
```

### Midpoint Dashed Line
```pine
// Source: established linePool pattern (Phase 1/3) + line.style_dashed
line midLine = line.new(
    x1    = fvgLeftBar,
    y1    = math.avg(fvgTop, fvgBottom),
    x2    = bosBar,
    y2    = math.avg(fvgTop, fvgBottom),
    xloc  = xloc.bar_index,
    style = line.style_dashed,
    color = color.white,
    width = 1
)
array.push(linePool, midLine)
if array.size(linePool) > MAX_ZONE_LINES
    line.delete(array.shift(linePool))
```

### Phase 5 Downstream Variable Declarations
```pine
// Source: CONTEXT.md Integration Points — Phase 4 exposes for Phase 5
var bool   zoneActive    = false   // true when a valid zone was found for current setup
var string zoneType      = "NONE"  // "FVG", "OB", "FVG+OB", or "NONE"
var float  zoneHigh      = na      // highest top among found zones (Phase 5 range check)
var float  zoneLow       = na      // lowest bottom among found zones
var float  zoneMidpoint  = na      // midpoint of primary zone (Phase 5 VWAP proximity check)
```

### FVG Scan Loop (Bullish Setup — Bearish Sweep Direction)
```pine
// Scan backward from bosBar to zoneSearchFromBar for bullish FVGs
// On bosConfirmed bar: bar_index == bosBar
int rangeLen  = bosBar - zoneSearchFromBar
int fvgCount  = 0

for i = 0 to rangeLen - 2   // need 3 candles: candle at i, i+1, i+2
    // At offset i: newest candle of the 3-candle FVG group
    // i=0 means BOS candle itself; use i=1 or more to be strictly before BOS
    bool bullishFvg = low[i] > high[i + 2]
    if bullishFvg
        int   fvgLeftBar = bar_index - (i + 2)   // oldest candle of the FVG group
        float fvgTop     = low[i]
        float fvgBottom  = high[i + 2]
        // ... draw box and midpoint line
        fvgCount += 1
```

---

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Separate label.new() for zone text | Inline `text` param in `box.new()` | Pine v5/v6 | Zero extra label budget; simpler code |
| `extend.right` on all boxes | `extend.none` per zone box geometry | Architectural decision | Boxes stable; don't grow with time |
| Scanning in real-time across multiple bars | Single-bar backward scan on confirmed BOS bar | Project design | No cross-bar state tracking for scan; no repainting risk |

**Deprecated/outdated:**
- `box.new()` without `text` parameter (Pine v4 era): Required separate `label.new()` calls for box annotations. Pine v5+ supports inline text — use that.

---

## Open Questions

1. **Scan range: include BOS bar candle in FVG scan?**
   - What we know: The BOS bar is the candle that closed beyond the swing point. It is part of the impulse. Including it as candle 3 of a 3-candle FVG is theoretically valid.
   - What's unclear: Whether the strategy intends "between sweep and BOS" to be exclusive (scanFrom+1 to bosBar-1) or inclusive (scanFrom to bosBar).
   - Recommendation: Include both endpoints (scanFrom to bosBar inclusive) for the most complete scan. The FVG's right edge box will be capped at bosBar regardless, so it doesn't matter visually which candle triggers the FVG detection.

2. **zoneType when both FVG and OB are found**
   - What we know: CONTEXT.md says draw both; Phase 5 needs `zoneType`.
   - What's unclear: Should `zoneType` be "FVG+OB", or should Phase 4 expose separate `fvgActive` and `obActive` booleans?
   - Recommendation: Set `zoneType = "FVG+OB"` when both found; expose additionally `var bool fvgActive` and `var bool obActive` as separate booleans for Phase 5 granularity.

3. **`zoneHigh` and `zoneLow` when multiple FVGs found**
   - What we know: Phase 5 uses `zoneHigh`/`zoneLow` for Fibonacci range overlap check.
   - What's unclear: Should these represent the union (min/max across all zones) or the primary zone (last FVG found)?
   - Recommendation: Use the union — `zoneHigh = math.max(allZoneTops)`, `zoneLow = math.min(allZoneBottoms)`. This gives Phase 5 the full zone envelope to check Fib overlap against.

4. **Bar index accessibility for FVG left edge in box.new()**
   - What we know: `box.new` accepts `left` as an absolute bar index when `xloc = xloc.bar_index`. On the BOS bar, `bar_index - offset` gives the correct absolute bar index for the historical FVG candle.
   - What's unclear: Whether Pine Script's `max_bars_back = 500` (set in `indicator()`) limits how far back the offset can reach.
   - Recommendation: The current `max_bars_back = 500` is already set at the `indicator()` level. The sweep-to-BOS window is at most ~6 bars on 5M (30 minutes), so the offset is tiny — no risk of exceeding bars_back limits.

---

## Validation Architecture

### Test Framework

| Property | Value |
|----------|-------|
| Framework | None — Pine Script indicators are validated visually on TradingView chart; no unit test framework exists |
| Config file | N/A |
| Quick run command | Load indicator on NQ1! 5M in TradingView; compile zero errors; inspect most recent zone box if present |
| Full suite command | TradingView replay mode — scroll to 3+ known historical SSR setups and verify zone boxes appear on correct candles |

### Phase Requirements -> Test Map

| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| ZONE-01 | FVG 3-candle gap detected in sweep-to-BOS range | Manual visual | Scroll to known NQ1! setup where impulse gap is visible; confirm box appears over gap | N/A |
| ZONE-02 | FVG box: green/red fill, solid border, dashed midpoint line, "FVG" label | Manual visual | Inspect box appearance on chart; verify fill transparency, border color, dashed line through center | N/A |
| ZONE-03 | OB: last opposing-color candle before BOS identified | Manual visual | Identify last bearish candle in sweep-to-BOS range; confirm OB box top/bottom match that candle's high/low | N/A |
| ZONE-04 | OB box: correct color, solid border, dashed midpoint, "OB" label | Manual visual | Inspect OB box on chart; verify styling matches FVG but text reads "OB" | N/A |
| ZONE-05 | No zone found: sweep label grays out, state resets, no box drawn | Manual visual | Find historical bar where sweep→BOS occurred but no FVG/OB in range; confirm gray sweep label, no box | N/A |

### Sampling Rate
- **Per task commit:** Compile zero errors; load on NQ1! 5M; confirm at least one zone box renders on a recent setup if one is visible
- **Per wave merge:** TradingView replay through 3+ historical setups: at least one with FVG only, one with OB, one invalidation (no zone)
- **Phase gate:** All 4 success criteria from ROADMAP.md verified visually before `/gsd:verify-work`

### Wave 0 Gaps
None — Pine Script has no automated test infrastructure; all validation is manual visual inspection on TradingView.

---

## Sources

### Primary (HIGH confidence)
- Pine Script v6 official docs — visuals/lines-and-boxes: https://www.tradingview.com/pine-script-docs/visuals/lines-and-boxes/ — `box.new()` signature, text parameters, FIFO pool pattern
- Pine Script v6 official docs — visuals/colors: https://www.tradingview.com/pine-script-docs/visuals/colors/ — `color.new()` transparency values
- Project codebase (NQ_SSR_Indicator.pine) — Phase 3 BOS block lines 804-864: confirmed `sweepCandleBar` and `sweepDirection` are cleared on the BOS bar before Phase 4 can run
- Phase 3 RESEARCH.md — established patterns for FIFO pool management, `barstate.isconfirmed` gating, `grayOutSweepLabel()` helper

### Secondary (MEDIUM confidence)
- PineScript Market — FVG definition: https://pinescriptmarket.com/learn/price-action/fair-value-gap — 3-candle gap condition (`low > high[2]` for bullish)
- PineWizards box.new documentation: https://pinewizards.com/box-functions/box-new-function/ — full parameter list confirmed against official docs
- TradingView scripts (community) — Order Block definitions: multiple sources confirm "last opposing candle before BOS" as the standard OB definition

### Tertiary (LOW confidence)
- FVG scan index orientation (which candle is [i] vs [i+2]) is reasoned from Pine Script offset convention and FVG definition; requires careful verification during implementation and visual spot-checking.

---

## Claude's Discretion — Resolved Recommendations

### Box Fill Transparency
**Recommendation:** `color.new(color.green, 80)` / `color.new(color.red, 80)` (80% transparent).
**Rationale:** Sits in the middle of the specified 70-85% range. Subtle enough not to obscure candles underneath, opaque enough to be recognizable as a zone. Matches the visual weight of existing session shading.

### Label Placement (Inside vs Above Box)
**Recommendation:** Inside box, center-aligned (`text_halign = text.align_center`, `text_valign = text.align_center`).
**Rationale:** Uses `box.new()` inline text — zero label pool cost. Centered placement is unambiguous and works even for narrow boxes. Does not require separate label object creation or separate pool management.

### Gray-Out Color on Zone Invalidation
**Recommendation:** Reuse `grayOutSweepLabel()` directly — same `color.new(color.gray, 50)` established in Phase 3.
**Rationale:** CONTEXT.md specifics section explicitly states gray-out should "visually match the Phase 3 timeout gray-out — same color, same moment." Using the identical helper function guarantees this match.

### boxPool FIFO Cap
**Recommendation:** `MAX_BOX_OBJECTS = 200` (existing value — no change needed).
**Rationale:** At 3 boxes per setup (2 FVGs + 1 OB), the 200-slot pool holds ~66 historical setups before FIFO eviction. On NQ 5M with 1-3 setups per session, this provides 3-4 weeks of visible history — more than sufficient for replay and analysis.

---

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH — all built-ins verified against Pine v6 official docs; existing project patterns reused
- Architecture patterns: HIGH — direct extensions of Phase 1/2/3 patterns; state preservation fix confirmed against actual code
- FVG/OB algorithm: HIGH for logical structure; MEDIUM for exact offset arithmetic (requires implementation verification)
- Pitfalls: HIGH — sweepCandleBar reset issue is definitively confirmed from code inspection

**Research date:** 2026-03-16
**Valid until:** 2026-09-16 (Pine Script v6 API stable; box.new parameters unlikely to change within 6 months)
