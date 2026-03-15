# Project Research Summary

**Project:** NQ SSR TradingView Indicator
**Domain:** Pine Script v6 ICT/SMC Visual Indicator (NQ Futures)
**Researched:** 2026-03-15
**Confidence:** MEDIUM

## Executive Summary

The NQ SSR indicator is a TradingView Pine Script v6 overlay indicator that visualizes a specific four-phase ICT trading setup — Sweep, Break of Structure, Zone identification, and Confluence scoring — applied to NQ/MNQ futures. The correct implementation approach is a single `.pine` file organized into 13 logical sections, using v6 user-defined types (UDTs) for the SSR state machine, array-managed drawing pools to stay within TradingView's hard limits, and multi-timeframe data via `request.security()` for 4H bias and 1H structure. The indicator must operate as a sequential state machine: each phase gates the next, with hard invalidation conditions (30-minute BOS timeout, zone mitigation tracking). This is not a generic ICT/SMC tool — the sequential phase-gate logic is the primary differentiator over publicly available indicators.

The key architectural constraint is Pine Script's single-file execution model with strict resource ceilings: 500 boxes, 500 lines, 500 labels, and roughly 40 `request.security()` calls per script. All detection logic must run on confirmed (closed) bars only to prevent repainting. MTF calls must be unconditional at the top of the script. NQ futures session boundaries require explicit `"America/New_York"` timezone handling in all `time()` function calls to handle ET/CT offset and DST transitions correctly. These constraints must be baked in from the start — retrofitting them is expensive.

The highest implementation risks are: (1) repainting from unconfirmed HTF bars producing live signals that disappear, (2) drawing object accumulation silently breaking the visual on low timeframes, and (3) session timezone errors corrupting PDH/PDL/ONH/ONL levels. All three are established, well-understood Pine Script pitfalls with clear prevention patterns. Building the foundation layer (drawing pools, session detection, confirmed-bar discipline) before any feature work eliminates most of the risk surface.

## Key Findings

### Recommended Stack

Pine Script v6 is the only viable language — it is the sole language TradingView supports, and v6 specifically adds UDTs (`type` keyword), method syntax, and improved array/matrix APIs that map cleanly onto the SSR state machine and drawing pool patterns. The `indicator()` declaration (not `strategy()`) is correct because the project requires no auto-execution, no P&L panels, and minimal overhead. VWAP should use `ta.vwap` for simplicity, but the futures-specific VWAP anchor ambiguity (Globex session vs. RTH session) requires verification and explicit documentation for the trader. Development requires no toolchain: write in the TradingView Pine Script editor, run on `CME_MINI:NQ1!` or `MNQ1!` with the chart timezone set to America/New_York.

**Core technologies:**
- Pine Script v6: Entire indicator — only language supported; v6 UDTs are required for clean SSR state machine implementation
- `indicator()` with `overlay=true`: Correct script type — draws on price chart, no P&L panel, no strategy overhead
- `request.security()` with tuple returns: MTF data access for 4H structure and 1H BOS — must be unconditional at script top level
- `ta.vwap`: Session VWAP — built-in is session-aware; verify RTH vs. Globex anchor for futures
- v6 UDTs (`type SsrSetup`): State machine tracking — cleaner and less error-prone than parallel `var float` declarations
- `var array<box/line/label>`: Drawing pool management — required to stay within 500-object limits

### Expected Features

The SSR indicator has a well-defined feature set derived directly from the strategy document. The ecosystem benchmark is ICT Concepts by LuxAlgo, which draws FVGs, OBs, and BOS but does NOT implement sequential phase-gate logic. Every feature the strategy requires is implementable in Pine Script v6.

**Must have (table stakes):**
- FVG visualization — core ICT concept; every SMC indicator draws FVGs; users expect consistent bull/bear color-coding
- Order Block identification — second most expected ICT element; mark last opposing candle before BOS with zone box and midpoint
- BOS lines with directional labels — shift confirmation; must be 5M close-confirmed (no wick-only BOS)
- Liquidity sweep detection — the SSR trigger; requires wick-through + reversal-within-N-candles confirmation filter
- Key reference levels (PDH/PDL/ONH/ONL/VWAP) — the sweep targets; without them sweep detection has nothing to sweep
- Session time boundary display — London-NY Overlap and NY Open windows; gating condition for all SSR logic
- Visual on/off toggles per component — expected in all production SMC indicators
- Directional color-coding — universal convention: bull=green, bear=red across all zone types

