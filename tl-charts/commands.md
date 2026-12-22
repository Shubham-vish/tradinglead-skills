# tl-charts command reference

Source-only snapshot from an isolated frontend registry; installed Desktop execution is not certified. Rediscover live availability before use.
Use explicit tab targeting and inspect the final JSON status. Do not guess IDs or grant permissions.

Do not infer grant permissions from `mutates`: Desktop discovery can omit structured grant metadata. Read [tl-desktop](../tl-desktop/SKILL.md) for the verified local-change versus cloud-watchlist access rules.

## `chart.share`

Create a 7-day read-only link, revoke it, or copy to a new saved layout.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `action` | create\|revoke\|copy |
| `id` | Share id for revoke/copy. |

## `chart.viewState`

Read bounded native chart view/scale/timezone and drawing toolbar state.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `chart.setView`

Set native view; ranges request positioning, not verified history. Symbol/interval: chart.open. Date: guarded navigator.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `rightOffset` | Optional -10000..10000 bars. |
| `barSpacing` | Optional 0.5..100 CSS px. |
| `scrollToRealtime` | Optional true: latest revealed bar during replay, never enables live. |
| `chartType` | Optional named chart type. |
| `priceScale` | {mode?:normal\|percent\|log,autoScale?:boolean,range?:{from,to} prices; range turns autoScale off; replay-safe} |
| `visibleRange` | {preset:5y\|1y\|6m\|3m\|1m\|5d\|1d} OR {from,to} epoch seconds |
| `goToDate` | UTC date, offset ISO timestamp, or epoch seconds. |
| `timezone` | Available timezone ID from viewState. |
| `legend` | {ohlcVisible:boolean} |
| `mainSeriesVisible` | Optional boolean. |

## `chart.compare`

List/add/remove native Compare/Overlay only; never other studies. Adds use selected feed; no fallback.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `action` | list\|add\|remove |
| `symbol` | Required for add. |
| `kind` | Optional add: compare (default)\|overlay. |
| `id` | Exact listed id for remove. |
| `offset` | Optional list offset. |
| `limit` | Optional list 1-50. |

## `chart.action`

Request native toolbar action. Screenshot returns bounded PNG, not a file. Replay guards undo/redo/date/compare.

Retry key: **required**. External local-assistant access is still required.
Effects: **panel, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `action` | undo\|redo\|settings\|screenshot\|fullscreen\|resetScale\|objectTree\|compareDialog\|goToDate |
| `enabled` | Required boolean only for fullscreen. |

## `drawings.list`

Page user drawings on the active chart: id/tool/name/text, points, style, visibleOn, shownOnCurrentInterval, visible/locked, plus chart symbol/interval and layout save state. Excludes managed visuals. catalog:true instead returns every drawable tool with its point count, style keys and visibleOn presets.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `catalog` | Optional true: return the tool catalog instead of drawings. |
| `group` | Optional catalog group: trend-line\|gann-and-fibonacci\|patterns\|prediction-and-measurement\|geometric-shapes\|annotation. |
| `tool` | Optional tool filter. |
| `name` | Optional case-insensitive name contains. |
| `offset` | Optional 0-10000. |
| `limit` | Optional 1-50, default 50. |

## `drawings.create`

Draw on the active chart: one drawing, or items[] (1-50, all-or-nothing). Points are {time epoch seconds, price}; count per tool from drawings.list {catalog:true}. Optional label text, Object-tree name, style, fib levels, saved template and timeframe visibility.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `tool` | Tool id from the catalog. |
| `points` | {time,price}[] with the tool's point count. |
| `text` | Optional label/text, max 500. |
| `name` | Optional Object-tree name, max 80 (tag AI drawings). |
| `style` | Optional {color,width 1-10,lineStyle solid\|dotted\|dashed,extendLeft,extendRight,fillColor,fillOpacity 0-100,textColor,fontSize 6-72,bold,italic,labelAlign left\|center\|right,labelPosition top\|middle\|bottom,showPrice,borderColor}. Colors #RRGGBB[AA] or rgb[a](). |
| `levels` | Optional fib levels: numbers or {value,color}, 1-24. |
| `visibleOn` | Optional preset all\|intraday\|daily-and-above\|current-only\|current-and-above\|current-and-below, or {seconds\|minutes\|hours\|days\|weeks\|months: true\|[from,to]\|false, ticks, ranges}. |
| `template` | Optional saved drawing template name for this tool (style only; applied before style). |
| `locked` | Optional boolean. |
| `position` | Optional long_position/short_position {stop, target} prices; entry is the first point. |
| `items` | Optional batch of 1-50 objects with the fields above; exclusive with them. |

## `drawings.update`

