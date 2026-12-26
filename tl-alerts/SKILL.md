---
name: tl-alerts
description: Set up TradingLead chart and cloud alerts. Read cross-run Activity and delivery receipts, preview and manage hosted runs and groups, configure HTTPS webhooks, check reach, link Telegram/WhatsApp and test channels. Use tl-screening for scheduled saved screens and simulated fills. Activation and browser push stay in-app. No broker orders.
---

# TradingLead alerts and notifications

Start with [tl-desktop](../tl-desktop/SKILL.md) for connection, grants and
retries. Exact fields: [commands.md](commands.md). Discover the commands on the
intended tab before use. The **Alerts** right-sidebar panel is
`workspace.openSidebar {"panel":"alerts"}`.

## Two alert systems — pick the right one

| | Chart alerts (`alerts.*`) | Server alerts (`execution.*`) |
| --- | --- | --- |
| Where it runs | Keep Charts open and signed in; older builds may require the panel open | On TradingLead servers, app closed or open |
| Trigger | Horizontal or trendline, last/close/wick depending on feed | Closed candles (level/trend), Pine/Python, or recorded order flow if offered |
| Notifies | In-app Live card only | Available linked channels, including WhatsApp, Telegram, push and HTTPS webhooks |
| Multi-ticker | No | Pine groups only; respect the worker limit, never over 100 |
| Starts | Immediately on create | Created **inactive**; the user activates it in-app |

For **stocks entering or leaving a saved screen**, use
[tl-screening](../tl-screening/SKILL.md), not a hosted run per stock. Check
`notifications.read` first. Require `screening.schedules` and
`screening.catalog` → `capabilities.schedules:true`. Read schedules with
`screening.schedules {}`. Open `{"review":true}` only after confirming the
saved rule and stock list. Starting and stopping remain in the Scanner.
SQL screens must return `ticker`. Paper simulation is optional and separate
from the user's Paper account.

If the user wants "alert me on my phone" or "when the app is closed", that is a
**server alert plus a notification channel**. Chart alerts never leave the app.

## Fast path: check first, write only what was requested

Check the live descriptor, not just the skill revision. If `execution.read.what`
offers `preflight`, this single read checks the worker and builds the exact
definition without saving, sending messages or uploading code:

```json
{"type":"execution.read","params":{"what":"preflight","spec":{"name":"TCS level","symbol":"NSE:TCS-EQ","interval":"5m","trigger":{"type":"price","level":4000,"direction":"above","priceSource":"close"}}}}
```

- `readyForPreview:false`: report `blocker.code` and `blocker.message`. Each
  `sources` entry lists `dataSource`, usable `intervals` in seconds, `excluded`
  tickers, `priceOnly`, `exactCatalog` and requested-interval `maxLookback`.
  Resolve ambiguity with an explicit `spec.dataSource`. Never silently replace
  a venue, drop tickers, change timeframe or convert to on-device monitoring.
- `readyForPreview:true`: use the returned `definition` and `definitionHash`
  directly at step 7. `workflow` describes consent, preview count, creation and
  the in-app handoff. Check `notifications.read` independently for phone delivery.
  A missing exact catalog means membership is unverified, not that all symbols work.
- On older builds use steps 5-6. A legacy builder can put gold on Yahoo NSE:
  **reject that combination**. A chart symbol or draft never proves coverage.
  `yahoo/nse` is NSE equity only. Never assume a new source is live.
- For a dry run stop before writes. For a historical test stop after preview.
  A test notification is a separate real send. Never auto-send one.

## Complete AI-driven setup (server alert to phone)

1. **Account and grants.** `workspace.getState` must show `authenticated` and
   `allowAgentWrites`. Without the write grant every change fails with
   `APPROVAL_REQUIRED`; agents cannot grant it.
2. **Where would alerts go now?** `notifications.read {}` returns `reach`
   (channels that would receive an alert right now) plus each channel's
   `linked`/`enabled`/`mutedUntil` and browser-push `devices`.
3. **Link a channel** if `reach` is empty and the user agrees:
   `notifications.manage {"operation":"link","channel":"telegram"}` returns a
   one-time `url` (`t.me`/`wa.me`) with `expiresAt`. Give the URL to the user;
   **they** must open it and press Start (Telegram) or send the prefilled
   message (WhatsApp). Poll `notifications.read` every few seconds until
   `channels.telegram.linked` is true; stop at `expiresAt` and offer a new link.
   Browser push needs the browser permission prompt, so open that tab with
   `workspace.openSidebar {"panel":"alerts","section":"notifications"}` and ask
   the user to press "Turn on in this browser". An open panel refreshes by
   itself after your `notifications.manage` changes and when the window regains focus.
