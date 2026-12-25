# BingX Spot Trade — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Common parameters** (apply to all endpoints below):

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| timestamp | int64 | Yes | Request timestamp in milliseconds |
| recvWindow | int64 | No | Request validity window in ms, max 5000 |

---

## Place Order

### POST /openApi/spot/v1/trade/order — Place Order

Rate limit: 10/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, format `BASE-QUOTE`, e.g. `BTC-USDT` |
| side | string | Yes | Side: `BUY` / `SELL` |
| type | string | Yes | Order type: `MARKET` / `LIMIT` / `TAKE_STOP_LIMIT` / `TAKE_STOP_MARKET` / `TRIGGER_LIMIT` / `TRIGGER_MARKET` |
| quantity | float64 | No | Original quantity, e.g., 0.1BTC |
| quoteOrderQty | float64 | No | Quote order quantity (e.g. `100` USDT). If both `quantity` and `quoteOrderQty` are provided, `quantity` takes precedence |
| price | float64 | No | Price, e.g., 10000USDT |
| stopPrice | string | Conditional | Trigger price; required for `TAKE_STOP_LIMIT`, `TAKE_STOP_MARKET`, `TRIGGER_LIMIT`, `TRIGGER_MARKET` types |
| timeInForce | string | No | Time in force: `GTC` / `IOC` / `FOK` / `PostOnly`; required for `LIMIT`, default `GTC` |
| newClientOrderId | string | No | Custom order ID (1–40 chars: letters, digits, `_`). Must be unique across active orders |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Trading pair |
| orderId | long | System order ID |
| transactTime | long | Transaction timestamp (milliseconds) |
| price | string | Order price |
| origQty | string | Order quantity |
| executedQty | string | Filled quantity |
| cummulativeQuoteQty | string | Cumulative filled amount (quote asset) |
| status | string | Order status |
| type | string | Order type |
| side | string | Side |
| clientOrderId | string | Custom order ID |

---

### POST /openApi/spot/v1/trade/batchOrders — Batch Place Orders (up to 5)

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| data | array | Yes | Array of order objects |
| sync | bool | No | `false` (default): parallel placement (all orders must share the same symbol/side/type); `true`: sequential placement |

Each order object fields: `symbol`, `side`, `type`, `quantity`, `quoteOrderQty`, `price`, `stopPrice`, `timeInForce`, `newClientOrderId`.

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orders | array | Order result list; each entry has the same structure as the Place Order response |

---

## Cancel Order

### POST /openApi/spot/v1/trade/cancel — Cancel Single Order

Rate limit: 5/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair |
| orderId | long | No | Order ID (provide either `orderId` or `clientOrderId`) |
| clientOrderId | string | No | Custom order ID (1–40 chars). Provide either `orderId` or `clientOrderId`. **Only supported within 2 hours of order creation**; use `orderId` to cancel orders older than 2 hours |
| cancelRestrictions | string | No | Restrict cancellation by status: `NEW` / `PENDING` / `PARTIALLY_FILLED` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Trading pair |
| orderId | long | System order ID |
| price | string | Order price |
| origQty | string | Order quantity |
| executedQty | string | Filled quantity |
| cummulativeQuoteQty | string | Cumulative filled amount |
| status | string | Order status (after cancellation: `CANCELED`) |
| type | string | Order type |
| side | string | Side |
| clientOrderId | string | Custom order ID |

> **Compatibility Note:** When the target order does not exist (already filled or cancelled), the server may return error code `100400` in addition to `100404`; inspect `msg` and reconcile order state via the Query Single Order endpoint below.

---

### POST /openApi/spot/v1/trade/cancelOrders — Batch Cancel Orders

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair |
| orderIds | string | Yes | Order Ids: for example:orderIds=id1,id2,id3 |
| clientOrderIds | string | No | Custom order IDs, for example: clientOrderIds=id1,id2,id3 |
| process | int | No | `0` (default) or `1`. When `process=1`, valid `orderIds` are cancelled partially and invalid ones are returned in `fails` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orders | array | Cancel result list; each entry has the same structure as the Cancel Single Order response |

---

### POST /openApi/spot/v1/trade/cancelOpenOrders — Cancel All Open Orders for a Trading Pair

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | No | Trading pair; if omitted, cancels all open orders across all pairs |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orders | array | List of cancelled orders; each entry has the same structure as the Cancel Single Order response |

---

### POST /openApi/spot/v1/trade/cancelAllAfter — Cancel All After (Kill Switch)

Rate limit: 1/s per UID.

Automatically cancels all open orders after a specified timeout. Prevents residual positions after program errors by continuously sending heartbeat requests to reset the countdown.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| type | string | Yes | Request type: ACTIVATE-Activate, CLOSE-Close |
| timeOut | long | Yes | Timeout duration (seconds); required when `type=ACTIVATE`; range 10–120 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| triggerTime | long | Timestamp (ms) when auto-cancel will trigger; `0` when closed |

