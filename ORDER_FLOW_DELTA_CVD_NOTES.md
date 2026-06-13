# Order Flow Delta + CVD Indicator Notes

This file is a handoff note for the TradingView Pine script in
`ORDER_FLOW_DELTA_CVD.pine`. It records what has already been built, how the
signals work, and the main constraints to keep in mind when editing it later.

## Goal

Build a lightweight TradingView Pine v6 lower-pane order-flow helper for futures.
The user wants GoCharting-style per-candle order-flow numbers:

- Total volume
- Delta
- Cumulative delta

The indicator also includes optional high-volume visuals, absorption signals,
exhaustion signals, and previous-session VP reaction filtering.

## Current Script

File:

- `ORDER_FLOW_DELTA_CVD.pine`

Strategy file:

- `ORDER_FLOW_DELTA_CVD.pine`

Runtime assumptions:

- Pine Script v6.
- Uses TradingView `request.footprint()`.
- Requires TradingView footprint/order-flow support and the relevant exchange
  data feed.
- Only one `request.footprint()` call is allowed by TradingView. The script must
  not add another footprint request.

## Strategy Automation

The strategy version keeps the same signal engine and still uses only one
`request.footprint()` call.

## Asset Profiles

The strategy has an `Asset profile` input. `Custom` uses the manual input values.
`NQ 5M` overrides the script inputs internally with the 5-minute NQ profile
values.

### NQ 5M

Profile metadata:

- Trading range: `2026-03-03 02:00` to `2026-06-11 14:15`
- Backtesting range: `2026-03-02 00:00` to `2026-06-11 14:15`
- Symbol: `CME_MINI:NQ1!`
- Timeframe: `5 minutes`
- Point value: `20`
- Chart type: `Candles`
- Currency: `USD`
- Tick size: `0.25`
- Precision: `Default`

Important profile inputs:

- CVD reset: `Day`
- Show last candles: `160`
- Text size: `Normal`
- High volume lookback/multiplier: `20` / `1.5`
- Absorption min score: `95`
- Require absorption confirmation: `Off`
- Absorption confirmation bars: `2`
- Exhaustion lookback: `12`
- Exhaustion min score: `95`
- Require exhaustion CVD divergence: `On`
- Require exhaustion confirmation: `On`
- Exhaustion confirmation bars: `8`
- Exhaustion confirmation mode: `Close past midpoint`
- Exhaustion previous session VP: `Off`
- Use previous session VAH/VAL: `Off`
- Session VP rows: `48`
- Show previous session VP levels: `Off`
- Signal VWAP filter: `Off`
- Signal key-level filter: `Off`
- Show failed absorption: `Off`
- Strategy stop loss: `ATR`
- Strategy ATR length: `14`
- Strategy SL ATR multiplier: `8`
- Strategy SL percent value: `2.5`
- Strategy take profit: `R multiple`
- Strategy TP reward/risk: `2`
- Strategy TP percent value: `0.5`
- Strategy exit on opposite signal: `On`
- Strategy reverse on opposite signal: `On`
- Strategy trade exhaustion signals: `Off`
- Strategy trade failed absorption: `Off`
- Show debug table: `Off`

TradingView-level properties for the NQ 5M setup:

- Initial capital: `100000`
- Order size: `1% of equity`
- Pyramiding: `0`
- Bar Magnifier: `On`
- Fill orders on bar close: `Off`
- Commission: `0`
- Slippage: `1 tick`
- Verify price for limit orders: `0 ticks`
- Margin long/short: `0%` in the strategy declaration so the leverage input is
  not blocked by TradingView's margin requirement.
- Recalculate after order is filled: `On`
- Recalculate on every tick: `Off`
- Recalculate on bar close: `On`

The script declaration sets the initial capital, default order-size display, zero
margin, pyramiding, and slippage defaults to match the NQ 5M setup. Pine can use
the `NQ 5M` profile to override script inputs, but it cannot switch the chart
symbol, timeframe, visible date range, or every Strategy Tester property from a
normal profile input. Set those remaining fields in the chart and Strategy Tester
UI.

