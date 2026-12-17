# BingX OpenAPI Frequently Asked Questions (FAQ)

Synced with the official BingX OpenAPI FAQ (`/docs/sign-auth/sign-faq`), sorted by most recently updated first.

## How should I reconnect after a WebSocket disconnection, and how can I backfill missed messages via REST API?

_Updated: 2026-12-17_

WebSocket streams deliver real-time push events and do not automatically replay messages missed while disconnected. To keep local market data and account state consistent, follow the standard workflow: **exponential-backoff reconnect → buffer new events → REST snapshot & time-window backfill → idempotent merge**:

1. **Disconnect detection & reconnect strategy**: Monitor heartbeat timeouts on the client side (for example, treat the connection as broken if no server `Ping` or frame arrives for 20–30 seconds), then reconnect using exponential backoff with jitter (e.g. `1s → 2s → 4s → 8s`, capped at `30s`) and re-send your subscriptions. For private user data streams, if the outage approaches or exceeds 60 minutes or `PUT /openApi/user/auth/userDataStream` fails, call `POST /openApi/user/auth/userDataStream` to obtain a fresh ListenKey before reconnecting (extend every 30 minutes during normal operation).
2. **Subscribe and buffer first, then backfill via REST**: Immediately after reconnecting and re-subscribing, buffer incoming WebSocket events in memory before calling REST endpoints for snapshots or gap history. Once REST reconciliation finishes, replay only buffered events newer than the REST snapshot version or timestamp so no events are lost across the handoff boundary.
3. **REST backfill endpoints for public market streams**:
   - **Depth / Local OrderBook (`@incrDepth`, `@depth`)**: Fetch a fresh full depth snapshot to rebuild the local book (USDT-M: `GET /openApi/swap/v2/quote/depth`, Coin-M: `GET /openApi/cswap/v1/market/depth`, Spot: `GET /openApi/spot/v1/market/depth`), discard buffered frames with `lastUpdateId <= snapshot lastUpdateId`, then apply subsequent updates in order.
   - **K-Lines (`@kline_*`)**: Query from the last received candle timestamp (overlapping 1–2 bars earlier) as `startTime` via `GET /openApi/swap/v3/quote/klines` (USDT-M), `GET /openApi/cswap/v1/market/klines` (Coin-M), or `GET /openApi/spot/v2/market/kline` (Spot), deduplicating by candle open timestamp.
   - **Trades (`@trade`)**: Fetch recent trades via `GET /openApi/swap/v2/quote/trades` (USDT-M) or `GET /openApi/spot/v1/market/trades` (Spot) and deduplicate by trade ID.
4. **REST backfill endpoints for private order & account streams** (set `startTime` 10–30 seconds before the disconnect timestamp to cover boundary overlap):
   - **USDT-M Perpetual**: Rebuild current state with `GET /openApi/swap/v2/trade/openOrders`, `GET /openApi/swap/v2/user/positions`, and `GET /openApi/swap/v3/user/balance` (pass `currency=USDT` if trading USDT contracts only); then backfill orders filled or cancelled during the outage via `GET /openApi/swap/v2/trade/allOrders` and `GET /openApi/swap/v2/trade/fillHistory` (or query specific orders via `GET /openApi/swap/v2/trade/order` with `orderId` / `clientOrderId`).
   - **Coin-M Perpetual**: Rebuild state with `GET /openApi/cswap/v1/trade/openOrders`, `GET /openApi/cswap/v1/user/positions`, and `GET /openApi/cswap/v1/user/balance`, and backfill completed orders via `GET /openApi/cswap/v1/trade/orderHistory`.
   - **Spot**: Rebuild state with `GET /openApi/spot/v1/trade/openOrders` and `GET /openApi/spot/v1/account/balance`, and backfill filled/cancelled orders and executions via `GET /openApi/spot/v1/trade/historyOrders` and `GET /openApi/spot/v1/trade/myTrades`.
5. **Rate-limit & idempotency best practices**: When recovering many symbols simultaneously, pace REST backfill requests in batches to avoid triggering rate limit `100410`; always deduplicate merged records using `orderId`, `tradeId`, `lastUpdateId`, or `updateTime` so strategy state machines never double-count fills or duplicate orders.

## How can I safely test USDT-M perpetual order quantity precision and MARKET order size limits? Does `/v2/trade/order/test` validate margin or min/max rules?

_Updated: 2026-12-17_

