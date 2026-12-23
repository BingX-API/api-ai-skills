# BingX API Broker — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Common HTTP headers for broker-attributed requests:**

| Header | Required | Description |
|--------|----------|-------------|
| `X-BX-APIKEY` | Yes | Trading user's API Key (for order placement) or Broker's Main Account API Key (for commission queries) |
| `X-SOURCE-KEY` | Yes (for attribution) | Approved Broker `sourceKey` (`[A-Za-z0-9_-]+`). Echoed back in the HTTP response header when attribution succeeds |

**Common query parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |
| `recvWindow` | int64 | No | Request validity window in ms (`1`–`5000`, default `5000`) |

---

## 1. Place USDT-M Perpetual Order (With Broker Attribution)

### Endpoint

`POST /openApi/swap/v2/trade/order`

Rate limit: 10/s per UID.

Places a USDT-M perpetual futures order on behalf of an authorized user. Attach your approved `sourceKey` in the `X-SOURCE-KEY` HTTP request header together with the user's `X-BX-APIKEY`. When the response echoes the same `X-SOURCE-KEY` header, broker fee attribution is active.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `side` | string | Yes | Order direction: `BUY` or `SELL` |
| `positionSide` | string | Yes | Position side: `BOTH` (one-way mode), `LONG` or `SHORT` (hedge mode) |
| `type` | string | Yes | Order type: `MARKET`, `LIMIT`, `STOP_MARKET`, `STOP`, `TAKE_PROFIT_MARKET`, `TAKE_PROFIT`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |
| `quantity` | float | No | Order quantity in contract coin units |
| `quoteOrderQty` | float | No | Quote order quantity in USDT (ignored if `quantity` is also provided) |
| `price` | float | No | Limit price (required for `LIMIT`, `STOP`, `TAKE_PROFIT`) |
| `stopPrice` | float | No | Trigger price (required for stop and take-profit order types) |
| `timeInForce` | string | No | `GTC`, `IOC`, `FOK`, `PostOnly` (default `GTC` for `LIMIT`) |
| `clientOrderId` | string | No | Custom order ID, 1–40 chars (`MARKET` and `LIMIT` only) |
| `reduceOnly` | string | No | `true` or `false` (one-way mode only; do not send in hedge mode) |