4. **Test** only when the user asked or agreed (it sends a real message):
   `notifications.manage {"operation":"test","channel":"telegram"}`. Per-channel
   result `sent` means the provider accepted it, not that it was read;
   `skipped` carries `detail` (`not_linked`, `paused`, `plan_required`). Max 5
   tests per 10 minutes (`NOTIFY_RATE_LIMITED`).
5. **Check the server.** `execution.read {"what":"capabilities"}`: needs
   `enabled`, a ready worker, the `kinds`/`languages` you need, `modes`
   containing `signals`, and a `dataSources` entry. Copy `provider`, `source`,
   an offered `intervals` value (seconds) and an `adjustments` value from it.
   Respect `limits` (including active-run slots and group size).
6. **Build the definition** instead of hand-writing it:
   `execution.read {"what":"definition","spec":{...}}` returns the exact
   definition v1 and `definitionHash` the Cloud alert form would produce (same
   data-source, adjustment, trading-hours and script-trigger rules), plus
   `symbols`, `tradingHours`, `script` (kind, `events`/`condition`) and `next`.
   Nothing is saved. Spec: `name`; `symbol`, or `symbols` (up to 100, Pine
   scripts only; take them from `watchlists.list` or a Cloud Scanner result);
   `interval` (`"15"`, `"15m"`, `"1h"`, `"1D"`, or a number of seconds);
   optional `dataSource` `"provider/source"`, `adjustment`, `lookbackBars`
   (default 100 on price-only feeds, otherwise 300), `frequency` (default `once_per_bar`); `trigger`:
   - `{"type":"price","level":4000,"direction":"above|below|either|touch","priceSource":"close|wick"}`
   - `{"type":"trend","points":[{"time":T1,"price":P1},{"time":T2,"price":P2}],"direction":"above"}`
     Use epoch seconds, not milliseconds.
   - Only if `flow.event` and the explicit venue are offered: `{"type":"flow","types":["sweep"],"side":"any","cooldownSeconds":300}`.
     Use `interval:60`, the exact `tlflow/<venue>` source and no candle settings.
     Optional `minNotional` in USD. Types: whale, sweep, burst, absorption,
     iceberg, pulled_wall, liquidation. This uses recorded events, not candles.
   - `{"type":"script","language":"pine|python","source":SRC,"inputs":{},"target":"events|condition","output":"Basis","direction":"above","level":N}`.
     Read a saved script's `source`/`inputs` with `indicators.get` (Pine) or
     `pythonIndicators.get`. Pine scripts with `alert()`/`alertcondition()` or
     strategies default to `events`; plain indicators need `condition` with an
     `output` (plot id or title; a preview result lists `plots`). Python
     strategies need `"pythonKind":"strategy"`.
7. **Preview** the exact definition (below):
   `execution.manage {"operation":"preview","definition":{...}}`, then poll
   `execution.read {"what":"preview","id":PREVIEW_ID}` until `succeeded` or
   `failed`. Show the user the preview result (historical signals) before
   continuing. Check the hash and expiry before creating. Poll the same preview
   ID with bounded backoff, not repeated submissions. For a group keep at most
   three previews in flight, check each symbol's own hash and stop on any failure.
8. **Create inactive.** Single ticker:
   `{"operation":"createRun","definition":SAME,"previewId":PREVIEW_ID}`.
   Many tickers: preview the template once per ticker (each with its own
   `series.symbol`), then
   `{"operation":"createGroup","definition":TEMPLATE,"symbols":[...],"previews":{"SYM":"PREVIEW_ID",...}}`
   where the template's `series.symbol` equals `symbols[0]`.
9. **Hand activation to the user.** External callers get
   `USER_CONSENT_REQUIRED` for `activate`/`activateGroup` by design. Open the
   dialog on its Runs tab with
   `workspace.openSidebar {"panel":"alerts","section":"serveralerts"}` and ask
   the user to press **Review & activate** and confirm. Poll
   `execution.read {"what":"run","id":...}` (or `group`) until `status` is
   `active`.