1. **Scope & permissions of `POST /openApi/swap/v2/trade/order/test`**: This test endpoint requires a signed request with Perpetual Futures Trading permission enabled (it does not freeze margin or create a real order), and validates signature, request parameter binding, and symbol validity—it does not check account margin, available positions, quantity precision, or min/max order limits. For full end-to-end risk-free validation, send orders to `POST /openApi/swap/v2/trade/order` on VST Demo (`https://open-api-vst.bingx.com`).
2. **Quantity precision & minimum order rules**: Extra decimal places beyond a contract's `quantityPrecision` (from `GET /openApi/swap/v2/quote/contracts`) are truncated down to the step size rather than rejected. Opening orders must still satisfy both `tradeMinQuantity` and `tradeMinUSDT` (violations return `101400` / `101414`, distinct from insufficient margin `101204` / `101253` and insufficient closeable position `101205` / `101206`).
3. **`MARKET` max order size**: USDT-M perpetuals do not enforce a fixed static per-order max quantity cap; maximum executable size is governed by available margin, current leverage-tier max position notional (`GET /openApi/swap/v2/trade/leverage`), and market-order slippage protection.

## How can USDT-only perpetual quant clients optimize efficiency when querying positions, open orders, and balances?

_Updated: 2026-12-16_

1. **Explicitly pass `currency=USDT`**: When calling `GET /openApi/swap/v2/user/positions`, `GET /openApi/swap/v2/trade/openOrders`, or `GET /openApi/swap/v3/user/balance`, clients trading USDT-margined perpetual contracts only are recommended to pass `currency=USDT` (or specify `symbol`, e.g., `BTC-USDT`, for single-pair queries) to return only the required settlement currency data and reduce payload size.
2. **Prefer private WebSocket streams**: Subscribe to private WebSocket streams (`ACCOUNT_UPDATE` and `ORDER_TRADE_UPDATE`) for real-time state updates and use REST polling only for reconnect or low-frequency reconciliation.
3. **Pace periodic REST polling smoothly**: When scheduling periodic REST queries, maintain a reasonable polling interval and spread requests evenly.

## How do I test with VST Demo Trading via API? What are the base URLs and how do I get demo funds?

_Updated: 2026-12-15_

BingX Perpetual Futures Demo Trading (VST) runs on dedicated endpoints completely isolated from live trading:
REST Base URL: https://open-api-vst.bingx.com
WebSocket URL: wss://open-api-vst.bingx.com/swap-market
1. Switch to Demo Trading (VST) in the BingX web or mobile app to claim initial virtual funds (you can top up again in the UI when balance runs low).
2. Use your standard API Key with Perpetual Futures Trading permission enabled, and send requests to open-api-vst.bingx.com.
3. If you encounter 100413 or 100410, verify that your API Key and IP whitelist are valid and reduce request frequency.

## Why do overseas VPS/cloud servers encounter access restrictions, HTTP 403, or error 100419 on REST or WebSocket?

_Updated: 2026-12-15_

This is typically caused by one of three reasons:
1. Regional compliance restrictions: IP addresses located in restricted jurisdictions cannot access certain trading or market endpoints. Ensure your server region complies with BingX Terms of Service.
2. Shared cloud egress IP: Shared VPS/cloud NAT IPs may trigger temporary protection (HTTP 403 or temporary WebSocket restriction) if other tenants send abusive traffic. Use a dedicated static public IP and respect rate limits.
3. IP whitelist mismatch (100419): If IP whitelisting is enabled on your API Key, confirm your current public IPv4 egress address is listed in API Key management.

## How should I handle error 109415 (trading paused) on TradFi / non-crypto perpetual contracts (stocks, forex, commodities)?

_Updated: 2026-12-15_

Non-crypto (TradFi) perpetual contracts such as stocks, forex, commodities, and indices follow traditional market trading hours. Requests outside active trading hours return error code 109415.
1. Call GET /openApi/swap/v1/quote/tradingSchedule to check market open/close schedules for the contract.
2. Call GET /openApi/swap/v2/quote/contracts to verify active tradable symbols.
3. Important: Do not repeatedly poll paused (109415) or offline (109418) symbols at high frequency, as excessive error responses can trigger temporary rate restriction (109429).

## Why does a historical K-line (candlestick) query return an empty array (`data: []`) or error `100204`? What are the lookback windows and `limit` caps?

_Updated: 2026-12-16_

Guaranteed historical lookback windows and per-request `limit` caps vary by product line and interval. Queries outside the available window return `HTTP 200` with `{"code": 0, "msg": "", "data": []}` on futures endpoints, or business error `code=100204` on spot endpoints:

