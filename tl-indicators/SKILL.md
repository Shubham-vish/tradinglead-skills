---
name: tl-indicators
description: Plan, create and refine TradingLead chart indicators. Define calculations, inputs, non-repainting behavior and visual design; choose native studies, Pine Script or Python; route validation, saved source and chart instances to tl-pine or tl-python. Not strategy execution, parameter optimization or implementation work.
---

# Indicator planning and creation

Start with [tl-desktop](../tl-desktop/SKILL.md) to target the correct chart
and discover installed capabilities. This skill owns the indicator design
workflow, not a duplicate command catalog; see [command routes](commands.md).

## Choose the correct workflow

| Need | Owner |
| --- | --- |
| Existing native indicator or indicator template | [tl-charts](../tl-charts/SKILL.md) |
| Pine v5/v6 source, chart-native plots and drawings | [tl-pine](../tl-pine/SKILL.md) |
| Python calculations, supported packages and custom chart output | [tl-python](../tl-python/SKILL.md) |
| Entry/exit orders, costs, fills and performance | [tl-backtesting](../tl-backtesting/SKILL.md), plus the source-language skill |
| Parameter sweeps, holdout and walk-forward | [tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md) |
| Multi-symbol screening | [tl-screening](../tl-screening/SKILL.md) |
| Saved alerts and delivery | [tl-alerts](../tl-alerts/SKILL.md) |
| Manual replay or forward simulated trading | [tl-paper-trading](../tl-paper-trading/SKILL.md) |

Pine Script support is a documented subset, not full TradingView parity.
Use `indicators.listCapabilities` or `pythonIndicators.capabilities`
before choosing syntax, packages, visuals or execution mode. Python Desktop
SDK scripts and browser-compatible Python have different requirements.
Do not convert between languages automatically or replace a dirty draft.

## Plan before authoring

1. Define one observable purpose: what the indicator measures, its formula
   and the decisions it helps interpret. An indicator signal is not an order
   or evidence of profitability.
2. Record the feed, symbol, interval, session/timezone and required history.
   Specify warmup, missing bars, zero denominators and unavailable secondary
   data. Do not silently substitute another feed.
3. Define typed adjustable inputs, defaults, ranges and expected extremes.
   State whether signals use closed bars or can change intrabar, how
   higher-timeframe confirmation works and where repainting can occur.
4. Design only necessary plots, overlay/pane placement, colors, labels,
   tables and visibility. Keep dense chart annotations readable. Do not
   assume a visual is supported merely because Pine or Python has similar syntax.
5. Choose a small baseline and a few observable cases: normal history,
   warmup/insufficient data, a boundary input and any session or timeframe
   transition relevant to the formula. Define expected results before coding.

For trade-style visuals in an ordinary indicator, use the
[Pine visual authoring guide](../tl-pine/SKILL.md#parameterized-backgrounds-overlays-and-trade-style-annotations)
or Python's documented `plots`/`fills`/`linefills`/`drawings`/`tables`.
Both can compose backgrounds, bounded highlights, connections and label
tooltips/hover price levels; they do not inherit all backtest renderer controls.
Separate fill/border visibility, expose meaningful geometry/appearance inputs,
and verify the installed renderer instead of promising arbitrary hover events
or exact pixel parity.

## Author, validate and verify

Use the selected language owner's workflow. Validate the exact source;
compiler success proves neither numeric correctness nor rendering.
Python syntax/AST validation is separate from execution. Pine strategy
declarations compile in Studio but run through Backtesting, not indicator Apply.

Inspect existing source and applied instances before writes. Saving is
optional and does not apply; applying does not save. Updating an existing
instance is explicit. Source ID/revision, stable instance ID and native
entity ID are different identities; reread revisions after a conflict.

Apply to the intended chart only when requested. Check calculation values
against the planned cases and inspect actual plots, annotations, inputs and
appearance on that chart. Verify refresh/update, visibility and removal
where affected, without modifying unrelated studies or user data.
Keep exact source and report data/runtime limitations rather than claiming
unsupported correctness, cloud sync or deployment.

Sharing, code-hidden publications and paid licensing have separate access
rules. Follow the language owner's library/sharing instructions; a saved
script is not a publication or license. Do not infer command availability
for publication, scanner filters or alerts from chart Apply.
