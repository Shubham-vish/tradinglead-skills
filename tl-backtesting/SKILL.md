---
name: tl-backtesting
description: Use TradingLead to run and inspect Python or Pine Script strategy backtests, applied strategy state, saved runs, presets, comparisons and exports. Owns single-run execution and evidence, not simulator implementation, parameter optimization, manual paper orders or HTML reports.
---

# Backtesting, saved setups and result evidence

Start with [tl-desktop](../tl-desktop/SKILL.md). Read `backtesting.capabilities` and
[commands.md](commands.md). Prefer `backtesting.*`; `simulation.*` names are
compatibility aliases, not a second engine.

The updated chart shows separate Backtest trades, trade labels, positions and protection
legend rows for both Python and Pine results, including automatic reruns.
Their eyes toggle layers; gears open focused Style/Visibility settings with
preview, Apply and Cancel. These are read-only projections of recorded results,
not new calculations or broker orders. Position entries and stop/target levels
can be hidden independently. Trade boxes are detached from their candle arrows;
entry-to-exit paths remain available. Existing viewport/density limits still apply.
The Trades visibility switch is shared with paper closed trades.
The separate Trade labels eye hides entry/exit boxes without hiding arrows,
exact fills, paths or position/protection badges. It remembers the label mode
(none/selected/all) and appearance. Its gear contains label-only settings;
preview/Apply/Cancel and Reset styles do not reset arrow/path/level styles.
The switch is account-local (`tradeLabels`), not a new cloud preference.

On updated frontends, **Trade labels > Style > Placement** groups candle gap,
label-to-arrow distance and label border visibility/colour/thickness. Both
Compact and Extended arrow presets use detached left-aligned label boxes.
**Trades > Style > Arrows** groups height, thickness, candle gap, head length
and head angle. All controls work with both presets; selecting a preset resets
only arrow geometry, preserving gaps, labels and colours. Arrows are one filled silhouette, not separate
head/shaft drawings. Head length fits inside the total height. These app-owned
arrows appear in Desktop screenshots, not native canvas-only chart exports;
unmapped hosts retain a native fallback with fixed head geometry. Head and
border preferences remain account-local for older shared-layout compatibility.
All these edits preview until Apply and Cancel discards unsaved changes.

Newer frontends also expose **Trade Highlight** in Trades style settings:
hover a visible arrow, label, fill or path for one shared details card and
entry-to-exit region; click/tap to pin and Escape to dismiss. The trade table
can preview trades already in the chart projection. Same-marker navigation
keeps exit legs separate. Boundary thickness/style and region opacity use the
same appearance preview/Apply/discard transaction. Open trades end at the last
captured candle, and their SL/TP risk shading remains independent. This is an
app-owned visual, not a separate script indicator or saved user drawing.
Discover `capabilities.chartOptions.drawing` before using these options;
local source support does not establish installed or deployed availability.

Guided synthetic Practice Labs are intentionally human-operated and have no AI
lesson commands. They are not normal-account backtests or
`backtesting.practice` paper sessions; never guess a training scope or redirect
normal-account commands into a lesson.

**Owns:** Running, inspecting and preserving a strategy result through existing
commands. Use [tl-python](../tl-python/SKILL.md) only when authoring or debugging
Python source/SDK usage; a Pine run does not require that skill or Python
runtime readiness. Pine strategy source must follow the discovered backtest
contract, not indicator-only validation.

**Does not own:** Parameter experiments
([tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md)), paper orders
([tl-paper-trading](../tl-paper-trading/SKILL.md)), HTML reports
([tl-research](../tl-research/SKILL.md)), or changes to TradingLead's engine.

## Run deliberately

1. Confirm the active account, chart's feed/symbol/interval and loaded history.
   The command captures that chart context; there are no `account`, `feed`,
   `symbol` or `interval` overrides on `run`/`applyStrategy`. Stop and rediscover
   after an account change.
2. Discover supported strategy output and configuration. State initial
   capital, quantity, instrument model, commission, slippage, warmup, stops and
   targets explicitly where relevant; do not label user assumptions
   exchange-verified.