Change up to 50 exact user drawing IDs: show/hide, lock, remove, move points (one ID), text, name, style, fib levels, template, timeframe visibility or z-order. Preflights all; rolls back on failure. saveTemplate stores one drawing's style as a named template.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `ids` | 1-50 unique IDs from list. |
| `visible` | Optional boolean. |
| `locked` | Optional boolean. |
| `remove` | Optional true; exclusive with other changes. |
| `points` | Optional new points; one ID, same count. |
| `text` | Optional text. |
| `name` | Optional name. |
| `style` | Optional, as drawings.create. |
| `levels` | Optional, as drawings.create. |
| `visibleOn` | Optional, as drawings.create. |
| `template` | Optional saved template name. |
| `zOrder` | Optional front\|back. |
| `position` | Optional, as drawings.create (positions only). |
| `saveTemplate` | Optional {name 1-80, replace?:true}: one ID; saves its style (no text/points) as an account template for its tool, after other changes. |

## `drawings.setMode`

Set drawing modes/tool or reorder existing favorites. Confirmed removeAll deletes all user drawings, preserving managed visuals.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `tool` | Optional drawing/cursor/brush/measure/zoom tool. |
| `magnet` | Optional boolean. |
| `lockAll` | Optional boolean. |
| `hideAll` | Optional boolean. |
| `favoriteOrder` | All current favorite tool IDs from chart.viewState, ordered; max 50. |
| `removeAll` | Optional true. |
| `confirm` | Required true only with removeAll. |

## `studyTemplates.manage`

Native indicator templates, not drawing styles/layouts. Apply replaces native studies only, preserving symbol/interval; no replay. Indicator grant/retry key required, including list.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.
Local indicator/backtesting grant required.

| Parameter | Contract |
| --- | --- |
| `action` | list\|save\|apply\|delete |
| `name` | Required except list; max 80. |
| `replace` | save only: true to overwrite. |
| `confirm` | Required true for apply/delete. |
| `offset` | list only, 0-10000. |
| `limit` | list only, 1-50. |

## `layout.workspaces`

List account-owned research workspaces and cloud status; local copies remain available offline.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

Parameters: `{}`.

## `layout.workspace`

Save all panes/strategy settings or open an independent copy in a new tab without rerunning backtests. Delete removes only the saved workspace. Results sync separately.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, navigate, code, quota, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `action` | save\|open\|delete |
| `name` | Required for save: 1-80 characters. |
| `id` | Required for open/delete: workspace ID. |
| `confirmed` | Required true for delete. |

## `layout.getState`

Read split-chart layout: active pane, maximized pane, split sizes and each pane's last symbol/feed/interval. chart.*/studies.*/indicators.* always target the active pane.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `saved` | Optional boolean: also list up to 50 saved chart layouts (needs sign-in). |

## `layout.set`

Change split layout (up to 8 charts), split or close a pane, active pane (retargets chart.* commands), focus/restore, split sizes, fullscreen or pane linking.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, panel, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `layout` | single\|columns\|rows\|left\|right\|top\|bottom\|columns3\|rows3\|grid\|columns4\|rows4\|left3\|top3\|grid5\|columns5\|grid6\|grid6v\|grid8\|grid8v |
| `split` | {pane?, direction: right\|down\|left\|up}: split a pane (default active); the new chart copies it and becomes active |
| `closePane` | Pane id to close (needs 2+ charts, not during replay) |
| `activePane` | Pane id in layout |
| `maximize` | bool |
| `horizontal` | 25-75 |
| `vertical` | 25-75 |
| `fullscreen` | bool |
| `sync` | {symbol?,interval?,drawings?} bools: active pane drives symbol/interval; drawings copy between panes on the same symbol and feed |

## `layout.saved`

Save the active pane's chart as a named saved layout, or load a saved layout id (from layout.getState saved:true) into the active pane, replacing its chart.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, panel, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `action` | save\|load. |
| `name` | save: 1-64 chars. |
| `id` | load: saved layout id. |

## `grid.getState`

Read the mounted Chart Grid: settings, universe, ranking, paging and a bounded page of card symbols with load status.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `offset` | Optional 0-499 card offset. |
| `limit` | Optional 1-100, default 24. |
| `options` | Optional boolean: include universe choices (max 200). |

## `grid.configure`

Change the mounted Chart Grid; source/sort/filter/paging changes reset page. Verify with grid.getState.

Retry key: **required**. External local-assistant access is still required.
Effects: **panel, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `universe` | getState option |
| `timeframe` | 5-1M |
| `candles` | 50-500 |
| `density` | size |
| `pageSize` | 6\|12\|18\|24 |
| `paging` | pages\|more |
| `indicators` | sma20\|ema50 |
| `volume` | bool |
| `sort` | {field,direction} |
| `filters` | partial; null clears |
| `page` | 1-based |
| `linkTimeframe` | bool |
| `refresh` | true |
| `chartIndicators` | copy\|basic |
| `theme` | id |
| `width` | px |
| `expanded` | bool |
| `openCard` | page symbol to active chart |
| `panel` | close\|openPage, alone |

