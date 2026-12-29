# BingX OpenAPI Frequently Asked Questions (FAQ)

Synced with the official BingX OpenAPI FAQ (`/docs/sign-auth/sign-faq`), sorted by most recently updated first.

## What if creating an API Key on the web requires facial verification, but my PC has no camera (or the API Management page fails to load)?

_Updated: 2026-12-29_

1. **Create via the BingX Mobile App**: If facial verification is triggered when creating an API Key on PC Web and your computer does not have a camera, open the **BingX App** (`Home` -> `More` -> `API Management`) to complete facial verification and create or manage your API Key, IP whitelist, and permissions.
2. **Web page loading issues**: If the web API Management page fails to load in a specific local network environment, try switching networks or using the BingX App instead (existing valid API Keys remain usable via Open API endpoints).

## Why does placing or closing a perpetual futures order via Open API return error `101414` (`"cross multi position mode not support current order source"`), and how do I resolve it?

_Updated: 2026-12-28_

1. **Supported Open API margin modes**:
   - Perpetual Futures Open API order placement and closing support `CROSSED`, `ISOLATED`, and `SEPARATE_ISOLATED` (`positionId` is required when closing in `SEPARATE_ISOLATED` mode), and do not currently support Separate Cross (Cross Multi-Position) mode.
   - Error code `101414` can also indicate that leverage exceeds the contract maximum—always inspect the returned `msg` to distinguish the cause.
2. **How to resolve**:
   - When `msg` states `"cross multi position mode not support current order source"`, first close any open positions and cancel pending orders for that symbol in Separate Cross mode via the BingX App/Web.
   - Then switch the symbol to `CROSSED`, `ISOLATED`, or `SEPARATE_ISOLATED` via `POST /openApi/swap/v2/trade/marginType` (or in the BingX App/Web) before retrying your Open API order.

## How do I set or cancel Take-Profit / Stop-Loss (TP/SL) orders via the Perpetual Futures API, and how do I associate an opening order, `positionId`, and TP/SL orders?

_Updated: 2026-12-28_

1. **Setting & canceling TP/SL (including One-Way / Cross Margin mode)**:
   - **Inline with order placement**: Pass `takeProfit` / `stopLoss` JSON objects in `POST /openApi/swap/v2/trade/order` so protective TP/SL orders are automatically placed after the opening order fills.
   - **Standalone TP/SL orders**: Submit `POST /openApi/swap/v2/trade/order` with `type=TAKE_PROFIT_MARKET` or `STOP_MARKET` (or limit types `TAKE_PROFIT` / `STOP`), `stopPrice`, and `quantity` (or `closePosition=true`). In One-Way Mode, pass `positionSide=BOTH` with the opposite `side`; in Hedge Mode, pass `positionSide=LONG` + `side=SELL` (or `positionSide=SHORT` + `side=BUY`).
   - **Canceling TP/SL orders**: Query pending TP/SL `orderId` values via `GET /openApi/swap/v2/trade/openOrders`, then call `DELETE /openApi/swap/v2/trade/order` (with `symbol` and `orderId`) or batch-cancel by `type` (`STOP_MARKET` / `TAKE_PROFIT_MARKET`) via `DELETE /openApi/swap/v2/trade/allOpenOrders`.
2. **Associating an opening order, `positionId`, and TP/SL orders**:
   - Query the filled opening order via `GET /openApi/swap/v2/trade/order` or active positions via `GET /openApi/swap/v2/user/positions` to obtain the position identifier (REST `positionID` / `positionId`, or WebSocket `o.pi`).
   - Query `GET /openApi/swap/v2/trade/openOrders` and match pending TP/SL orders sharing that same `positionID` to get their `orderId` values (`mainOrderId` applies to TWAP orders only; live private WebSocket `ORDER_TRADE_UPDATE` also exposes the parent order ID in `o.li`, and REST `openOrders` is recommended as the authoritative reconciliation fallback).

## Does the Spot Order API support `TAKE_STOP_MARKET` stop-loss sell orders, and is a dry-run order validation endpoint (`order/test`) available for both Spot and USDT-M Perpetual?

_Updated: 2026-12-28_

1. **Spot `TAKE_STOP_MARKET` support**: Yes. `POST /openApi/spot/v1/trade/order` supports `type=TAKE_STOP_MARKET` (as well as `TAKE_STOP_LIMIT`, `TRIGGER_MARKET`, and `TRIGGER_LIMIT`). Pass `side=SELL`, `type=TAKE_STOP_MARKET`, `stopPrice`, and `quantity`, and ensure precision and min/max notional limits match `GET /openApi/spot/v1/common/symbols`.
2. **Dry-run validation endpoint (`order/test`) availability**:
   - **USDT-M Perpetual** provides `POST /openApi/swap/v2/trade/order/test` (validates signature, parameters, and symbol without freezing margin or placing a real order; check quantity/notional rules via `GET /openApi/swap/v2/quote/contracts`, `GET /openApi/swap/v1/tradingRules`, and `GET /openApi/swap/v2/trade/leverage`).
   - **Spot** does not currently provide a dry-run `/order/test` endpoint; validate price/quantity precision and min/max notional limits locally against `GET /openApi/spot/v1/common/symbols` before calling `POST /openApi/spot/v1/trade/order`.

## What is the unit of `openInterest` (is there a contract multiplier)? Can sub-accounts trade via API independently and does their volume count toward the main account's VIP tier?

_Updated: 2026-12-28_

1. **`openInterest` units & no contract multiplier**:
   - **USDT-M / USDC-M Perpetual (`GET /openApi/swap/v2/quote/openInterest` & `GET /openApi/swap/v3/quote/openInterest`)**: `openInterest` is denominated in **quote currency (USDT / USDC, i.e. USD-denominated notional value)**, with **no** separate contract multiplier (do not multiply again by contract face value or price).
   - **Coin-M Perpetual (`GET /openApi/cswap/v1/market/openInterest`)**: `openInterest` is denominated in **base asset** (e.g., BTC for `BTC-USD`), with **no** separate contract multiplier.
   - **Open Interest History (`GET /openApi/swap/v1/openInterest/history`)**: `openInterest` (and `points[].openInterest`) is base-asset quantity (e.g., BTC for `BTC-USDT`), while `openInterestValue` is quote-currency (USDT / USDC, USD-denominated) notional value.
