# Order Flow Delta + CVD Strategy

A Pine Script v6 TradingView strategy and lower-pane order-flow tool for futures.
It focuses on footprint delta, cumulative volume delta, absorption, exhaustion,
failed absorption, and contextual filters while staying inside TradingView's
runtime and drawing limits.

## What It Does

- Displays per-candle footprint values:
  - total volume
  - delta
  - cumulative volume delta
- Detects candle-level buy and sell absorption.
- Detects buying and selling exhaustion with optional CVD divergence.
- Tracks failed absorption as an optional continuation signal.
- Adds optional VWAP band and session high/low context filters.
- Builds a lightweight previous-session volume profile approximation from
  per-bar `hlc3` and footprint volume.
- Provides optional chart markers, debug diagnostics, settings export, and
  strategy automation.

## Files

- `ORDER_FLOW_DELTA_CVD.pine` - main Pine Script strategy.
- `ORDER_FLOW_DELTA_CVD_NOTES.md` - detailed implementation notes, assumptions,
  settings, limitations, and validation gates.
- `Task.md` - working plan and development checklist.

## Design Principles

This project is built around a few hard constraints:

- Use only one `request.footprint()` call.
- Avoid `request.security()` to keep request usage and runtime pressure low.
- Keep labels under TradingView's limits with a rolling text-label buffer.
- Gate signal logic on confirmed bars to avoid repainting signals.
- Treat strategy automation separately from indicator signal quality.
- Keep exhaustion warning-only by default in the NQ 5M profile.

## Important Limitations

This is an order-flow heuristic, not a tick-accurate execution engine.

- Absorption is detected at the candle level, not exact price level.
- Previous-session volume profile levels are approximated from bar samples.
- TradingView historical strategy fills are constrained by its broker emulator
  and available lower-timeframe data.
- Bar Magnifier can improve fill simulation, but it does not prove tick-perfect
  historical execution.
- The current script should be manually compiled and validated in TradingView
  after any local edits.

## TradingView Setup

Recommended starting point:

- Chart: `CME_MINI:NQ1!`
- Timeframe: `5 minutes`
- Asset profile input: `NQ 5M`
- Chart type: Candles
- Bar Magnifier: On
- Fill orders on bar close: Off
- Recalculate after order is filled: On
- Recalculate on every tick: Off
- Slippage: at least 1 tick
- Commission: set to your real cost model

The script cannot set the chart symbol, timeframe, visible date range, data feed,
or every Strategy Tester property from Pine inputs. Those must be checked in the
TradingView UI.

## Validation Checklist

Do not treat the automated strategy as proven until:

- The script compiles in TradingView without errors or warnings.
- Footprint data is available for the intended symbol and date range.
- Commission, slippage, sizing, margin, and fill settings are realistic.
- Results survive segmented or walk-forward testing.
- Sensitivity tests around absorption score, ATR stop multiplier, and
  reward/risk do not collapse the edge.
- Debug table output confirms signals fire for the intended reasons.

## Current Verdict

The indicator framework is intentionally high quality for the TradingView/Pine
environment: it combines footprint delta, CVD, absorption, exhaustion, failed
absorption, context filters, non-repainting signal gates, and explicit risk
controls while respecting platform limits.

The automated strategy is not considered proven until it passes live TradingView
compile checks and realistic Strategy Tester validation.
