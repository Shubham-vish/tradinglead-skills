---
name: tl-journal
description: Manage TradingLead trade, daily, weekly, monthly and trading-compass journals. Read/create/update/delete/recover reviews, filter reviews by type/date/text, copy them as Markdown or JSON for AI analysis, add hand-entered trades, import executions, risk plans, playbooks, image attachments and saved paper/replay snapshots; page trade evidence, run per-currency reports and read journal insights (feelings, setups, mistakes, plan, hold time, revenge trades) with an AI coaching prompt. Saved account records only, never broker orders or source-session edits.
---

# Trading journal

Start with [tl-desktop](../tl-desktop/SKILL.md) for connection, explicit tab
targeting and access. Discover the addressed tab's `journal.*` commands before
using [the command contract](commands.md). This is a source-only addition until
the running tab advertises these commands; a skill bundle is not deployment.

## Read, edit, verify

1. List the appropriate section: `reviews`, `trades`, `imports`, `plans`,
   `playbooks`, `media` or `snapshots`. Follow `nextOffset` until null.
2. Read the exact saved ID with `get`, or a derived lifecycle with `trade`.
   Preserve the current `revision` and all fields you are not changing.
3. Write with a fresh `idempotencyKey` and `expectedRevision`. Use zero only
   for new IDs. Updates replace the complete review/record, not a field patch.
4. Read back the same ID. A local revision and `cloudPending:true` mean saved
   on this device, not confirmed on another device.

Retry the identical command with the same key after an uncertain response.
After a revision conflict, re-read, merge the intended change explicitly and
use a new key. Never increment a revision by guessing or overwrite a user's
unsaved draft. All reads/writes belong to the currently signed-in account;
there is no caller-supplied owner or broker execution permission.

## Review CRUD

The chart right rail has **Journal**. Open it with the advertised
`workspace.openSidebar` panel `journal`. Trade-row Journal buttons in broker
positions/fills, live paper sessions and replay/backtests open the same
account-owned editor; outside charts they open a journal dialog.

Trade reviews accept optional `trade` metadata: `symbol`, `side` (`long` or
`short`), `currency` (three uppercase letters), `source`, `reference`,
`entryTime`, `exitTime`, `entryPrice`, `exitPrice`, `quantity`, `amount`, `pnl`,
`executionTime`, `executionPrice`, `stopPrice`, `targetPrice`, `fees`, `mfe`/`mae`
(non-negative price distances) and `exitReason` (`stop`, `target`, `manual`,
`trailing`, `square-off`, `time`). Times are epoch milliseconds. Unknown
numbers are null; negative P&L is allowed. These editable annotations never
change executions or performance calculations. An isolated broker fill does
not establish entry/exit or position direction.

UI evidence supports image upload and Ctrl+V/Cmd+V anywhere in an open review,
plus **Capture chart** followed by full-chart or rectangular region selection.
Capture uses the active pane as it appears now; it does not restore historical
trade-time candles. Review the preview before attaching. UI images are limited
to 2 MB and 12 attachments per review; command transport limits below are smaller.

`annotate` creates, updates and recovers reviews. `kind` is `trade`, `day`,
`week`, `month` or `goals`. `period` is a stable trade ID, YYYY-MM-DD, a Monday
YYYY-MM-DD, YYYY-MM, or `compass`, respectively. Daily periods follow the UI's
Asia/Kolkata journal dates. Use the returned review ID for read/delete; do not
confuse a trade ID with its review ID.

`fields` supports `plan`, `execution`, `lesson`, `next`, `tags`, `mood`,
`discipline` and `status` (`draft` or `reviewed`). Trade reviews also take the
quick-review fields `setup`, `emotion` and `mistakes` (comma lists, e.g.
`"Calm, FOMO"`), `followedPlan` (`yes`/`no`) and `rating` (`1`-`5` execution
stars); use `""` when unknown. Status is required; reviewed entries need
reflection text or a quick-review field. Text fields allow 12,000 characters;
tags allow 300, title 300. Ask for the trader's subjective assessment rather
than inventing emotions, discipline ratings or lessons as observed facts.