10. **Verify end to end.** After a trigger, read
   `execution.read {"what":"events","id":RUN_ID,"includeDelivery":true,"limit":20}`;
   each event's `delivery` shows per-channel `sent`/`failed`/`skipped`.

Never activate, test-send or unlink without the user's explicit request. Never
promise that an alert will fire or that a message was read. Not investment advice.

## Diagnose a missing cloud notification

```json
{"type":"execution.read","params":{"what":"activity","limit":20}}
```

Use this when the live `what` field offers `activity`. Read `events` across
hosted runs. Pass `nextCursor` as `cursor` until null, even if a page is empty.
For one run (also the fallback on older tabs), use `what:"events"` with
`id`, `includeDelivery:true` and `limit:20`. Do not claim complete history
from one page. `alerts.activity` is only for chart rules.

1. Match `runId`, symbol and candle time. If missing, check run status,
   activation time and closed candles. A preview is not a live trigger.
2. Inspect `delivery.channels` and `delivery.reason`. A null receipt is
   unknown, not failure. `retry` is not final. `sent` is provider acceptance,
   not confirmation on the device. Do not replay a send to resolve uncertainty.
3. Compare `notifications.read` → `reach` with the intended channel. This
   is current reach, not the channel state when an old event occurred.
   For scheduled screens inspect the schedule's `status`, `closedAt` and
   `delivery` instead. An unchanged match set need not send anything.

## Server alert definition v1

```json
{"type":"execution.manage","idempotencyKey":"server-alert-preview-001","params":{"operation":"preview","definition":
 {"schemaVersion":1,"name":"TCS above 4000","mode":"signals","kind":"price.crossing",
  "series":{"provider":"PROVIDER","source":"SOURCE","symbol":"NSE:TCS-EQ","intervalSeconds":900,"adjustment":"none"},
  "symbolInfo":{"timezone":"Asia/Kolkata","session":"0915-1530:23456"},
  "lookbackBars":300,"frequency":"once",
  "condition":{"output":"close","direction":"above","level":4000}}}}
```

```json
{"type":"notifications.manage","idempotencyKey":"notify-link-telegram-001","params":{"operation":"link","channel":"telegram"}}
```

- `provider`/`source`/`intervalSeconds`/`adjustment`: copy from
  `capabilities.dataSources`; never guess.
- `symbolInfo.timezone` is IANA; `session` is `24x7` or
  `HHMM-HHMM[,HHMM-HHMM][:days]` (days 1=Sunday..7=Saturday). Optional
  3-letter `currency`.
- `lookbackBars` 1-`limits.maxLookbackBars`; `frequency` `once|once_per_bar`.
- Price `condition`: `direction` `above|below|either|touch`; optional
  `priceSource` `wick` (default candle close). Trend line: replace `level` with
  `"line":{"points":[{"time":EPOCH_SECONDS,"price":P},{"time":LATER,"price":Q}]}`.
- Script: `"kind":"script","language":"pine|python","source":"..."`, optional
  `inputs`/`pineSettings`; either script alert/order events (no `condition`) or
  `"condition":{"output":"PLOT_NAME","direction":"above|below|either","level":N}`.
  Scripts upload source, so `preview`/`createRun`/`createGroup` need
  `"hostedExecutionConsent":true` — only after the user agrees.
- `name` 1-120 characters. Definitions are ≤256 KiB. Edit by previewing and
  creating a new run; runs are not edited in place.

## Managing server alerts

- List: `execution.read {"what":"runs"}` / `{"what":"groups"}` (pages of 1-20,
  follow `cursor`). Status: `active`/`activating` = monitoring; `paused`;
  `blocked`/`failed` = needs attention (read `error`); `stopped` is final.
- Pause/resume/stop: `{"operation":"pause","id":RUN_ID,"expectedRevision":N}`
  (`pauseGroup`/`resumeGroup`/`stopGroup` for groups). Read the run first for
  `revision`; on `EXECUTION_REVISION_CONFLICT`, reread and confirm with the user.
  Stop is permanent — only when the user asked.
- Tickers of a group: `updateGroupSymbols` with the full new `symbols` list and
  `previews` for exactly the symbols needing a new run (`{}` for removals only).
  Added tickers stay inactive until the user activates the group in-app.
- History: `{"what":"events","id":RUN_ID}` (1-100; 1-20 with
  `includeDelivery`).

## Notification channels

