# API Error Code Reference

Retry guidance below does not authorize replaying state-changing requests. After an ambiguous write outcome, query operation status using its identifier before considering another submission. Treat network errors, unreadable responses and HTTP errors as `OUTCOME_UNKNOWN` for writes.

All BingX OpenAPI responses use `{ "code": <int>, "msg": "<string>", "data": ... }`. A `code` of `0` means success; any non-zero code indicates an error. This document lists all known error codes by category.

---

## HTTP Error Codes

HTTP-level status codes applicable to all endpoints.

| Code | Description |
|------|-------------|
| `400` | Bad Request — Invalid request format. |
| `401` | Unauthorized — Invalid API Key. |
| `403` | Forbidden — You do not have access to the requested resource. |
| `404` | Not Found — The requested resource does not exist. |
| `418` | Continued access after receiving 429, IP has been banned. Stop requests and wait. |
| `429` | Too Many Requests — Requests are too frequent, rate-limited by the system. |
| `500` | Internal Server Error — Internal server error. |
| `504` | Gateway Timeout — The server failed to get a response; further confirmation required. |

---

## Common Error Codes

Applies to all endpoints. Common errors applicable across endpoints. Covers signature verification, API Key validation, IP whitelist, rate limiting, etc.

| Code | Description |
|------|-------------|
| `100001` | Request signature verification failed. Verify the signature algorithm, parameter order, and API secret. |
| `100004` | The API key does not have the required trading permission. Enable it in the API Key management page. |
| `100400` | Request routing error. Common reasons: API endpoint does not exist — verify the path in the API docs; Incorrect request method (GET/POST). |
| `100404` | The requested API path does not exist or the request method is incorrect. Verify the URL and method. |
| `100410` | Request rate limit exceeded. Distinguish three scenarios by checking `msg` (not every `100410` requires waiting 300 seconds): **(1) REST instant endpoint throttling** (no unblock timestamp; returns `{"code":100410,"msg":"Too many requests, please retry later"}`) — short-term burst throttling without a temporary ban; reduce concurrency and retry with exponential backoff (plus jitter); **(2) REST IP / UID rate-limit throttling & temporary block** (`msg` explicitly distinguishes scope: `IP rate limit exceeded` for IP-scoped limits or `Account rate limit exceeded` for account UID-scoped limits, generic fallback `rate limited`, appending `Please retry after <ms> (in <s>s).` when a per-endpoint temporary block up to 300s is active; all `100410` responses uniformly include the standard HTTP `Retry-After` header in seconds, per-endpoint isolated and retries during cooldown do not extend the timer) — check `msg` to distinguish shared IP vs. account UID throttling, stop polling immediately, and retry after `Retry-After` seconds or the specified unblock timestamp; **(3) WebSocket single-connection request throttling** (up to 300 upstream requests per 10s per connection, excluding `Ping`/`Pong` heartbeats; returns `{"code":100410,"msg":"Too many requests on this WebSocket connection (limit: 300 requests per 10s), please slow down"}`) — the connection stays open and at most one error frame is returned per 10s window; pace and batch subscribe/unsubscribe requests. |
| `80403` | WebSocket subscription topic count exceeds the per-connection limit (maximum 200 topics; returns `your topic num over max 200`) or unauthorized. The connection stays open; reduce topics per connection or split across multiple connections (up to 600 connections per IP). |
| `100412` | Request is missing the signature parameter. Include a valid signature in your request. |
| `100413` | API Key is incorrect or missing. Ensure the API Key is correct and not deleted, and that `X-BX-APIKEY` is set in the HTTP request header. |
| `100419` | The request IP is not in the API Key IP whitelist. Check IP whitelist settings in the API Key management page. |
| `100421` | Invalid or expired timestamp (`Invalid or expired timestamp (serverTime: <ms>).`). Use the returned `serverTime` in milliseconds to resynchronize your local clock. |
| `100500` | System busy. Please retry later. |
| `100503` | Service is temporarily busy or request timed out (retryable). Retry with exponential backoff; for write operations such as order placement or cancellation, query order status before retrying. |
| `109429` | Continuous-Error Circuit Breaker (NOT a regular rate-limit block; applies across all REST endpoints, strictly per-endpoint isolated). Triggered only when a stuck/zombie client loop continuously fails with the exact same error code on an endpoint over a time window with zero successful requests in between (normal occasional errors will not trigger it); **only the failing API endpoint is circuit-broken while all other APIs remain completely unaffected**. Developers MUST inspect application error logs and fix the underlying error code reported in `msg` before resuming requests after `can retry after time` (ms); retrying without fixing the root cause will keep producing the same failure and re-trip the circuit breaker. |

### Typical Error Response JSON Examples

All example payloads below use synthetic placeholders (no real user identifiers, order/position IDs, wallet addresses, emails, phone numbers, IPs, or credentials):

```json
// 100410 (Scenario 1) — Instant endpoint throttling (no unblock timestamp; use exponential backoff)
{"code": 100410, "msg": "Too many requests, please retry later"}

// 100410 (Scenario 2) — REST IP / UID throttling & temporary block (scope-distinguished + HTTP Retry-After header in seconds)
{"code": 100410, "msg": "IP rate limit exceeded. Please retry after 1797415006153 (in 179s)."}
{"code": 100410, "msg": "Account rate limit exceeded. Please retry after 1797415006153 (in 179s)."}

// 100410 (Scenario 3) — WebSocket single-connection request throttling (300 requests per 10s; connection stays open)
{"id": "", "code": 100410, "msg": "Too many requests on this WebSocket connection (limit: 300 requests per 10s), please slow down", "dataType": "", "data": null}

// 80403 — WebSocket single-connection topic limit exceeded (max 200 topics; connection stays open)
{"id": "sub-1", "code": 80403, "msg": "your topic num over max 200", "dataType": "", "data": null}

// 100413 — Invalid or missing API Key
{"code": 100413, "msg": "Incorrect apiKey, please check your valid api key in https://bingx.com/en/account/api"}

// 100421 — Timestamp mismatch (sync local clock using serverTime)
{"code": 100421, "msg": "Invalid or expired timestamp (serverTime: 1797414830396)."}

// 100204 — Spot symbol not found or query outside supported range
{"code": 100204, "msg": "symbol is not found.", "timestamp": 1797414830396}

// 109415 — Perpetual contract trading paused (non-crypto symbols include next trading session)
{"code": 109415, "msg": "NCSKAVGX2USD-USDT is currently paused for trading. Next trading session: 2026-12-16 14:30:00 UTC (1797431400000) to 2026-12-16 21:00:00 UTC (1797454800000). Check active symbols via /openApi/swap/v2/quote/contracts or trading hours via /openApi/swap/v1/quote/tradingSchedule.", "data": {}}

// 101204 — Insufficient available margin
{"code": 101204, "msg": "Insufficient margin", "data": {}}

// 109429 — Continuous-error circuit breaker (zombie-request protection: same error repeated over a window with zero successes)
{"code": 109429, "msg": "over 10 error code:109425 requests within 900000 ms for this api, please verify and fix it ,can retry after time: 1797414833501", "data": {}}
```