2. **Sub-account API Keys & shared VIP tier**:
   - Sub-accounts can create dedicated API Keys (switch to the sub-account in API Management or manage via sub-account API endpoints) with independent Spot/Futures permissions and IP whitelists.
   - Sub-accounts share the VIP fee tier with the main account, calculated from the combined cumulative trading volume or total asset balance across the main account and sub-accounts. (Note: `Inner Transfer` and `Agent/Partner` endpoints require Main Account API Keys.)

## Can I use BingX public market data REST/WebSocket APIs or the VST Demo environment in a personal or third-party app/website? Do I need an API Key or written authorization?

_Updated: 2026-12-26_

1. **No API Key or separate written authorization required for public market data**: Public REST endpoints (such as K-lines, 24h Ticker, Order Book Depth, Funding Rate, and Contracts) and public market WebSocket streams do not require an API Key, HMAC signature, or separate written approval. Developers may integrate them into personal or third-party market analysis apps/websites while complying with BingX API terms and rate limits (e.g., `300/10s` per IP for REST market endpoints; include `X-SOURCE-KEY` when applicable).
2. **Integration best practices & browser CORS**:
   - Respect each interval's guaranteed historical lookback window and `limit` cap (see the K-line endpoint reference).
   - Prefer WebSocket market streams over high-frequency REST polling for real-time charts to avoid IP `100410` rate limiting.
   - Public API endpoints do not expose browser CORS headers for direct frontend calls; web applications should proxy public market requests through their own backend service.
3. **VST Demo environment (`https://open-api-vst.bingx.com`)**: Any registered BingX account can create an API Key (`Read + Perpetual Futures` permissions) and test USDT-M Perpetual strategies with virtual VST funds—no separate approval is required.
4. **Commercial multi-user / account-authorization integrations**: If your application allows multiple end users to connect their BingX accounts or execute trades via your platform, apply to become an official **BingX API Broker** (`?view=broker`) and integrate **Fast API (OAuth 2.0)** with `X-SOURCE-KEY` attribution.

## What is the complete VST Demo Trading integration guide and live-vs-demo difference checklist?

_Updated: 2026-12-25_

To test USDT-M Perpetual strategies with zero capital risk on BingX VST Demo Trading, follow this consolidated integration guide and live-vs-demo difference checklist:

1. **Dedicated REST & WebSocket Endpoints**:
   - **REST Base URL**: `https://open-api-vst.bingx.com` (read-only `GET` network-failure fallback: `https://open-api-vst.bingx.pro`).
   - **WebSocket URL**: Public market stream `wss://vst-open-api-ws.bingx.com/swap-market`; private account stream `wss://vst-open-api-ws.bingx.com/swap-market?listenKey=<key>`. Generate and extend (every 30 min) VST ListenKeys against `https://open-api-vst.bingx.com/openApi/user/auth/userDataStream` — never mix live ListenKeys or live WebSocket hosts with VST.
2. **Shared API Keys & No VST-Only Permission Toggle**:
   - VST shares the same API Keys and permission switches as production live trading (there is **no** separate switch to enable Futures trading for VST only). New keys default to **Read-only**; enable **Read + Perpetual Futures** permissions for VST trading (Spot, Transfer, and Withdraw permissions are not required).
   - Which environment receives an order is determined strictly by the Base URL. To prevent test scripts from accidentally placing live orders, create a **dedicated sub-account API Key** for testing and bind strict egress IP whitelists.
3. **Perpetual Demo vs. Standard Futures Demo Account Separation**:
   - **Standard Futures Demo** and **Perpetual Futures Demo** maintain **separate** demo account balances, order books, and positions (they do not directly share available margin).
   - VST Open API (`https://open-api-vst.bingx.com`) operates exclusively on the **USDT-M Perpetual Futures Demo account** (pass `currency=VST` or omit when querying balance/positions/orders). You can transfer VST between Standard and Perpetual demo accounts inside the BingX Web/App UI, or call `POST /openApi/swap/v2/trade/getVst` on VST to claim additional demo funds when balance runs low.
4. **`data.uid` vs. VST Balance `userId` Difference Is Expected**:
   - `GET /openApi/account/v1/uid` returns `data.uid` (your short display UID, matching the profile UI and `balance.shortUid`), whereas `userId` in `GET /openApi/swap/v3/user/balance` is the long-format unique account ID. Always verify account ownership using `String(data.uid) === balance.shortUid`.
5. **Endpoint & Behavior Differences from Live Production**:
   - **Live-only endpoints (not supported on VST)**: Multi-Assets Mode endpoints (`GET/POST /openApi/swap/v1/trade/assetMode`, `GET /openApi/swap/v1/user/marginAssets`, `GET /openApi/swap/v1/trade/multiAssetsRules`) and `POST /openApi/swap/v2/trade/cancelAllAfter` are production-only. Calling `assetMode` on VST returns **HTTP `404`** regardless of key permissions (and Hedge Mode / `dualSidePosition` is separate from Multi-Assets Mode).
   - **Root JSON permission response**: On HTTP 200, `GET /openApi/v1/account/apiPermissions` and `GET /openApi/v1/account/apiRestrictions` return the permission object directly at the JSON root without a `{code, msg, data}` wrapper — do not assert `code === 0`.
   - **K-line history & tradable contracts**: On VST, `1m` K-lines cover the last **14 days** and max `limit` is `1000` across all intervals. Query `GET /openApi/swap/v2/quote/contracts` on VST for currently tradable symbols (including TradFi contracts) and precision rules.
6. **Independent Rate Limits**: `open-api-vst.bingx.com` and live `open-api.bingx.com` maintain completely independent rate-limit counters and do not share quotas.
7. **Common Troubleshooting (`100413` / `100410` / `109400`)**:
   - **`100413`** (invalid/missing API Key): Check `X-BX-APIKEY`, signature, key expiry/deletion, IP whitelist, and Perpetual Futures permission.
   - **`100410`** (rate limit): VST enforces independent per-endpoint 300s temporary cooldowns; wait for HTTP `Retry-After` or the unblock timestamp in `msg` before retrying.
   - **`109400`** (invalid parameter): Verify clock sync (`recvWindow <= 5000ms`), exact symbol name, price/quantity precision, and `stopLoss`/`takeProfit` JSON formatting.

