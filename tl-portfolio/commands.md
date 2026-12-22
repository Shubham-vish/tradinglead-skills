# tl-portfolio command reference

Source-only snapshot from an isolated frontend registry; installed Desktop execution is not certified. Rediscover live availability before use.
Use explicit tab targeting and inspect the final JSON status. Do not guess IDs or grant permissions.

Do not infer grant permissions from `mutates`: Desktop discovery can omit structured grant metadata. Read [tl-desktop](../tl-desktop/SKILL.md) for the verified local-change versus cloud-watchlist access rules.

## `brokers.list`

List broker accounts readable here (Fyers chart-feed login, Fyers Desktop login, Zerodha Kite, extra Fyers IDs, Paper when on) with connection state, which can trade (kite, fyers, paper) and chart-overlay switches. Never returns credentials.

Retry key: **not required**. External local-assistant access is still required.
Effects: **network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

Parameters: `{}`.

## `brokers.read`

Read live broker data for one account from brokers.list: holdings, positions, orders (status all|open|complete|cancelled|rejected), trades (today's fills) or funds. Rows are normalized like the Portfolio panel with a summary. Uses broker API quota; never places orders.

Retry key: **not required**. External local-assistant access is still required.
Effects: **quota, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `account` | Required account id from brokers.list |
| `section` | Required holdings\|positions\|orders\|trades\|funds |
| `status` | orders only: all\|open\|complete\|cancelled\|rejected (default all) |
| `symbol` | Optional case-insensitive symbol/name filter, e.g. SBIN |
| `limit` | Optional 1-500 rows (default 100) |

## `brokers.trade`

kite|fyers: user must click the order dialog; poll tradeStatus. paper: simulated, runs directly; market fills need fresh chart prices. exit_all reviews every position, then sends sequential market exits; reports partial failures. Risk guard applies to entries.

Retry key: **required**. External local-assistant access is still required.
Effects: **ui, quota, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `account` | Required kite\|fyers\|paper |
| `action` | Required cancel_order\|modify_order\|exit_position\|position_order\|place_order\|exit_all |
| `cancelOpenOrders` | exit_all only: optionally cancel all working orders first (default false) |
| `orderId` | cancel_order/modify_order: order_id from brokers.read orders |
| `quantity` | Optional. modify_order: total; position_order: <= open qty for exit/stop/target; place_order: MCX lots, NFO units |
| `price` | modify_order/position_order/place_order: limit price (LIMIT, SL) |
| `triggerPrice` | modify_order/position_order stop/place_order SL\|SL-M: trigger price |
| `symbol` | exit_position/position_order: EXCHANGE:SYMBOL from positions; place_order: tradable EXCHANGE:SYMBOL (paper: any chart symbol) |
| `product` | exit_position/position_order: required if ambiguous; place_order: MIS\|CNC equity, MIS\|NRML F&O/MCX |
| `side` | place_order: Required buy\|sell |
| `intent` | position_order: Required exit\|add\|stop\|target |
| `orderType` | position_order: exit/add MARKET\|LIMIT, stop SL\|SL-M, target LIMIT; place_order: MARKET\|LIMIT\|SL\|SL-M; default MARKET |
| `newOrder` | position_order stop/target: true adds instead of editing (paper always adds) |
| `waitSeconds` | Optional 0-25 seconds to wait (default 20) |

## `brokers.paperState`

Read the Paper (live market) account: whether it is turned on, the running session (name, capital, cash, equity, realised/unrealised P&L, open positions, working orders) and saved sessions (paused/ended) with their result. Use brokers.read account paper for positions/orders/trades.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `limit` | Optional 1-100 saved sessions (default 20) |
| `stats` | Optional true to add win rate and P&L from each saved session's fills |

## `brokers.paperSession`

Manage the Paper (live market) account: enable|disable, start (name, capital) a session, end (cancels orders, squares off at last price, archives), pause (keeps positions), resume a saved session, rename the running one or delete one (deleting the running one clears its positions).

Retry key: **required**. External local-assistant access is still required.
Effects: **ui, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `action` | Required enable\|disable\|start\|end\|pause\|resume\|rename\|delete |
| `name` | start/rename: session name up to 80 characters |
| `capital` | start: optional starting capital 1000-1e10 (default 1000000) |
| `sessionId` | resume/delete: session id from brokers.paperState |

## `brokers.tradeStatus`

Poll brokers.trade: pending, dismissed, ok (accepted, not filled), partial or error. exit_all includes per-row progress/results. cancel=true dismisses review or stops unsent batch rows; cannot recall sent requests.

Retry key: **not required**. External local-assistant access is still required.
Effects: **none**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `requestId` | Required requestId from brokers.trade |
| `cancel` | Optional true to dismiss the pending dialog |

## `brokers.signIn`

Open the broker's sign-in window for the user: kite (Zerodha), fyers-local (Fyers chart-feed login) or fyers-account (add/re-sign an extra Fyers ID; Fyers sessions end daily). Poll brokers.list until connected.

Retry key: **not required**. External local-assistant access is still required.
Effects: **ui, network**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `account` | Required kite\|fyers-local\|fyers-account |

## `brokers.manageAccount`

Rename (nickname) or remove an extra Fyers portfolio account from brokers.list. remove asks the user to confirm in the app and deletes the saved session from this computer.

Retry key: **required**. External local-assistant access is still required.
Effects: **ui, network, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `account` | Required account:<id> from brokers.list |
| `operation` | Required rename\|remove |
| `label` | rename: nickname up to 40 characters ('' clears) |

## `brokers.chartOverlay`

Show or hide broker positions/orders/trades on the chart (Portfolio 'On chart' switch and legend layers). Omit all params to read the current state.

Retry key: **not required**. External local-assistant access is still required.
Effects: **write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `enabled` | Optional boolean master switch |
| `trades` | Optional boolean trade markers layer |
| `orders` | Optional boolean working-order lines layer |
| `positions` | Optional boolean position lines layer |

## `brokers.riskGuard`

Read or set an account's Risk guard (enforced by the order ticket and one-click trades; exits always pass). Omit limits to read; null clears one. Raising or clearing asks the user.

Retry key: **required**. External local-assistant access is still required.
Effects: **ui, write**. These are possible consequences, not permissions. Writes run automatically for a signed-in account; always pass a retry key.

Requires Desktop protocol 2 with `catalog.aliases` negotiation. Older shells omit this command; verify live availability and do not substitute private execution.

| Parameter | Contract |
| --- | --- |
| `account` | Required account id from brokers.list |
| `dailyLoss` | Optional max loss today |
| `maxPositions` | Optional max open symbols |
| `maxQuantity` | Optional max quantity per order |
| `riskAmount` | Optional risk per trade for SL sizing |
