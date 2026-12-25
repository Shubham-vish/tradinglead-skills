# tl-alerts command reference

Source-only snapshot from an isolated frontend registry; installed Desktop execution is not certified. Rediscover live availability before use.
Use explicit tab targeting and inspect the final JSON status. Do not guess IDs or grant permissions.

Do not infer grant permissions from `mutates`: Desktop discovery can omit structured grant metadata. Read [tl-desktop](../tl-desktop/SKILL.md) for the verified local-change versus cloud-watchlist access rules.

## `execution.read`

Cloud alerts: preflight a spec without saving or uploading scripts. Returns readyForPreview, source options, blockers and the definition if ready. A successful preview is still required. definition builds directly. Also read capabilities, previews, runs, events and groups.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `what` | capabilities\|preview\|runs\|run\|events\|activity\|groups\|group\|definition\|preflight |
| `spec` | preflight\|definition: {name, symbol\|symbols (multi: Pine only, up to 100), interval ('5m','1h','1D' or seconds), dataSource? 'provider/source', adjustment?, lookbackBars?, frequency? once\|once_per_bar, trigger:{type:price,level,direction?,priceSource? close\|wick} \| {type:trend,points:[{time,price},{time,price}] (epoch seconds),direction?,priceSource?} \| {type:script,language pine\|python,source,inputs?,pineSettings?,pythonKind?,target? events\|condition,output?,direction?,level?} \| {type:flow,types,side?,minNotional?,cooldownSeconds?} (flow: explicit tlflow venue, interval 60, no candle settings)} |
| `id` | Preview, run or group id (preview, run, events, group) |
| `limit` | Optional page size: runs/groups/activity 1-20, events 1-100 (1-20 with includeDelivery) |
| `cursor` | Optional cursor from a previous page |
| `includeDelivery` | events: true to attach notification outcomes. activity always includes delivery across Cloud alerts (sent = provider accepted, not read). |

## `execution.manage`

Change hosted execution. preview: bounded historical preview of a definition v1 (scripts need hostedExecutionConsent:true). createRun: inactive run from a succeeded matching preview. createGroup: inactive multi-ticker group from a template (series.symbol = symbols[0]) plus a succeeded preview per symbol. pause/resume/stop[Group] need expectedRevision. updateGroupSymbols sets membership; added symbols need previews, stay inactive. activate/activateGroup: in-app review with user consent only.

Retry key: **required**. External local-assistant access is still required.
Effects: **code, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `operation` | preview\|createRun\|activate\|pause\|resume\|stop\|createGroup\|activateGroup\|pauseGroup\|resumeGroup\|stopGroup\|updateGroupSymbols |
| `definition` | preview/createRun/createGroup: execution definition v1 |
| `previewId` | createRun: succeeded preview id |
| `symbols` | createGroup/updateGroupSymbols: full unique symbol list |
| `previews` | createGroup: {symbol: previewId} for every symbol; updateGroupSymbols: exactly the symbols needing a new run (added, selected without a run, or never-activated ones to re-preview); {} for removal only |
| `hostedExecutionConsent` | preview/createRun/createGroup/updateGroupSymbols: true for kind script (uploads source) |
| `id` | Run or group id |
| `expectedRevision` | Run or group revision you reviewed |
| `reviewedDefinitionHash` | activate/activateGroup: definitionHash the user reviewed |

## `notifications.read`

Read server-alert channels and reach: Telegram/WhatsApp, browser/iPhone devices and HTTPS webhook (secret never returned). Chart sidebar alerts never notify.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

Parameters: `{}`.

## `notifications.manage`

Manage server-alert channels. link: Telegram/WhatsApp URL for human completion. configure: public HTTPS webhook URL, optional write-only secret. enable/disable/unlink; Telegram mute/unmute; test sends a real message (5/10min), only with user consent. Browser/iPhone registration stays in-app.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `operation` | link\|enable\|disable\|mute\|unmute\|unlink\|test\|configure |
| `channel` | telegram\|whatsapp\|webpush\|apns\|webhook (test: optional = all enabled) |
| `deviceId` | webpush/apns enable/disable/unlink: device id from notifications.read |
| `duration` | mute only: 1h\|4h\|morning |
| `url` | configure webhook: public HTTPS URL, max 2048 |
| `secret` | configure webhook: optional max 256; omitted preserves, empty clears |

## `alerts.list`

List this account's saved cloud chart alert rules (id, ticker, timeframe, status, direction, price/trendline, frequency, price source). Read-only; does not return live trigger state.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Parameters: `{}`.

## `alerts.create`

Save an on-device rule, not a drawing. Keep Charts open and signed in; no phone delivery. Use price OR points. Trendlines, close and wick require matching loaded chart history. Horizontal last uses default quotes unless bindChart is true.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `ticker` | Canonical ticker, e.g. NSE:TCS-EQ |
| `price` | Horizontal level |
| `points` | Trend: two {time,price} anchors at chart bar opens (epoch seconds) |
| `priceSource` | last (default)\|close\|wick |
| `bindChart` | true to capture the current chart feed |
| `direction` | Optional above\|below\|either\|touch, default above |
| `timeframe` | Chart resolution e.g. 1, 15, 1D; default 1D |
| `frequency` | Optional once\|once_per_bar\|every_cross, default once |
| `name` | Optional label |
| `message` | Optional trigger note, max 500 |
| `expiresAt` | Optional future ISO UTC; stops monitoring after |

## `alerts.setEnabled`

Enable (resume) or disable (pause) a saved alert rule by id, using its latest saved version. Requires sign-in, write permission and an idempotencyKey.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Saved alert rule id |
| `enabled` | Required boolean; true resumes, false pauses |

## `alerts.update`

Edit a saved alert at its latest version. price: horizontal rules only. Needs write grant + idempotencyKey.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Saved alert rule id |
| `name` | Optional |
| `price` | Optional |
| `direction` | Optional above\|below\|either\|touch |
| `priceSource` | Optional last\|close\|wick |
| `frequency` | Optional once\|once_per_bar\|every_cross |
| `message` | Optional; "" clears |
| `expiresAt` | Optional future ISO UTC; null clears |

## `alerts.activity`

Read one page of persisted cloud alert trigger events, newest first. Not the panel's in-memory live monitor state.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `ruleId` | Optional rule id |
| `limit` | Optional 1-50, default 20 |
| `cursor` | Optional cursor from a previous page |

## `alerts.delete`

Delete a saved alert rule by id. Does not remove chart drawings. Requires sign-in, write permission and an idempotencyKey.

Retry key: **required**. External local-assistant access is still required.
Effects: **network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

| Parameter | Contract |
| --- | --- |
| `id` | Saved alert rule id |