---

### POST /openApi/spot/v1/trade/order/cancelReplace — Cancel and Replace Order

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | The trading pair, for example: BTC-USDT, please use uppercase letters |
| cancelOrderId | long | No | The ID of the order to be canceled |
| cancelRestrictions | string | No | Restrict cancellation by status: `NEW` / `PENDING` / `PARTIALLY_FILLED` |
| side | string | Yes | New order side: `BUY` / `SELL` |
| type | string | Yes | MARKET/LIMIT/TAKE_STOP_LIMIT/TAKE_STOP_MARKET/TRIGGER_LIMIT/TRIGGER_MARKET |
| quantity | float64 | No | New order quantity |
| quoteOrderQty | float64 | No | New order amount (MARKET BUY) |
| price | float64 | No | New order price |
| stopPrice | string | Conditional | Trigger price; required for `TAKE_STOP_LIMIT`, `TAKE_STOP_MARKET`, `TRIGGER_LIMIT`, `TRIGGER_MARKET` order types |
| newClientOrderId | string | No | Custom order ID for the new order (1–40 chars: letters, digits, `_`) |
| cancelClientOrderId | string | No | User-defined client order ID of the order to cancel (1–40 chars). **Only supported within 2 hours of order creation**; pass `cancelOrderId` for orders older than 2 hours |
| cancelReplaceMode | string | Yes | `STOP_ON_FAILURE` (abort new order if cancel fails) or `ALLOW_FAILURE` (place new order even if cancel fails) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| cancelResult | string | Cancel result: `SUCCESS` / `FAILURE` |
| newOrderResult | string | New order result: `SUCCESS` / `FAILURE` |
| cancelResponse | object | Cancel response; same structure as Cancel Single Order response |
| newOrderResponse | object | New order response; same structure as Place Order response |

---

## Query Orders

### GET /openApi/spot/v1/trade/query — Query Single Order

Rate limit: 10/s per UID.

> **Important (`clientOrderId` 2-Hour Window):** Querying by `clientOrderId` is only supported within **2 hours** of order creation. Requests using `clientOrderId` after 2 hours fail with error code **`100400`** (`Query by clientOrderId is only supported within 2 hours of order creation; please query by orderId instead.`). Always persist the system-generated `orderId` returned on order placement and query by `orderId` (or the order history endpoint `/openApi/spot/v1/trade/historyOrders`) beyond 2 hours.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair |
| orderId | long | No | System order ID (provide either `orderId` or `clientOrderId`; required instead of `clientOrderId` for orders older than 2 hours) |
| clientOrderId | string | No | Custom order ID (1–40 chars). Provide either `orderId` or `clientOrderId`. **Only supported within 2 hours of order creation** (returns `100400` beyond 2 hours; use `orderId` after 2 hours) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Trading pair |
| orderId | long | System order ID |
| price | string | Order price |
| origQty | string | Order quantity |
| executedQty | string | Filled quantity |
| cummulativeQuoteQty | string | Cumulative filled amount |
| status | string | Order status: `PENDING` / `NEW` / `PARTIALLY_FILLED` / `FILLED` / `CANCELED` / `FAILED` |
| type | string | Order type |
| side | string | Side |
| time | long | Order placement time (milliseconds) |
| updateTime | long | Last update time (milliseconds) |
| origQuoteOrderQty | string | Original order amount (quote asset) |
| fee | string | Fee amount |
| feeAsset | string | Fee asset |
| clientOrderId | string | Custom order ID |
| stopPrice | string | Trigger price |

---

### GET /openApi/spot/v1/trade/openOrders — Query Current Open Orders

Rate limit: 10/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | No | Trading pair; if omitted, returns all open orders across all pairs |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orders | array | Open order list (ascending by `orderId`); each entry has the same structure as the Query Single Order response |

---

### GET /openApi/spot/v1/trade/historyOrders — Query Order History

Rate limit: 10/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | No | Trading pair |
| orderId | long | No | If orderId is set, orders >= orderId. Otherwise, the most recent orders will be returned. |
| startTime | long | No | Start timestamp (milliseconds) |
| endTime | long | No | End timestamp, Unit: ms |
| pageIndex | int | No | Page number, starting from 1; default 1 |
| pageSize | int | No | Page size, must >0,Max 100,If not specified, it defaults to 100. Restriction: pageIndex * pageSize <= 10,000. |
| status | string | No | status: FILLED (fully filled) CANCELED: (canceled) FAILED: (failed) |
| type | string | No | order type: MARKET/LIMIT/TAKE_STOP_LIMIT/TAKE_STOP_MARKET/TRIGGER_LIMIT/TRIGGER_MARKET |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orders | array | Historical order list (descending by `updateTime`, latest first); each entry has the same structure as the Query Single Order response |
| total | int | Total record count |