```json
{"type":"journal.annotate","params":{"review":{"kind":"day","period":"2026-12-14","title":"Session review","fields":{"plan":"Wait for a confirmed retest.","status":"draft"}},"expectedRevision":0},"idempotencyKey":"journal-day-create-001"}
```

## Find, copy and export reviews

`list` section `reviews` and `export` accept the same filters as the UI's
**All reviews** library: `kind` (trade/day/week/month/goals), `from` and `to`
(inclusive YYYY-MM-DD journal days) and `query` (case-insensitive text over
title, period, symbol and every note field). Filters are rejected on other
sections. A note's day is its period date, the first day of a month review,
the trade's exit/execution/entry day, or else its last update.

`export` is read-only and returns the filtered notes as structured Markdown
(`format` default, the same text the UI's **Copy** button produces) or JSON
(`format:"json"`; `{exportedAt,count,notes:[{type,period,title,status,updatedAt,trade,fields}]}`).
Content comes in 64,000-character slices: append `content` and repeat with
`offset:nextOffset` until it is null. Use it when the trader asks to summarise,
analyse or share their journal.

```json
{"type":"journal.export","params":{"kind":"day","from":"2026-12-01","to":"2026-12-31","query":"breakout"}}
```

Excel (.xlsx) and PDF files are UI downloads from the **Export** menu; the
bridge cannot save files for the user. Produce those from the JSON if needed.

## Add a trade by hand

`addTrade` records one closed round trip in the **Broker, imported & manual trades**
ledger, exactly like the UI's **Add trade** form. `trade` needs `symbol`,
`side` (`long`/`short`), `quantity`, `entryPrice`, `exitPrice`, `entryTime` and
`exitTime` (epoch milliseconds or ISO strings with an offset); `charges`
defaults to 0 and `currency` to the symbol's currency (INR for NSE/BSE). Exit
must follow entry. Pass a stable `id` you can reuse: retrying the same `id`
returns `alreadyAdded:true` rather than a second trade. The response gives
`tradeId` (for `trade`, `plan` or a trade review) and `netPnl`. It is ledger
evidence only, never a broker or paper order.

```json
{"type":"journal.addTrade","params":{"id":"tcs-2026-12-10","trade":{"symbol":"NSE:TCS-EQ","side":"long","quantity":10,"entryPrice":4100,"exitPrice":4132.5,"entryTime":"2026-12-10T09:20:00+05:30","exitTime":"2026-12-10T10:05:00+05:30","charges":24}},"idempotencyKey":"journal-addtrade-tcs-001"}
```

Ask for every price, quantity and time; never invent fills. For several
trades from a broker file prefer `importCsv`.

## Broker trades

While the Desktop app is open with a connected broker (Zerodha Kite, Fyers or
an extra Fyers account), the journal saves that day's broker fills into
**Broker, imported & manual trades** every few minutes, labelled with the
broker and client ID (for example `Zerodha Kite · AB1234`). They stay in the
journal after the broker disconnects. Broker books carry no charges, so those
trades show gross P&L marked "before charges" and are left out of `report`
statistics until charges are known. Users can turn this off with the "Save my
broker trades to the journal" checkbox. Read them like any import (`list`
section `imports` / `trades`); do not re-import the same fills by CSV.

## Other record CRUD

`saveRecord` takes `{id,kind,data}` and `expectedRevision`. Choose a stable
new ID beginning with the kind and `:`; reuse it on retries. Do not send
`account`, `revision`, `deleted`, `originalData` or cloud/storage metadata.

| Kind | Data |
| --- | --- |
| `import` | `{fills,startsFlat,coverage?}`. 1-10,000 fills. Each has source, brokerAccount, executionId, symbol, side (`buy`/`sell`), quantity, price, time (epoch milliseconds), currency; optional product, multiplier and fees. Unknown multiplier/fees are null, not zero. |
| `plan` | `{entry,stop,target,quantity,multiplier,costs,setup,notes}`; unknown numbers null. ID must be `plan:` plus an existing saved trade ID. `journal.plan` is the equivalent convenience command. |
| `playbook` | `{title,fields}`. Title 1-100 characters, review fields as above. Templates retain draft status. |
| `media` | `{target,image,name?,stage?}`. Target is the review ID used by the UI, image is a PNG/JPEG/WebP base64 data URL, stage before/during/after. At most 12 attachments per target. |
| `snapshot` | `{source,sessions}`. Source paper/replay. At most 500 unique sessions shaped `{session:{id,...},trades:[...]}`. Trade evidence uses id, epoch-second time, transaction_type BUY/SELL, exchange, tradingsymbol, quantity, average_price, optional entry_time, pnl, currency, multiplier and product. Preserve source fields from real evidence, never invent fills. |

