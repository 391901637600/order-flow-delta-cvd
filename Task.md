# Order Flow Delta + CVD Task Plan

## Objective

Improve the strategy without adding another `request.footprint()` call and without turning the script into a larger, harder-to-tune framework.

## Implementation Checklist

- [x] Re-check the Pine script for duplicated or bloated areas before editing.
- [x] Fix stale notes around the exhaustion VP bonus and current score behavior.
- [x] Add a compact debug table for signal scores, filter status, and trade gating.
- [x] Split exhaustion markers from automated exhaustion entries with explicit inputs.
- [x] Add optional VWAP and previous/session high-low context filters.
- [x] Add failed absorption tracking as an optional continuation signal.
- [x] Strengthen exhaustion confirmation with optional structure confirmation.
- [x] Keep previous-session VP as the lightweight default and document its limits.
- [x] Run static syntax-oriented checks that are possible outside TradingView.

## Validation Notes

- Static checks confirmed one `request.footprint()` call.
- No `request.security()` call was added.
- Optional failed absorption adds only two chart marker plots.
- Footprint text labels now use a rolling array buffer capped at
  `displayBars * 3`, so the 3-label-per-bar display stays inside TradingView's
  500 label-ID limit instead of creating labels indefinitely.
- Raw/confirmed signal markers now share plot calls through dynamic offsets,
  and the warning-only strategy alert conditions were removed because
  `alertcondition()` has no effect inside strategies. The current visual/alert
  style call count is 18.
- Current-session high/low filters no longer reuse the prior session's levels on
  the first bar of a new session.
- Exhaustion is warning-only by default for automated strategy entries.
- Bar Magnifier is enabled for more realistic historical stop/target fills when
  TradingView has lower-timeframe data available.
- `process_orders_on_close` is now `false` so closed-bar footprint signals fill
  on the next available tick by default instead of assuming same-close fills.
- `calc_on_order_fills` is now `true`, and stop/target prices are re-anchored
  to `strategy.position_avg_price` after fills. Signal-candle stops keep the
  signal candle extreme, while R-multiple targets are recalculated from actual
  filled risk.
- A same-bar re-entry guard blocks repeated entries on the same bar after
  order-fill recalculation. This matters because historical bars are not full
  tick streams, even when Bar Magnifier improves intrabar fill simulation.
- `max_bars_back` now matches the largest configurable series lookback
  (`Signal VWAP stdev length` max `1000`).
- Per user instruction, no TradingView MCP tooling is used going forward.
- `ORDER_FLOW_DELTA_CVD_NOTES.md` now has explicit S-tier validation gates for
  compile, footprint availability, realistic fills, segmented testing, and
  parameter sensitivity.
- Historical validation before MCP removal: offline Pine analysis passed with
  `issue_count = 0`; server-side Pine facade validation passed with
  `compiled = true`, `error_count = 0`, `warning_count = 0`; and the live Pine
  editor diagnostics returned `error_count = 0`.
- The current file has changed after those historical compile checks. Per the
  no-MCP instruction, the current revision still needs a manual TradingView
  compile pass.
- The cloned TradingView MCP folder was removed from `.tools/` per user
  instruction.
- TradingView Strategy Tester validation was stopped because the active chart
  still had an older saved script instance attached. That made the retrieved
  tester metrics unreliable for validating the current file.
- The current conclusion is: top-tier TradingView order-flow indicator
  framework, not yet a proven S-tier automated strategy.
- Remaining validation must happen manually in TradingView Desktop/Strategy
  Tester: current script attachment, footprint availability, realistic fills,
  commissions, segmented tests, and parameter sensitivity.

## Bloat Control Rules

- Keep the single footprint request.
- Prefer shared helper functions over repeated text logic.
- Make new filters optional and disabled by default unless they preserve current profile behavior.
- Avoid adding new labels or plots unless they are essential.
- Keep debug output in one small table, not scattered chart objects.
- Do not refactor unrelated strategy settings export code unless needed for correctness.
