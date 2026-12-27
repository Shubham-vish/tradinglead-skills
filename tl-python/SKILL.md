---
name: tl-python
description: Author and manage isolated TradingLead Python indicators and strategy source. Use for syntax-only validation, calculate(bars, params), typed inputs, plots/drawings, saved source history, apply/update and named appearance settings. Desktop Strategy SDK requirements differ from browser-compatible Python; no live broker orders.
---

# TradingLead Python authoring and indicators

For indicator design and language selection, start with
[tl-indicators](../tl-indicators/SKILL.md); Pine Script source belongs to
[tl-pine](../tl-pine/SKILL.md).

Start with [tl-desktop](../tl-desktop/SKILL.md). Read
`pythonIndicators.capabilities` before execution; exact commands are in
[commands.md](commands.md).

Close an opened Pine/Python Inputs or Style dialog with
`indicators.closeSettings {"discard":false}` and a unique retry key. This needs
the indicator grant, never applies edits, and refuses busy or dirty dialogs.
Use `discard:true` only when explicitly discarding unsaved dialog changes.
Removing its indicator also closes the associated dialog.
Python errors expose stable codes and safe bounded guidance/diagnostics.
Installed Desktop 0.1.7 still replaces top-level `PYTHON_*` messages with
`Command failed.`; actionable top-level messages need the newer Desktop bridge.

**Owns:** Writing/revising Python source and using the existing source-library
and indicator commands. Strategy execution and result evidence belong to
[tl-backtesting](../tl-backtesting/SKILL.md); parameter experiments belong to
[tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md). This is not the
implementation guide for changing TradingLead's Python runtime or simulator.

## Browser-only learner handoff

The CLI command workflow starts through Desktop. A learner using only the
website instead uses the existing **Indicator Studio > Python** UI; do not ask
them to run Desktop discovery commands as a prerequisite for browser authoring.

1. Open the intended chart and wait for its candles. Open Studio's Python tab,
   preserving any existing draft. Choose ordinary dictionary-returning
   `calculate(bars, params)` source for a browser-compatible lesson, not a
   template importing the Desktop-only `tradinglead` SDK.
2. Open **Runtime** and inspect its detailed status, messages and package
   availability. **Refresh runtime status** rechecks readiness; it is not an
   installer. Browser feature, network/package-load or isolation failures are
   blockers, not permission for unrestricted execution or another data feed.
3. Review the editor's syntax diagnostics separately from runtime readiness.
   Editing, an empty Problems list or saving does not establish successful
   calculation. If the checker is unavailable, record that rather than a pass.
4. Save deliberately when a library is available and inspect its confirmation;
   sign-in may be required. Otherwise preserve a local copy without claiming a
   cloud save. Review **Parameters** and any selected existing chart instance.