3. Use `backtesting.run` with source **OR** saved source `id`, setting
   `language:"pine"` for a Pine `strategy()` (Python is the default).
   Python supports `strategyMode:"vectorized"|"sequential"` and parameters;
   Pine is vectorized only and does not accept Python parameters. Pine
   strategies run in Backtesting, not `indicators.apply` or provider scans.
   Pine runs do not require Python execution readiness. Pass a retry key.
   Pine accepts typed `inputs` by declared variable ID and optional explicit
   `pineSettings`: initial capital, quantity type/value, commission type/value,
   integer slippage ticks, pyramiding and long/short margin. Omit overrides to
   preserve declaration defaults. Generic Python config is rejected for Pine.
   Pine parameter experiments on a completed frozen run belong to
   [tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md), including preview,
   explicit measurement and confirmed selected-parameter rerun. Do not invent
   grid fields on `run` or assume TradingView equivalence.
4. The returned run can be `preparing`. Poll `backtesting.get` until a terminal
   result or explicit error. Never report that a merely accepted run completed.
5. Read metrics, trades, events and equity with bounded pages. `cancel`
   requests cancellation; inspect the resulting state afterward.

Python sequential mode sees only completed-prefix candles and post-fill account state.
Its maximum/default is 250 candles; Pine and vectorized Python default to 10,000
and support at most 20,000. Above 10,000 needs the user's in-app approval, which
lasts until local midnight; agents cannot approve. A larger `bars` value then fails
with `LARGE_BACKTEST_APPROVAL_REQUIRED`: ask the user to allow it in the app or use
10,000 or fewer. Existing setups retain explicit saved limits.
The newest candle is excluded. No real broker execution
occurs.

On the TradingLead cloud feed, runs on Nifty 50, Bank Nifty, `XAUUSD`, `XAGUSD`
or `US100` at `1`/`5`/`15` read finished months from month files saved on the
device (see History files in [tl-markets](../tl-markets/SKILL.md)). The first run
on a symbol/interval downloads those months once; later runs, including other
strategies, reuse them and fetch only the current month. Results are unchanged. Source with hard-coded future information is not automatically certified.

Omitted `range` uses the chart's selection; `range:null` fetches the latest closed
source candles up to the cap or source exhaustion, not unlimited history.
An explicit `{from,to}` uses inclusive epoch milliseconds and requires verified
source-session coverage within the cap. Apply pins the period for symbol/timeframe
reruns; chart zoom does not change it. Fetch failure must not produce a shorter
successful backtest. Inspect the returned actual period and candle count.

Python signals are decided at candle close and fill on a later eligible candle. Read
capabilities for ambiguous-bar, stop/target, gap, trailing and accounting rules.
An exit leg is not necessarily a distinct independent position.
Win/loss classification uses net P&L after allocated fees: positive is a win,
negative is a loss, and exact zero is neither. Breakevens remain in the win-rate
denominator and break losing streaks; profit factor excludes zero-P&L legs.

An optional `sessionSchedule` pins explicit user-assumed IANA timezone, ISO
weekdays, regular `open`/`close`, holidays and `specialSessions:[{date,open,close}]`.
Overrides replace the whole session on that local opening date, even on a
holiday or weekend, so evening Muhurat and half-days can be represented.
Hours are explicit assumptions, not an inferred exchange calendar. For example,
`{date:"2025-10-21",open:"18:00",close:"19:00"}` models an assumed evening session;
verify actual exchange hours rather than treating this example as official.
Captured 1-240 minute backtest/replay candles must be in-session and on that
date's opening-time grid. Invalid candles fail, never silently filter or fill
gaps. Calendar candles retain source date buckets. Replay inherits the pinned
schedule; forward uses the same overrides for closures, continuity and next open.

New Pine runs preserve the emulator's actual fills, quantities, allocated fees,
FIFO open lots and candle-close equity, not re-simulated directional signals.
Slippage is in fill prices. Main-report drawdown is candle-close sampled; the
separate emulator report may include intrabar extremes. Older runs labeled
`pine-direction-resimulation-legacy` retain their original evidence and cannot
be compared with `pine-authoritative-v1` runs. `process_orders_on_close` permits
closing-tick fills; `close`/`close_all(immediately=true)` close on that tick independently.
Stop-limit orders activate before their limit leg can fill; limit verification
uses `backtest_fill_limits_assumption` ticks. Slippage applies to market/stop
fills, not limits. Tick/fill recalculation, bar magnifier and standard-OHLC
override flags remain rejected; these historical fills are not real-tick parity.
Primary and authorized secondary history are frozen at the closed-candle
cutoff; source lookahead is still the author's responsibility.