## Are BingX Spot and USDT-M Perpetual API order cancellation rate limits counted per account or per symbol? How should I handle the 10-minute restriction?

_Updated: 2026-12-24_

To maintain order-book stability and healthy API trading, BingX enforces rolling 1-hour order cancellation rate limits on both Spot API and USDT-M Perpetual Futures API (official announcement: `https://bingx.com/en/support/articles/39958644800537`):

1. **Scope & formula (Account-level, NOT per symbol)**: Tracked and enforced **per account UID** across **all trading pairs** within each product line — **not per individual symbol** (Spot and USDT-M Perpetual are calculated independently of each other) — over a rolling **1-hour** window. Once triggered, the 10-minute restriction applies across all symbols under that account for that product line and order category. `Order Cancellation Rate = Number of Canceled Orders / Total Historical Completed Orders (Filled + Canceled)` across all symbols under the account over the past 1 hour.
2. **Trigger thresholds** (both order count AND cancellation rate `>= 99%` must be met):
   - **All Orders**: `>= 2,000` orders and `>= 99%` cancellation rate in the past 1 hour.
   - **Limit / Post Only (Maker) / IOC / FOK**: `>= 500` orders and `>= 99%` cancellation rate for that order category in the past 1 hour.
3. **Restriction duration & impact**: Once triggered, buying (Spot) or opening/adding positions (USDT-M Perpetual) for the affected order type is automatically restricted for **10 minutes** and lifted automatically afterward. Selling and reducing/closing positions remain unaffected.
4. **Error codes & troubleshooting**: During the restriction, Spot API returns error code `100400` and USDT-M Perpetual API returns error code `109400` (with a link to the official announcement in `msg`). Note that auto-canceled `PostOnly`, `IOC`, and `FOK` orders count toward your cancellation rate. Pause new buy/open orders for that category for 10 minutes instead of tight-loop retrying (which could also trip the `109429` repeated-error circuit breaker), and tune quoting logic to improve fill ratios.
5. **Official reference**: For complete details and any future threshold updates, always refer to the BingX announcement: `https://bingx.com/en/support/articles/39958644800537`.

## Which APIs should I query to check contract specifications and trading rules before placing USDT-M Perpetual orders, and how should I handle order-size or position-limit errors (`101487`, `101209`, `101429`, `112414`)?

_Updated: 2026-12-24_

Before submitting USDT-M Perpetual orders (single or batch), fetch and cache the latest contract specifications, trading rules, and account leverage/position limits using the three endpoints below so your client can validate parameters and split large orders proactively:

1. **Contract specs & precision (`GET /openApi/swap/v2/quote/contracts`, public)**: Check contract status (`status`, `apiStateOpen`, `apiStateClose`), price/quantity precision (`pricePrecision`, `quantityPrecision`), minimum order quantity (`tradeMinQuantity`), and minimum notional (`tradeMinUSDT`).
2. **Trading rules & price protection (`GET /openApi/swap/v1/tradingRules`, public, requires `symbol` and `timestamp`)**: Check minimum order size/value (`minSizeCoin`, `minSizeUsd`), maximum open orders (`maxNumOrder`), limit-order price protection bounds (`buyMaxPrice`, `buyMinPrice`, `sellMaxPrice`, `sellMinPrice`), market-order price cap ratio (`marketRatio`), and trigger protection threshold (`protectionThreshold`). Full tier tables are also available at `https://bingx.com/en/tradeInfo/perpetual/trading-rules/BTC-USDT/`.
3. **Account leverage & position limits (`GET /openApi/swap/v2/trade/leverage`, signed)**: Query your account's effective max leverage (`maxLongLeverage`, `maxShortLeverage`), maximum position notional for the current leverage tier (`maxPositionLongVal`, `maxPositionShortVal`), and remaining openable volume/value (`availableLongVol`, `availableShortVol`, `availableLongVal`, `availableShortVal`).
4. **Troubleshooting common limit errors**:
   - **`101487`** (exceeds maximum open amount for market orders): Split the order into smaller market orders, lower your leverage, or switch to `LIMIT` orders.
   - **`101209` / `101429`** (exceeds maximum position value for current leverage): Inspect `maxPositionLongVal` / `maxPositionShortVal` and `availableLongVal` / `availableShortVal` via `GET /openApi/swap/v2/trade/leverage`, then lower leverage or reduce order size.
   - **`112414`** (total position amount reached platform limit): Reduce existing positions on the symbol before opening additional exposure.

## Do public market endpoints require `X-SOURCE-KEY` or signing? Why does `100410` still trigger when `X-RateLimit-Requests-Remain` appears non-zero?

_Updated: 2026-12-25_