Snapshot IDs can be `snapshot:paper`/`snapshot:replay` (the UI inclusion slots)
or explicitly named batches. Overlapping sessions use the last stored snapshot
in record-ID order; avoid overlapping batches, and update the original slot
when correcting included evidence. The mounted UI may also overlay current
unsaved session evidence; command reports use saved snapshots only.

```json
{"type":"journal.saveRecord","params":{"record":{"id":"playbook:retest","kind":"playbook","data":{"title":"Retest","fields":{"plan":"Wait for confirmation.","status":"draft"}}},"expectedRevision":0},"idempotencyKey":"journal-playbook-create-001"}
```

Prefer `importCsv` for execution files. Use the exact same stable `source` and
`brokerAccount` on subsequent imports. An order ID is not an execution ID.
`startsFlat:true` requires verified opening history, not merely today's fills.
Original imports survive correction; read `get` section `original` to inspect
them. Contradictory duplicates across batches reject the entire save.

The transport allows **1.9 MB JSON per journal command**, including base64 and
escaped text. Resize an image to fit (roughly 1.4 MB binary or less), or split
imports/snapshots. Do not split a flat-start import in a way that claims every
later batch begins flat. UI upload limits are separate.

## Delete and recover

Use `delete` with collection `entries` or `records`, exact ID and positive
current revision. It hides the record and retains a tombstone; it is not secure
erasure. There is no cascading removal. Read/list with `includeDeleted:true`,
then recover using `annotate` or `saveRecord` with its latest revision and
retained data. CSV re-import never silently recovers an intentionally deleted
batch.

Derived trades are not editable records. Correct or delete the exact import
or saved snapshot explicitly; this changes derived analytics, not a broker,
source paper session or dependent review. Never delete source evidence merely
to improve reported performance.

## Bounded reads and analytics

- `list`/`get`/`trade` return 50 rows by default, at most 100. Follow
  `nextOffset`; repeated reads are current state, not a frozen multi-page export.
  Compare record revisions while assembling pages and restart if changed.
- Import `get` pages current or original fills. Snapshot `get` pages session
  summaries; pass `sessionId` to page that session's trades.
- Attachment `get` defaults to metadata. Section `image` returns successive
  64,000-character slices of the data URL, using character offsets.
- `report` includes saved imports and included paper/replay snapshots.
  Complete-trade performance excludes unknown opening inventory, exit-only
  evidence, open trades and missing costs/multipliers. Costs overrides are
  estimates. Currencies remain separate; the curve is realised P&L, not equity.

- `insights` reads saved closed trades (imports, manual trades) in one
  currency (default: the one with most trades), optionally limited by UTC exit
  day `from`/`to`, merges each trade's review quick fields and returns `stats`,
  `reviewedTrades` and up to eight `insights` `{id,tone,title,detail}`. Fewer
  than five trades returns no insights. `coachPrompt:true` adds a ready-made
  prompt for an AI coach. Patterns are correlations from the trader's own
  tags, not advice.

```json
{"type":"journal.insights","params":{"from":"2026-12-01","coachPrompt":true}}
```

Fresh broker reads belong to [tl-portfolio](../tl-portfolio/SKILL.md);
source practice sessions belong to [tl-paper-trading](../tl-paper-trading/SKILL.md).
Cloud sync/conflict choices, bulk backup/restore, native capture, xlsx/PDF
downloads and the panel's view preferences (Write as note vs guided, open
tab, **Trades from** source, library filters, "Ask to journal when a paper
trade closes", "Show journaled trades on chart"; synced per account) remain UI
workflows. These commands do not certify deployed backend support, cloud
receipts, full broker history or live order execution.