> For the complete parameter list (including `stopLoss`, `takeProfit`, `workingType`, `stopGuaranteed`, and `closePosition`), see [`skills/swap-trade/api-reference.md`](../swap-trade/api-reference.md).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `order.orderId` | int64 | Numeric order ID (may exceed JS `Number.MAX_SAFE_INTEGER`) |
| `order.orderID` | string | String order ID (use this in JS/TS to prevent precision loss) |
| `order.symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `order.side` | string | Order side (`BUY` or `SELL`) |
| `order.positionSide` | string | Position side (`BOTH`, `LONG`, `SHORT`) |
| `order.type` | string | Order type |
| `order.origQty` | string | Order quantity |
| `order.price` | string | Order price |
| `order.status` | string | Order status: `NEW`, `PENDING`, `FILLED`, `PARTIALLYFILLED`, `CANCELLED`, `FAILED` |
| `order.clientOrderId` | string | Custom order ID if supplied |

**Response header verification:**

- Confirm the HTTP response header `X-SOURCE-KEY` matches the `sourceKey` sent in the request header.

---

## 2. Query API Transaction Commission (Non-Invitation / Other Users)

### Endpoint

`GET /openApi/agent/v1/reward/third/commissionDataList`

Rate limit: 20/s per UID.

Returns daily API trading commission records for users who did **not** register via the broker's direct referral link ("other users", 10% public tier subject to final approved rate). Requires the Broker's **Main Account API Key**. Supports historical data from `2023-12-01` onward.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `commissionBizType` | int | Yes | Commission business type: `81` = perpetual contract API commission; `82` = spot trading API commission |
| `startTime` | int64 | Yes | Start timestamp in milliseconds (`Long`); supports data after `2023-12-01` |
| `endTime` | int64 | Yes | End timestamp in milliseconds (`Long`); maximum query window is 30 days |
| `pageIndex` | int | Yes | Page number (`> 0`) |
| `pageSize` | int | Yes | Page size (`1`–`100`) |
| `uid` | int64 | No | Optional filter by a specific trading user UID |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of API transaction commission records (see fields below) |
| `total` | int | Total number of matching records |

**Record fields inside `data.list`:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | Trading user UID (non-invitation relationship) |
| `commissionTime` | long | Commission settlement date timestamp |
| `tradeVolume` | string | API order trading volume converted to USDT |
| `commissionVolume` | string | Rebate commission amount in USDT |
| `commissionBizType` | int | `81` = perpetual contract; `82` = spot |

> **Empty Result Contract:** When no records match, `data` may be `null` instead of `{ "list": [], "total": 0 }`. Handle `data == null` defensively.

---

## 3. Query Daily Commission Details (Directly Referred Users)

### Endpoint

`GET /openApi/agent/v2/reward/commissionDataList`

Rate limit: 20/s per UID.

Returns daily commission records per directly referred user across spot, perpetual swap, standard futures, copy trading, and MT5 (up to 50% public tier subject to final approved rate). Requires the Broker's **Main Account API Key**. Supports a sliding 365-day retention window with up to 30 days per query.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `startTime` | int64 | Yes | Start timestamp in milliseconds (`Long`); max 30-day window within the last 365 days |
| `endTime` | int64 | Yes | End timestamp in milliseconds (`Long`); max 30-day window |
| `pageIndex` | int | Yes | Page number (`> 0`) |
| `pageSize` | int | Yes | Page size (`1`–`100`) |
| `uid` | int64 | No | Optional filter by a specific invited user UID |
| `invitationCode` | string | No | Optional filter by invitation code |
| `businessType` | string | No | Optional business line filter: `perpetualFutures`, `standardFutures`, `spot`, `copyTradePro`, `mt5` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of daily commission records (see fields below) |
| `total` | int | Total number of matching records |
| `currentAgentUid` | long | Current broker/agent UID |

**Record fields inside `data.list`:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | Invited user UID |
| `commissionTime` | long | Commission settlement date timestamp |
| `tradingVolume` | string | Total trading volume across all business lines in USDT |
| `commissionVolume` | string | Total commission rebate amount in USDT |
| `spotTradingVolume` | string | Spot trading volume converted to USDT |
| `swapTradingVolume` | string | Perpetual contract trading volume converted to USDT |
| `stdTradingVolume` | string | Standard contract trading volume converted to USDT |
| `extCopyTradingVolume` | string | Copy trading volume converted to USDT |
| `mt5TradingVolume` | string | MT5 trading volume converted to USDT |
| `spotCommissionVolume` | string | Spot commission rebate amount in USDT |
| `swapCommissionVolume` | string | Perpetual contract commission rebate amount in USDT |
| `stdCommissionVolume` | string | Standard contract commission rebate amount in USDT |
| `extCopyCommissionVolume` | string | Copy trading commission rebate amount in USDT |
| `mt5CommissionVolume` | string | MT5 commission rebate amount in USDT |

---

## Official Public Portals & Fast API Domains

| Resource | URL | Purpose |
|----------|-----|---------|
| **API Management** | https://bingx.com/en-us/account/api/ | Users create API Keys and grant trading permissions |
| **Partner Center** | https://hi.bingx.com/login | Approved brokers view daily rebates under **Data Details → Broker** |
| **Open API Docs (Broker Tab)** | https://developers.bingx.com/api-docs/en?view=broker (Chinese: https://developers.bingx.com/api-docs/zh-TW?view=broker) | Read program rules, Fast API overview (`#fast-api`), submit API Broker application, check review status, and view onboarding guide |
| **Fast API OAuth Authorization Page** | https://bingx.com/broker/oauth | Approved API Brokers redirect users here for OAuth 2.0 login and consent |
| **Fast API OAuth Token & Credential Host** | https://plat-oauth.bingx.com | Exchange authorization `code` for `access_token` and query user Open API credentials (`open-api-info`); requires approved `client_id` / `client_secret` and registered static egress IP whitelist (no `0.0.0.0/0` or `::/0`) |
| **Open API Docs (Full Route Index)** | [`references/docs-routes.md`](../references/docs-routes.md) | Look up exact `developers.bingx.com` page URLs for any guide or endpoint |