1. **Public market data authentication & `X-SOURCE-KEY`**: Public market endpoints (such as `GET /openApi/swap/v2/quote/contracts`, `GET /openApi/swap/v3/quote/klines`, and `GET /openApi/spot/v1/market/depth`) do **not** require `X-BX-APIKEY`, `signature`, or `X-SOURCE-KEY`. `X-SOURCE-KEY` is an order-attribution HTTP header issued to approved **API Brokers** via the [Broker portal](https://developers.bingx.com/api-docs/en?view=broker); standard developers calling public or personal trading endpoints do not need to apply for a Broker `X-SOURCE-KEY`.
2. **Two `100410` scenarios & `X-RateLimit-Requests-Remain`**:
   - Each endpoint enforces its own documented UID-scoped (1s window) or IP-scoped (10s window) rate limit independently.
   - Error `100410` covers **two distinct scenarios** — inspect `msg` before waiting 300s:
     - **Instant endpoint throttling** (`msg`: `"Too many requests, please retry later"`, no unblock timestamp): triggered by short-term burst concurrency without a 300s ban. Reduce concurrency and retry with exponential backoff (plus jitter).
     - **IP / UID throttling & temporary block** (`msg`: `"IP rate limit exceeded"` / `"Account rate limit exceeded"`, appending `Please retry after <ms> (in <s>s).` when a per-endpoint temporary block up to 300s is active; all `100410` responses uniformly include the HTTP `Retry-After` header in seconds): during an active temporary block, `X-RateLimit-Requests-Remain` only reflects the short window counter while the block remains active until the `Retry-After` duration or unblock timestamp expires. Pause requests for that endpoint until unblocked.

## Can I trade real stocks/ETFs (with fractional shares, T+1 settlement, or dividends) via BingX Open API? What commercial multi-user integration model is supported?

_Updated: 2026-12-24_

1. **Tokenized stocks & TradFi perpetuals (not direct brokerage custody)**: BingX Open API does **not** provide direct real-stock brokerage custody, fractional equity share settlement (T+1), or cash dividend / automatic dividend reinvestment (DRIP) APIs. Instead, eligible users can trade **tokenized stock Spot pairs** (e.g., `NVDAX-USDT` via Spot APIs) and **TradFi / US-stock USDT-M perpetual contracts** (e.g., `NCSK*` symbols discoverable via `GET /openApi/swap/v2/quote/contracts`, subject to market-hour trading schedules and `109415` when closed).
2. **Single API Key across products & regional compliance**: A single BingX API Key can carry Spot, Perpetual Futures, and Read permissions simultaneously (managed in API Management). Product availability and symbol eligibility are subject to each user's regional compliance and KYC status.
3. **Commercial third-party platform integration**: If you are building a commercial third-party trading or investment platform where end users connect their BingX accounts, apply to the **BingX API Broker Program** and **Fast API (OAuth 2.0 Quick Connect)** on the [Broker portal](https://developers.bingx.com/api-docs/en?view=broker).

## Why do WebSocket connections occasionally disconnect? How should I reconnect automatically and backfill missed data via REST API?

_Updated: 2026-12-24_

Long-lived WebSocket connections cannot remain permanently open over the public internet. In addition to client-side network fluctuations, missed `Ping`/`Pong` heartbeats, or expired private-stream ListenKeys, BingX delivers WebSocket traffic through partnered third-party global CDN providers for low-latency edge access and protection. When a third-party CDN provider performs routine cluster upgrades, rolling edge-node maintenance, or routing updates, active WebSocket connections on those nodes may be reset or closed (commonly observed as close code `1006` or `unexpected EOF`). Occasional disconnections resulting from third-party CDN cluster changes are normal and unavoidable in distributed global infrastructure.

Because WebSocket streams deliver real-time push events and do not automatically replay messages missed while disconnected, production clients should implement an automated recovery workflow: **disconnect detection → exponential-backoff reconnect → buffer new events → REST snapshot & time-window backfill → idempotent merge**:

1. **Disconnect detection & reconnect strategy**: Monitor heartbeat timeouts on the client side (for example, treat the connection as broken if no server `Ping` or frame arrives for 20–30 seconds), then reconnect using exponential backoff with jitter (e.g. `1s → 2s → 4s → 8s`, capped at `30s`) and re-send your subscriptions. Treat occasional single-connection resets as expected operational events rather than fatal errors. For private user data streams, if the outage approaches or exceeds 60 minutes or `PUT /openApi/user/auth/userDataStream` fails, call `POST /openApi/user/auth/userDataStream` to obtain a fresh ListenKey before reconnecting (extend every 30 minutes during normal operation).
2. **Subscribe and buffer first, then backfill via REST**: Immediately after reconnecting and re-subscribing, buffer incoming WebSocket events in memory before calling REST endpoints for snapshots or gap history. Once REST reconciliation finishes, replay only buffered events newer than the REST snapshot version or timestamp so no events are lost across the handoff boundary.
3. **REST backfill endpoints for public market streams**:
   - **Depth / Local OrderBook (`@incrDepth`, `@depth`)**: For incremental depth (`@incrDepth`), establish a new WebSocket connection and resubscribe, waiting until an `action=all` full snapshot (up to 1024 aggregated levels per side on USDT-M) is actually received on that new connection to replace the local book before applying subsequent `action=update` frames (note: USDT-M `GET /openApi/swap/v2/quote/depth` and Coin-M `GET /openApi/cswap/v1/market/depth` do **not** return `lastUpdateId` and cannot be used to filter or stitch WebSocket deltas; only Spot `GET /openApi/spot/v1/market/depth` carries a point-in-time `lastUpdateId`). For limited-depth channels (`@depth*`), each push or corresponding REST depth response is already a standalone top-N snapshot.
   - **K-Lines (`@kline_*`)**: Query from the last received candle timestamp (overlapping 1–2 bars earlier) as `startTime` via `GET /openApi/swap/v3/quote/klines` (USDT-M), `GET /openApi/cswap/v1/market/klines` (Coin-M), or `GET /openApi/spot/v2/quote/klines` (Spot), deduplicating by candle open timestamp.
   - **Trades (`@trade`)**: Fetch recent trades via `GET /openApi/swap/v2/quote/trades` (USDT-M) or `GET /openApi/spot/v2/quote/trades` (Spot) and deduplicate by trade ID.
4. **REST backfill endpoints for private order & account streams** (set `startTime` 10–30 seconds before the disconnect timestamp to cover boundary overlap):
   - **USDT-M Perpetual**: Rebuild current state with `GET /openApi/swap/v2/trade/openOrders`, `GET /openApi/swap/v2/user/positions`, and `GET /openApi/swap/v3/user/balance` (pass `currency=USDT` if trading USDT contracts only); then backfill orders filled or cancelled during the outage via `GET /openApi/swap/v2/trade/allOrders` and `GET /openApi/swap/v2/trade/fillHistory` (or query specific orders via `GET /openApi/swap/v2/trade/order` with `orderId` / `clientOrderId`).
   - **Coin-M Perpetual**: Rebuild state with `GET /openApi/cswap/v1/trade/openOrders`, `GET /openApi/cswap/v1/user/positions`, and `GET /openApi/cswap/v1/user/balance`, and backfill completed orders via `GET /openApi/cswap/v1/trade/orderHistory`.
   - **Spot**: Rebuild state with `GET /openApi/spot/v1/trade/openOrders` and `GET /openApi/spot/v1/account/balance`, and backfill filled/cancelled orders and executions via `GET /openApi/spot/v1/trade/historyOrders` and `GET /openApi/spot/v1/trade/myTrades`.
5. **Rate-limit & idempotency best practices**: When recovering many symbols simultaneously, pace REST backfill requests in batches to avoid triggering rate limit `100410`; always deduplicate merged records using `orderId`, `tradeId`, `lastUpdateId`, or `updateTime` so strategy state machines never double-count fills or duplicate orders.

## What is BingX Fast API (OAuth 2.0 Quick Connect)? Who can apply, and what are the integration flow and required materials?

_Updated: 2026-12-23_

1. **Overview & Eligibility**: Fast API is an OAuth 2.0 one-click authorization solution exclusively for **approved BingX API Brokers**. Complete API Broker onboarding first on the docs portal **Broker** page (`https://developers.bingx.com/api-docs/en?view=broker`, Chinese: `https://developers.bingx.com/api-docs/zh-TW?view=broker`), then apply for Fast API OAuth credentials (`client_id` / `client_secret`). Approved credentials are delivered via email.
2. **Standard OAuth 2.0 Integration Flow**:
   - The user initiates connection on the Broker platform and is redirected to the BingX OAuth page (`https://bingx.com/broker/oauth`) to sign in and grant consent.
   - After consent, BingX redirects back to the Broker's registered OAuth Redirect URL with an authorization `code`.
   - The Broker backend exchanges the `code` for an `access_token` via `https://plat-oauth.bingx.com`.
   - Using the `access_token`, the Broker backend calls `open-api-info` on `https://plat-oauth.bingx.com` to retrieve the user's Open API `apikey` and `apisecret`, then sends signed trading requests carrying `X-BX-APIKEY` and the approved `X-SOURCE-KEY` header.
3. **Application Materials & Security Requirements**: Prepare your Platform name, Brand name, Logo URL (optional), BingX long UID (used for Broker onboarding), Email (for receiving credentials), OAuth Redirect URL, API Key Redirect URL, and **Egress IP Whitelist**. Valid static IPv4/IPv6 addresses or CIDR ranges are required; wildcard whole-internet ranges (`0.0.0.0/0` or `::/0`) are strictly prohibited. See also the Broker page (`https://developers.bingx.com/api-docs/en?view=broker#fast-api`).

## Does VST simulated trading share API Keys with live trading? Why do `apiPermissions` / `apiRestrictions` omit `code`? How do I query max leverage per perpetual symbol?

_Updated: 2026-12-23_

1. **Shared API Keys & dedicated WS for VST**: VST simulated trading uses REST `https://open-api-vst.bingx.com` and dedicated WebSocket `wss://vst-open-api-ws.bingx.com/swap-market` (obtain and extend private ListenKeys via `https://open-api-vst.bingx.com/openApi/user/auth/userDataStream`). It shares the same API Keys and permission settings as live trading. New keys default to Read-only; enable **Read + Perpetual Futures** permissions for VST swap trading (Spot, Transfer, and Withdraw permissions are not needed). On `100413`, check key status/expiry, IP whitelist, and Perpetual Futures permission; on `100410` (independent VST rate limits such as `/openApi/swap/v2/trade/openOrders`), wait until the HTTP `Retry-After` cooldown expires.
2. **Root JSON response without `{code, msg, data}`**: On HTTP 200, `GET /openApi/v1/account/apiPermissions` and `GET /openApi/v1/account/apiRestrictions` return the permission JSON object directly at root (no top-level `code` field). Parse root fields directly instead of checking `code === 0`.
3. **Max leverage per perpetual symbol (authenticated, account-specific)**: Leverage limits are **account-scoped authenticated data** — maximum allowed leverage varies by account and account tier. Consequently, the public `GET /openApi/swap/v2/quote/contracts` endpoint returns only market-wide specifications (precision, min qty, status) and does not expose leverage limits. To query your account's actual maximum long and short leverage for a symbol, send an **API Key signed request** to `GET /openApi/swap/v2/trade/leverage` (passing `symbol`) and read `maxLongLeverage` and `maxShortLeverage`.

## How do I apply for the BingX API Broker Program? Is there an online application entry on the docs portal, and how do I verify `X-SOURCE-KEY` attribution?

_Updated: 2026-12-23_

1. **Online application & status lookup**: Open the **Broker** tab on the official BingX Open API Documentation portal (`https://developers.bingx.com/api-docs/en?view=broker`, Chinese: `https://developers.bingx.com/api-docs/zh-TW?view=broker`), sign in to your BingX account, and click **Apply now**. Provide your unique Broker name (cannot contain `bingx`), Broker Short UID for receiving rebates, desired `SourceKey` (letters, numbers, underscores, and hyphens only), platform description, and contact/documentation links. Each account can submit up to **20 applications**, official replies arrive within **7 days**, and you can track review status, confirmed rebate rates, or withdraw pending applications via **Check application status** on the same page.
2. **Eligibility requirements (all 4 required)**: an independent brand with an established referral channel, your own product ecosystem, at least **US$5 million** in monthly trading volume, and more than **500 active users**.
3. **Rebates & reporting**: Eligible spot and futures trading fee commissions settle daily — up to **50%** for directly referred users and **10%** for other users (final rates confirmed upon approval). Once broker dashboard access is granted, check daily earnings in Partner Center (`https://hi.bingx.com/login` → Data Details → Broker) or query programmatically via `GET /openApi/agent/v2/reward/commissionDataList` and `GET /openApi/agent/v1/reward/third/commissionDataList`.
4. **Integration & attribution verification**: After approval, users create API Keys with required trading permissions in BingX API Management (`https://bingx.com/en-us/account/api/`). Include both `X-BX-APIKEY` and your approved `X-SOURCE-KEY` in the HTTP request headers on every order request. When the HTTP response echoes the same `X-SOURCE-KEY` header, rebate attribution is active. See [`skills/broker/SKILL.md`](../broker/SKILL.md) for full details.

## Does calling the Internal Transfer API (`POST /openApi/wallets/v1/capital/innerTransfer/apply`) require per-transaction facial verification? Can sub-accounts call it, and is a recipient UID whitelist supported?

_Updated: 2026-12-22_

Internal transfers between BingX accounts are supported via REST API with the following requirements and limits:
1. **Permissions & facial verification**: The API Key must have **Withdraw** permission enabled. **No per-transaction facial verification is required when calling the API** (facial/Passkey verification is only required when creating or modifying a Withdraw-enabled API Key in the console).
2. **Account scope & rate limit**: **Main Account only** (Sub-account API Keys cannot call this endpoint). Rate limits are **2 req/s per UID** and **2 req/s per IP**.
3. **Parameters & whitelist**: Recipient UID whitelisting is not currently supported on this endpoint. Specify recipient type via `userAccountType` (`1=UID`, `2=phone number`, `3=email`) and account type via `walletType` (`1=Fund`, `2=Standard Futures`, `3=Perpetual Futures`, `15=Spot`), and query transfer records via `GET /openApi/wallets/v1/capital/innerTransfer/records`.

## Do Agent/KOL APIs support Webhook push callbacks for referral verification or commissions? How can I query my account's effective Maker/Taker fee rates via read-only Open API?

_Updated: 2026-12-22_

1. **No Webhook callbacks for Agent APIs**: BingX Agent/Partner endpoints do not provide Webhooks or outbound push callbacks. Use a **Main Account** read-only API Key to query referral relationships and commission records synchronously via REST (e.g., `GET /openApi/agent/v1/account/inviteAccountList`, `GET /openApi/agent/v2/reward/commissionDataList`).
2. **Querying effective Maker/Taker fee rates**: Call the read-only signed commission-rate endpoint for the corresponding product line:
   - **USDT-M Perpetual**: `GET /openApi/swap/v2/user/commissionRate` (5 req/s per UID, 2 req/s per IP)
   - **Spot**: `GET /openApi/spot/v1/user/commissionRate` (2 req/s)
   - **Coin-M Perpetual**: `GET /openApi/cswap/v1/user/commissionRate` (5 req/s)

## Why does `data.uid` from `GET /openApi/account/v1/uid` differ from `userId` in `GET /openApi/swap/v3/user/balance`? What is the difference between `data.uid`, `userId`, and `shortUid`, and how should I verify account ownership?

_Updated: 2026-12-21_

This is expected behavior. The three fields represent the account's public short UID and long-format account ID:
1. **`data.uid` (`GET /openApi/account/v1/uid`)**: The account's display/profile short UID (returned as a JSON integer, matching the UID shown in the BingX Web/App profile page).
2. **`shortUid` (`GET /openApi/swap/v3/user/balance` and `GET /openApi/cswap/v1/user/balance`)**: The same display/profile short UID as `data.uid`, formatted as a string.
3. **`userId` (`GET /openApi/swap/v3/user/balance`)**: The account's long-format unique ID (typically a 16–19 digit numeric string) mapped 1:1 to the short UID. It is expected for `userId` to differ numerically from the profile UID.
4. **Recommended verification**: Call `GET /openApi/account/v1/uid` and `GET /openApi/swap/v3/user/balance` using the same HMAC-SHA256 signed API Key and compare `String(data.uid) === balance.shortUid` to verify that the returned balance and position data belong to the authenticated account.

## If `GET /openApi/swap/v2/user/income` returns `code: 0` with an empty result (or `null`), or `/openApi/swap/v2/user/income/export` returns an XLSX with only headers, does that guarantee zero fund-flow records? Are `startTime` and `endTime` inclusive?

_Updated: 2026-12-21_

An empty response indicates that no records matched the current query parameters—it does not independently assert total completeness across all scopes:
1. **Check query filters & account**: Verify `symbol`, `currency` (`USDT` vs `USDC`), `incomeType`, the time range (defaults to the last **7 days** when both `startTime` and `endTime` are omitted, with **3 months** retention), and confirm which account the API Key belongs to via `GET /openApi/account/v1/uid`. To cross-check, query without `incomeType` or compare against `totalFunding` in `GET /openApi/swap/v2/trade/positionHistory` and the BingX web fund-flow page.
2. **Time boundary semantics (`[startTime, endTime)`)**: `startTime` is **inclusive** and `endTime` is **exclusive**. Although millisecond timestamps are passed, filtering operates at **second-level precision**—use whole-second timestamps (ending in `000`) when paginating consecutive windows, and allow a short buffer after recent executions for ledger settlement.

## Which endpoints provide Liquidation Heatmap, Liquidation Levels/Statistics, Historical Open Interest, and Long/Short Ratios? What are the API Key requirements and rate limits?

_Updated: 2026-12-21_

BingX USDT-M Perpetual provides both public (no API Key required) and read-only signed endpoints for market-intelligence data:
1. **Public endpoints (no API Key required, 500 requests / 10s per IP)**:
   - Real-time Open Interest: `GET /openApi/swap/v2/quote/openInterest`
   - Real-time Funding Rate / Mark Price: `GET /openApi/swap/v2/quote/premiumIndex`
   - Funding Rate History: `GET /openApi/swap/v2/quote/fundingRate`
2. **Read-only signed endpoints (require API Key with Read permission; no trading permission required)**:
   - Liquidation Heatmap (`GET /openApi/swap/v1/liquidation/heatmap`, 1 req/s per UID) and Liquidation Levels (`GET /openApi/swap/v1/liquidation/levels`, 2 req/s per UID): provide estimated liquidation pressure across long/short positions; filtering by specific leverage tiers (e.g., 10x, 25x, 50x, 100x) is not currently supported.
   - Liquidation Statistics (`GET /openApi/swap/v1/liquidation/statistics`, 2 req/s per UID): note the `/v1/` path (there is no `/v2/` path); individual market-wide liquidation events are not exposed via public REST or WebSocket streams.
   - Open Interest History (`GET /openApi/swap/v1/openInterest/history`, 2 req/s per UID): supports hourly intervals (refer to `pointInterval` in the response).
   - Long/Short Ratio History (`GET /openApi/swap/v1/longShortRatio/history`, 2 req/s per UID): supports global accounts, top trader accounts, and top trader positions.

## Do Agent/Partner Open APIs (`/openApi/agent/*`, such as `inviteAccountList` and `commissionDataList`) require the Main Account API Key, or can a Sub-account API Key be used?

_Updated: 2026-12-21_

Use the **Main Account API Key** (read-only permission) when calling Agent/Partner Open APIs:
1. **Main-account identity binding**: Endpoints such as `GET /openApi/agent/v1/account/inviteAccountList`, `GET /openApi/agent/v2/reward/commissionDataList`, `GET /openApi/agent/v1/reward/channelCommissionList`, `GET /openApi/agent/v1/reward/third/commissionDataList`, and `GET /openApi/agent/v1/asset/partnerData` query affiliate relationships and commission records directly under the authenticated API Key's UID.
2. **Sub-account API Key behavior**: Calling these endpoints with a Sub-account API Key evaluates the sub-account UID rather than the parent agent account, which returns empty invited-user or commission lists.

## Can Spot or Perpetual Futures copy-trading lead traders open copy-trade positions via Open API? Will regular API orders be copied by followers?

_Updated: 2026-12-20_

Copy-trading support via Open API differs between Spot and Perpetual Futures:
1. **Spot Copy Trading**: Spot Copy Trading endpoints (`/openApi/copyTrading/v1/spot/*`) only support selling/closing existing copy-trade buy orders (`POST /openApi/copyTrading/v1/spot/trader/sellOrder`) and querying trader overview, profit, and order history. Opening new Spot copy-trade buy orders is not supported via API and must be performed in the BingX App or Web interface. Regular Spot orders placed via `POST /openApi/spot/v1/trade/order` are **not** copied by followers.
2. **Perpetual Futures Copy Trading**: Eligible Futures lead traders can open copy-trade positions using the standard USDT-M Perpetual order endpoint (`POST /openApi/swap/v2/trade/order`) on supported pairs (queryable via `GET /openApi/copyTrading/v1/PFutures/tradingPairs`), and manage, close, or set TP/SL on traced orders via `/openApi/copyTrading/v1/swap/trace/*`.

## Why do a few endpoints such as `GET /openApi/v1/account/apiPermissions` return HTTP 200 without top-level `code` and `data` fields in the JSON response?

_Updated: 2026-12-20_

A small number of legacy account-permission endpoints return the payload object directly at the JSON root instead of the standard `{"code": 0, "msg": "", "data": ...}` wrapper:
1. **Direct-object endpoints**: `GET /openApi/v1/account/apiPermissions` returns `{"apiKey": "...", "permissions": [...], "ipAddresses": [...], "note": "..."}` directly, and `GET /openApi/v1/account/apiRestrictions` returns `{"ipRestrict": true, "createTime": ..., ...}` directly.
2. **Client parsing guidance**: When calling these endpoints, verify HTTP status `200` and check the expected root-level business fields (such as `permissions` or `ipRestrict`) rather than asserting a mandatory top-level `code == 0` field across every endpoint.

## When calling `GET /openApi/spot/v1/oco/openOrderList`, does `{"code":0,"msg":"","data":{}}` mean there are no open OCO orders? How does pagination work?

_Updated: 2026-12-21_

Yes. Returning an empty JSON object `data: {}` indicates there are no open OCO orders (or no records on the requested page):
1. **Response shape**: When open OCO orders exist, `data` is returned directly as a JSON array of OCO order objects (no outer pagination wrapper or `total` field), with each OCO group linked by `orderListId` (`ocoLimit` and `ocoTps` legs). When there are no open OCO orders or `pageIndex` exceeds available pages, `data` is returned as `{}` rather than `[]`.
2. **Client parsing & pagination**: Handle both JSON array and empty object `{}` during deserialization (treat `{}` as an empty list). Both `pageIndex` (1-based, default `1`) and `pageSize` (default `100`, max `100`) are required; results are returned in descending order (newest first). Increment `pageIndex` starting from `1` until fewer than `pageSize` items are returned or `data` is `{}`.

## How can I determine from a WebSocket K-line message (@kline_*) that a candle has closed and its OHLCV data will no longer change?

_Updated: 2026-12-21_

BingX WebSocket K-line streams (`@kline_<interval>`) push live updates for the active candle period and do not include a separate boolean close flag (such as `isClosed`). Clients should detect candle finalization by tracking the candle period timestamp:
1. **Timestamp fields by product line**: USDT-M Perpetual uses `data[].T` (candle open timestamp in ms, aligned to the interval boundary); Spot uses `K.t` (candle open time in ms) and `K.T` (candle close time in ms); Coin-M Perpetual uses `data[].t` (candle open time in ms).
2. **Rollover detection logic**: Store the active candle's timestamp in memory (`prevTs`). When a subsequent message arrives with a newer candle timestamp (`ts > prevTs`), the previous candle has closed and its OHLCV values will no longer change.
3. **Low-activity boundary & paced REST backfill**: During quiet market periods where the next bar has not yet produced a trade update, compare server time against the candle close boundary (`K.T` or `openTime + interval`) and optionally reconcile via REST (`GET /openApi/swap/v3/quote/klines`, `GET /openApi/cswap/v1/market/klines`, or `GET /openApi/spot/v2/quote/klines`). After a WebSocket disconnect, buffer new frames before backfilling (overlapping 1–2 candles earlier and deduplicating by timestamp); when recovering many symbols concurrently, batch and pace requests smoothly and apply exponential backoff with jitter on HTTP `429` or error `100410`.
## Can an API Key enable Perpetual Futures Trading only for VST Demo Trading without affecting my live account?

_Updated: 2026-12-19_

API Key permissions do not have a separate toggle for VST Demo Trading versus Live Trading:
1. **Shared key permissions, endpoint-based routing**: Enabling Perpetual Futures Trading on an API Key allows it to trade on both Live and VST Demo environments. Which environment receives the order is determined solely by the Base URL you call (`https://open-api.bingx.com` for Live vs. `https://open-api-vst.bingx.com` for VST Demo).
2. **Risk isolation recommendation**: To prevent test scripts from accidentally placing live orders, create a dedicated sub-account and separate API Key for testing, verify the configured Base URL before enabling trading permissions, and bind strict IP whitelists.
## What should I do if I forgot to save my API Secret after creating an API Key? Can I view it again later?

_Updated: 2026-12-19_

For account security, your API Secret is displayed only once when the API Key is created and cannot be retrieved afterward:
1. **One-time display**: After closing or refreshing the creation modal, only the API Key remains visible in the API Management console.
2. **Recovery steps**: Create a new API Key in the API Management console and store both the new API Key and API Secret securely. Once your application is updated and verified with the new credentials, delete the old API Key.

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
WebSocket URL: wss://vst-open-api-ws.bingx.com/swap-market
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
3. **Spot Regular K-Lines (`GET /openApi/spot/v2/quote/klines`, legacy `GET /openApi/spot/v2/market/kline`, default `timeZone=8`)**: `1m` last **7 days** (max `1440`), `3m` last **30 days** (max `1200`), `5m` last **45 days** (max `1200`), `15m` last **180 days** (max `1000`), `30m`–`12h` last **360 days** (max `720`–`1200`), `1d` last **365 days** (max `1000`), `3d` last **1080 days**, `1w` last **2500 days**, `1M` **since symbol listing**.
4. **Spot Historical K-Lines (`GET /openApi/spot/v2/quote/historicalKlines`, legacy `GET /openApi/market/his/v1/kline`, fixed UTC+8, max `1000`)**: `1m`–`15m` **365+ days** (from `2025-01-01`), `30m`–`12h` **730+ days** (from `2024-02-24`), `1d` from `2024-01-01`, `3d`/`1w`/`1M` last **720 days** (use the regular Spot K-line endpoint for older `3d`/`1w`/`1M` data). Passing `startTime` returns results in **ascending** order advancing by `startTime + limit × interval`.
5. When fine-grained intervals fall outside the lookback window, switch to a coarser interval (such as `1h` or `1d`) or paginate chronologically within the supported window.

## How should I initialize and maintain a local OrderBook on USDT-M Perpetual WebSocket incremental depth (e.g., BTC-USDT@incrDepth) when lastUpdateId gaps or reconnects occur?

_Updated: 2026-12-29_

USDT-M Perpetual `{symbol}@incrDepth` delivers both `action=all` snapshots and `action=update` deltas directly over WebSocket. Maintain your local book as follows:
1. **Gate initialization on the first `action=all`**: A subscription acknowledgement (`code=0`) is not a snapshot; discard any `action=update` arriving before the first `action=all` and initialize only after `action=all` (up to 1024 aggregated price levels per side) is actually received on the active subscription connection (delivery of `action=all` is best-effort, not guaranteed).
2. **Replace on `action=all`, overwrite or delete on `action=update`**: Replace the entire local book whenever a subsequent `action=all` arrives (such as periodic refreshes during quiet periods). Apply `action=update` frames in reception order: delete a level when quantity is `0` (including levels cleared or pushed outside the top-1024 window), otherwise overwrite with that updated absolute quantity (not a delta to add).
3. **Do not stitch against Swap REST depth or rely on a 3-message buffer**: After initialization on an active connection, steady-state frames generally increment `lastUpdateId` by `+1` (`N -> N+1`), but duplicate IDs can appear right at subscription startup, `lastUpdateId` resets across backend nodes on reconnect, and no predecessor ID, update range, or checksum is provided. USDT-M REST `GET /openApi/swap/v2/quote/depth` (up to 1000 levels) returns only timestamp `T` without `lastUpdateId` and cannot be aligned with WebSocket deltas, nor can buffering 3 messages guarantee recovery.
4. **Rebuild via a fresh connection on any gap or disconnect**: On any disconnect, parse error, post-initialization `lastUpdateId` gap/rollback, or crossed book (`bestBid >= bestAsk`), stop using local state immediately, open a new WebSocket connection, resubscribe, and rebuild only after `action=all` is received on that new connection (ignore old-connection or post-unsubscribe snapshots).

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

## How long is the penalty when rate-limited (100410)? How do I distinguish IP vs. Account rate limits, and does it affect other endpoints?

_Updated: 2026-12-28_

1. Two distinct `100410` scenarios with explicit IP vs. Account scope in `msg` (not every `100410` is a 300s ban):
   - **Instant endpoint throttling** (`msg`: `"Too many requests, please retry later"`, no unblock timestamp): triggered by short-term burst concurrency without entering a 300s temporary block; reduce concurrency and retry using exponential backoff with jitter.
   - **IP / UID rate-limit throttling & temporary block** (`msg` distinguishes `"IP rate limit exceeded"` vs. `"Account rate limit exceeded"`, generic fallback `"rate limited"`, appending `Please retry after <ms> (in <s>s).` when a per-endpoint temporary block up to 300s / 5 minutes is active; **all `100410` responses uniformly include the standard HTTP `Retry-After` header in seconds**): check `msg` to identify whether the shared egress IP or account UID hit the quota, stop polling, and retry after `Retry-After` seconds or the unblock timestamp.
2. Per-endpoint isolation: Both throttling and temporary blocks apply only to the specific endpoint; other endpoints under the same UID or IP remain unaffected.
3. Non-extending countdown: Retrying during a temporary block does not reset or extend the timer. The server returns the remaining wait time in both the HTTP `Retry-After` header (seconds) and `msg`. Honor `Retry-After` and stop tight-loop retries to avoid firewall HTTP `418` responses.

## When is error code 109429 triggered, and how does it differ from rate limit error 100410?

_Updated: 2026-12-25_

1. Different triggers: `100410` is triggered by request-rate throttling (either instant burst throttling or up to 300s IP/UID temporary blocks); `109429` is a short-lived circuit breaker specifically targeting stuck/zombie client loops that continuously hit the exact same error code on an endpoint over a time window with zero successful requests in between.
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

_Updated: 2026-12-25_

Each IP supports up to **600** WebSocket connections, and each connection supports up to **200** topics (exceeding this limit returns error code `80403`: `your topic num over max 200` without disconnecting). Each connection also enforces an upstream request rate limit of **300 requests per 10 seconds** (covering `sub`/`unsub` requests; `Ping`/`Pong` heartbeats are excluded). Excess requests are rejected without disconnecting, returning error code `100410` at most once per 10-second window (`Too many requests on this WebSocket connection (limit: 300 requests per 10s), please slow down`).