1. **USDT-M Perpetual (`GET /openApi/swap/v3/quote/klines`, `GET /openApi/swap/v1/market/markPriceKlines`, default `timeZone=0`)**: `1m` last **360 days** (max `1440`), `3m`/`5m` last **30 days** (max `1000`), `15m` last **90 days** (max `1000`), `30m` last **365 days** (max `1000`), `1h` last **730 days** (max `1000`), `2h`–`12h` last **1095 days** (max `1000`), `1d`–`1M` **since symbol listing** (max `1000`). On VST demo (`open-api-vst.bingx.com`), `1m` covers the last **14 days** and max `limit` is `1000` across all intervals.
2. **Coin-M Perpetual (`GET /openApi/cswap/v1/market/klines`, all-lowercase `timezone` default `0`, max `1000` across all intervals)**: `1m` last **14 days**, `3m` last **45 days**, `5m` last **90 days**, `15m` last **180 days**, `30m` last **365 days**, `1h`–`12h` last **730 days**, `1d`–`1M` **since symbol listing**.
3. **Spot Regular K-Lines (`GET /openApi/spot/v2/market/kline`, `GET /openApi/spot/v2/quote/klines`, default `timeZone=8`)**: `1m` last **7 days** (max `1440`), `3m` last **30 days** (max `1200`), `5m` last **45 days** (max `1200`), `15m` last **180 days** (max `1000`), `30m`–`12h` last **360 days** (max `720`–`1200`), `1d` last **365 days** (max `1000`), `3d` last **1080 days**, `1w` last **2500 days**, `1M` **since symbol listing**.
4. **Spot Historical K-Lines (`GET /openApi/market/his/v1/kline`, `GET /openApi/spot/v2/quote/historicalKlines`, fixed UTC+8, max `1000`)**: `1m`–`15m` **365+ days** (from `2025-01-01`), `30m`–`12h` **730+ days** (from `2024-02-24`), `1d` from `2024-01-01`, `3d`/`1w`/`1M` last **720 days** (use the regular Spot K-line endpoint for older `3d`/`1w`/`1M` data). Passing `startTime` returns results in **ascending** order advancing by `startTime + limit × interval`.
5. When fine-grained intervals fall outside the lookback window, switch to a coarser interval (such as `1h` or `1d`) or paginate chronologically within the supported window.

## How should I maintain a local OrderBook if lastUpdateId gaps occur in the WebSocket incremental depth stream (e.g., BTC-USDT@incrDepth)?

_Updated: 2026-12-15_

Follow the standard snapshot-plus-delta reconciliation workflow:
1. Connect to WebSocket, subscribe to <symbol>@incrDepth, and buffer incoming delta events.
2. Fetch a full depth snapshot via REST (e.g., GET /openApi/swap/v2/quote/depth) to obtain the baseline lastUpdateId.
3. Discard buffered events with lastUpdateId <= snapshot lastUpdateId, then apply subsequent updates in order (quantity 0 removes the price level).
4. Whenever a lastUpdateId gap or reconnect is detected, immediately re-fetch the REST depth snapshot and rebuild your local book rather than applying updates across missing frames.

## How should positionSide and side be passed in One-Way Mode vs. Hedge Mode for perpetual futures orders and leverage?

_Updated: 2026-12-15_

First check your account mode via GET /openApi/swap/v1/positionSide/dual (dualSidePosition=true means Hedge Mode; false means One-Way Mode):
Hedge Mode: Pass positionSide as LONG or SHORT when placing orders, and pass side as LONG or SHORT on /openApi/swap/v2/trade/leverage.
One-Way Mode: Pass positionSide as BOTH when placing orders, and pass side as BOTH on /openApi/swap/v2/trade/leverage.
A mismatch between parameters and your account position mode returns error code 109400.

## What are the format, case-sensitivity, and query-window rules for clientOrderId?

_Updated: 2026-12-15_

All BingX Open APIs standardize on camelCase clientOrderId (batch: clientOrderIds, cancel-and-replace: cancelClientOrderId), while request inputs remain backward-compatible with legacy clientOrderID.
1. Length & characters: Use 1–40 alphanumeric, underscore, or hyphen characters, unique across active orders.
2. Case handling: USDT-M perpetual futures automatically normalize clientOrderId to lowercase for storage and responses; using lowercase directly is recommended.
3. Spot query window: Querying spot orders by clientOrderId is only supported within 2 hours of order creation; after 2 hours, query by the exchange-assigned orderId instead.

## How should I troubleshoot error codes 109403, 100441, or 112414 when placing orders?

_Updated: 2026-12-15_