The strategy sends explicit entry quantities through `strategy.entry(qty = ...)`,
so the TradingView `Order size` property is preserved as profile metadata but
does not size entries. Use the script's `Strategy sizing mode` instead.

Sizing modes:

- `Equity leverage`: order quantity is calculated from account equity converted
  to the symbol currency:
  `strategy.convert_to_symbol(strategy.equity) * Strategy leverage /
  (close * syminfo.pointvalue)`.
  On NQ, this can produce fractional contracts when the account is too small for
  one full contract.
- `Fixed contracts`: order quantity is
  `Strategy base order quantity * Strategy leverage`. This is the old behavior
  and can create unrealistic backtests if margin is disabled.

The profile does not lock the quantity, leverage, sizing-mode, lifeline,
flat-entry, or TP/SL-zone visibility inputs; they stay editable while
`Asset profile = NQ 5M`.

Default trade mapping:

- Long on buy absorption.
- Short on sell absorption.

Optional trade mapping:

- Long on selling exhaustion.
- Short on buying exhaustion.
- Long on failed sell absorption.
- Short on failed buy absorption.

These are separately configurable with the `Strategy long on...` and
`Strategy short on...` inputs. `Strategy direction` can limit the script to long
only, short only, or both directions.

`Strategy trade exhaustion signals` is a master gate for exhaustion-based
entries. Turning it off leaves exhaustion markers active but prevents exhaustion
from opening trades. `Strategy trade failed absorption` is separate and allows
failed sell absorption to trigger longs and failed buy absorption to trigger
shorts. The `NQ 5M` profile keeps exhaustion warning-only by default because
exhaustion can mark a pause before continuation, not only a reversal.

Order behavior:

- `pyramiding = 0`.
- Orders use TradingView's default next-available-tick fill behavior. This is a
  more conservative baseline because the footprint signal is only known after
  the signal bar closes.
- `calc_on_order_fills = true` lets the strategy recalculate after entries are
  filled. ATR, ticks, percent, and target-derived exits are then re-anchored to
  `strategy.position_avg_price` instead of the signal close. Signal-candle stops
  remain anchored to the signal candle extreme, and R-multiple targets are
  recalculated from the actual filled risk.
- A same-bar re-entry guard prevents the strategy from opening another trade on
  the same bar after an order-fill recalculation. This keeps historical tests
  from benefiting from repeated synthetic intrabar entries on one signal bar.
- `use_bar_magnifier = true` improves historical stop/target fill simulation
  when TradingView has lower-timeframe data available.
- `calc_on_every_tick` remains off. Historical TradingView bars do not contain a
  complete tick stream, so realtime tick-by-tick behavior can diverge from
  historical backtests.
- `Strategy leverage` is a direct number input from `1` to `500`.
- In `Equity leverage` mode, `Strategy leverage` controls maximum notional
  exposure relative to account equity.
- In `Fixed contracts` mode, `Strategy leverage` multiplies contract quantity.
- Strategy margin long/short is set to `0%` in `strategy()`, so the leverage
  input is handled by the script instead of TradingView rejecting orders because
  of futures notional margin checks.
- Raw signals trade only after the signal bar closes.
- Confirmed signals trade when confirmation arrives, not on the historical
  candle where the marker is visually offset.
- If bullish and bearish strategy signals occur on the same bar, the strategy
  skips the new entry to avoid ambiguous automation.

Risk controls:

- Stop-loss mode: `Signal candle`, `ATR`, `Ticks`, `Percent`, `R multiple`, or
  `Off`.
- Signal-candle stops use the signal bar high/low plus the configured tick
  buffer.
- The stop-loss `R multiple` mode derives the stop from a non-R take-profit
  distance divided by `Strategy TP reward/risk`. Do not use SL `R multiple` and
  TP `R multiple` together because that is circular.