## Source, applied definition and frozen result are different

| Identity | Correct operation |
| --- | --- |
| Saved source `py_…` / `pine_…` | Author/save/read through `pythonIndicators.*` / `indicators.*`; saving does not apply or backtest |
| Applied strategy | `applyStrategy` requires exact `source` text; optional `sourceId` / `revision` identify its saved **draft base**, not verified text equality |
| Frozen result `sim-…` | `get` / revision-pinned `export`; this source, inputs, settings and candles are the evidence, not the current source-library file |
| Preset / saved snapshot | Reusable Python setup / archived result respectively; neither is an applied chart-instance ID |

`run` accepts source **or** `id` plus optional saved `expectedRevision`.
`applyStrategy` takes `source`, optional `sourceId` and `revision`, **not** `id`
or `expectedRevision`. Run labels use `versionSuffix`; Apply labels use
`version`. Saved Python parameters and Pine inputs can supply defaults for
saved-ID runs, but Python `strategyMode` still defaults to vectorized: pass it
explicitly along with config, bars/range and session assumptions when reproducing
a sequential setup. Saved Pine source inputs are not per-run `pineSettings`.
Applied draft runs expose `strategy.baseSource` with `relationship:"draft-base"`;
their `strategy.sourceId/revision` remain null.

## Read evidence without changing the run

- `backtesting.get`: page `trades`, `events`, `equity` or `optimization` (legacy `research`); inspect
  totals, offsets and analytics truncation. `risk` permits explicit regular
  sampling assumptions for annualized statistics; omission does not annualize.
  Use `limit:1-100`. For trades/events/equity, advance `offset` by returned
  `rows.length` until `total` is consumed; those sections do not promise
  `nextOffset`. Optimization/candidate-check pages expose `nextOffset`.
  `risk.samplingBasis:"sessionBars"` requires an explicit user calendar and
  complete observed 1-240 minute session grid. `candidateChecks` pages retained
  compact candidate-check reports; `attemptIndex` selects an earlier retained
  attempt only with section optimization/research.
- `backtesting.export`: stopped runs only. Fix `expectedRevision` across all
  chunks, follow returned offsets, concatenate JSON text and parse only when
  complete. Offsets count UTF-16 code units, not bytes.
- Preserve recorded order/position links and replay cutoffs when explaining
  trades. Do not infer missing entry rationale or confuse queued protection
  with a filled event.
- Report unknown freshness, gaps, adjustments and calendar assumptions
  honestly. Run creation time is not a candle/source timestamp.

Reading newer evidence-enabled runs can persist exposure bookkeeping without
changing their source, candles, execution accounting or revision. Read-only
inspection is not a claim that held-out evidence remains unseen.

`backtesting.compareView`, `paperPreflight` and `paperParity` require Desktop
protocol 2 with `catalog.aliases`; older shells omit them. Discover the exact
live contract before use. Comparison exports are local reviewed saved-run
views, not native chart screenshots. Paper parity executes strategies and
requires explicit confirmation; preflight alone does not prove parity.

## Parallel tabs and original chart restoration

The current source isolates applied strategies by account, research tab, pane
and layout. Refresh restores the recorded result without automatically rerunning
it. Duplicated live tabs fork their research identity. This is same-device
session restoration, not cloud workspace or closed-Desktop-tab recovery.

Use different tabs for concurrent backtests: one backtest/optimization is
admitted per account/tab. Two same-origin execution slots are shared with local
Pine scans; queued work waits rather than creating unlimited workers. Closing
the owning renderer interrupts its work. Different origins and external broker
clients do not share these limits. Installed Desktop behavior is not certified
by this source-only documentation; rediscover the addressed tab.