5. Only when ready and authorized, use **Run on chart** (or the selected
   instance's update action), then inspect **On chart**, runtime errors and
   actual plotted values. A ready status alone is not execution evidence.

If the UI says Desktop is required or Run remains disabled, inspect Runtime
and the action's reason; never bypass the control. Keep the lesson at
authoring/review until a supported runtime and successful normal run are
verified. Do not promise browser execution from this guide or a source-code
capability alone. Guided Practice Labs remain separate human-operated lessons.

## Runtime and data contract

Check `executionReady` in the `pythonIndicators.capabilities` response and the
addressed tab's runtime details before executing. Browser-compatible
standard-library/NumPy/pandas indicators may run in a disposable browser
sandbox; the bundled `tradinglead` Strategy SDK, native/OS packages and hard
process isolation require Desktop. Neither case permits unrestricted host
Python, filesystem/network access or a silent runtime substitution. Saving
source is possible without executing it; **save is not syntax validation**.
`pythonIndicators.validate` checks syntax with the isolated AST checker
without running imports or calculations. Inspect `valid` and `diagnostics`;
`validation:"syntax-only"` does not certify strategy correctness. An
unavailable checker is an error.

The entry point is `calculate(bars, params)`, or
`calculate(bars, params, context)` for declared secondary datasets. Bars are chronological OHLCV
dictionaries; `time` is milliseconds, `volume` can be `None`. Output values
must align to the input candles: scalar plots use finite numbers or `None`,
while `candles`/`bars` plots use OHLC dictionaries or `None`.

```python
# @input {"id":"enabled","type":"bool","default":true,"group":"Display"}
def calculate(bars, params):
    return {
        "title": "Close reference",
        "overlay": True,
        "plots": [{
            "id": "close",
            "title": "Close",
            "color": "#22c55e",
            "values": [bar["close"] if params.get("enabled", True) else None for bar in bars]
        }]
    }
```

Keep plot IDs stable so appearance survives replacement/restoration. Drawings
are bounded and use returned input-bar timestamps; discover supported shapes.
Discover current runtime limits for candles, plots and drawings. There is no
fixed source-character cap; storage, the 2 MiB command/transport budgets and
runtime limits still apply. Leave room for the complete request envelope.

### Badges with hover levels and tables

Python has the same badge and table primitives as Pine.

- **Badge** drawing (Pine `label.new`):
  `{"id","shape":"badge","points":[{time,price}],"text","color","style":{"textColor","direction":"down|up|none","fontSize","bold"},"tooltip","levels":[{"price","name","color"}]}`.
  - `tooltip` (up to 2000 characters) and `levels` (1-20) are badge-only.
  - Hovering draws one dashed live price line per level, so a badge can
    highlight one level or several.
- **Tables** (Pine `table.new`): top-level `"tables"` (at most 20) of
  `{"id","position":"top_right",...,"rows":[[str|cell|None]],"merges":[{startCol,startRow,endCol,endRow}]}`.
  - Sizes run from 1-100 rows by 1-100 columns.
  - Cell keys are `text`, `bgColor`, `textColor`, `size`, `halign`, `valign`,
    `tooltip`, `bold`, `italic`, `monospace`, `width` and `height`.
  - Table ids must not reuse plot or drawing ids.
  - Tables follow the indicator's eye, and a tables-only result is valid.
- The Desktop SDK provides `badge()`, `level()`, `table()` and `cell()`;
  `indicator(..., tables=)` and `Strategy.result(..., tables=)` accept them.
- The `badges-table` capability example shows the plain dictionary form.
- Strategy plots, drawings, badges and tables also render with the backtest
  run (frozen to that run).
- Pine-style visuals share Pine's renderer (indicators and backtests):
  - plot `style` `"background"` (`bgcolor`) or `"barcolor"`: one bool/number/None
    per bar, `color`, optional `colors` and `transparency` 0-100.
  - plot `style` `"shape"` (`plotshape`) or `"char"` (`plotchar`): `shape`
    (arrow/triangle up/down, circle, cross, xcross, diamond, square, flag,
    label_up/down) or `char` (1-4), `location` above/below/absolute, `text`,
    `textColor`, `size`. Pane indicators need `location: "absolute"` prices.
  - top-level `fills` `{id, plot1, plot2, color, colors, transparency, fillGaps}`
    between line/linebr/stepline plots.
  - drawing `shape: "polyline"` (2-1000 points, `closed`, `curved`,
    `style.backgroundColor`) and top-level `linefills` `{id, line1, line2,
    color, transparency}` between trend_line/ray/extended_line drawings.
  - The `pine-visuals` capability example ("Python Pine-style Visuals") uses
    all of them. Only `arrow_up`/`arrow_down` markers are native chart shapes;
    other shapes render as anchored text glyphs.
  - SDK helpers: `bgcolor()`, `barcolor()`, `marker()`, `fill()`,
    `polyline()`, `linefill()`; pass `fills=`/`linefills=` to `indicator()` or
    `Strategy.result()`.

Typed `# @input` JSON comments support `int`, `float`, `bool`, `string`, `enum`,
`color` (`#RRGGBB`) and `null`, plus
title/group/description/min/max/step/options. Keep domain validation in
Python too. Read the runtime's current parameter limits before use. Validated finite JSON
parameters may include nested objects and arrays; `_simulation` is reserved.
The sweep grid in [tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md)
still requires flat parameter keys and bounded candidates.

Optional `# @data` JSON comments declare same-provider secondary datasets; for
example `# @data {"id":"daily","timeframe":"1D","bars":1000}`. Read supplied
`context["datasets"]["daily"]["bars"]` and align backward by `closeTime`, never
by the higher-timeframe open time or a future value. Missing provider data is
an error, not permission to fetch it from Python. Input values do not rewrite
these declarations. Discover the full contract and limits in capabilities.

## Account source and chart lifecycle

1. Read capabilities/examples, inspect the chart and optionally run
   `pythonIndicators.validate`; syntax-only success is not an execution test.
2. Optionally call `pythonIndicators.save` with title, source and parameters.
   Updates need the current `expectedRevision`; `replace:true` explicitly
   replaces a same-title saved item. Reread after a conflict.
   Source is cached locally and synchronized to the account library when
   configured/authorized. Inspect cloud confirmation: `persisted:true` alone
   is not proof of cross-device storage. Offline/conflicting writes retain
   the local source and report their state.
3. `pythonIndicators.apply` executes source **OR** a saved `id`; use a retry
   key. Supplying `instanceId` updates that applied instance; `entityId` is
   the alternative target, not an additional simultaneous target.
   Optional `strategyMode` selects vectorized/sequential for this chart
   instance; omission uses the saved mode. Saving can also retain the mode.
4. Inspect `pythonIndicators.applied` for status, error, plot metadata and
   provenance. Inspect plotted values through `chart.snapshot`.
5. Treat failures and missing-runtime diagnostics explicitly; do not fabricate
   a successful result or silently substitute a different data source.

`list/get/history/restore/delete` manage saved source. Restoration creates a
new source revision. `remove` detaches an applied instance and owned drawings,
not its saved source. Stable instance IDs, native entity IDs and library IDs
are distinct; none is a backtest `runId`. On `apply`, omitting `parameters`
uses the saved parameters (or `{}` for inline source); supplying `parameters`
replaces that object, not a deep merge. Include the values you need to retain.

External save/apply show their result in Studio by default; use
`showInStudio:false` for deliberate headless work. Inspect `data.studio`:
`status:"error",operationCompleted:true` means the mutation succeeded but
Studio could not show it. Preserve returned IDs and dirty drafts; resolve the
blocker and retry only `indicators.openEditor`, not the completed save/apply.

The shared `indicators.openEditor` command opens Studio, waits for mounting and
selects Python automatically. Supply exactly one saved `id`, stable applied
`instanceId` (preferred), or current native `entityId`. Applied snapshots reopen
their exact source, parameters, execution mode and update target without running
Python. Clean editors refresh; dirty drafts, restoring targets and noneditable
source are protected. `indicators.editorState.visible` reports actual host
visibility, separately from the embedded editor's `open` state.

For an unsaved handoff, use `indicators.openDraft` with `language:"python"`
and nonempty `source`, optionally `title`; this command has no Python
`parameters` or `strategyMode` field. A nonempty Python draft starts with `{}`
parameters and retains the editor's execution mode; use explicit save/apply
parameters for reproducible execution. To request the toolbar's guided **New**
draft, send exactly `{"source":"","language":"python"}` with a retry key.
It seeds guidance comments only, clears saved/update identity,
and does not compile, execute or alter chart instances. Whitespace-only source is
invalid. A manually emptied editor is not repopulated. Python recovers its
local draft after editor remount: exact source (including empty text), title,
raw parameter text and execution mode are scoped to the account or guest on
this browser/device. This is not a saved library revision or cross-device
sync, and recovery does not execute or reapply the script. Practice Labs use
their separate workspace and do not read/write this normal-account draft.
If local storage reports a failure, copy the draft before closing.

Opening source/New preserves dirty drafts and refuses `DRAFT_DIRTY` or `BUSY`;
save/discard locally or wait rather than inventing a discard override. Cancelled
requests do not roll back completed writes: inspect the library/applied state
before retrying with the same key and identical parameters. Studio opening
exits native chart fullscreen before showing its dock; `STUDIO_NOT_VISIBLE`
requires resolving visibility, not reapplying a study. Read `editorState.dock`;
there is no command to select Studio's right/window docking mode.

`showInputs` opens typed calculation controls; user Apply is explicit.
Programmatic recalculation uses `apply` with new parameters and the existing
target. `setVisibility` and `showSettings` do not run Python. Named appearance
is also programmable: use a stable `instanceId` OR primary applied `entityId` with
`pythonIndicators.getSettings`, preserve the full returned snapshot as
`expected`, clone/edit supported style fields as `settings`, then call
`pythonIndicators.setSettings` with a retry key. Preserve plot IDs/order and
metadata; reread on conflict. It does not recalculate or save source.
For defaults, separately read `getSettings` with `defaults:true`. Copy desired
default style/visibility fields into `settings` and pass `reset:["style"]`,
`["visibility"]` or both to clear those retained overrides. Keep the unmodified
**current**, not default, snapshot as `expected`. Stable targets tolerate native
entity replacement but never silently select a different logical study.

## Manual and unavailable surfaces

Runtime installation/setup, editor clipboard/AI-fix controls, library backup
import/export and cloud-conflict resolution remain UI workflows, not commands.
Do not invoke host Python or private diagnostics to fill those gaps.
The command catalog has no Python restore-queue retry command; inspect
`pythonIndicators.applied` restore errors and use Studio recovery. Reapplying
requires exact source or a saved ID even when updating an `instanceId`.
Source and isolated-test evidence do not establish installed Desktop/native
rendering or account-cloud readiness; discover the intended tab separately.

## Strategies are separate from indicator plotting

Capabilities include current source examples such as `strategy-ema-sdk` and
`sequential`; discover them rather than guessing imports or SDK methods.
`from tradinglead import Strategy, ta` is the bundled strategy/TA surface.
The shared Studio Docs browser describes the actual supported functions.

Running/applying an indicator draws visuals. It does **not** evaluate a
backtest just because the source also returns strategy decisions. Use
[tl-backtesting](../tl-backtesting/SKILL.md) for execution and analytics.
Sequential mode supplies prefix-only candles and post-fill account state;
vectorized mode has a different causality guarantee. Neither certifies
hard-coded future information. No live broker orders are supported.