- Take-profit mode: `R multiple`, `ATR`, `Ticks`, `Percent`, or `Off`.
- Stop-loss and take-profit modes are independent, so SL can be off while TP is
  still active.
- The R-multiple TP depends on a valid SL distance. If SL is off, use ATR, ticks,
  or percent TP instead.
- Optional lifeline drawdown guard. When enabled, the strategy tracks peak
  strategy equity, closes the active position when drawdown reaches the configured
  percent or cash threshold, and blocks new entries for the rest of the test.
- Optional exit on opposite signal.
- Optional reversal on opposite signal.
- Optional flat-entry gate. When `Strategy only enter when flat` is enabled,
  opposite signals can still close a trade, but they cannot open the reverse
  side until the strategy is flat.
- Optional smart lifeline. When enabled, it can move the active stop to
  breakeven after the trade reaches the configured R multiple and pause new
  entries for a configured number of bars after a closed-loss streak. This is
  designed to protect trades only after they have shown favorable movement and
  to reduce repeated regime losses without cutting every fresh red trade.
- Optional max-bars-in-trade exit, where `0` disables the time exit.
- Optional on-chart TP/SL visualization. When enabled, the strategy draws the
  active entry price, stop-loss level, and take-profit level on the price chart
  with line/box objects. This avoids consuming TradingView plot slots while
  still showing red risk and green reward zones.
- Signal marker text colors are intentionally constant. Dynamic marker colors
  are kept for signal strength, but dynamic text colors increase TradingView's
  plot-count usage and can push the script over the 64-plot limit.

The strategy intentionally does not use `alertcondition()` because TradingView
reports that alert conditions have no effect inside strategies. Strategy alerts
should use TradingView order-fill alerts. The only script-generated alert is the
optional settings export described below.

### Settings Export

TradingView does not expose a direct export button for a script's input dialog.
The strategy therefore includes two helper inputs:

- `Show settings export`
- `Send settings export alert`

`Show settings export` prints the active inputs as a JSON-like block in a table
on the chart. This is useful for visually checking or retyping a setup.

`Send settings export alert` calls Pine's dynamic `alert()` with the same
JSON-like block. To use it:

1. Enable `Send settings export alert`.
2. Create a TradingView alert from the strategy.
3. Select `Any alert() function call`.
4. Read or copy the settings text from the alert message/log.
5. Turn `Send settings export alert` off again after exporting.

### Debug Table

`Show debug table` prints a compact one-cell table for the latest bar. It shows:

- Absorption and exhaustion scores.
- Bullish/bearish context pass state.
- VWAP and key-level filter pass state.
- VP reaction and CVD divergence state.
- Failed absorption state.
- Strategy signal, entry, and risk-gate state.

The debug table is intentionally one table cell rather than labels or many
separate rows, so it does not increase label usage or materially expand the
visual object footprint.

## Core Data Flow

The script requests one footprint object:

```pinescript
footprint fp = request.footprint(ticksPerRow)
```

From that footprint it derives:

- `totalVolume = footprint.total_volume(fp)`
- `deltaVolume = footprint.delta(fp)`

The CVD is calculated manually:

- Reset mode input: `Never`, `Session`, `Day`, `Week`
- Session input default: `1800-1700:1234567`
- Session reset also checks for a large time gap so futures sessions behave more
  reliably around breaks.

## Three Text Rows

The lower pane displays up to `displayBars` candles, default `80`, max `160`.

Each visible candle uses three labels:

- y = `2`: total volume
- y = `1`: delta
- y = `0`: CVD

The script caps `displayBars` because TradingView has label limits. A rolling
label buffer deletes older text labels beyond `displayBars * 3`. With max 160
bars and 3 labels per bar, the script keeps up to 480 labels, under the declared
`max_labels_count = 500`.

The rows are kept in view using invisible anchor plots:

- top anchor around `2.8`
- bottom anchor around `-0.8`

## High-Volume Visuals

High volume is based on:

```text
totalVolume >= SMA(totalVolume, highVolumeLength) * highVolumeMultiplier
```