New chart-captured runs retain an immutable native layout/drawing snapshot and
applied indicator definitions. `chartBinding.restoration:"snapshot-captured"`
distinguishes these from older reference-only results.
`backtesting.restoreChartLayout` requires the stopped run's `runId`,
`expectedRevision`, `confirmed:true` and a retry key. Confirm discarding the
selected pane's unsaved view first. Select the original feed and remove any
applied strategy, replay or appearance preview before restoring.
The action creates a new unnamed layout copy without overwriting the original
named layout or rerunning the backtest. Indicators can recompute and consume
provider history. `loadRequested` is acceptance, not readiness: poll
`chart.getState`, then show the saved result separately.
This command requires protocol 2 with `catalog.aliases`; older shells omit it.

## Separate local stores and cloud copies

| Store | Workflow |
| --- | --- |
| Active runs | `list/get/delete`; current source retains up to 20 runs, including applied strategy results. IndexedDB stores independent compressed records, each bounded to 32 Mi characters raw and 32 MiB stored; the old localStorage store is migrated. The legacy localStorage fallback has a shared 3 MiB stored budget. A 21st `run` fails with `SIMULATION_HISTORY_FULL`. Capacity is not execution concurrency; inspect live capabilities on older builds. |
| History on this device | `libraryList/librarySave/libraryRestore/libraryDelete/libraryMigrate/libraryUpdate/libraryExport/libraryImport`; IndexedDB, up to 1,000 runs / 2 GB (32 MB per run), same in browser and Desktop |
| Reusable complete setups | `presetList/presetGet/presetSave/presetDelete`; source, parameters, mode, config, bars, range and session assumptions |

Active and saved runs enqueue automatic cloud copies. Run info and `cloudSync`
distinguish durable local intent from a receipt confirming the current
generation. Keep local data until cloud confirmation; queued, offline, rejected
and conflict states are not backups. Saved source libraries sync separately;
unsaved drafts and local scan results are not uploaded by run persistence.
The current implementation still has a local-save/outbox crash window and
requires server conditional-create support for safe simultaneous first writes.
Cross-device recovery has not been authenticated in this change.

Read current revisions before mutations. `librarySave` needs the active
`expectedRevision` and `expectedLibraryRevision` (0 only for a new saved copy).
Restore requires a free active slot and does not start execution. Never delete
user runs automatically to make space.
On `SIMULATION_HISTORY_FULL` (20 recent slots full), do not delete anything and do
not stop. Move the oldest runs to History on this device, which keeps every result:
`libraryMigrate {"oldest":5}` (see `details.nextCommand`), then rerun. For long
sweeps, with the user's OK, send `libraryMigrate {"autoMove":true}` once (sent alone;
`false` turns it off); the oldest finished backtest then moves automatically. The
user can do the same from the red banner's **Manage runs**. AI suites may delete
only IDs they created during the same invocation, additionally requiring `AI TEST`
names.
`libraryList` can filter `scope:"all"|"backtest"|"paper"` (paper includes
replay and forward). `libraryUpdate` requires the saved revision and changes
only display name, notes and tags; immutable run evidence is untouched.

Reusable presets currently contain **Python** source only, even though regular
backtests accept both languages. Preset `snapshot` requires `title`, `source`, `parameters`, `config`,
`strategyMode`, `bars`, **explicit** `range` and **explicit** `sessionSchedule`
(null where appropriate). Updating a preset requires its `id` and
`expectedRevision`; no source or strategy runs on save/get. Loading a preset
into the editor is a UI operation, not an invented `presetLoad` command.
The active chart still determines symbol/feed/interval.

`libraryExport {runId}` reads one saved snapshot; `libraryImport {run, summary}`
imports it as a new run. Neither executes source or restores an active run.

**Backup file (all data, including optimization).** To give the user a complete
backup, call `libraryExport {scope?:"all"|"recent"|"history", runIds?}` without
`runId`. It returns `exportId`, `totalChars`, `sha256`, `runs[]` and the first
`text` chunk; repeat with `{exportId, offset: nextOffset}` until `done`, join the
chunks, check the SHA-256 and write a `.json` file. It contains candles, trades,
frozen source and settings, optimization attempts, candidate checks and notes.
A big library can take ~25 s; if a call times out, repeat the same request (the
build is reused). To restore, send the file text to `libraryImport {text, offset,
importId?, done}` in chunks of at most 400,000 characters; runs land in History on
this device and existing runs are reported in `alreadyHere`, never overwritten. The
user can also use History → **Download all/selected** and **Import file**.