These three codes indicate distinct risk-control or account-limit conditions:
109403 (Futures risk forbidden): Triggered by abnormal trading behavior such as excessive cancel-to-fill ratios or aggressive top-of-book quoting. Reduce cancellation frequency and retry after the restriction lifts, or contact support with your UID if it persists.
100441 (Spot account abnormal / KYC required): Indicates account status restriction or pending advanced identity verification (KYC). Complete verification in your BingX account settings or contact support.
112414 (Platform total position limit reached): Your total position notional has reached the platform limit. Reduce existing positions or lower your order size before opening new positions.

## How long is the penalty when rate-limited (100410)? Does it affect other endpoints or extend the block if I keep retrying?

_Updated: 2026-12-16_

1. Fixed 300-second (5-minute) temporary block: Exceeding either a UID-scoped limit (1s window) or an IP-scoped limit (10s window) once immediately triggers a 300-second (5-minute) temporary block returning error code `100410`.
2. Per-endpoint isolation: The block only applies to the specific throttled endpoint; other endpoints under the same UID or IP remain unaffected.
3. Non-extending countdown: Retrying during the 300-second cooldown does not reset or extend the timer. The server returns the remaining wait time in both the HTTP `Retry-After` header (seconds) and `msg` (`Rate limit exceeded. Please retry after <ms> (in <s>s).`). Honor `Retry-After` and stop tight-loop retries to avoid firewall HTTP `418` responses.

## When is error code 109429 triggered, and how does it differ from rate limit error 100410?

_Updated: 2026-12-16_

1. Different triggers: `100410` is a fixed 300-second (5-minute) rate-limit block caused by exceeding request frequency quotas; `109429` is a short-lived circuit breaker specifically targeting stuck/zombie client loops that continuously hit the exact same error code on an endpoint over a time window with zero successful requests in between.
2. Per-endpoint isolation & normal traffic unaffected: Only the specific API endpoint experiencing continuous errors is circuit-broken—all other API endpoints under the same account or IP remain completely unaffected. Occasional errors or requests interspersed with successful responses will not trigger `109429`.
3. Recommended handling: Inspect the underlying error code and unblock timestamp (`can retry after time: <ms>`) in the `109429` response message, audit your application error logs, and thoroughly fix the root cause (such as filtering paused/delisted symbols, correcting invalid parameters, or fixing account mode mismatches) **before** resuming requests after the unblock timestamp. Simply waiting for the cooldown to expire without fixing the underlying error will keep producing the same failure and repeatedly re-trip the `109429` circuit breaker.

## Are rate limits shared between VST Demo Trading and live trading? How do rate limits work when multiple accounts share one server IP?

_Updated: 2026-12-15_

1. Demo vs. Live are independent: VST Demo (open-api-vst.bingx.com) and Live (open-api.bingx.com) maintain completely separate rate-limit counters and do not share quotas.
2. Multiple accounts sharing one egress IP: UID-scoped signed endpoints are counted per account, whereas IP-scoped public market endpoints and firewall protections share the egress IP quota. Apply throttling or use dedicated IPs for high-frequency multi-account setups.

## When using the Withdraw API (/openApi/wallets/v1/capital/withdraw/apply), must the destination address be added to the address book whitelist first?

_Updated: 2026-12-15_

Yes. Before withdrawing via API, you must add and verify the destination wallet address in your BingX Withdrawal Address Book; unlisted addresses return error code 100414.
Also ensure your API Key has Withdraw permission enabled and bind a static IP whitelist for fund security.

## What symbol name should I pass when trading gold, stocks, forex, or other non-crypto (TradFi) perpetual contracts via API?

_Updated: 2026-12-15_

Do not guess display tickers such as GOLDUSD. Always fetch the exact API symbol from GET /openApi/swap/v2/quote/contracts first.
1. Locate the target contract in the response and use its exact symbol field (non-crypto contracts commonly start with prefixes such as NCCO / NCSK / NCFX and end with -USDT).
2. Pass that exact symbol string to quote and trade endpoints to avoid error 109425 (symbol does not exist).

## Why do spot grid strategy orders (e.g., Infinity Grid) return error 100404 when queried via the standard Spot Open API?

_Updated: 2026-12-15_

Orders executed by grid trading bots belong to the dedicated grid strategy account rather than the standard spot or sub-account spot wallet.
Consequently, querying them via standard spot order endpoints (such as /openApi/spot/v1/trade/query) returns 100404—this does not mean the order failed to fill. Check grid order history in the BingX web or mobile strategy panel.

## Why might trading fees not appear immediately in /v2/user/income right after a fill, or why do tradeId values differ from fillHistory?

_Updated: 2026-12-15_