Defaults:

- `High volume lookback = 20`
- `High volume multiplier = 1.5`

Visual behavior:

- Total-volume number turns orange.
- Lower-pane background gets a subtle orange highlight if enabled.

This is intentionally lightweight and uses no extra labels.

## Absorption Logic

Absorption is a candle-level heuristic, not price-level footprint absorption.

Buy absorption means:

```text
strong negative delta
+ high effort / high volume
+ price rejects from the low
+ candle body is not too large
```

Sell absorption means:

```text
strong positive delta
+ high effort / high volume
+ price rejects from the high
+ candle body is not too large
```

Optional context filters can further require bullish absorption to occur near the
lower VWAP band or tracked session lows, and bearish absorption near the upper
VWAP band or tracked session highs. These filters are off by default.

### Absorption Score

Absorption uses a 0-100 score:

- Volume intensity: 25 points
- Delta intensity: 25 points
- Delta as share of total volume: 20 points
- Close rejection: 20 points
- Small body / poor result for effort: 10 points

Inputs:

- `Absorption delta multiplier`
- `Absorption min delta share`
- `Absorption close rejection`
- `Absorption max body share`
- `Absorption min score`

### Absorption Non-Repaint Behavior

Raw absorption signals are gated with:

```pinescript
barstate.isconfirmed
```

So raw signals only appear after the candle closes.

If `Require absorption confirmation` is enabled:

- The script waits `Absorption confirmation bars`.
- It checks that the relevant absorption candle level held.
- It plots the confirmed marker back on the original signal candle using a
  negative offset.

The marker appears later, but it is placed on the original candle intentionally.

### Failed Absorption

Failed absorption is an optional continuation signal.

- Failed buy absorption: a buy absorption signal forms, then price closes below
  the absorption candle low within `Failed absorption bars`, adjusted by
  `Failed absorption break ticks`.
- Failed sell absorption: a sell absorption signal forms, then price closes
  above the absorption candle high within the same window.

The script tracks one active buy absorption and one active sell absorption at a
time. It fires only once per tracked absorption event. Failed buy absorption is
bearish; failed sell absorption is bullish. Display and strategy trading are
separate:

- `Show failed absorption` controls chart markers.
- `Strategy trade failed absorption` controls whether those events can open
  strategy trades.

## Exhaustion Logic

Exhaustion is separate from absorption.

Buying exhaustion means:

```text
price makes a new local high
+ positive delta is weaker than previous push
+ optional CVD divergence
+ close rejects from the high
+ candle body is not too large
+ optional reaction at previous-session VP levels
```

Selling exhaustion means:

```text
price makes a new local low
+ negative delta is weaker than previous push
+ optional CVD divergence
+ close rejects from the low
+ candle body is not too large
+ optional reaction at previous-session VP levels
```

### Exhaustion Score

Exhaustion currently scores:

- New local high/low: 20 points
- Delta weakness: 30 points
- CVD divergence: 25 points
- Close rejection: 15 points
- Small body: 10 points

The current score is capped by construction at 100 points. Previous-session VP no
longer adds a score bonus; in `Require reaction` mode it is a filter only.

Inputs:

- `Exhaustion lookback`
- `Exhaustion delta weakness`
- `Exhaustion close rejection`
- `Exhaustion max body share`
- `Exhaustion min score`
- `Require exhaustion CVD divergence`
- `Require exhaustion confirmation`
- `Exhaustion confirmation bars`
- `Exhaustion confirmation mode`

### Exhaustion Non-Repaint Behavior

Raw exhaustion signals also require:

```pinescript
barstate.isconfirmed
```

If confirmation is enabled:

- The script waits `Exhaustion confirmation bars`.
- `Hold extreme` preserves the original behavior: buying exhaustion confirms
  only if price does not make a higher high and close remains below the signal
  candle close; selling exhaustion confirms symmetrically.
- `Close past midpoint` still requires the signal extreme to hold, but also
  requires close to move past the signal candle midpoint.