---

### GET /openApi/spot/v1/trade/myTrades — Query Trade Fills

Rate limit: 5/s per UID.

> **Retention & Default Window:** Supports querying trade fills within the **past 7 days** only. If `startTime` / `endTime` are omitted or invalid, data from the **past 24 hours** is returned by default.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, e.g. BTC-USDT, please use uppercase letters |
| orderId | long | No | Filter by order ID |
| startTime | long | No | Start timestamp (milliseconds) |
| endTime | long | No | End timestamp (milliseconds) |
| fromId | long | No | Starting trade ID. By default, the latest trade will be retrieved |
| limit | int | No | Number of results; default 500, max 1000 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| fills | array | Trade fill list |
| fills[].symbol | string | Trading pair |
| fills[].id | long | Fill ID |
| fills[].orderId | long | Order ID |
| fills[].price | string | Fill price |
| fills[].qty | string | Fill quantity |
| fills[].quoteQty | string | Fill amount (quote asset) |
| fills[].commission | string | Fee amount |
| fills[].commissionAsset | string | Fee asset |
| fills[].time | long | Fill time (milliseconds) |
| fills[].isBuyer | bool | Whether the user is the buyer |
| fills[].isMaker | bool | Whether the order is a maker order |

---

### GET /openApi/spot/v1/user/commissionRate — Query Commission Rate

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, e.g. BTC-USDT, please use uppercase letters |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| symbol | string | Trading pair |
| makerCommissionRate | string | Maker commission rate (e.g. `0.001` = 0.1%) |
| takerCommissionRate | string | Taker commission rate |

---

## OCO Orders

OCO (One-Cancels-the-Other) places a limit order and a stop-limit order simultaneously; when one is filled or triggered, the other is automatically cancelled.

### POST /openApi/spot/v1/oco/order — Create OCO Order

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, e.g., BTC-USDT, please use uppercase letters |
| side | string | Yes | Side: `BUY` / `SELL` |
| quantity | float64 | Yes | Order quantity (base asset) |
| limitPrice | float64 | Yes | Limit order execution price |
| triggerPrice | float64 | Yes | Stop-limit order trigger price |
| orderPrice | float64 | Yes | Stop-limit order execution price after trigger |
| listClientOrderId | string | No | Custom unique ID for the entire Order List, only supports numeric strings, e.g., "123456" |
| aboveClientOrderId | string | No | Custom order ID for the above order |
| belowClientOrderId | string | No | Custom order ID for the below order |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orderListId | long | OCO group ID |
| contingencyType | string | Contingency type (`OCO`) |
| listStatusType | string | OCO group status |
| listOrderStatus | string | OCO group order status |
| transactionTime | long | Creation time (milliseconds) |
| symbol | string | Trading pair |
| orders | array | Order pair; each entry contains `symbol`, `orderId`, `clientOrderId` |
| orderReports | array | Detailed order info; each entry has the same structure as the Place Order response |

---

### POST /openApi/spot/v1/oco/cancel — Cancel OCO Order

Rate limit: 2/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| orderId | string | No | The order ID of the limit order or the stop-limit order. Either orderId or clientOrderId must be provided. |
| clientOrderId | string | No | The User-defined order ID of the limit order or the stop-limit order |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orderListId | long | OCO group ID |
| contingencyType | string | Contingency type |
| listStatusType | string | OCO group status |
| listOrderStatus | string | Order status (`ALL_DONE`) |
| transactionTime | long | Cancellation time (milliseconds) |
| symbol | string | Trading pair |
| orders | array | Order pair list |
| orderReports | array | Detailed cancellation info |

---

### GET /openApi/spot/v1/oco/orderList — Query OCO Order Details

Rate limit: 5/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| orderListId | string | No | OCO group ID; at least one of `orderListId` or `listClientOrderId` required |
| clientOrderId | string | No | Custom order ID |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| orderListId | long | OCO group ID |
| contingencyType | string | Contingency type |
| listStatusType | string | List status |
| listOrderStatus | string | Order status |
| listClientOrderId | string | OCO group custom ID |
| transactionTime | long | Creation time (milliseconds) |
| symbol | string | Trading pair |
| orders | array | Order pair list, containing `orderId`, `clientOrderId` |

---

### GET /openApi/spot/v1/oco/openOrderList — Query All Open OCO Orders

Rate limit: 5/s per UID (IP rate limit group 2).

