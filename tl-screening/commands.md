# tl-screening command reference

Source-only snapshot from an isolated frontend registry; installed Desktop execution is not certified. Rediscover live availability before use.
Use explicit tab targeting and inspect the final JSON status. Do not guess IDs or grant permissions.

Do not infer grant permissions from `mutates`: Desktop discovery can omit structured grant metadata. Read [tl-desktop](../tl-desktop/SKILL.md) for the verified local-change versus cloud-watchlist access rules.

## `screening.getState`

Read mounted Scanner draft, revisions and run status without opening it. Unmounted: ready:false, draft:null. Use screening.show to open. Requires real sign-in.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `screening.show`

Switch the visible Scanner or Scanned History view without running or changing rules. Leaving historical results clears that comparison.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `view` | scanner\|history; history requires advertised support. |

## `screening.catalog`

Read server presets, fields, SQL schema, original strategy catalog and account limits. Strategy discovery failures are explicit; does not scan or open Scanner.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `screening.listUniverses`

List available active, saved watchlist, flagged and predefined category choices. Explicit symbols are also supported. Does not open Scanner.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `screening.configure`

Replace the visible rules and optionally select a universe, without executing. Read getState first.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `definition` | Complete preset/custom/sql/classic/indicator definition without tickers; use catalog. Classic uses screeners:[{name,parameters}] from the advertised strategy catalog. Indicator (only when catalog.indicator.available) uses script:{language:pine\|python, savedId (account library ID; source is frozen, library unchanged) or source, inputs? keyed by Pine variable ID, strategyMode?:sequential} and condition:{kind:output\|color\|marker\|alert\|strategy per catalog.indicator.condition_kinds_by_language, output? (plot id/exact title; alert title), operator?, value? (number; color hex/rgb()/color.name; alert exact message; strategy long\|short), within_bars:1-100 closed bars}. getState reports sourceBytes, never source. |
| `universe` | Optional {kind:active\|watchlist\|flag\|category\|symbols,name?,tickers?}. |
| `expectedRevision` | Required visible draft revision from getState. |

## `screening.run`

Start the visible preset/custom/SQL/Classic/indicator scan once. Consumes allowance, including cache hits. Poll getResults; no automatic retry.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, network, panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `expectedRevision` | Required current visible draft revision. |
| `cacheMode` | Optional refresh or prefer_cache (matching result under 60s); requires advertised support. Classic is refresh-only. |

## `screening.getResults`

Read this visible run's bounded results, warnings and pagination. Closing Scan cancels pending work; with Scanner closed returns RUN_NOT_FOUND without opening it.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Required ID from run. |
| `offset` | Optional zero-based row offset. |
| `limit` | Optional 1-25 rows, default 10. |

## `screening.cancel`

Cancel the current visible run; Scanner closed: RUN_NOT_FOUND, never opens. Submitted server work may count toward allowance.

Retry key: **not required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Required ID from run. |

## `screening.getAnalysis`

Read the actual visible results grid, discovered column IDs, analysis revision and paged filtered rows across all pages. No query; never opens Scanner.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Current completed run/history ID. |
| `offset` | Optional filtered-row offset, 0-1000. |
| `limit` | Optional 1-25 rows, default 10. |
| `columnOffset` | Optional column offset, 0-10000. |
| `columnLimit` | Optional 1-50 columns, default 25. |

## `screening.setAnalysis`

Change the actual grid's display/filter/selection without scanning. Discover column IDs and revision through getAnalysis first. Scanner closed: RUN_NOT_FOUND.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Current completed run/history ID. |
| `expectedAnalysisRevision` | Current positive analysis revision. |
| `search` | Optional search text, at most 500 characters. |
| `filters` | Replace filters with up to 20 {columnId,operator,value?}; at most two AND conditions per column; operators eq\|neq\|gt\|gte\|lt\|lte\|contains\|startsWith\|endsWith\|blank\|notBlank; typed values. |
| `sort` | Replace sorting with up to 20 {columnId,direction:asc\|desc}. |
| `hiddenColumns` | Replace hidden metric columns with up to 200 discovered IDs. |
| `selectedTickers` | Replace selection with up to 2500 unique canonical returned tickers; hidden selections do not refine. |
| `expanded` | Optional boolean: open/close expanded analysis. |
| `reset` | Optional true to reset the grid; cannot combine with other changes. |

## `screening.refine`

Use the actual filtered or filtered-selected grid stocks as the next universe, retaining prior metric stages. Does not execute; configure next rules without universe, then run. Scanner closed: RUN_NOT_FOUND.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Current completed run/history ID. |
| `expectedRevision` | Current draft revision. |
| `expectedAnalysisRevision` | Current grid revision from getAnalysis. |
| `scope` | filtered\|selected; includes all filtered pages, excludes hidden selections. |