- `Break signal range` still requires the signal extreme to hold, but requires
  close to break the opposite side of the signal candle range.
- The confirmed marker is offset back to the original signal candle.

## Shared Context Filters

The script has optional filters that apply to reversal-style absorption and
exhaustion signals:

- `Signal VWAP filter`: `Off` or `Require VWAP extremes`.
- `Signal VWAP stdev length`
- `Signal VWAP stdev multiplier`
- `Signal key-level filter`: `Off`, `Previous session extremes`,
  `Current session extremes`, or `Previous or current session extremes`.
- `Signal key-level proximity ticks`

The VWAP filter uses `ta.vwap(hlc3)` and a standard deviation of price distance
from VWAP. Bullish reversal signals must form at or below the lower VWAP band;
bearish reversal signals must form at or above the upper VWAP band.

The key-level filter tracks previous-session and current-session highs/lows from
the configured CVD session without adding another data request. Bullish reversal
signals use lows as context; bearish reversal signals use highs as context.

Both filters are disabled by default.

## Previous-Session VP Reaction Filter

The user reported exhaustion signals were too early. To slow them down, the
script now has a previous-session VP reaction filter for exhaustion.

Inputs:

- `Exhaustion previous session VP`: `Off`, `Require reaction`
- `Use previous session POC`
- `Use previous session VAH/VAL`
- `Session VP rows`
- `Session VP value area %`
- `Session VP proximity ticks`
- `Session VP max bars`
- `Show previous session VP levels`

Default mode:

- `Require reaction`

The previous-session VP setting no longer adds a score boost. In `Require
reaction` mode it only filters exhaustion signals that do not react near the
selected previous-session VP levels.

### How The VP Approximation Works

The script does not use TradingView's built-in Volume Profile indicator values.
Those levels are not exposed in a straightforward way that fits this script.

Instead, it builds a lightweight previous-session approximation:

1. During the current session, store one price/volume sample per bar.
2. Price sample is `hlc3`.
3. Volume sample is `totalVolume` from footprint, falling back to chart `volume`.
4. On the next session start, build a histogram from the stored session bars.
5. Calculate:
   - previous-session POC
   - previous-session VAH
   - previous-session VAL
6. Freeze those levels for the new session.

This means the profile levels are stable and non-repainting once the session is
complete.

### VP Reaction Rules

Buying exhaustion checks reaction near:

- previous-session POC
- previous-session VAH

Selling exhaustion checks reaction near:

- previous-session POC
- previous-session VAL

Proximity is:

```text
syminfo.mintick * Session VP proximity ticks
```

## Visuals

Pane markers:

- `ABS` triangle up near bottom: buy absorption
- `ABS` triangle down near top: sell absorption
- `EXH` diamond near top: buying exhaustion
- `EXH` diamond near bottom: selling exhaustion

Chart markers:

- Optional with `Show absorption on chart`
- Optional with `Show exhaustion on chart`
- Uses `force_overlay = true` while keeping the indicator in a lower pane.

Previous-session VP levels:

- POC: yellow line
- VAH/VAL: purple lines
- Plotted on the main chart with `force_overlay = true`

## Alerts

The strategy does not define `alertcondition()` entries. TradingView warns that
`alertcondition()` has no effect inside strategies, so the script keeps alerts
limited to:

- TradingView's built-in strategy order-fill alerts.
- The optional dynamic `alert()` used by `Send settings export alert`.

## Performance Notes

The script is designed to stay reasonably lightweight:

- One footprint request only.
- Footprint text labels are kept in a rolling array buffer capped at
  `displayBars * 3`, matching the three-label-per-bar display while staying
  below TradingView's 500 label-ID limit when `displayBars <= 160`.
- High-volume and score calculations are simple series math.
- Previous-session VP histogram is built only at session boundaries, not on every
  bar.
- During a session, VP storage only appends or overwrites one sample per bar.
- Context filters reuse chart series and session state; they do not add another
  footprint request.