Cloud backup is a **separate manual Saved History UI workflow**, when configured
and authorized: save locally, choose Back up on that saved row, and inspect its
confirmed cloud revision. Cloud Restore imports into the local saved library;
`libraryRestore` then needs a free active slot. There are no public
`backtesting.cloud*` commands. `librarySave`/`libraryExport` alone never upload,
and chart-layout/replay preference sync is not a backup of the run ledger.
Do not invoke private cloud clients, tokens or endpoints to fill this command gap.

`compare` compares 2-4 same-sample saved snapshots. Follow pagination and
disclose differing assumptions instead of ranking incompatible runs. All runs
must share feed, symbol, interval, primary candle fingerprint, first/last
candle, mode, lifecycle state and processed horizon. Python
(`shared-simulation`) and Pine (`pine-authoritative-v1`) runs on the same
candles can be compared: the response sets `mixedEngines:true`, lists
`executionModels` and appends an engine caveat. Report that caveat; fill timing,
sizing and fees differ, so do not attribute the gap to strategy logic alone.
Legacy `pine-direction-resimulation-legacy` runs must be rerun first.

## Chart presentation, not execution

- `show` can restore a run's feed/symbol/interval and optionally focus a
  `tradeId`; this is an intentional chart navigation.
  The selected backtest's **Show on chart** toolbar button uses this same
  command, even after removing its strategy. It displays the recorded result;
  it does not reapply the strategy or run a new backtest.
- `getChartOptions` / `setChartOptions` control marker/label/connection/risk
  visibility, styles and future-run date selection without rerunning Python.
  Read `options` (saved), `effectiveOptions` (including preview), and `preview`
  separately. Default `action:"save"` persists immediately. For reversible
  appearance edits, use `action:"preview"`, `previewId:"YOUR_SESSION_ID"` and
  `options`; then `action:"apply"` or `"cancel"` with that ID, omitting
  options/range. Repeated preview replaces that session's patch. Each action
  needs a fresh retry key. Competing user settings are refused, not discarded;
  runtime closure/revocation clears agent previews. Cancellation cannot undo a
  completed Apply. Re-read after uncertain transport outcomes.
  Discover drawing bounds in `capabilities.chartOptions.drawing`: arrow/fill
  widths, leader width/color/style, path font/color/bold/italic and label gap
  are nested `drawing` options; connection layer widths/styles use `styles`.
  Adaptive label placement is automatic, not an execution setting.
  `scriptPlots` maps discovered projection plot keys to visibility booleans;
  `scriptDrawings` toggles Pine drawings/effects/tables independently of trade
  markers/labels. No separate legend-click API is necessary.
- `showSettings` opens the real native chart dialog.
- `removeFromChart` detaches overlays but retains results and does not stop
  a paper clock. `delete` is a separate destructive active-run operation.
- `applyStrategy` attaches one Python or Pine strategy to the chart; read
  `appliedStrategy` for its run/status. Another explicit Apply replaces the
  applied strategy in place, cancels its in-flight run and reruns while retaining
  the auto-rerun choice. `removeStrategy` retains the last run/history. With automatic
  rerun enabled the applied strategy recomputes on chart symbol/interval
  change **while Backtesting and the document are visible**, reconciling when
  reopened. Hidden automatic work is suspended; explicit Run/Apply is separate.
  `setStrategyAutoRerun` explicitly toggles that behavior. Confirm
  chart readiness and the resulting run before treating a rerun as complete;
  applied setup retains inputs, execution settings, bars/range and session
  defaults. `indicators.openDraft` can open its unsaved source in Studio with
  Pine `inputs` and `pineSettings`; a result's source must come from its frozen
  export, never the latest library revision.
- Pine Apply renders supported plots/drawings from the same frozen execution
  with actual fill markers, not another indicator calculation. Visibility and
  native child removal act on the whole owned group and retain the run.
  Projection metadata discloses bounded omitted open-lot levels.