**Should have (differentiators):**
- SSR setup status panel — 4-phase sequential tracker showing current phase, invalidation state; not present in any public SMC indicator
- HTF bias dashboard — 4H structure + 1H BOS + VWAP in one glanceable table; eliminates timeframe-flipping
- Sweep confirmation with wick-through + reversal filter — dramatically reduces false signals vs. generic level-touch detection
- Zone confluence scoring — VWAP proximity, Fib 50-79% range, HTF OB overlap; only marks setup valid at confluence_count >= 1
- BOS 30-minute timeout/invalidation — auto-clears stale sweep signals; prevents chart clutter
- Breaker Block identification — third-priority zone type (former S/R flip); less common in free indicators

**Defer (v2+):**
- TradingView alert system — explicitly out of scope in PROJECT.md; defer until visual validation complete
- Volatility regime label (ATR-based) — useful for position sizing but not required for setup detection
- News event no-trade zone marker — no native calendar API in Pine Script; manual input workaround acceptable for v1
- Swing point HH/HL/LH/LL labeling — useful structural context but HTF bias result is what the trader acts on
- Automated execution / strategy mode — explicitly out of scope; regulatory risk, different execution model

### Architecture Approach

The indicator is a single `.pine` file organized into 13 sections with comment banners: Inputs, Constants, MTF Data Requests, Session and Key Levels, Swing Point Detection, Sweep Detection, BOS Detection, FVG Detection, OB Detection, Confluence Scoring, HTF Bias Engine, Drawing Management, and Labels/Table. Data flows in one direction through a detection pipeline — raw OHLC flows through each detection stage, and Drawing Management is the terminal consumer that never feeds back. All `request.security()` calls must appear unconditionally in Section 3 regardless of user toggle settings. All detection logic in Sections 5-10 must execute only inside `barstate.isconfirmed` guards. The state machine in Section 7 (BOS) controls which stages are active; phases advance only forward and reset on timeout or explicit invalidation.

**Major components:**
1. Foundation (Inputs + Constants + Session/Key Levels + VWAP) — configuration and reference data; no dependencies; must be built first
2. MTF Layer (MTF Data Requests + HTF Bias Engine) — 4H structure and 1H BOS via `request.security()`; depends on Foundation
3. Detection Layer (Swing + Sweep + BOS) — the SSR phase 1 and 2 state machine; depends on Foundation
4. Zone Layer (FVG + OB Detection) — SSR phase 3; depends on Detection Layer having established `bos_bar`
5. Scoring Layer (Confluence) — SSR phase 4; depends on Zone Layer and MTF Layer
6. Presentation Layer (Drawing Management + Labels/Table) — terminal consumer; depends on all above

### Critical Pitfalls

1. **Repainting from unconfirmed HTF bars** — Always use `lookahead=barmerge.lookahead_off` and gate HTF reads on confirmed bars. An HTF bias that flips mid-session and retracts when the 4H bar closes is the most damaging failure mode: the indicator looks perfect on history but is unreliable live.

2. **Drawing object accumulation hitting the 500-object limit** — Implement array-based FIFO deletion pools in Phase 1, before any feature work. Each drawing type gets its own `var array<box/line/label>`. On every creation event, shift-delete from the front when the array exceeds the configured max. Retrofitting this into an existing codebase is painful.

3. **NQ session timezone errors (ET vs. CT, DST)** — Always pass `"America/New_York"` as the timezone argument to all `time()` calls. Never use the `hour` built-in alone for session gating on CME futures. Write a session-time utility function once and test it across a DST boundary before building anything on top of it.

4. **FVG and OB detection using unconfirmed current-bar values** — All pattern detection must run inside `barstate.isconfirmed`. The `high[0]` / `low[0]` values mid-bar will cause FVG boxes to appear and then vanish on candle close. Establish confirmed-bar discipline as a hard rule in Phase 1.

5. **Duplicate BOS signals from level-based conditions** — Use edge-triggered detection (`close > swing_high and close[1] <= swing_high` or `ta.crossover()`) rather than a persistent level check. A level-based condition fires on every bar while price is above the level, producing stacked duplicate BOS arrows that exhaust the drawing budget within a single session.

## Implications for Roadmap

Based on the architectural dependency graph and pitfall phase-mapping, a 6-phase build order is recommended:

### Phase 1: Foundation — Drawing Infrastructure, Session, and Reference Levels
**Rationale:** All other components depend on session detection and drawing pools. Building drawing management and key level computation first establishes the safety patterns (array deletion, confirmed-bar discipline, ET timezone) that prevent the three most expensive pitfalls. The architecture research explicitly flags: establish the array-deletion pattern and session-time utility before any feature work.
**Delivers:** Working PDH/PDL/ONH/ONL lines on the chart, correct session boundary shading, VWAP line, drawing pool architecture in place, indicator scaffold with all `max_X_count` parameters declared.
**Addresses features:** Key reference level overlays, session time boundary display, visual toggle infrastructure, VWAP.
**Avoids:** Pitfall 2 (drawing limits), Pitfall 3 (ET/CT timezone), Pitfall 7 (lookback timeout), Pitfall 13 (overlay parameter).