- Failed absorption uses two small state trackers.
- The debug table uses one table cell.
- Raw and confirmed markers share plot calls with dynamic offsets to reduce
  plot-count pressure.

Potential heavy settings:

- Very high `Session VP rows`
- Very high `Session VP max bars`
- Very high `displayBars`
- Leaving all optional visual markers enabled can increase plot-count pressure.

## Known Limitations

1. Absorption is candle-level, not exact price-level absorption.
2. Exhaustion is a heuristic and should be treated as a warning signal, not an
   entry trigger by itself.
3. Previous-session VP is an approximation based on per-bar `hlc3` volume, not
   TradingView's exact volume profile engine.
4. The script cannot use another `request.footprint()` call.
5. VWAP and session high/low filters are contextual approximations. They improve
   location quality but do not prove reversal.
6. Margin is disabled in the strategy declaration and sizing is handled by the
   script, so backtests must still be checked for realistic contracts,
   commission, slippage, and fill assumptions.
7. Historical fills remain constrained by TradingView's intrabar data model.
   Bar Magnifier improves fill simulation when lower-timeframe data is
   available, but it does not create unlimited tick-history proof.
8. Prior MCP-based compile checks are historical only. Per user instruction, no
   TradingView MCP tooling is used going forward. Reliable chart attachment,
   footprint availability, and Strategy Tester validation must be reviewed
   manually in TradingView Desktop.

## S-Tier Validation Gates

Do not call the automated strategy S-tier until these checks pass in TradingView:

1. Pine compilation passes without errors or warnings. Historical validation
   before MCP removal: offline analysis returned `issue_count = 0`; server-side
   Pine facade validation returned `compiled = true`, `error_count = 0`,
   `warning_count = 0`; and live Pine editor diagnostics returned
   `error_count = 0`. The current file has changed since those checks. Future
   compile validation should be done manually in TradingView.
2. `NQ 5M` profile shows footprint data on the intended chart and date range.
3. Strategy Tester includes realistic commission, slippage, Bar Magnifier, and
   default next-available-tick fills.
4. Results remain acceptable if `Fill orders on bar close` is toggled on for
   comparison, but the default off run is the baseline.
5. Results remain acceptable when inspected against TradingView's historical
   intrabar/tick limitations. In particular, no same-bar re-entry behavior or
   Bar Magnifier coverage gap should be carrying the result.
6. Results remain acceptable with exhaustion entries disabled, because
   absorption should be the core edge and exhaustion should not carry the system.
7. Walk-forward or segmented tests show that one period is not carrying the
   whole result.
8. Sensitivity tests around absorption score, ATR stop multiplier, and reward/risk
   do not collapse the edge.
9. The debug table confirms live signals are passing for the intended reasons:
   score, CVD, context, and risk gates should align with the chart.

The current validation stops at compile and architecture proof. It does not
prove an S-tier automated strategy because current-file Strategy Tester results
with realistic costs, segmentation, and sensitivity checks have not been
validated.

If those gates pass, the indicator framework has a strong claim to being
top-tier because it combines footprint delta, CVD divergence, location filters,
failed absorption, non-repainting confirmation, and explicit risk controls while
staying inside TradingView's footprint and drawing limits.

## Likely Future Improvements

Useful next steps:

- Add manual key levels as an optional signal filter.
- Consider lower-timeframe OHLCV-based VP approximation if it can be done without
  another footprint request.
- Add separate color/shape inputs for chart markers.
- Compare the default warning-only exhaustion mode against explicit
  exhaustion-entry runs.

## If TradingView Reports Errors

Likely areas to inspect first:

- `request.footprint()` availability and footprint method names.
- `force_overlay` support in the user's Pine version.
- `input.session("1800-1700:1234567")` session string compatibility.
- Dynamic `offset = -absorptionConfirmationBars` or
  `offset = -exhaustionConfirmationBars`.
- Array loops in the previous-session VP block.

When fixing compiler errors, change only the smallest necessary section and keep
the existing behavior intact unless the user asks for a design change.