---

## Futures Error Codes

Errors related to USDT-M and Coin-M perpetual futures (swap and cswap endpoints).

| Code | Description |
|------|-------------|
| `100466` | Account information has changed (e.g., concurrent position or margin update). Refresh account and position state and retry. |
| `100501` | Coin-M trading system is temporarily busy (retryable). Retry with backoff after reconciling write status. |
| `101201` | The current position is too large for the requested leverage. Reduce position size before adjusting. |
| `101202` | Order value is below the contract minimum. Increase the order value; query contract info for the minimum. |
| `101204` | Insufficient margin to place the order. Add margin, lower leverage, or reduce order size. |
| `101205` | No position exists to close. Query positions first to confirm a position exists. |
| `101206` | Account available balance is insufficient. Add funds and retry. |
| `101208` | Insufficient market liquidity to fill the order. Reduce order size or place a LIMIT order. |
| `101209` | The maximum position value for the current leverage has been reached. Lower leverage or reduce order size. |
| `101210` | Account belongs to a restricted region or account status is abnormal. Verify account status or contact support. |
| `101211` | Order price exceeds the allowed range (too high or too low). Adjust the price to within the allowed range. |
| `101212` | Available balance is insufficient for this order. Reduce order amount or add funds. |
| `101214` | Funding fee settlement is in progress. Retry in a few seconds. |
| `101215` | Post Only order was cancelled because it would have been filled immediately. Adjust the price or use a different order type. |
| `101219` | Account assets are being processed and temporarily unavailable. Please retry later. |
| `101222` | Current leverage risk is too high. Lower leverage and retry. |
| `101243` | The number of your TP/SL orders has exceeded the limit. Cancel unneeded TP/SL orders or consolidate take-profit/stop-loss settings before retrying. |
| `101253` | Insufficient margin (including adjustable margin). Add funds or reduce order notional. |
| `101290` | A Reduce Only order can only decrease an existing position. Ensure the order does not exceed the current position size. |
| `101400` | Order parameter validation failed. Possible reasons: order amount or quantity below minimum; TP/SL price does not match position direction; duplicate clientOrderId; trading pair suspended. |
| `101412` | Account information has changed. Please refresh and try again. |
| `101413` | Currently in non-trading hours. Retry during trading hours. |
| `101414` | Leverage exceeds limit or unsupported position/margin mode — may exceed maximum for the trading pair, be restricted during certain periods, or the current mode (e.g., Separate Cross / cross multi-position mode, or one-way mode on non-crypto contracts) is not supported for OpenAPI orders. If `msg` states `"cross multi position mode not support current order source"`, close/cancel existing positions and orders on the symbol and switch to `CROSSED`, `ISOLATED`, or `SEPARATE_ISOLATED` via `POST /openApi/swap/v2/trade/marginType` or the BingX App/Web (`positionId` is required when closing in `SEPARATE_ISOLATED` mode). |
| `101415` | This trading pair is suspended from opening positions or trading. Check announcements for resumption. |
| `101419` | Pending orders reached the upper limit. Cancel some pending orders first. |
| `101425` | The target order does not exist (commonly already filled or canceled when amending/operating). Query open/historical orders to confirm final state. |
| `101428` | The Guaranteed Stop Loss feature is currently unavailable for this account or symbol. Place a standard Stop Loss order instead. |
| `101429` | This order exceeds the current position limit. Reduce order size or check the position limit. |
| `101434` | Trial Fund accounts cannot hold both long and short positions. Close existing position first. |
| `101460` | For long positions, the order price must be higher than the estimated liquidation price. |
| `101461` | For short positions, the order price must be lower than the estimated liquidation price. |
| `101479` | The position is not in Isolated Margin Mode. Switch to Isolated Margin Mode first. |
| `101481` | The clientOrderId has already been used. Use a unique clientOrderId for each new order. |
| `101483` | Advanced identity verification (KYC) is required to use this feature. |
| `101484` | Account belongs to a restricted region or advanced identity verification is required. |
| `101485` | The closing order size is below the minimum. Increase the closing size. |
| `101487` | Account has not activated or signed the required trading agreement / feature permission. |
| `101500` | Futures account or trading system is temporarily busy (retryable). Retry with exponential backoff; for write operations, query order status by orderId/clientOrderId before retrying. |
| `101505` | Futures order service is temporarily busy (retryable). Retry with backoff and query by clientOrderId first before resubmitting to avoid duplicate orders. |
| `102201` | Order was canceled because filling it may result in negative account assets. Add margin or reduce order size. |
| `102202` | Market or close order triggered the matching-engine slippage price protection limit. Split the order size or use a LIMIT order. |
| `103200` | Price / quotation service temporarily unavailable. Retryable with backoff (query order status first for writes). |
| `104103` | Cannot switch position mode while positions or pending orders exist. Close all positions and cancel all orders first. |
| `104108` | One-way position mode does not support separate isolated margin mode. Switch to Hedge mode first. |
| `104411` | Insufficient available balance in Coin-M perpetual futures account. Add margin in the settlement asset and retry. |
| `104414` | This feature is not available for copy trading lead traders. Use a non-lead-trader account. |
| `104418` | Insufficient margin in Coin-M perpetual futures account. Add margin in the settlement asset or reduce order size and retry. |
| `104423` | Coin-M Stop Loss trigger price violates directional validation (e.g., for short positions, SL trigger price must be higher than Mark Price). Adjust trigger price and retry. |
| `104424` | Currently in non-trading hours. Retry during trading hours. |
| `104426` | Order exceeds the current leverage-tier position limit for this Coin-M contract. Reduce leverage or adjust the order amount and retry. |
| `104427` | The Coin-M trading pair is currently unavailable for trading (may be unlisted, delisted, or suspended). Query active contracts via /openApi/cswap/v1/market/contracts. |
| `104435` | Coin-M order does not exist (may already be filled/canceled or invalid orderId/clientOrderId). Verify the order identifier. |
| `104500` | Futures backend system is temporarily busy (retryable). Retry with exponential backoff; for write endpoints, query order status by orderId/clientOrderId before retrying. |
| `106500` | Downstream RPC or backend service call failed. Retryable with backoff; for writes, reconcile order status first. |
| `106551` | Internal history/query service temporarily unavailable. Retryable with backoff. |
| `109201` | The same order number was submitted more than once in a short period. Use a unique clientOrderId. |
| `109400` | Invalid request parameters or order cancellation rate limit reached. Common reasons: symbol format error (must end with -USDT or -USDC); missing required parameters (symbol / timestamp / side / type, etc.); parameter value out of allowed range (limit, interval, positionSide, etc.); invalid or skewed timestamp; query time range exceeds limit (e.g. 7 days or 90 days); position mode mismatch (e.g. PositionSide must be BOTH in one-way mode); or 1-hour order cancellation rate limit triggered (10-minute buy/open restriction; see `https://bingx.com/en/support/articles/39958644800537`). |
| `109403` | Request blocked by account risk control. Please contact customer service. |
| `109415` | The trading pair is currently paused for trading (commonly TradFi/non-crypto contracts outside market hours). For scheduled contracts, `msg` includes the next trading session window (`Next trading session: <UTC start/end & ms timestamps>`). Check active symbols via /openApi/swap/v2/quote/contracts or trading hours via /openApi/swap/v1/quote/tradingSchedule. |
| `109417` | This trading pair is in pre-launch status and not yet open. Check the contract list for opening time. |
| `109418` | The contract symbol is currently offline. Check active symbols via /openApi/swap/v2/quote/contracts. |
| `109419` | This symbol is not supported via Open API. Verify supported contracts via /openApi/swap/v2/quote/contracts. |
| `109420` | No position exists for the specified symbol. Query position information first. |
| `109421` | Order lookup failed or its current state is unsupported by the query. Inspect `msg`: Swap `openOrder` also rejects non-`PENDING` records, even when an active conditional order appears in `openOrders`. This code alone does not prove a fill, cancellation, or loss of protection. |
| `109425` | The trading pair does not exist or is not supported. Call /openApi/swap/v2/quote/contracts to verify. |
| `109429` | Continuous-error circuit breaker (zombie-request protection, per-endpoint isolated). Triggered only when the same endpoint repeatedly returns the same error code over a time window with zero successful requests in between; **only the failing API endpoint is circuit-broken while all other APIs remain completely unaffected**. Fix the underlying error code shown in `msg` and wait until `can retry after time` (ms) before retrying. |
| `109430` | The account has pending TWAP orders. Wait for or cancel existing TWAP orders first. |
| `109500` | Internal server error (retryable). For state-changing writes (place/cancel order), query order status by `clientOrderId` / `orderId` before retrying to avoid duplicate execution. |
| `109501` | Downstream network or query service temporarily unavailable (retryable). Retry with backoff; for write operations, reconcile order status first. |
| `109701` | Network request exception. Check your network connection and retry. |
| `109702` | Internal downstream network or service timeout. Retryable with backoff; reconcile write status before retrying. |
| `110200` | Conditional/trigger order service is temporarily unavailable (retryable). Retry later after checking existing open orders to avoid duplicates. |
| `110203` | Available amount for closing is insufficient. Reduce closing quantity or wait for pending orders to fill. |
| `110206` | TP/SL order count has reached the limit. Cancel open orders that are no longer needed before submitting new orders, subject to user confirmation. For USDT-M only, check `maxNumOrder` in [Trading Rules](../swap-market/api-reference.md#13-trading-rules); do not apply the USDT-M limit to Coin-M. |
| `110280` | This trading pair is suspended from opening positions. Check announcements for resumption. |
| `110284` | The Guaranteed Stop Loss feature is not available for this trading pair or account. |
| `110287` | The maximum position value for the current leverage has been reached. Lower leverage or reduce order size. |
| `110400` | The submitted order parameters do not meet the requirements. Verify price, quantity, etc. |
| `110401` | Stop-loss price validation failed (e.g., SL Price must be lower than Trigger Price or violates directional constraints). Verify position direction, trigger price, and order price before retrying. |
| `110402` | Order price is invalid — must be greater than the minimum price. Adjust the order price. |
| `110406` | A Stop Loss order already exists for this position. Cancel the existing one first. |
| `110407` | A Take Profit order already exists for this position. Cancel the existing one first. |
| `110411` | For long positions, the Stop Loss price should be lower than the current price. |
| `110412` | For short positions, the Stop Loss price should be greater than the current price. |
| `110413` | For long positions, the Take Profit price should be greater than the current price. |
| `110414` | For short positions, the Take Profit price should be lower than the current price. |
| `110415` | The trailing stop callback rate is below the minimum. Increase the callback rate. |
| `110416` | The trailing callback rate (priceRate) for a TRAILING_STOP_MARKET or TRAILING_TP_SL order exceeds the maximum allowed limit for this contract. Reduce priceRate and retry. |
| `110418` | The trailing stop distance exceeds the maximum. Decrease the trailing distance. |
| `110419` | For short trailing stops, the activation price must be greater than the Last/Mark Price. |
| `110420` | For long trailing stops, the activation price must be lower than the Last/Mark Price. |
| `110422` | The order size is below the minimum per-order requirement. Increase the order size. |
| `110424` | Order size exceeds available balance. Reduce order size or add funds. |
| `110425` | Order size does not meet the contract precision or step size requirement. |
| `110426` | The submitted order parameters do not meet the requirements. Verify and retry. |
| `110427` | The SL limit price is below the allowed minimum. Increase the SL limit price. |
| `110428` | The SL limit price is above the allowed maximum. Decrease the SL limit price. |
| `110500` | Order system busy. Please retry later. |
| `112414` | The total position amount has reached the platform limit. Reduce existing positions first. |
| `112605` | This trading pair is not supported in your region due to compliance restrictions. Choose another supported trading pair. |
| `118420` | TWAP order does not exist (may already be completed, canceled, or invalid). Query TWAP open or historical orders to confirm order status. |
| `118500` | Futures trading or strategy query service is temporarily busy (retryable). Retry with exponential backoff; for write operations, reconcile order status before retrying. |
| `124402` | Leverage adjustment is restricted for this symbol during the current period (e.g., max leverage cap such as 5x during specific market-hour windows). Lower the target leverage or retry during regular trading hours. |
| `124405` | Leverage above 100x is currently unavailable due to low liquidity. Lower the leverage multiplier and retry. |

---

## Spot Error Codes

Errors returned by spot market data and trading endpoints.

| Code | Description |
|------|-------------|
| `100202` | Account balance is insufficient. Add funds and retry. |
| `100204` | Requested data not found. Common reasons: symbol does not exist or is misspelled; no kline or trade data in the queried time range; query time span is too wide. |
| `100400` | Request parameter error, resource not found, or order cancellation rate limit reached. Common reasons: missing required parameter (e.g. timestamp); invalid symbol format (should be like BTC-USDT); invalid interval value; order does not exist; `clientOrderId` exceeded the 2-hour Spot query window; or 1-hour order cancellation rate limit triggered (10-minute buy restriction; see `https://bingx.com/en/support/articles/39958644800537`). |
| `100404` | Order does not exist. The order may have been filled or cancelled. |
| `100405` | HTTP method not allowed (for example, calling a Spot write endpoint such as order placement or cancellation with GET instead of POST). Use the HTTP method specified in the API documentation. |
| `100410` | Too many erroneous requests in a short period, triggering rate limit. Fix parameters and retry. |
| `100421` | Request rejected. Common reasons: LIMIT pending orders reached max (1000); trading pair not available for API orders. |
| `100440` | Order price deviates too much from market price, triggering price protection. Adjust the price. |
| `100441` | Account is abnormal or advanced identity verification is required. Complete KYC or contact support. |
| `100490` | Spot trading pair is offline. Check status via /openApi/spot/v1/common/symbols. |
| `100500` | System busy or query failed. Please retry later. |
| `101402` | This account does not support trading of this pair. Verify account permissions and pair status. |

---

## Account / Wallet / Agent Error Codes

Errors returned by account management, wallet deposit/withdrawal, sub-account, and agent endpoints.

| Code | Description |
|------|-------------|
| `100202` | Insufficient assets. Add funds and retry. |
| `100208` | Asset transfer is currently in progress. Do not resubmit blindly; check account balance or transfer history later to confirm completion. |
| `100400` | Invalid request parameters. Common reasons: amount must be greater than 0; main account does not exist; missing required parameter (e.g. uid). |
| `100401` | The account is currently unavailable (the account may be inactive, restricted, or inaccessible). Verify account status before retrying. |
| `100403` | The current account is not the main account. This endpoint is restricted to main accounts only. |
| `100414` | The withdrawal address is not in your address book whitelist. Add and verify the address in your BingX address book first. |
| `100424` | The specified UID does not exist or has been removed. Verify the UID and retry. |
| `100437` | Coin does not exist or deposit address query failed. Verify the coin name. |
| `100450` | The current account information is incorrect (e.g. invalid sub-account UID). |
| `100453` | The target user is neither your direct nor indirect referee. Verify the invitation relationship before querying agent commission data. |
| `100500` | System busy. Please retry later. |
| `900900` | Agent or account query failed or is temporarily unavailable. Verify the UID parameter and retry later. |

---

## Per-Endpoint Common Error Codes

Commonly observed error codes per endpoint (synced with online docs; 194 endpoints mapped, business error codes listed first). General common codes (`100001`, `100004`, `100410`, `100412`, `100413`, `100419`, `100500`, and `100421` on non-Spot endpoints) plus standard HTTP status codes (`400`, `401`, `403`, `404`, `418`, `429`, `500`, `504`) apply as **Common Error Codes (General & HTTP)** across all REST endpoints.

| Method | Endpoint | Common Error Codes |
|--------|----------|--------------------|
| `GET` | `/openApi/swap/v3/quote/klines` | `109415`, `109429`, `109418`, `109425`, `109400`, `109500`, `109701`, `100503`, `100400`, `109419`, `100410` |
| `GET` | `/openApi/swap/v2/quote/openInterest` | `109415`, `109429`, `109418`, `109425`, `109400`, `100410` |
| `GET` | `/openApi/spot/v1/market/depth` | `100204`, `100400`, `100410` |
| `GET` | `/openApi/swap/v2/quote/premiumIndex` | `109429`, `109415`, `109418`, `109425`, `109400`, `100503`, `100400`, `100410` |
| `GET` | `/openApi/swap/v2/quote/depth` | `109429`, `109415`, `109418`, `109425`, `109400`, `100400`, `100410` |
| `GET` | `/openApi/spot/v1/ticker/24hr` | `100204`, `100400`, `100410` |
| `POST` | `/openApi/swap/v2/trade/order` | `109421`, `101205`, `109400`, `101204`, `109429`, `101253`, `101487`, `101400`, `109425`, `109403`, `101212`, `110406`, `109420`, `110206`, `110424` |
| `GET` | `/openApi/swap/v2/trade/order` | `109421`, `101205`, `109400`, `101204`, `109429`, `101253`, `101487`, `101400`, `109425`, `109403`, `101212`, `110406`, `109420`, `110206`, `110424` |
| `DELETE` | `/openApi/swap/v2/trade/order` | `109421`, `101205`, `109400`, `101204`, `109429`, `101253`, `101487`, `101400`, `109425`, `109403`, `101212`, `110406`, `109420`, `110206`, `110424` |
| `GET` | `/openApi/spot/v1/market/trades` | `100204`, `100400`, `100410` |
| `GET` | `/openApi/swap/v2/quote/ticker` | `109425`, `109429`, `109415`, `109418`, `109400`, `100400`, `100503`, `100404`, `100410` |
| `GET` | `/openApi/swap/v2/user/positions` | `100421`, `109400`, `109425`, `109429`, `109500`, `100503`, `100413`, `100410`, `100419`, `100001`, `100412` |
| `GET` | `/openApi/swap/v2/quote/fundingRate` | `109415`, `109429`, `109418`, `109425`, `109400`, `109702`, `109419`, `100400`, `100410` |
| `GET` | `/openApi/spot/v1/trade/query` | `100404`, `100400`, `100421`, `100410`, `100413`, `100001` |
| `GET` | `/openApi/spot/v2/market/kline` | `100204`, `100400`, `100410` |
| `GET` | `/openApi/api/v3/asset/transfer` | `100400`, `100410`, `100413`, `100419`, `100500`, `100001` |
| `GET` | `/openApi/swap/v2/quote/bookTicker` | `109429`, `109425`, `109418`, `109415`, `109400`, `100410` |
| `GET` | `/openApi/swap/v2/quote/trades` | `109415`, `109429`, `109418`, `109425`, `109400`, `100410` |
| `POST` | `/openApi/spot/v1/trade/cancel` | `100400`, `100405`, `100421`, `100410`, `100500`, `100001`, `100413`, `100419`, `100412` |
| `POST` | `/openApi/spot/v1/trade/order` | `100202`, `100400`, `100421`, `100441`, `100490`, `100405`, `100440`, `101402`, `100410`, `100004`, `100413`, `100419`, `100001`, `100412`, `100500` |
| `GET` | `/openApi/spot/v1/account/balance` | `100421`, `100419`, `100413`, `100410`, `100001`, `100412` |
| `GET` | `/openApi/spot/v1/ticker/bookTicker` | `100204`, `100400` |
| `GET` | `/openApi/swap/v2/trade/leverage` | `109415`, `109400`, `109418`, `109429`, `100421`, `109425`, `101201`, `101253`, `109500`, `100503`, `109419`, `100413`, `100410`, `100419`, `100500` |
| `POST` | `/openApi/swap/v2/trade/leverage` | `109415`, `109400`, `109418`, `109429`, `100421`, `109425`, `101201`, `101253`, `109500`, `100503`, `109419`, `100413`, `100410`, `100419`, `100500` |
| `GET` | `/openApi/swap/v2/trade/allOrders` | `109400`, `109425`, `109429`, `109500`, `100421`, `109501`, `100410`, `100413`, `100001`, `100412`, `100419` |
| `GET` | `/openApi/wallets/v1/capital/config/getall` | `100421`, `100413`, `100419`, `100001`, `100410`, `100412` |
| `GET` | `/openApi/spot/v1/trade/myTrades` | `100421`, `100400`, `100410`, `100413`, `100419`, `100500`, `100001` |
| `GET` | `/openApi/swap/v2/trade/allFillOrders` | `109400`, `109429`, `109425`, `109500`, `109702`, `100421`, `100503`, `100410`, `100413`, `100419`, `100001` |
| `GET` | `/openApi/spot/v1/trade/openOrders` | `100421`, `100400`, `100419`, `100413`, `100410`, `100001` |
| `GET` | `/openApi/swap/v2/user/income` | `109400`, `109500`, `100421`, `109425`, `100410`, `100413`, `100419`, `100001` |
| `GET` | `/openApi/swap/v3/user/balance` | `109400`, `100421`, `109500`, `109429`, `100503`, `100413`, `100419`, `100001`, `100410`, `100412` |
| `GET` | `/openApi/swap/v2/trade/openOrders` | `109400`, `100421`, `109500`, `109425`, `109429`, `100503`, `100410`, `100413`, `100419`, `100001` |
| `POST` | `/openApi/spot/v1/trade/batchOrders` | `100421`, `100202`, `100441`, `100400`, `100410`, `100413` |
| `GET` | `/openApi/swap/v2/trade/marginType` | `109415`, `109418`, `109425`, `109400`, `100421`, `104103`, `109429`, `101253`, `109500`, `100413`, `100410`, `100419`, `100001`, `100004`, `100500` |
| `POST` | `/openApi/swap/v2/trade/marginType` | `109415`, `109418`, `109425`, `109400`, `100421`, `104103`, `109429`, `101253`, `109500`, `100413`, `100410`, `100419`, `100001`, `100004`, `100500` |
| `GET` | `/openApi/market/his/v1/kline` | `100204`, `100400`, `100503`, `100410` |
| `GET` | `/openApi/swap/v2/trade/positionHistory` | `109400`, `109429`, `109425`, `109500`, `100421`, `100413`, `100001`, `100410` |
| `POST` | `/openApi/swap/v1/positionSide/dual` | `104103`, `109400`, `100421`, `104108`, `100001`, `100413`, `100419`, `100410`, `100004` |
| `GET` | `/openApi/swap/v1/positionSide/dual` | `109400`, `100421`, `109500`, `104108`, `100001`, `100413`, `100419`, `100410`, `100004` |
| `GET` | `/openApi/swap/v1/maintMarginRatio` | `109415`, `109429`, `109418`, `109400`, `100421`, `109425`, `100410`, `100419`, `100413` |
| `GET` | `/openApi/swap/v1/trade/positionHistory` | `109400`, `109500`, `109425`, `109429`, `100421`, `109501`, `100413`, `100419`, `100410`, `100001` |
| `GET` | `/openApi/swap/v2/trade/forceOrders` | `109400`, `109702`, `109500`, `100421`, `100413`, `100410` |
| `GET` | `/openApi/spot/v2/market/depth` | `100204`, `100400` |
| `POST` | `/openApi/swap/v2/trade/positionMargin` | `101479`, `101253`, `109400`, `100410`, `100413` |
| `GET` | `/openApi/spot/v1/user/commissionRate` | `100400`, `100421`, `100410`, `100419`, `100413`, `100001` |
| `GET` | `/openApi/contract/v1/allOrders` | `100413`, `100419` |
| `GET` | `/openApi/swap/v1/ticker/price` | `109429`, `109425`, `109415`, `109418`, `100503`, `109400`, `100410` |
| `GET` | `/openApi/swap/v1/market/markPriceKlines` | `109429`, `109415`, `109418`, `109425`, `109701`, `109500`, `109400`, `100503`, `100410` |
| `GET` | `/openApi/spot/v2/quote/ticker` | `100204`, `100400` |
| `GET` | `/openApi/swap/v2/user/commissionRate` | `109400`, `100421`, `100410`, `100419`, `100413`, `100001` |
| `GET` | `/openApi/swap/v2/quote/contracts` | `109418`, `109415`, `109425`, `109429`, `100503`, `109400`, `100400` |
| `GET` | `/openApi/contract/v1/balance` | `100413`, `100419` |
| `GET` | `/openApi/v1/account/apiPermissions` | `100421`, `100413`, `100419`, `100410`, `100001`, `100412` |
| `GET` | `/openApi/api/v3/capital/deposit/hisrec` | `100421`, `100419`, `100413`, `100410`, `100001` |
| `GET` | `/openApi/swap/v2/trade/fillHistory` | `109429`, `109400`, `109500`, `109702`, `109425`, `100421`, `100413`, `100419`, `100410`, `100001` |
| `POST` | `/openApi/spot/v1/trade/cancelOrders` | `100400`, `100421`, `100410`, `100413` |
| `GET` | `/openApi/spot/v2/ticker/price` | `100204` |
| `GET` | `/openApi/swap/v1/market/historicalTrades` | `109400`, `109429`, `109425`, `109415`, `109418` |
| `GET` | `/openApi/api/v3/asset/transferRecord` | `100400`, `100410`, `100413`, `100001`, `100419`, `100500` |
| `GET` | `/openApi/wallets/v1/capital/deposit/address` | `100437`, `100403`, `100400`, `100421`, `100410`, `100419`, `100413` |
| `GET` | `/openApi/api/v3/capital/withdraw/history` | `100421`, `100419`, `100413`, `100410` |
| `GET` | `/openApi/swap/v1/trade/fullOrder` | `109400`, `109429`, `109500`, `109501`, `100419`, `100413`, `100001` |
| `GET` | `/openApi/swap/v1/liquidation/levels` | `109500`, `109400`, `109425`, `100410`, `100413`, `100419` |
| `GET` | `/openApi/fund/v1/account/balance` | `100421`, `100410`, `100419`, `100413`, `100001`, `100500` |
| `GET` | `/openApi/swap/v1/tradingRules` | `109400`, `109429`, `100410` |
| `GET` | `/openApi/swap/v1/liquidation/heatmap` | `109500`, `109400`, `100410`, `100413` |
| `GET` | `/openApi/spot/v2/quote/klines` | `100204`, `100400`, `100410` |
| `POST` | `/openApi/swap/v2/trade/batchOrders` | `110206`, `101419`, `109403`, `101429`, `101204`, `109400`, `101215`, `109201`, `101400`, `100400`, `110413`, `110414`, `109500`, `101214`, `100404` |
| `DELETE` | `/openApi/swap/v2/trade/batchOrders` | `110206`, `101419`, `109403`, `101429`, `101204`, `109400`, `101215`, `109201`, `101400`, `100400`, `110413`, `110414`, `109500`, `101214`, `100404` |
| `GET` | `/openApi/swap/v1/liquidation/statistics` | `109500`, `109400`, `100421`, `100413`, `100410`, `100419`, `100001` |
| `POST` | `/openApi/swap/v1/trade/autoAddMargin` | `101202`, `101479`, `109400`, `100413` |
| `POST` | `/openApi/swap/v1/trade/assetMode` | `109500`, `100419`, `100413` |
| `GET` | `/openApi/swap/v1/trade/assetMode` | `109500`, `100419`, `100413` |
| `GET` | `/openApi/spot/v1/trade/historyOrders` | `100421`, `100400`, `100419`, `100413`, `100410`, `100500`, `100001` |
| `GET` | `/openApi/agent/v1/account/inviteRelationCheck` | `100450`, `100400`, `900900`, `100421`, `100410`, `100419`, `100001`, `100413` |
| `GET` | `/openApi/agent/v2/reward/commissionDataList` | `100400`, `100453`, `100410`, `100413` |
| `DELETE` | `/openApi/swap/v2/trade/allOpenOrders` | `100400`, `109400`, `109425`, `100404`, `100004`, `100410`, `100001`, `100413`, `100419` |
| `GET` | `/openApi/cswap/v1/user/positions` | `104414`, `100421`, `100410`, `100413`, `100419`, `100500` |
| `GET` | `/openApi/account/v1/allAccountBalance` | `100421`, `100400`, `100413`, `100419`, `100500`, `100412` |
| `GET` | `/openApi/v1/account/apiRestrictions` | `100001`, `100413`, `100419` |
| `GET` | `/openApi/cswap/v1/trade/leverage` | `104414`, `100410`, `100413` |
| `POST` | `/openApi/cswap/v1/trade/leverage` | `104414`, `100410`, `100413` |
| `GET` | `/openApi/cswap/v1/trade/openOrders` | `104414`, `100410`, `100413` |
| `GET` | `/openApi/cswap/v1/user/balance` | `104414`, `100413`, `100410`, `100001`, `100419`, `100500` |
| `GET` | `/openApi/cswap/v1/trade/orderHistory` | `104414`, `100413`, `100410`, `100419`, `100001` |
| `GET` | `/openApi/cswap/v1/trade/orderDetail` | `104435`, `104414`, `104500`, `100413` |
| `GET` | `/openApi/contract/v1/allPosition` | `100421`, `100413`, `100419` |
| `GET` | `/openApi/spot/v2/quote/historicalKlines` | `100204`, `100400`, `100503`, `100410` |
| `POST` | `/openApi/swap/v1/trade/closePosition` | `109400`, `109403`, `101208`, `102202`, `102201`, `100404`, `101205`, `100413` |
| `GET` | `/openApi/swap/v1/openInterest/history` | `109500`, `109400`, `100421`, `100413`, `100410`, `100001`, `100412` |
| `GET` | `/openApi/account/v1/uid` | `100421`, `100424`, `100419`, `100413`, `100001` |
| `GET` | `/openApi/wallets/v1/capital/innerTransfer/records` | `100403`, `100400`, `100413`, `100001`, `100410` |
| `GET` | `/openApi/swap/v1/longShortRatio/history` | `109500`, `109400`, `100421`, `100413`, `100410`, `100419` |
| `GET` | `/openApi/market/his/v1/trade` | `100204`, `100503`, `100400` |
| `POST` | `/openApi/copyTrading/v1/spot/trader/sellOrder` | `100400`, `100410`, `100413` |
| `GET` | `/openApi/subAccount/v1/list` | `100400`, `100413` |
| `GET` | `/openApi/subAccount/v1/assets` | `100421`, `100400`, `100410`, `100419`, `100413` |
| `POST` | `/openApi/cswap/v1/trade/positionMargin` | `104411`, `100413` |
| `POST` | `/openApi/api/asset/v1/transfer` | `100400`, `100004`, `100413` |
| `POST` | `/openApi/wallets/v1/capital/subAccountInnerTransfer/apply` | `100400`, `100437`, `100413`, `100004` |
| `GET` | `/openApi/agent/v1/account/inviteAccountList` | `100421`, `100400`, `100419`, `100413` |
| `GET` | `/openApi/swap/v1/quote/tradingSchedule` | `109419`, `109425`, `100410` |
| `GET` | `/openApi/spot/v2/quote/trades` | `100204`, `100400` |
| `GET` | `/openApi/copyTrading/v1/PFutures/traderDetail` | `100400`, `100413` |
| `GET` | `/openApi/content/v1/announcement` | `109400`, `100410` |
| `GET` | `/openApi/cswap/v1/user/commissionRate` | `100410`, `100413` |
| `POST` | `/openApi/wallets/v1/capital/withdraw/apply` | `100437`, `100400`, `100414`, `100202`, `100404`, `101201`, `100413`, `100004`, `100410`, `100001` |
| `POST` | `/openApi/spot/v1/trade/cancelOpenOrders` | `100421`, `100400`, `100410`, `100413`, `100001` |
| `GET` | `/openApi/wallets/v1/capital/deposit/subHisrec` | `100419`, `100413` |
| `POST` | `/openApi/cswap/v1/trade/order` | `101206`, `101212`, `104411`, `104418`, `104423`, `104414`, `100466`, `100413`, `100500` |
| `GET` | `/openApi/swap/v1/positionMargin/history` | `109400`, `100413` |
| `GET` | `/openApi/spot/v2/quote/price` | `100204` |
| `POST` | `/openApi/account/transfer/v1/subAccount/transferAsset` | `100202`, `100400`, `100453`, `100413`, `100004`, `100001` |
| `GET` | `/openApi/agent/v1/asset/partnerData` | `100400`, `100410`, `100413` |
| `GET` | `/openApi/agent/v1/asset/depositDetailList` | `100400`, `100413` |
| `POST` | `/openApi/swap/v2/trade/closeAllPositions` | `109403`, `109415`, `100400`, `100404`, `100413` |
| `GET` | `/openApi/copyTrading/v1/PFutures/profitHistorySummarys` | `100400`, `100413` |
| `POST` | `/openApi/swap/v1/trade/cancelReplace` | `109400`, `100410`, `100413` |
| `POST` | `/openApi/spot/v1/trade/order/cancelReplace` | `100400`, `100202`, `100441`, `100421`, `100500`, `100413` |
| `GET` | `/openApi/spot/v2/quote/bookTicker` | `100204` |
| `GET` | `/openApi/cswap/v1/market/openInterest` | `100500` |
| `GET` | `/openApi/spot/v2/quote/depth` | `100204`, `100400` |
| `GET` | `/openApi/spot/v1/common/symbols` | `100400` |
| `GET` | `/openApi/swap/v2/trade/openOrder` | `109421`, `109400`, `100001`, `100413` |
| `POST` | `/openApi/swap/v2/trade/order/test` | `109400`, `100400`, `100404`, `100001`, `100004`, `100413`, `100410`, `100419` |
| `POST` | `/openApi/spot/v1/oco/order` | `100400`, `100202`, `100413` |
| `POST` | `/openApi/swap/v1/trade/amend` | `109421`, `109400`, `101425`, `100413` |
| `GET` | `/openApi/account/transfer/v1/subAccount/asset/transferHistory` | `100421`, `100400`, `100413` |
| `GET` | `/openApi/api/asset/v1/transfer/supportCoins` | `100400`, `100001`, `100419`, `100413` |
| `GET` | `/openApi/spot/v2/quote/historicalTrades` | `100204`, `100400` |
| `GET` | `/openApi/copyTrading/v1/PFutures/profitDetail` | `100400`, `100413` |
| `GET` | `/openApi/swap/v1/twap/openOrders` | `109400`, `100410`, `100413` |
| `GET` | `/openApi/account/v1/apiKey/query` | `100400`, `100401`, `100421`, `100413`, `100001`, `100419` |
| `POST` | `/openApi/swap/v2/trade/getVst` | `109500`, `109429`, `100404`, `100400`, `100413` |
| `GET` | `/openApi/agent/v1/commissionDataList/referralCode` | `100400`, `100413` |
| `GET` | `/openApi/swap/v1/trade/multiAssetsRules` | `109400` |
| `GET` | `/openApi/spot/v1/oco/openOrderList` | `100400` |
| `GET` | `/openApi/copyTrading/v1/swap/trace/currentTrack` | `100400` |
| `GET` | `/openApi/swap/v2/server/time` | `100400`, `100410` |
| `GET` | `/openApi/wallets/v1/capital/subAccount/deposit/address` | `100400`, `100410`, `100413` |
| `POST` | `/openApi/wallets/v1/capital/innerTransfer/apply` | `100400`, `100413`, `100004` |
| `POST` | `/openApi/subAccount/v1/create` | `100400`, `100413`, `100004` |
| `POST` | `/openApi/account/transfer/v1/subAccount/transferAsset/supportCoins` | `100400`, `100413`, `100004`, `100001` |
| `GET` | `/openApi/swap/v1/quote/chartSymbols` | `109400`, `100413` |
| `POST` | `/openApi/subAccount/v1/apiKey/create` | `100400`, `100413`, `100004` |
| `POST` | `/openApi/cswap/v2/trade/order` | `100413` |
| `GET` | `/openApi/agent/v1/reward/third/commissionDataList` | `100400`, `100413` |
| `DELETE` | `/openApi/cswap/v1/trade/cancelOrder` | `100400`, `100413` |
| `GET` | `/openApi/agent/v1/account/superiorCheck` | `100400`, `100001`, `100413` |
| `POST` | `/openApi/subAccount/v1/apiKey/edit` | `100400`, `100004`, `100413` |
| `POST` | `/openApi/swap/v2/trade/cancelAllAfter` | `109400`, `100400`, `100404`, `100413` |
| `GET` | `/openApi/cswap/v1/market/ticker` | `100400` |
| `GET` | `/openApi/agent/v1/reward/channelCommissionList` | `100400`, `100413` |
| `POST` | `/openApi/account/v1/innerTransfer/authorizeSubAccount` | `100413`, `100004` |
| `POST` | `/openApi/subAccount/v1/updateStatus` | `100413`, `100004` |
| `GET` | `/openApi/subAccount/v1/allAccountBalance` | `100413` |
| `GET` | `/openApi/copyTrading/v1/spot/traderDetail` | `100413` |
| `GET` | `/openApi/swap/v1/user/marginAssets` | `100413` |
| `POST` | `/openApi/wallets/v1/capital/deposit/createSubAddress` | `100400`, `100413`, `100004` |
| `POST` | `/openApi/wealth/v1/product/dual-currency/invest-asset-list` | `100400`, `100413` |
| `GET` | `/openApi/cswap/v1/trade/allFillOrders` | `104414`, `104435`, `100413` |
| `GET` | `/openApi/cswap/v1/trade/marginType` | `100413`, `100004` |
| `POST` | `/openApi/cswap/v1/trade/marginType` | `100413`, `100004` |
| `GET` | `/openApi/swap/v1/twap/historyOrders` | `109400`, `100413` |
| `POST` | `/openApi/copyTrading/v1/PFutures/setCommission` | `100400`, `100413`, `100001` |
| `GET` | `/openApi/wallets/v1/capital/subAccount/innerTransfer/records` | `100403`, `100413` |
| `GET` | `/openApi/wealth/v1/product/dual-currency/order-records` | `100400` |
| `POST` | `/openApi/copyTrading/v1/swap/trace/closeTrackOrder` | `100400` |
| `GET` | `/openApi/copyTrading/v1/PFutures/tradingPairs` | `100413` |
| `GET` | `/openApi/swap/v2/user/income/export` | `100413` |
| `POST` | `/openApi/wealth/v1/product/dual-currency/order` | `100400`, `100413` |
| `POST` | `/openApi/swap/v1/twap/order` | `100413` |
| `GET` | `/openApi/spot/v1/oco/orderList` | `100413` |
| `POST` | `/openApi/subAccount/v1/apiKey/del` | `100413` |
| `POST` | `/openApi/spot/v1/oco/cancel` | `100400`, `100413` |
| `POST` | `/openApi/cswap/v1/trade/closeAllPositions` | `100413` |
| `POST` | `/openApi/copyTrading/v1/swap/trace/setTPSL` | `100400`, `100413` |
| `GET` | `/openApi/wealth/v1/product/dual-currency/position` | `100400`, `100413` |
| `GET` | `/openApi/cswap/v1/trade/forceOrders` | `100413` |
| `GET` | `/openApi/swap/v1/user/positionShareTemplates` | `100413` |
| `GET` | `/openApi/copyTrading/v1/spot/profitDetail` | `100413` |
| `POST` | `/openApi/social/v1/swap/signal` | `100413` |
| `GET` | `/openApi/wealth/v1/product/dual-currency/pre-order` | `100413` |
| `DELETE` | `/openApi/cswap/v1/trade/allOpenOrders` | `100400` |
| `GET` | `/openApi/wallets/v1/capital/deposit/riskRecords` | `100413` |
| `POST` | `/openApi/swap/v1/trade/batchCancelReplace` | `100413` |
| `POST` | `/openApi/swap/v1/twap/cancelOrder` | `100413` |
| `POST` | `/openApi/swap/v1/trade/reverse` | `100413` |
| `GET` | `/openApi/swap/v1/user/positionShareData` | `100413` |
| `GET` | `/openApi/swap/v1/user/positionShareImage` | `100413` |
| `POST` | `/openApi/spot/v1/trade/cancelAllAfter` | `100413` |
| `GET` | `/openApi/copyTrading/v1/spot/profitHistorySummarys` | `100413` |
| `GET` | `/openApi/copyTrading/v1/spot/historyOrder` | `100413` |
| `GET` | `/openApi/activity/v1/getPublicActivityList` | `100400` |