### Phase 2: MTF Bias Engine
**Rationale:** HTF bias data from 4H and 1H is needed by both the Confluence Scoring layer and the dashboard table. Establishing confirmed-bar MTF patterns here, as a standalone module with no detection dependencies, makes the repainting pitfall visible early when there is nothing else on the chart to mask it.
**Delivers:** HTF bias dashboard table (4H BULLISH/BEARISH/NEUTRAL, 1H BOS direction, VWAP positioning), all `request.security()` calls consolidated into tuple returns.
**Addresses features:** HTF bias dashboard.
**Avoids:** Pitfall 1 (repainting), Pitfall 5 (MTF call count), Pitfall 6 (VWAP anchor).

### Phase 3: Sweep Detection and BOS State Machine (SSR Phases 1-2)
**Rationale:** Sweep and BOS together form the gate that determines when Zone Layer logic activates. They must be built and validated as a unit — BOS detection only activates after a confirmed sweep, and the 30-minute timeout is owned by the BOS phase. Getting `sweep_bar` and `bos_bar` accurate before building FVG/OB prevents the downstream zone detection from scanning the wrong candle range.
**Delivers:** Sweep markers (wick-through + reversal filter), BOS lines with directional labels, 30-minute timeout invalidation, SSR phase variable tracking (phase 0-2).
**Addresses features:** Liquidity sweep detection, BOS detection, BOS timeout/invalidation.
**Avoids:** Pitfall 4 (unconfirmed bar values), Pitfall 9 (duplicate BOS signals), Pitfall 14 (sweep confirmation off-by-one).

### Phase 4: Zone Detection — FVG and Order Block (SSR Phase 3)
**Rationale:** FVG and OB detection both depend on `bos_bar` being accurate (they scan the `[sweep_bar, bos_bar]` range). Building them only after Phase 3 is validated prevents wasted iteration. OB invalidation logic (mitigation tracking and deletion) must be built in the same phase as OB creation — it cannot be deferred.
**Delivers:** FVG boxes (bullish/bearish, color-coded), OB zone boxes with midpoint lines, OB mitigation/deletion logic, SSR phase variable advances to phase 3.
**Addresses features:** FVG visualization, Order Block identification.
**Avoids:** Pitfall 8 (OBs that never disappear), Pitfall 4 (confirmed-bar discipline on 3-candle FVG pattern).

### Phase 5: Confluence Scoring and SSR Status Panel (SSR Phase 4)
**Rationale:** Confluence scoring is the final gate before a setup is marked valid. It aggregates VWAP proximity, Fib 50-79% range check, and HTF OB overlap — requiring data from Foundation (VWAP), MTF Layer (HTF OB), and Zone Layer (zone bounds). The SSR setup status panel is the product's key differentiator and belongs here as the visual representation of the complete state machine.
**Delivers:** Confluence count per zone, `setup_valid` flag, SSR status panel table (4-phase sequence display), valid setup marker on chart.
**Addresses features:** Zone confluence scoring, SSR setup status panel.
**Avoids:** Pitfall 12 (incorrect Fibonacci swing points — document which swing points the Fib calculation uses and manually verify against 3 setups before shipping).

### Phase 6: Polish, Toggles, and Validation
**Rationale:** Input toggles (show/hide per component) and final visual polish are lowest-risk changes and belong last, after all detection logic is validated. This phase also covers multi-timeframe chart testing (5M, 15M, 1H) and DST boundary verification.
**Delivers:** All input toggle controls wired to drawing visibility, final color palette and label styling, performance validation on 1M chart, DST boundary test, indicator ready for daily use.
**Addresses features:** Visual on/off toggles per component, directional color-coding consistency, multi-timeframe adaptive behavior.
**Avoids:** Pitfall 10 (v5 tutorial code creeping in during polish).

### Phase Ordering Rationale

- Foundation first because drawing pools and session detection have zero dependencies but are prerequisites for everything else. Pitfalls 2, 3, and 4 are all foundational — addressing them in Phase 1 removes them as failure modes for all subsequent phases.
- MTF Layer second because it has no detection dependencies and surfaces the repainting pitfall early with maximum visibility. If HTF bias is wrong, it is immediately obvious on an otherwise empty chart.
- Sweep and BOS before FVG/OB because the zone scan range (`sweep_bar` to `bos_bar`) is an output of Phase 3. Building zones before this is confirmed means any error in BOS detection corrupts zone detection silently.
- Confluence and status panel last in the detection chain because they are pure consumers: they aggregate outputs from all prior phases and produce the final setup signal.
- Polish last because toggles and cosmetics are the safest changes and should not block functional validation.

