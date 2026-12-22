# tl-journal command reference

Source-only snapshot from an isolated frontend registry; installed Desktop execution is not certified. Rediscover live availability before use.
Use explicit tab targeting and inspect the final JSON status. Do not guess IDs or grant permissions.

Do not infer grant permissions from `mutates`: Desktop discovery can omit structured grant metadata. Read [tl-desktop](../tl-desktop/SKILL.md) for the verified local-change versus cloud-watchlist access rules.

## `journal.list`

Read account-owned reviews, saved trade lifecycles or record metadata. Includes explicitly saved paper/replay snapshots, not unfetched sessions or live broker history. Device storage; no broker calls.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `section` | Required reviews\|trades\|imports\|plans\|playbooks\|media\|snapshots. |
| `includeDeleted` | Optional boolean, default false; include retained deleted records. |
| `source` | Optional exact execution source. |
| `brokerAccount` | Optional exact broker account reference. |
| `symbol` | Optional symbol substring. |
| `offset` | Optional nonnegative row offset. |
| `limit` | Optional 1-100; default 50. |
| `kind` | Optional trade\|day\|week\|month\|goals. |
| `from` | Optional YYYY-MM-DD; notes on or after this journal day. |
| `to` | Optional YYYY-MM-DD; notes on or before this journal day. |
| `query` | Optional text matched against title, period, symbol and note fields. |

## `journal.get`

Read one review or record, including its revision. Fills and snapshot sessions/trades are paged. Media defaults to metadata; image returns bounded data-URL chunks. Original import evidence is retained separately.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `collection` | Required entries\|records. |
| `id` | Required saved record ID. |
| `includeDeleted` | Optional boolean, default false; include retained deleted records. |
| `section` | Optional data (default)\|original (imports)\|image (media). |
| `sessionId` | Optional exact snapshot session ID to page its trades. |
| `offset` | Optional row offset, or character offset for image. |
| `limit` | Optional 1-100 rows; image chunks are fixed at 64000 characters. |

## `journal.annotate`

Create, replace or recover a trade/day/week/month/compass review at its exact revision. Unsaved UI drafts remain untouched. Saved locally with pending cloud state.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `review` | Required {kind,period,title,fields}; optional trade metadata for trade reviews: symbol,side,currency,source,reference,entryTime,exitTime,entryPrice,exitPrice,quantity,amount,pnl,executionTime,executionPrice,stopPrice,targetPrice,fees,mfe,mae (price distances),exitReason stop\|target\|manual\|trailing\|square-off\|time. Times are epoch milliseconds; unknown numbers null. Fields plan,execution,lesson,next,tags,mood,discipline,status; trade quick review setup, emotion and mistakes (comma lists), followedPlan yes\|no, rating 1-5 (empty when unknown); reviewed status needs text or a quick field; optional writingMode guided\|freeform and note (Markdown, up to 60000 characters). Compass kind is goals, period compass. |
| `expectedRevision` | Required current revision, or 0 to create. Read again after conflicts; never guess. |

## `journal.plan`

Create, replace or recover user-recorded initial risk and setup for a saved trade. Never modifies broker orders.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `tradeId` | Required ID from journal.list trades. |
| `plan` | Required {entry,stop,target,quantity,multiplier,costs,setup,notes}; unknown numbers null. |
| `expectedRevision` | Required current revision, or 0 to create. Read again after conflicts; never guess. |

## `journal.saveRecord`

Create, replace or recover an import, risk plan, playbook, image attachment or session snapshot. Whole-record replacement; exact revision required. Original import evidence retained; conflicting execution IDs rejected atomically. Never modifies source sessions or broker orders.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `record` | Required {id,kind,data}. Kinds import\|plan\|playbook\|media\|snapshot; see journal skill for schemas. No account or storage metadata accepted. |
| `expectedRevision` | Required current revision, or 0 to create. Read again after conflicts; never guess. |

## `journal.delete`

Soft-delete one saved review or record at its current revision. Retains evidence and cloud tombstone; no cascade. Derived trades cannot be deleted directly: explicitly delete/correct their import or snapshot. Source ledgers and broker orders are unchanged.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `collection` | Required entries\|records. |
| `id` | Required saved record ID. |
| `expectedRevision` | Required positive current revision. |

## `journal.trade`

Read one derived saved trade with paged allocated fills. Includes saved paper/replay evidence with explicit coverage. Never edits a broker or source ledger.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `tradeId` | Required ID from journal.list trades. |
| `offset` | Optional nonnegative row offset. |
| `limit` | Optional 1-100; default 50. |

## `journal.importCsv`

Import at most 10,000 execution rows (2 MB CSV). Deduplicates stable account execution IDs and preserves source evidence. Missing costs/multipliers remain unknown. Deleted imports must be recovered explicitly, not silently recreated.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `csv` | Execution CSV with executionId,symbol,side,quantity,price,time,currency and optional product,fees,multiplier. |
| `source` | Stable source namespace, e.g. kite. |
| `brokerAccount` | Stable broker account reference; never reuse for another account. |
| `startsFlat` | Required boolean: true only with confirmed complete history from flat. |

## `journal.export`

Copy saved reviews as structured Markdown (ready to paste into any AI) or JSON, filtered like the All reviews library. Returns 64000-character slices; follow nextOffset. Read-only.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `format` | Optional markdown (default)\|json. |
| `kind` | Optional trade\|day\|week\|month\|goals. |
| `from` | Optional YYYY-MM-DD; notes on or after this journal day. |
| `to` | Optional YYYY-MM-DD; notes on or before this journal day. |
| `query` | Optional text matched against title, period, symbol and note fields. |
| `offset` | Optional character offset. |

## `journal.addTrade`

Add one hand-entered closed trade (entry and exit) to the Imported & manual trades ledger, like the UI's Add trade form. Retrying the same id is a no-op. Never places broker orders.

Retry key: **required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `id` | Required stable key for this trade, 1-60 letters, digits, - or _; reuse it on retries. |
| `trade` | Required {symbol,side long\|short,quantity,entryPrice,exitPrice,entryTime,exitTime,charges?,currency?}. Times are epoch milliseconds or ISO strings; charges default 0; currency defaults from the symbol. |

## `journal.insights`

Patterns (feelings, setups, mistakes, plan, hold time, revenge trades, stars) and stats from saved closed trades with their reviews. Needs 5+ trades; one currency; read-only.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `currency` | Optional ISO currency; default the one with most trades. |
| `from` | Optional first UTC exit day YYYY-MM-DD. |
| `to` | Optional last UTC exit day YYYY-MM-DD. |
| `coachPrompt` | Optional boolean; add an AI coaching prompt. |

## `journal.report`

Per-currency realised P&L, drawdown, holding times and R from saved imports and included session snapshots. Unknown-start, exit-only, open and unknown-cost trades excluded; no currency conversion or live broker read.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `source` | Optional exact execution source. |
| `brokerAccount` | Optional exact broker account reference. |
| `symbol` | Optional symbol substring. |