1. Eventual consistency: Income records are settled asynchronously after execution, so a brief delay may occur immediately after a fill. Retry after a few seconds or poll incrementally by time window.
2. Reconciliation: tradeId definitions differ between fillHistory and income; do not rely solely on 1:1 tradeId joins. Reconcile using symbol, time range (startTime/endTime), tranId, and account balance snapshots.

## Why is facial verification or Passkey required when creating an API Key, and what permissions should I grant to read-only third-party tools?

_Updated: 2026-12-15_

1. Security verification: Creating an API Key, changing permissions, or editing IP whitelists are sensitive security actions that may require facial verification, Passkey, or 2FA.
2. Least-privilege permissions: When connecting read-only tax or portfolio tools (e.g., Cryptact / BlockPit / Koinly), grant Read-Only permission only—never enable Trading or Withdraw permissions.

## Where are BingX servers located?

_Updated: 2026-12-04_

BingX is hosted on AWS in the Singapore region (ap-southeast-1), utilizing multiple Availability Zones, including Availability Zone IDs: apse1-az1, apse1-az2, and apse1-az3 to ensure high availability and stability.

## What is UID?

_Updated: 2026-12-04_

UID stands for User ID, which is a unique identifier for each user (including parent users and sub-users). UID can be viewed in the personal information section of the web or app interface, and it can also be obtained through the GET /openApi/account/v1/uid interface.

## How many API Keys can a user apply for?

_Updated: 2026-12-04_

Each parent user can create up to 20 sets of API Keys. Each parent user can also create up to 20 sub-users, and each sub-user can create up to 20 sets of API Keys. Each API Key can be set with different permissions.

## Why do I often experience disconnections and timeouts?

_Updated: 2026-12-04_

It could be due to network fluctuations. We recommend reconnecting in such cases.

## Why does WebSocket connection always get disconnected?

_Updated: 2026-12-04_

You can check if your code returns a Pong after receiving a Ping. If you are subscribing to account-related websockets, please also check if you are regularly updating the listenkey. We recommend using our sample code first.

## Why does signature authentication always fail?

_Updated: 2026-12-04_

Please carefully read our signature authentication instructions, or test using our sample code first.

## Is the API Key for U-based contracts the same as Spot trading?

_Updated: 2026-12-04_

The API Key for U-based contracts is the same as the API Key for Spot trading. However, the permissions for spot trading and contract trading are separate and need to be configured accordingly.

## How many types of risk control restrictions does BingX have for APIs?

_Updated: 2026-12-04_

BingX has three types of risk control strategies for APIs: api rate limiting, trading restrictions, and network firewall restrictions. These restrictions may change at any time.
Interface rate limiting: The rate limiting for each api may vary. Please refer to the specific api documentation for details.
Trading restrictions: Trading behavior is evaluated based on the behavior of regular users. If your trading behavior deviates significantly from that of regular users, you may be prohibited from trading, and the duration of the prohibition is uncertain. The duration of the trading prohibition may increase under the following circumstances:
1. Frequently occupying the best bid and ask prices.
2. Frequently placing/canceling orders without any trades.
3. Very low trade completion rate, where the completion rate = number of trades / (number of placed orders + number of canceled orders).
4. Very low trade weight, where the trade weight = total trade amount / (total placed order amount + total canceled order amount).
5. Continuously sending frequent requests after receiving a 429 error response.
Network Firewall Restrictions: Currently, we do not provide explicit information about network firewall restrictions. If you receive an HTTP 403 error message, it means you have violated a network firewall rule. In most cases, this error occurs due to excessive requests and will result in a five-minute temporary ban. However, if your requests are considered malicious, it may lead to a longer ban or even permanent suspension.

## How to report API errors?

_Updated: 2026-12-04_

Please contact our official customer service and provide the following template to report the issue. Our technical support will assist you:
1. Problem description.
2. User ID (UID) and order ID (if related to account or order), API KEY.
3. Complete request parameters (if applicable).
4. Complete JSON formatted response.
5. Time and frequency of the issue (when it started, if it can be reproduced).
6. Signature information.

## Does the API support standard contract trading?

_Updated: 2026-12-04_

Currently not supported.

## Does the API support stocks, forex, commodities, stock indices, and other TradFi or non-crypto perpetual pairs?

_Updated: 2026-12-04_

Supported.

## Does the mobile app support API Key management?

_Updated: 2026-12-04_

Supported.

## How many channels can be subscribed per IP address on BingX?

_Updated: 2026-12-04_

Each IP supports up to 240 WebSocket connections, and each connection supports up to 200 topics (exceeding the limit returns error code 80403). There is also a subscription rate limit; please do not exceed 10/s.