### Research Flags

Phases likely needing deeper research during planning:
- **Phase 2 (MTF Bias Engine):** The exact behavior of `request.security()` with tuple returns and confirmed-bar patterns in Pine v6 should be verified against current TradingView docs. The `~40 call limit` figure is from training data and needs confirmation.
- **Phase 5 (Confluence Scoring):** Fibonacci 50-79% range calculation requires agreeing on the exact swing point definition from the strategy document. Verify manually against 3+ known setups before trusting automation. VWAP anchor decision (RTH vs. Globex) needs explicit confirmation with the trader before implementation.

Phases with standard patterns (skip research-phase):
- **Phase 1 (Foundation):** Drawing pool patterns, session time() syntax, and PDH/PDL incremental tracking are well-documented Pine Script v6 patterns. No novel research needed.
- **Phase 3 (Sweep/BOS):** Edge-triggered BOS detection and sweep confirmation patterns are directly specified in the strategy document. Standard Pine implementation.
- **Phase 4 (FVG/OB):** 3-candle FVG detection and OB identification are established ICT patterns with clear implementation in Pine. The mitigation tracking uses the same array-pool pattern from Phase 1.
- **Phase 6 (Polish):** Input controls and visual styling are standard Pine Script settings.

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Pine v6 as target is confirmed from PROJECT.md (HIGH). Drawing limits (500/type), MTF call budget (~40), and specific v6 API details are from training data through Aug 2025 — verify against current TradingView docs before relying on exact numbers. |
| Features | MEDIUM | Feature requirements derived from NQ_Strategy_ClaudeCode.md (HIGH confidence primary source) and ICT/SMC ecosystem knowledge from training data (MEDIUM). Comparable indicators (LuxAlgo) confirmed as benchmark; verify current TradingView library state. |
| Architecture | HIGH | Pine Script v6 architecture patterns (single-file, `var` arrays, unconditional MTF, `barstate.isconfirmed`) are well-established, consistent across documentation and community practice. The 13-section layout and component dependency graph are directly supported by Pine's execution model. |
| Pitfalls | MEDIUM-HIGH | Core pitfalls (repainting, drawing limits, ET/CT timezone, confirmed-bar, duplicate BOS) are reproducible, well-understood Pine Script failure modes with clear prevention patterns. Exact limit values (500 drawings, ~40 MTF calls) need verification against current docs. |

**Overall confidence:** MEDIUM

### Gaps to Address

- **Drawing and MTF call limits:** The 500 boxes/lines/labels limit and ~40 `request.security()` call limit are from training data. Verify both against current TradingView Pine Script v6 documentation at https://www.tradingview.com/pine-script-docs/ before finalizing the drawing budget and MTF architecture. If limits differ, update the budget allocation in ARCHITECTURE.md.
- **VWAP anchor for NQ futures:** Confirm with the trader whether VWAP should anchor at Globex open (6pm ET) or RTH open (9:30am ET). This affects the `ta.vwap` vs. custom VWAP decision and the confluence scoring logic. Must be resolved before Phase 2.
- **Fibonacci swing point definition:** The strategy document defines confluence as the zone falling in the "50-79% retracement of the impulse leg." The exact impulse leg definition (sweep extreme to BOS candle) needs manual validation against 3-5 historical setups before automating. Flag for Phase 5 planning.
- **Pine Script v6 post-Aug 2025 changes:** Any API changes between training data cutoff (Aug 2025) and today (March 2026) are unknown. Spot-check the v6 release notes for array, UDT, and `request.security()` changes before implementation.

## Sources

### Primary (HIGH confidence)
- `.planning/PROJECT.md` — Pine Script v6 target, indicator vs. strategy decision, out-of-scope features
- `NQ_Strategy_ClaudeCode.md` — Full SSR strategy definition, session times (ET), four-phase logic, confluence rules, invalidation conditions

### Secondary (MEDIUM confidence)
- Pine Script v6 Language Reference and User Manual (training knowledge through Aug 2025) — drawing limits, MTF patterns, `barstate.isconfirmed`, `ta.pivothigh/pivotlow` lag behavior, UDT syntax
- ICT/SMC indicator ecosystem (training knowledge through Aug 2025) — comparable indicators (LuxAlgo ICT Concepts, SMC), feature conventions, color coding standards
- TradingView community practice — drawing pool patterns, FIFO array management, confirmed-bar discipline

### Tertiary (LOW-MEDIUM confidence)
- ICT/SMC Pine Script public GitHub repositories — implementation patterns for FVG, OB, BOS; not verified against current TradingView version

---
*Research completed: 2026-03-15*
*Ready for roadmap: yes*