| Operation | Channel | Effect |
| --- | --- | --- |
| `link` | telegram, whatsapp | One-time URL for the user; not linked until they complete it |
| `configure` | webhook + `url`, optional `secret` | Save one public HTTPS destination; omitted secret preserves it, `""` removes signing |
| `enable` / `disable` | webhook | Pause/resume delivery without removing the URL |
| `unlink` | webhook | Delete destination and secret; explicit user request only |
| `enable` / `disable` | telegram, whatsapp, webpush (+`deviceId`) | Turn delivery on/off without unlinking |
| `mute` | telegram + `duration` `1h`/`4h`/`morning` (until 9 AM IST) | Temporarily silence alerts; needs Telegram connected with alerts on (else `CHANNEL_NOT_ACTIVE`) |
| `unmute` | telegram | Clear a mute set from the app, an agent or the Telegram bot |
| `unlink` | telegram, whatsapp, webpush (+`deviceId`) | Disconnect; needs a new link. Only on explicit request |
| `test` | any, or omit for all enabled | Real test message |

All are writes (`allowAgentWrites` + unique `idempotencyKey`). `NOTIFY_DISABLED`
means notifications are off server-wide; `NOTIFY_CHANNEL_UNAVAILABLE` means that
channel is not configured. A plan without alert access shows `plan_required` in
test/delivery results. The Telegram bot also offers mute/pause/test buttons,
and the app has a Mute menu; respect a mute the user set unless they ask to clear it.

### HTTPS webhook

`notifications.read` reports `channels.webhook` with `available`, `linked`, `enabled`,
`url`, and `hasSecret`; it never returns the shared secret. Only configure if the
user requested that destination. Use the existing compact `notifications.manage`:

```json
{"type":"notifications.manage","idempotencyKey":"webhook-config-001","params":{"operation":"configure","channel":"webhook","url":"https://hooks.example/alerts"}}
```

No test is sent by saving. Testing needs separate explicit consent:
`{"operation":"test","channel":"webhook"}`. Use `enable`, `disable`, or `unlink`
with `channel:"webhook"` for the other settings. Never echo a supplied secret.
`NOTIFY_WEBHOOK_URL` rejects HTTP, credentials/fragments, or DNS resolving to any
non-public address; `NOTIFY_WEBHOOK_DNS` asks the user to check DNS and retry.
Require `channels.webhook.available:true` before setup. Do not publish a
receiver URL containing a private path or query in reports. Use the in-app
secret field rather than passing credentials in CLI arguments.

Receivers get JSON `{eventId,alertName,symbol,price,time,text,url}` with
`Idempotency-Key: eventId`. If configured, `X-TL-Signature` is `sha256=` followed by
hex HMAC-SHA256 of the exact raw body bytes using the shared secret.
For scheduled scans, read `screening.closedAt`, `timeframe`, `entered`,
`exited`, `matches` and `paperFills` under `screening`. Do not invent a
single price for a multi-stock digest. Verify signatures before processing.
The receiver must deduplicate `eventId` before applying any side effects: a timeout
can cause the same request to arrive again during the two bounded retries.
This notification channel does not place or arm broker orders.

## Chart alerts (`alerts.*`)

### What a chart alert is, and when it is monitored

Rules are saved per account. Monitoring is **client-side** while Charts is
open and signed in. Compatible latest-price rules can use shared quotes;
other rules need their matching chart feed and candle history. Quote receipt
time is not market time. Reread `alerts.list` after a write. Older builds may
need the panel reopened. Saved status does not prove fresh prices or delivery.

**Expiry follows the same rule.** A rule past its `expiresAt` is shown as
*Expired* and is no longer subscribed or evaluated, but only the client
enforces this; the stored rule keeps `status:"active"` (`alerts.list`
reports `expired:true` alongside). Chart alerts send no Telegram, WhatsApp or push
notifications: the optional `message` appears in the in-app Live trigger card.

> If an older API rejects `message` or `expiresAt`, never silently remove them.

### Commands

| Command | Writes | Purpose |
| --- | --- | --- |
| `alerts.list` | no | Saved rules: id, name, ticker, timeframe, status, type, direction, detail, price source, frequency, revision, plus `message`, `expiresAt` and `expired` when set. Not trigger state. |
| `alerts.activity` | no | One page of persisted cloud trigger events, newest first. |
| `alerts.create` | yes | Horizontal or chart-bound trendline rule, subject to live fields. |
| `alerts.update` | yes | Edit fields of an existing rule. |
| `alerts.setEnabled` | yes | Pause (`false`) or resume (`true`). |
| `alerts.delete` | yes | Delete the rule (not any chart drawing). |