## `screening.listSaved`

Refresh this account's cloud-saved screener metadata. Does not load, run or open Scanner.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `offset` | Optional zero-based offset. |
| `limit` | Optional 1-25 items, default 10. |

## `screening.listHistory`

List this account's retained completed scans, not saved screener rules. Uncharged, no execution; does not open Scanner.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `offset` | Optional zero-based offset. |
| `limit` | Optional 1-25 metadata items, default 10. |

## `screening.openHistory`

Open a persisted result snapshot in the visible scanner. Does not rerun, consume allowance or change the current draft/universe. Use returned runId with getResults.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Discovered scan history ID. |

## `screening.useHistorySettings`

Copy the currently opened historical scan's rules and original stocks into the visible draft. No execution; starts an independent comparison on next run. Scanner closed: RUN_NOT_FOUND.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Currently opened historical run ID. |
| `expectedRevision` | Current draft revision. |

## `screening.deleteHistory`

Delete only this account's immutable scan snapshot, not saved rules. Requires real sign-in, cloud-write grant and retry key.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, panel, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Discovered scan history ID. |

## `screening.load`

Load saved rules into the visible UI without running; retain the currently selected universe.

Retry key: **not required**. External local-assistant access is still required.
Effects: **panel, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Saved screener ID. |
| `expectedRevision` | Required current visible draft revision. |

## `screening.save`

Persist visible rules to this account's cloud storage. Requires real sign-in, cloud-write grant and retry key. Updates need id and etag; omitted id creates a copy.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, panel, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `name` | 1-120 characters. |
| `description` | Optional description up to 1000 characters. |
| `id` | Optional saved ID. |
| `etag` | Required with id. |
| `expectedRevision` | Required current visible draft revision. |

## `screening.delete`

Delete a cloud-saved screener at its current etag. Requires cloud-write grant and retry key; leaves the visible draft intact.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, panel, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Saved screener ID. |
| `etag` | Current saved etag. |

## `screening.schedules`

Read cloud scan schedules or open review for the loaded saved rule. Start/stop only in app.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network, panel**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `review` | Optional true to show controls. |

## `screener.listCapabilities`

Discover supported backend screeners and their actual parameters before running a scan.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `screener.run`

Start an authenticated, plan-limited cloud scan without changing the grid. Every run consumes account allowance and reads current stored data, not streaming quotes. Poll getResults.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `tickers` | 1-500 canonical tickers, subject to account limits |
| `screeners` | 1-5 {name, parameters} from listCapabilities |
| `source` | Optional: default only. Broker-backed scanning is not available. |
| `refreshCache` | Optional legacy boolean; current screening always reads fresh. |

## `screener.getResults`

Read an owned scan's status, results, evidence and source timestamps.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Scan identifier returned by run. |

## `screener.cancel`

Cancel an owned scan. This does not undo a saved watchlist.

Retry key: **not required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Scan identifier returned by run. |

## `providerScreener.listCapabilities`

Discover bounded Desktop broker-candle screening, available providers, TLScript-Pine runtime requirements and closed-bar policy. Separate from SQL-backed screeners.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `providerScreener.run`

Paced local Pine/Python scan over 1-50 provider symbols. Python requires isolated Desktop runtime. No secondary data or provider fallback. Excludes newest candle; inspect timestamps. Consumes provider quota.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, code, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `language` | Optional pine (default) or python. |
| `feed` | Explicit registered Desktop history provider. |
| `tickers` | 1-50 unique canonical tickers. |
| `source` | Indicator source; execution and transport limits apply. |
| `inputs` | Optional string, finite-number or boolean inputs, at most 8000 serialized characters. |
| `interval` | Explicit supported chart resolution. |
| `plotIndex` | Optional nonnegative runtime numeric plot index, default 0. |
| `condition` | {operator:gt\|gte\|lt\|lte\|eq,value:finite number} |
| `bars` | Optional 2-1000 history bars, default 500. |

## `providerScreener.getResults`

Read local progress or an account-owned saved scan. Detached running snapshots are labelled interrupted and never resume automatically. No source or raw candle arrays are returned.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Local provider run ID. |

## `providerScreener.listHistory`

List account-owned saved local scans, recovering cloud copies when available. Up to 100 scans; source is retained privately with each snapshot, not returned in this listing.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

Parameters: `{}`.

## `providerScreener.deleteHistory`

Explicitly delete a saved scan and queue its cloud deletion. Cancel a scan in its owning tab first. Requires local write permission and an idempotency key.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `runId` | Saved local provider run ID. |

## `providerScreener.cancel`

Cancel a local broker scan and its pending history request. Does not undo watchlist writes or broker quota already consumed.

Retry key: **not required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `runId` | Local provider run ID. |