- Python strategy runs render the plots, drawings, hover-level badges and
  tables returned by `Strategy.result(...)` (or the plain result dictionary)
  through the same frozen strategy-visuals layer as Pine, with no
  recalculation. They are captured per run, follow its legend eye, and are
  cleared with it; [tl-python](../tl-python/SKILL.md) documents the schema.
- Backtests reuse paper trading's arrows, multiline entry/exit labels and native
  open-position price/quantity/P&L rays. `labels:"selected"` shows the selected
  exit candle or latest visible exit; `"all"` includes entry labels. Shared
  text-field and drawing settings apply to both. Same-candle exit legs are
  grouped on-chart without dropping ledger rows. Backtest levels are read-only;
  paper close/protection actions are never offered on a completed backtest.

### Apply, edit, reapply and reload safely

Read `appliedStrategy` after Apply, then poll its accepted `liveRunId` through
`get`. Apply acknowledgement is not run completion. Reapply the exact edited
source and complete desired setup; saving the library source alone changes
neither an existing applied definition nor a frozen result.

The last completed report survives a failed/cancelled replacement and exhausted
chart-transition retries. Inspect `stale`, `failedRunId`, `error` and bounded
`diagnostics`; stale results are not evidence for the current setup/chart.
Only a successful replacement discards the previous owned report. Capacity
recovery uses applied-lifecycle ownership/recorded attempt IDs, never matching
titles or source text; unrelated manual runs and unowned legacy failures are
not automatically reclaimed. The known-good result is not pre-deleted.

`persistence:"local"` confirms only the applied definition's local save.
`"session-only"` / `persistenceError` means edited text survives in memory, not
necessarily reload. The native **Retry saving strategy** button retries saving
without running; there is no corresponding public retry command. Do not reapply,
reload or delete storage merely to retry persistence. On reload a durable
definition restores and may recompute when the visible chart is ready; with
auto-rerun off it reuses retained evidence. This differs from paper clocks,
which never automatically resume.

Runtime diagnostics expose bounded allowlisted types, source coordinates and
fixed remediation, not arbitrary tracebacks, paths or secret-bearing messages.
Unknown details stay unavailable; never bypass the safe projection with private
diagnostic execution.

These describe current source contracts, not proof that an older packaged app
has them. Rediscover the addressed tab's capabilities before sending new fields.

For Python or Pine sweep/holdout/walk-forward use
[tl-backtesting-optimization](../tl-backtesting-optimization/SKILL.md); for replay and forward
paper use [tl-paper-trading](../tl-paper-trading/SKILL.md). Publish a saved HTML
explanation through [tl-research](../tl-research/SKILL.md), not a new backtest.

## Operator sequence and verification boundary

Historical Desktop exercise used INFY 1D on the default feed; this is not
installed-app acceptance of every current additive field or the latest lifecycle
fixes. Rediscover a ready addressed tab. Run from `TradingLead-Desktop` with
`--tab` and a fresh `--key` for every mutation:

1. `chart.open` → poll `chart.getState` until `ready:true` with the requested interval.
2. `backtesting.capabilities` (and `pythonIndicators.capabilities` for the
   `strategy-ema-sdk` Python example).
3. Pine: `backtesting.run` with `--source-file strategy.pine` and
   `{"language":"pine","bars":500,"inputs":{...},"versionSuffix":"v1"}`.
   Python: same command with `{"language":"python","parameters":{...}}`.
4. Poll `backtesting.get` until `completed`; read `metrics`, `analytics`, then
   page `trades`/`events`/`equity`. Add `risk` only with explicit sampling assumptions.
5. `backtesting.optimize` `mode:"sweep"` on the completed run (Pine `grid` uses
   declared input IDs); read `get` `section:"optimization"`.
6. `librarySave` each stopped run with current `expectedRevision` and
   `expectedLibraryRevision:0` for a new saved copy; then `compare` compatible
   same-sample saved IDs. A later optimization changes the active revision;
   reread it before saving. Existing copies need their current library revision.
7. Chart: `studies.apply` (built-in), `indicators.apply` (Pine indicator),
   `pythonIndicators.apply`, `backtesting.applyStrategy`; verify with `chart.snapshot`.
8. Clean up only what you created: `removeStrategy`, `indicators.remove`,
   `pythonIndicators.remove`, `studies.remove`, `delete`, `libraryDelete`.