## `grid.open`

Open the Chart Grid sidebar, optionally with explicit symbols or a completed visible scan's tickers in grid order.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `symbols` | 1-500 tickers |
| `runId` | Screening runId |
| `scope` | all\|filtered\|selected scan rows |
| `label` | 1-120 chars |
| `timeframe` | Optional |
| `candles` | Optional |
| `pageSize` | Optional |

## `chart.getState`

Read active chart context and history/live/navigation status. ready=widget only; poll dataReady (verified candles) before reading data. feedCatalog reports broker-catalog issues separately from error. Receipt time is not market freshness.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `chart.snapshot`

Export chart bars/study values without fetching. Check timestamps, completeness and truncation.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `bars` | Optional 1-25 trailing rows, default 5. |

## `chart.setLive`

Toggle supported live updates; may use broker quota. Requires AI access. Verify chart.getState.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `enabled` | Required boolean |

## `chart.reload`

Request history reload; may use provider quota. Verify readiness with chart.getState.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `chart.navigateHistory`

Browse bounded history. Never ends replay or enables live. Verify chart.getState.navigation.

Retry key: **not required**. External local-assistant access is still required.
Effects: **navigate, quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `action` | date\|latest\|previous\|retry |
| `date` | YYYY-MM-DD; required only for date |

## `chart.replayControl`

Control native manual Bar Replay; select opens the chart's notice and candle picker for user interaction. Other actions require an active native cursor. play/pause are idempotent (no-op when already in that state; response has playing and changed) and also drive an open paper session's toolbar playback; speed also sets paper playback cadence (virtual only; returns speed); other paper actions use backtesting commands. Requires local write approval and retry key. Inspect chart.getState.replay afterward.

Retry key: **required**. External local-assistant access is still required.
Effects: **navigate, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `action` | select\|play\|pause\|step\|speed\|end |
| `speed` | Required only for speed: 0.1-200 bars per second. |

## `studies.list`

Page native study names from the ready chart; not Pine source.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `offset` | Optional nonnegative offset. |
| `limit` | Optional 1-100, default 50. |

## `studies.inputs`

Read a discovered study's input types, defaults, bounds and options.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `name` | Exact name from studies.list. |

## `studies.apply`

Add a native study; no source execution/removals. Requires indicator grant and retry key. Verify chart.snapshot.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.
Local indicator/backtesting grant required.

| Parameter | Contract |
| --- | --- |
| `name` | Exact discovered study name. |
| `inputs` | Optional map of declared IDs to primitive values. |

## `studies.applied`

List bounded, unmanaged native studies on this chart with exact entity IDs and visibility. Excludes Pine, Python and backtest studies.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `offset` | Optional nonnegative offset. |
| `limit` | Optional 1-100, default 50. |

## `studies.setVisibility`

Toggle one exact built-in native study, never a managed script or drawing. Requires matching current visibility, indicator grant and retry key.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.
Local indicator/backtesting grant required.

| Parameter | Contract |
| --- | --- |
| `entityId` | Exact ID from studies.applied. |
| `name` | Exact study name from studies.applied. |
| `expectedVisible` | Current boolean visibility. |
| `visible` | Desired boolean visibility. |

## `studies.remove`

Remove one exact built-in native study only. Requires matching current visibility, indicator grant and retry key. Does not delete saved source or drawings.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.
Local indicator/backtesting grant required.

| Parameter | Contract |
| --- | --- |
| `entityId` | Exact ID from studies.applied. |
| `name` | Exact study name from studies.applied. |
| `expectedVisible` | Current boolean visibility. |

## `drawingTemplates.state`

Read the single selected editable user drawing and its type. No chart change or template contents.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `drawingTemplates.list`

List saved drawing template names for a tool (no selection needed), or for the selected drawing via entityId+type. No template contents.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `tool` | Tool id from drawings.list {catalog:true}; exclusive with entityId/type. |
| `entityId` | Selected drawing ID from state. |
| `type` | Selected drawing type from state. |
| `offset` | Optional nonnegative offset. |
| `limit` | Optional 1-50, default 50. |

## `drawingTemplates.apply`

Apply an exact saved template to the currently selected user drawing. Requires sign-in, local write approval and retry key; never creates or deletes drawings.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `entityId` | Selected drawing ID from state. |
| `type` | Selected drawing type from state. |
| `name` | Exact saved name from list. |

## `feeds.list`

Discover chart feeds. Inspect discovery.status: failed broker discovery returns only default with an explicit error and bounded discovery.reason, never cached brokers. Chart feeds do not change the backend screening source.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `chart.open`

Navigate this tab to an explicit symbol, chart feed and interval. This is not a broker trade.

Retry key: **not required**. External local-assistant access is still required.
Effects: **navigate, quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `symbol` | Canonical ticker |
| `feed` | Explicit provider ID or default |
| `interval` | Explicit resolution, e.g. 1D |