- **Response structure & empty-list contract**: When open OCO orders exist, `data` is returned **directly as a JSON array** of OCO order objects (no outer pagination wrapper or `total` field); each OCO group consists of child leg orders (`ocoLimit` / `ocoTps`) linked by `orderListId`. When there are **no open OCO orders** (or `pageIndex` exceeds available pages), `data` is returned as an **empty JSON object `{}`** (`{"code": 0, "msg": "", "data": {}}`) rather than `[]`. Clients should handle both array and empty object `{}` during deserialization and treat `data: {}` as zero open OCO orders.
- **Pagination & default sort order**: Results are sorted in descending order (newest first). Increment `pageIndex` (`1, 2, ...`) until fewer than `pageSize` items are returned or `data` is `{}`.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| pageIndex | int64 | Yes | Page number (1-based; values `< 1` default to `1`) |
| pageSize | int64 | Yes | Items per page (default `100`, max `100`; values `< 1` default to `100`) |
| recvWindow | int64 | No | Request validity window in milliseconds |
| timestamp | int64 | Yes | Request timestamp in milliseconds |

**Response `data` (JSON array of open OCO order objects, or `{}` when empty):**

| Field | Type | Description |
|-------|------|-------------|
| transactionTime | int64 | Order creation/update timestamp (ms) |
| orderId | string | System-generated unique order ID |
| clientOrderId | string | User-defined client order ID |
| symbol | string | Trading pair (e.g., `BTC-USDT`) |
| orderType | string | OCO leg order type: `ocoLimit` (OCO limit order), `ocoTps` (OCO stop-limit / TP-SL order) |
| side | string | Order side: `BUY`, `SELL` |
| triggerPrice | float64 | Trigger price for conditional leg (`0` for limit leg) |
| price | float64 | Limit order price |
| quantity | float64 | Order quantity in base asset |
| orderListId | string | OCO order group ID linking the two legs |
| status | string | Order status: `NEW`, `PENDING`, `PARTIALLY_FILLED`, `FILLED`, `CANCELED`, `FAILED` |

**Response Example (open OCO orders present):**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "transactionTime": 1735689600000,
      "orderId": "1800000000000000001",
      "clientOrderId": "demo-oco-leg-1",
      "symbol": "BTC-USDT",
      "orderType": "ocoTps",
      "side": "BUY",
      "triggerPrice": 87000,
      "price": 88000,
      "quantity": 0.001,
      "orderListId": "1800000000000000000",
      "status": "NEW"
    },
    {
      "transactionTime": 1735689600000,
      "orderId": "1800000000000000002",
      "clientOrderId": "demo-oco-leg-2",
      "symbol": "BTC-USDT",
      "orderType": "ocoLimit",
      "side": "BUY",
      "triggerPrice": 0,
      "price": 48000,
      "quantity": 0.001,
      "orderListId": "1800000000000000000",
      "status": "PENDING"
    }
  ]
}
```

**Response Example (no open OCO orders):**

```json
{
  "code": 0,
  "msg": "",
  "data": {}
}
```

---

### GET /openApi/spot/v1/oco/historyOrderList — Query Historical OCO Orders

Rate limit: 5/s per UID.

**Request Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| startTime | long | No | Start timestamp (milliseconds) |
| endTime | long | No | End timestamp (milliseconds) |
| pageIndex | int | Yes | Page number, starting from 1; default 1 |
| pageSize | int | Yes | Items per page; default 100, max 1000 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| ocoOrders | array | Historical OCO order list; each entry has the same structure as the Query OCO Order Details response |
| total | int | Total record count |

---

## Common Error Codes

Common error codes applicable to all endpoints:

| Code | Description |
|------|-------------|
| `100001` | Request signature verification failed. Verify the signature algorithm, parameter order, and API secret. |
| `100004` | The API key does not have the required trading permission. Enable it in the API Key management page. |
| `100410` | Request rate limit exceeded. Reduce request frequency and retry after the cooldown period. |
| `100412` | Request is missing the signature parameter. Include a valid signature in your request. |
| `100413` | API Key is incorrect or missing. Ensure `X-BX-APIKEY` is set in the HTTP request header. |
| `100419` | The request IP is not in the API Key IP whitelist. Check IP whitelist settings. |
| `100500` | System busy or query failed. Please retry later. |

Spot-specific error codes:

| Code | Description |
|------|-------------|
| `100202` | Account balance is insufficient. Add funds and retry. |
| `100204` | Requested data not found — symbol does not exist, no data in queried time range, or time span too wide. |
| `100400` | Request parameter error or resource not found — missing required parameter, invalid symbol format, invalid interval, or order does not exist. |
| `100404` | Order does not exist. The order may have been filled or cancelled. |
| `100421` | Request rejected — LIMIT pending orders reached max (1000) or trading pair not available for API orders. |
| `100440` | Order price deviates too much from market price, triggering price protection. Adjust the price. |
| `100441` | Account is abnormal or advanced identity verification is required. Complete KYC or contact support. |
| `100490` | Spot trading pair is offline. Check status via /openApi/spot/v1/common/symbols. |
| `101402` | This account does not support trading of this pair. Verify account permissions and pair status. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