Writes need sign-in, the general **write** grant (`allowAgentWrites`) and a
unique retry key. Missing grant: `APPROVAL_REQUIRED`; agents cannot grant it.
IDs are 1-128 letters, numbers, underscores or hyphens, copied from
`alerts.list`. Updates, toggles and deletes fetch the latest saved version and
write with its etag; they take no `etag`/`expectedRevision`. Resolve
`ALERT_CONFLICT` by rereading (and reopening the panel if needed), never by
blind overwrite. An uncertain write may have persisted: reread before retrying
with the same key.

### Create

```json
{"type":"alerts.list","params":{}}
```

```json
{"type":"alerts.create","params":{"ticker":"NSE:TCS-EQ","price":4000,"direction":"above","timeframe":"1D","frequency":"once"},"idempotencyKey":"alert-create-001"}
```

This example is not investment advice; create rules only when the user asked
and confirmed ticker and level. `ticker` is 1-64 letters/numbers/`:_.-`;
`price` is finite with absolute value ≤1e15; `direction`
`above|below|either|touch` (default `above`); `timeframe` a resolution like
`1`, `15`, `1D` (default `1D`, used for bar bucketing); `frequency`
`once|once_per_bar|every_cross` (default `once`); optional `name` 1-160
characters; optional `message` (1-500 characters, single line, no control
characters) and `expiresAt` (a **future** ISO UTC time
`YYYY-MM-DDTHH:MM:SS[.ffffff]Z`, e.g. `2026-12-31T09:15:00Z`; monitoring stops
after it). Horizontal `last` defaults to shared quotes. When advertised, use
`bindChart:true` for the selected feed or `priceSource:"close"` or `"wick"`
for chart candles. For trendlines replace `price` with two `points`:

```json
{"type":"alerts.create","params":{"ticker":"XAUUSD","timeframe":"5","priceSource":"close","points":[{"time":1700000100,"price":2000},{"time":1700000400,"price":2010}],"direction":"either"},"idempotencyKey":"example-trend-create-001"}
```

Replace both example anchors with actual loaded bar opens in **epoch seconds**.
Chart-bound rules require a ready, non-replay chart with matching ticker and
resolution. Use standard linear candles for trends. No drawing is added. If
the tab lacks `points`, hand off to the chart UI; never flatten a trendline.

### Edit

```json
{"type":"alerts.update","params":{"id":"EXACT_RULE_ID","price":4100,"frequency":"once_per_bar"},"idempotencyKey":"alert-update-001"}
```

Send `id` plus at least one of `name`, `price`, `direction`, `priceSource`
(`last|close|wick`), `frequency`, `message` (`""` clears) or `expiresAt`
(future ISO UTC; `null` clears; a new future time un-expires the rule). `price` applies only to horizontal rules;
on a trendline rule it fails with `ALERT_GEOMETRY_UNSUPPORTED` (move the line on
the chart instead). An edit equal to the saved rule returns `unchanged:true`
without writing. There are no notification-channel or ticker/timeframe
fields; do not invent them.

```json
{"type":"alerts.update","params":{"id":"EXACT_RULE_ID","message":"Check volume before entry","expiresAt":"2026-12-31T09:15:00Z"},"idempotencyKey":"alert-msg-001"}
```

```json
{"type":"alerts.setEnabled","params":{"id":"EXACT_RULE_ID","enabled":false},"idempotencyKey":"alert-pause-001"}
```

`alerts.delete {"id": ...}` removes the rule permanently; delete only rules the
user named. Reread `alerts.list` after every write.

### Trigger activity

```json
{"type":"alerts.activity","params":{"limit":20}}
```

Optional `ruleId`, `limit` 1-50 (default 20) and `cursor` from the previous
page. Each event has `id`, `ruleId`, `ruleRevision`, `eventType`, `detectedAt`,
`candleTime`, `price`, `level` and `acrossGap`; follow `cursor` until `null`
for a complete history. These are persisted cloud events, not the panel's live
in-memory monitor state. An empty page means no persisted events, not that
monitoring is running or that the price never crossed.

## UI-only

Dragging a trendline to edit saved geometry, reading the panel's live in-memory
activity view, activating server alerts and subscribing browser push are
interactive only. Chart alerts have no server-side expiry enforcement and no
out-of-app notifications.
