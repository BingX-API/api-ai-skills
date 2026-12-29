# BingX Perpetual Swap Trade — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Common parameters** (apply to all endpoints below):

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| timestamp | int64 | Yes | Request timestamp in milliseconds |
| recvWindow | int64 | No | Request validity window in ms, max 5000 |

---

## I. Place Orders

### 1. Place Order

`POST /openApi/swap/v2/trade/order`

Rate limit: 10/s per UID.

> **Pre-Order Trading Rules Checklist:** Before placing orders, query the contract specs endpoint (`/openApi/swap/v2/quote/contracts` — precision, `tradeMinQuantity`, `tradeMinUSDT`, status), the trading rules endpoint (`/openApi/swap/v1/tradingRules` — `minSizeCoin`, `minSizeUsd`, `maxNumOrder`, price protection bounds, `marketRatio`), and the leverage endpoint (`/openApi/swap/v2/trade/leverage` — `maxLongLeverage`/`maxShortLeverage`, `maxPositionLongVal`/`maxPositionShortVal`, `availableLongVal`/`availableShortVal`) to avoid limit rejections (`101400`, `101487`, `101209`, `101429`, `112414`).
>
> **Supported Margin Modes:** Open API order placement and closing support `CROSSED`, `ISOLATED`, and `SEPARATE_ISOLATED` (`positionId` required when closing), and do not currently support Separate Cross (Cross Multi-Position) mode. If orders fail with `101414` (`"cross multi position mode not support current order source"`), close/cancel active positions and pending orders on the symbol and switch to `CROSSED`, `ISOLATED`, or `SEPARATE_ISOLATED` via the Switch Margin Mode endpoint (`/openApi/swap/v2/trade/marginType`) or the BingX App/Web.

**Open order count (USDT-M):** The current limit is 200 orders, including `STOP_MARKET` and `TAKE_PROFIT_MARKET`. Query the corresponding contract's `maxNumOrder` (string) in [Trading Rules](../swap-market/api-reference.md#13-trading-rules) for the current limit. This is an order count, not the asset amount in `quantity`, and must not be interpreted as "20 TP/SL settings".

Do not assume a separate allowance of 200 for each side, position, or TP/SL order type. This API rule does not establish that frontend TP/SL setting limits have changed, and must not be applied to Coin-M contracts.

On `110206`, stop resubmitting the rejected order. Ask the user which open orders are no longer needed; obtain the required cancellation confirmation before cancelling them, then submit a new order only when authorized. Do not automatically remove protective TP/SL orders to free capacity.

**One-way reduce-only orders:** For the Place Order endpoint above, use `positionSide=BOTH` with `reduceOnly=true` to reduce, never increase, a position. When a contract is restricted from opening positions (`status=25`), this reduce-only closing order is not rejected with `109415` solely because of that status. Opening orders remain restricted. Other trading validations still apply; execution is not guaranteed. This exception does not imply that closing is allowed during every market closure or trading suspension, and must not be extrapolated to other endpoint versions. Do not send `reduceOnly` in Hedge Mode.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `side` | string | Yes | buying and selling direction SELL, BUY |
| `positionSide` | string | Yes | Position direction: `BOTH` in one-way mode; `LONG` or `SHORT` in hedge (dual-position) mode |
| `type` | string | Yes | Order type: `MARKET`, `LIMIT`, `STOP_MARKET`, `STOP`, `TAKE_PROFIT_MARKET`, `TAKE_PROFIT`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |
| `quantity` | float | No | Order quantity in contract coin units. Mandatory for `STOP_MARKET` and `TAKE_PROFIT_MARKET` even when `closePosition=true`. |
| `quoteOrderQty` | float | No | Quote order quantity (e.g. `100` USDT). If both `quantity` and `quoteOrderQty` are provided, `quantity` takes precedence |
| `price` | float | No | Price, represents the trailing stop distance in TRAILING_STOP_MARKET and TRAILING_TP_SL |
| `stopPrice` | float | No | Trigger price (required for `STOP_MARKET`, `STOP`, `TAKE_PROFIT_MARKET`, `TAKE_PROFIT`) |
| `timeInForce` | string | No | Time in force: `GTC`, `IOC`, `FOK`, `PostOnly`; required for `LIMIT`, default `GTC` |
| `clientOrderId` | string | No | Custom order ID, 1–40 characters, converted to lowercase by the system; must be unique per order; **supported for `MARKET` and `LIMIT` only** |
| `workingType` | string | No | Trigger price source: `MARK_PRICE` (mark price, **default**), `CONTRACT_PRICE` (last trade price), or `INDEX_PRICE` (index price); must be `CONTRACT_PRICE` when `stopGuaranteed=true` or `cutfee` |
| `stopGuaranteed` | string | No | true: Enables the guaranteed stop-loss and take-profit feature; false: Disables the feature; cutfee: Enable the guaranteed stop loss function and enable the VIP guaranteed stop loss fee reduction function. When stopGuaranteed is true or cutfee, the quantity field does not take effect. The guaranteed stop-loss feature is not enabled by default. Supported order types include: STOP_MARKET / TAKE_PROFIT_MARKET / STOP / TAKE_PROFIT / TRIGGER_LIMIT / TRIGGER_MARKET. |
| `closePosition` | string | No | `true` closes the entire position on trigger. Supported only for `STOP_MARKET` and `TAKE_PROFIT_MARKET`; `quantity` and `stopPrice` remain mandatory. Do not combine with `reduceOnly`. |
| `reduceOnly` | string | No | `true` or `false`; defaults to `false` in One-way Mode. Use `true` with `positionSide=BOTH` to reduce, never increase, a position. Do not send this parameter in Hedge Mode. |
| `activationPrice` | float | No | Activation price (for `TRAILING_STOP_MARKET`; defaults to current market price if omitted) |
| `priceRate` | float | No | Callback rate (required for `TRAILING_STOP_MARKET` and `TRAILING_TP_SL`, e.g. `0.05` = 5%) |
| `stopLoss` | string | No | JSON-string query parameter for an attached stop-loss. Its nested `stopPrice` and optional `price` must be JSON numbers |
| `takeProfit` | string | No | JSON-string query parameter for an attached take-profit. Its nested `stopPrice` and optional `price` must be JSON numbers |
| `positionId` | int | No | Not required in regular Hedge Mode. Required only when closing a position in Separate Isolated mode. |

**stopLoss / takeProfit object structure:**

```json
{
  "type": "STOP_MARKET",       // stopLoss: "STOP_MARKET" or "STOP"
                               // takeProfit: "TAKE_PROFIT_MARKET" or "TAKE_PROFIT"
  "stopPrice": 29000,          // Trigger price (required)
  "price": 28900,              // Limit execution price (required when type is "STOP" or "TAKE_PROFIT")
  "workingType": "MARK_PRICE", // Trigger price source: "MARK_PRICE" or "CONTRACT_PRICE"
  "stopGuaranteed": "false"    // String ("true" | "false" | "cutfee"); do not send JSON bool
}
```

Build and validate this object first, then pass `JSON.stringify(object)` as the outer query parameter. For example, use `{"stopPrice":63538.3}` rather than `{"stopPrice":"63538.3"}`. If a generic request helper receives an object value, it must serialize it with `JSON.stringify` before signing and transmitting; direct string interpolation produces `[object Object]`.

After any conversion or serialization change, generate a fresh `timestamp` and recompute the signature. Never alter parameters in an already signed request.

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | int | System order ID (numeric — may lose precision in JavaScript for large values) |
| `orderID` | string | System order ID (string — use this in JavaScript/TypeScript to avoid precision loss) |
| `symbol` | string | Trading pair |
| `side` | string | Order side |
| `positionSide` | string | Position side |
| `type` | string | Order type |
| `origQty` | string | Order quantity |
| `price` | string | Order price |
| `stopPrice` | string | Trigger price |
| `workingType` | string | Trigger price source |
| `status` | string | Documented REST order states: `NEW`, `PENDING`, `FILLED`, `PARTIALLYFILLED`, `CANCELLED`, `FAILED` |
| `clientOrderId` | string | Custom order ID |

> **Important:** BingX order IDs can exceed JavaScript's `Number.MAX_SAFE_INTEGER`. Always use the string `orderID` field (capital "ID") instead of the numeric `orderId` field when working in JavaScript/TypeScript to avoid precision loss.

**REST and WebSocket status names differ:** USDT-M V2 REST `order.status` uses `PARTIALLYFILLED` and `CANCELLED`; the account stream's `ORDER_TRADE_UPDATE.o.X` uses `PARTIALLY_FILLED` and `CANCELED`. Match each interface's actual field values instead of copying the other interface's enum spelling. `EXPIRED` is documented for the WebSocket stream; it is not part of the documented REST state list above.

---

### 2. Test Place Order

`POST /openApi/swap/v2/trade/order/test`

Rate limit: 5/s per UID.

**Response data:** Same order-validation response structure as Place Order; no order is created or filled.

Parameters are identical to the Place Order endpoint. No actual trade is executed. This endpoint does not enforce every validation performed by the real `/openApi/swap/v2/trade/order` endpoint, so success here does not guarantee that a real order will pass. The real endpoint validates nested `stopLoss` and `takeProfit` field types more strictly; always validate numeric fields and serialize nested JSON exactly as required before signing the real request.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `side` | string | Yes | buying and selling direction SELL, BUY |
| `type` | string | Yes | Order type: `MARKET`, `LIMIT`, `STOP_MARKET`, `STOP`, `TAKE_PROFIT_MARKET`, `TAKE_PROFIT`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |
| `positionSide` | string | Yes | Position direction: `BOTH` in one-way mode; `LONG` or `SHORT` in hedge (dual-position) mode |
| `reduceOnly` | string | No | `true` or `false`; defaults to `false` in One-way Mode. Do not send this parameter in Hedge Mode. |
| `price` | float64 | No | Price, represents the trailing stop distance in TRAILING_STOP_MARKET and TRAILING_TP_SL |
| `quantity` | float64 | No | Order quantity in contract coin units. Mandatory for `STOP_MARKET` and `TAKE_PROFIT_MARKET` even when `closePosition=true`. |
| `stopPrice` | float64 | No | Trigger price (required for stop/take-profit types) |
| `priceRate` | float64 | No | For type: TRAILING_STOP_MARKET or TRAILING_TP_SL; Maximum: 1 |
| `stopLoss` | string | No | Support setting stop loss while placing an order. Only supports type: STOP_MARKET/STOP |
| `takeProfit` | string | No | Support setting take profit while placing an order. Only supports type: TAKE_PROFIT_MARKET/TAKE_PROFIT |
| `clientOrderId` | string | No | Custom order ID (1–40 chars, converted to lowercase by the system). Must be unique across orders |
| `timeInForce` | string | No | Time in force: `GTC`, `IOC`, `FOK`, `PostOnly` |
| `closePosition` | string | No | `true` closes the entire position on trigger. Supported only for `STOP_MARKET` and `TAKE_PROFIT_MARKET`; `quantity` and `stopPrice` remain mandatory. Do not combine with `reduceOnly`. |
| `positionId` | int64 | No | Not required in regular Hedge Mode. Required only when closing a position in Separate Isolated mode. |
| `activationPrice` | float64 | No | Used with TRAILING_STOP_MARKET or TRAILING_TP_SL orders, default as the latest price(supporting different workingType) |
| `stopGuaranteed` | string | No | true: Enables the guaranteed stop-loss and take-profit feature; false: Disables the feature; cutfee: Enable the guaranteed stop loss function and enable the VIP guaranteed stop loss fee reduction function. When stopGuaranteed is true or cutfee, the quantity field does not take effect. The guaranteed stop-loss feature is not enabled by default. Supported order types include: STOP_MARKET: Market stop-loss order / TAKE_PROFIT_MARKET: Market take-profit order / STOP: Limit stop-loss order / TAKE_PROFIT: Limit take-profit order / TRIGGER_LIMIT: Stop-limit order with trigger / TRIGGER_MARKET: Market order with trigger for stop-loss. |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `orderId` | int64 | Order ID |
| `side` | string | Order direction: `BUY` / `SELL` |
| `positionSide` | string | `BOTH`, `LONG`, or `SHORT` |
| `type` | string | Order type |
| `clientOrderId` | string | Custom order ID (if provided) |
| `workingType` | string | Trigger price type, e.g. `MARK_PRICE` |

---

### 3. Batch Place Orders

`POST /openApi/swap/v2/trade/batchOrders`

Rate limit: 5/s per UID.

> **Pre-Order Trading Rules Checklist:** Before submitting batch orders, query `/openApi/swap/v2/quote/contracts`, `/openApi/swap/v1/tradingRules`, and `/openApi/swap/v2/trade/leverage` to verify precision, minimum order size, `maxNumOrder`, price protection bounds, and leverage/position limits per symbol (avoiding `101400`, `101487`, `101209`, `101429`, `112414`).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `batchOrders` | LIST<Order> | Yes | Array of orders, up to 5; each order uses the same structure as Place Order |

> Note: `batchOrders` is a JSON array. URL-encode the parameter value when it contains `[` or `{`.

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orders` | array | List of successfully placed orders |
| `errors` | array | List of failed orders with error details |

---

## II. Cancel Orders

### 4. Cancel Single Order

`DELETE /openApi/swap/v2/trade/order`

Rate limit: 10/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `orderId` | int | No | Order ID |
| `clientOrderId` | string | No | Customized order ID for users, with a limit of characters from 1 to 40. The system will convert this field to lowercase.|

**Response `data`:** Details of the cancelled order (same fields as Place Order response).

---

### 5. Batch Cancel Orders

`DELETE /openApi/swap/v2/trade/batchOrders`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |
| `orderIdList` | LIST<int64> | No | system order number, up to 10 orders [1234567,2345678] |
| `clientOrderIdList` | LIST<string> | No | Custom order IDs, up to 10 orders (`["abc1234567","abc2345678"]`). Converted to lowercase by the system |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `success` | array | List of successfully cancelled orders |
| `failed` | array | List of failed cancellations with error details |

---

### 6. Cancel All Open Orders

`DELETE /openApi/swap/v2/trade/allOpenOrders`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair with hyphen (e.g. `BTC-USDT`). Omit to cancel open orders across all symbols |
| `type` | string | No | Order type filter: `LIMIT`, `MARKET`, `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `STOP`, `TAKE_PROFIT`, `TRIGGER_LIMIT`, `TRIGGER_MARKET`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `success` | array | List of successfully cancelled orders |
| `failed` | array | List of failed cancellations with error details |

---

### 7. Cancel All After (Kill Switch)

`POST /openApi/swap/v2/trade/cancelAllAfter`

Rate limit: 1/s per UID.

Starts or stops a countdown timer. When the timer expires, all open orders are automatically cancelled. Useful to prevent orders from lingering after a network disconnection. **Production only** (unavailable on VST demo).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `type` | string | Yes | Request type: ACTIVATE-Activate, CLOSE-Close |
| `timeOut` | int | No | Countdown duration (seconds), range 10–120; required when `type=ACTIVATE` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `triggerTime` | int | Unix timestamp (seconds) when auto-cancel will trigger; returns `0` when `CLOSE` |
| `status` | string | Operation result: `ACTIVATED`, `CLOSED`, or `FAILED` |
| `note` | string | Additional information |

---

## III. Order Queries

### 8. Query Single Open Order Status

`GET /openApi/swap/v2/trade/openOrder`

Rate limit: 5/s per UID.

This endpoint is not a universal validity check for all conditional TP/SL orders. It only returns an order accepted by its `PENDING` status check. An active conditional order shown as `NEW` in `openOrders` can therefore return `109421` here, with the message `the status of this order is not PENDING,maybe it has completed`. That response alone does not establish that protection has expired, been cancelled, triggered, or filled.

For an active TP/SL, find its full order ID in `openOrders`, query `order` for subsequent status and executed quantity, and compare the associated position with `positions`. Preserve order and position IDs as strings. If query endpoints disagree about `workingType`, `reduceOnly` or other configuration, retain the original requests and responses for investigation; do not assume one endpoint's configuration is authoritative for every order type.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair with hyphen, e.g. `BTC-USDT` |
| `orderId` | int | No | Order ID |
| `clientOrderId` | string | No | Custom order ID (1–40 chars, converted to lowercase by the system) |

**Response `data`:** Open order object with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | int | Order ID |
| `symbol` | string | Trading pair |
| `side` | string | Order side |
| `positionSide` | string | Position side |
| `type` | string | Order type |
| `origQty` | string | Order quantity |
| `executedQty` | string | Filled quantity |
| `price` | string | Order price |
| `avgPrice` | string | Average fill price |
| `status` | string | Order status; this endpoint's successful path requires `PENDING`. Use `order` for later REST states such as `NEW`, `PARTIALLYFILLED`, `FILLED`, `CANCELLED` or `FAILED`. WebSocket state spellings differ; see [REST and WebSocket status names](#1-place-order) |
| `time` | int | Order placement time (milliseconds) |
| `updateTime` | int | Last update time (milliseconds) |

---

### 9. Query Order Details

`GET /openApi/swap/v2/trade/order`

Rate limit: 30/s per UID.

Query an order by orderId or clientOrderId. Can retrieve orders in any status (including filled or cancelled).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `orderId` | int64 | No | Order ID |
| `clientOrderId` | string | No | Customized order ID for users, with a limit of characters from 1 to 40. The system will convert this field to lowercase.|

**Response `data`:** Order object with the same fields as "Query Single Open Order Status".

---

### 10. Query All Current Open Orders

`GET /openApi/swap/v2/trade/openOrders`

Rate limit: 5/s per UID.

The former IP limits for account endpoint group 3 were removed on 2025-12-16. The source field `ip-rate-limitation: "3"` identifies a group, not requests per second. This does not imply unlimited requests or exemption from other service protections.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair with hyphen (e.g. `BTC-USDT`). Omit to query all open orders under the specified `currency` (or all currencies if both are omitted) |
| `currency` | string | No | Settlement currency: `USDT` or `USDC` (`VST` for demo trading). Omit to query all settlement currencies. For USDT-only perpetual accounts, passing `currency=USDT` is recommended. |
| `type` | string | No | Order type filter: `LIMIT`, `MARKET`, `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `STOP`, `TAKE_PROFIT`, `TRIGGER_LIMIT`, `TRIGGER_MARKET`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |

**Response `data`:** Array of open order objects (unordered — sort client-side by `time` or `orderId` if needed); each object has the same fields as "Query Single Open Order Status".

---

### 11. Order History

`GET /openApi/swap/v2/trade/allOrders`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair with hyphen (e.g. `BTC-USDT`). Omit to query historical orders across all symbols |
| `currency` | string | No | Settlement currency: `USDT` or `USDC` |
| `orderId` | int | No | Only return subsequent orders, and return the latest order by default |
| `startTime` | int | No | Start time (millisecond timestamp) |
| `endTime` | int | No | End time (millisecond timestamp) |
| `limit` | int | No | Number of results, default `500`, max `1000` |

> **Note:** When both `startTime` and `endTime` are omitted, defaults to historical orders from the **past 7 days** (`endTime = now`, `startTime = endTime - 7 days`). The maximum single query range is **7 days**; a range longer than 7 days returns error `109400` (`the query range is more than seven days`).

**Response `data`:** Array of historical orders (ascending by `orderId`); each object has the same fields as "Query Single Open Order Status".

---

### 12. Liquidation / Force Close Order Query

`GET /openApi/swap/v2/trade/forceOrders`

Rate limit: 10/s per UID.

Query forced liquidation orders triggered by liquidation (LIQUIDATION) or auto-deleveraging (ADL).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |
| `currency` | string | No | Settlement currency: `USDT` or `USDC` |
| `autoCloseType` | string | No | `LIQUIDATION` or `ADL` |
| `startTime` | int | No | Start time (millisecond timestamp) |
| `endTime` | int | No | End time (millisecond timestamp) |
| `limit` | int | No | The number of returned result sets The default value is 50, the maximum value is 100 |

**Response `data`:** Array of forced liquidation orders (unordered — sort client-side by `time` or `orderId` if needed; omitting `startTime` and `endTime` defaults to the last 7 days); same fields as "Order History".

---

### 13. Trade Fill History

`GET /openApi/swap/v2/trade/allFillOrders`

Rate limit: 5/s per UID.

Query historical filled orders for the account (retention: **past 30 days**).

- **Historical Retention & Out-of-Range Behavior:** Supports querying filled order records from up to the **past 30 days**. Records older than 30 days cannot be retrieved through this endpoint (archive fills locally for longer retention). Querying timestamps older than 30 days does not return an error (`code: 0`) and returns only records within the available retention window (or an empty array `[]` if the entire range is older than 30 days).
- **Time Window Rules:** Range semantics are `startTs < filledTime <= endTs`. If both `startTs` and `endTs` are omitted, or only `startTs` is provided without `endTs`, an empty array `[]` is returned. If only `endTs` is provided, available records within the past 30 days satisfying `filledTime <= endTs` are returned. Even when filtering by `orderId`, pass `startTs` and `endTs` (at least `endTs`), otherwise `[]` is returned. If `endTs > 0` and `startTs > endTs`, error `109400` is returned. For high-volume accounts, querying in smaller chunks (e.g. `<= 7` days per call) is recommended.
- **Default Sort:** Ascending by fill time (`filledTime`).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT` or `BTC-USDC`; omit to query all symbols under `currency` |
| `tradingUnit` | string | Yes | Trading unit: `COIN` (base asset such as BTC/ETH) or `CONT` (number of contracts) |
| `startTs` | int | No | Start timestamp in milliseconds (exclusive: `startTs < filledTime <= endTs`, retention up to past 30 days; recommended together with `endTs`, omitting when `endTs` is passed returns up to 30 days `<= endTs`) |
| `endTs` | int | Yes | End timestamp in milliseconds (inclusive: `startTs < filledTime <= endTs`, must be `>= startTs` else `109400`; omitting returns `[]`) |
| `orderId` | int | No | If `orderId` is provided, only filled orders for that `orderId` within the time range are returned (must still provide `endTs` / time range) |
| `currency` | string | No | Settlement currency: `USDT` (default) or `USDC` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `fill_orders` | array | Array of filled order objects (ascending by fill time; fields include `filledTm`, `filledTime`, `symbol`, `orderId`, `clientOrderId`, `side`, `positionSide`, `type`, `volume`, `price`, `amount`, `commission`, `currency`, `liquidatedPrice`, `liquidatedMarginRatio`, `triggerOrderId`) |

---

## IV. Position Management

### 14. Close All Positions

`POST /openApi/swap/v2/trade/closeAllPositions`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, for example: BTC-USDT, please use capital letters. |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `success` | array | List of successfully closed position IDs |
| `failed` | array | List of positions that failed to close with error details |

---

### 15. Close Position by positionId

`POST /openApi/swap/v1/trade/closePosition`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `positionId` | string | Yes | Position ID, will close the position with market price |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | int | Order ID generated by the position close |
| `positionId` | string | ID of the closed position |

---

### 16. Adjust Isolated Margin

`POST /openApi/swap/v2/trade/positionMargin`

Rate limit: 2/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |
| `amount` | float | Yes | Margin adjustment amount (USDT) |
| `positionSide` | string | No | Position side: `LONG` or `SHORT` |
| `positionId` | int | No | Position ID, if it is filled, the system will use the positionId first |
| `type` | int | Yes | adjustment direction 1: increase isolated margin, 2: decrease isolated margin |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `amount` | float | Adjustment amount |
| `type` | int | Adjustment direction |

---

## V. Leverage and Mode Settings

### 17. Query Margin Mode

`GET /openApi/swap/v2/trade/marginType`

Rate limit: 2/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `marginType` | string | Current margin mode: `ISOLATED`, `CROSSED`, or `SEPARATE_ISOLATED` |

---

### 18. Switch Margin Mode

`POST /openApi/swap/v2/trade/marginType`

Rate limit: 2/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |
| `marginType` | string | Yes | Target margin mode: `ISOLATED`, `CROSSED`, or `SEPARATE_ISOLATED` (isolated-split mode — allows multiple independent isolated positions for the same pair; `positionId` required when closing). Separate Cross (Cross Multi-Position) is not supported for Open API orders; switch to one of these three modes if encountering `101414`. |

**Response `data`:** Empty object (success returns `code: 0`).

---

### 19. Query Leverage and Available Position

`GET /openApi/swap/v2/trade/leverage`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `longLeverage` | int | Current long leverage |
| `shortLeverage` | int | Current short leverage |
| `maxLongLeverage` | int | Maximum long leverage |
| `maxShortLeverage` | int | Maximum short leverage |
| `availableLongVol` | string | Available quantity to open long |
| `availableShortVol` | string | Available quantity to open short |

---

### 20. Set Leverage

`POST /openApi/swap/v2/trade/leverage`

Rate limit: 5/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |
| `side` | string | Yes | Side to set: `LONG`, `SHORT` (hedge mode) or `BOTH` (one-way mode) |
| `leverage` | int | Yes | Leverage multiplier |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `leverage` | int | Leverage after update |
| `availableVol` | string | Available quantity to open at current leverage |
| `maxVol` | string | Maximum openable quantity |

---

### 21. Query Position Mode

`GET /openApi/swap/v1/positionSide/dual`

Rate limit: 2/s per UID.

**Parameters:** No additional parameters beyond [common parameters](#common-parameters).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `dualSidePosition` | bool | `true` = hedge (dual-side) mode; `false` = one-way mode |

---

### 22. Set Position Mode

`POST /openApi/swap/v1/positionSide/dual`

Rate limit: 4/s per UID.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `dualSidePosition` | true | Yes | `"true"` switches to hedge mode; `"false"` switches to one-way mode |

> Note: Ensure there are no open orders or positions before switching position mode; otherwise error code `104103` is returned.

**Response `data`:** Empty object (success returns `code: 0`).

---

## VI. Order Modification and Replacement

### 23. Amend Order

`POST /openApi/swap/v1/trade/amend`

Rate limit: 5/s per UID.

Modifies the quantity of an existing open order. The order must still be open (`NEW` or `PARTIALLYFILLED` in REST order responses).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `orderId` | int64 | No | System order ID (at least one of `orderId` or `clientOrderId` required) |
| `clientOrderId` | string | No | Custom order ID (at least one of `orderId` or `clientOrderId` required) |
| `quantity` | float | Yes | New order quantity after amendment (currently only supports reducing quantity) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | string | Order ID |
| `clientOrderId` | string | Custom order ID |
| `symbol` | string | Trading pair |
| `quantity` | string | Updated order quantity |

---

### 24. Cancel and Replace Order

`POST /openApi/swap/v1/trade/cancelReplace`

Rate limit: 5/s per UID.

Atomic operation: cancels an existing open order and immediately submits a new order, eliminating the time-window risk between cancel and re-submit.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `cancelOrderId` | int | No | System order ID to cancel (at least one of `cancelOrderId` or `cancelClientOrderId` required) |
| `cancelClientOrderId` | string | No | Original client-defined order ID to cancel (converted to lowercase by the system). Provide either `cancelOrderId` or `cancelClientOrderId` |
| `side` | string | Yes | Order side: `BUY` or `SELL` |
| `positionSide` | string | Yes | Position direction: `BOTH` (one-way mode), `LONG` or `SHORT` (hedge mode) |
| `type` | string | Yes | Order type: `LIMIT`, `MARKET`, `STOP_MARKET`, `TAKE_PROFIT_MARKET`, `STOP`, `TAKE_PROFIT`, `TRIGGER_LIMIT`, `TRIGGER_MARKET`, `TRAILING_STOP_MARKET`, `TRAILING_TP_SL` |
| `quantity` | float | No | Order quantity in contract coin units. Mandatory for `STOP_MARKET` and `TAKE_PROFIT_MARKET` even when `closePosition=true`. |
| `price` | float | No | Price, represents the trailing stop distance in TRAILING_STOP_MARKET and TRAILING_TP_SL |
| `cancelReplaceMode` | string | Yes | STOP_ON_FAILURE: If the order cancellation fails, the replacement order will not continue. ALLOW_FAILURE: Regardless of whether the cancellation succeeds or not, a new order is placed. |
| `cancelRestriction` | string | No | ONLY_NEW: If the order status is NEW, the cancellation will succeed. ONLY_PENDING: If the order status is PENDING, the cancellation will succeed. ONLY_PARTIALLY_FILLED: Restrict cancellation to a partially filled order (`PARTIALLYFILLED` in REST order responses). Keep the request enum `ONLY_PARTIALLY_FILLED` unchanged. |
| `reduceOnly` | boolean | No | `true` or `false`; defaults to `false` in One-way Mode. Do not send this parameter in Hedge Mode. |
| `stopPrice` | float64 | No | Trigger price (for stop/take-profit types) |
| `priceRate` | float64 | No | For type: TRAILING_STOP_MARKET or TRAILING_TP_SL ; Maximum: 1 |
| `workingType` | string | No | Trigger price source: `MARK_PRICE` (default) or `CONTRACT_PRICE` |
| `stopLoss` | string | No | Support setting stop loss while placing an order. Only supports type: STOP_MARKET/STOP |
| `takeProfit` | string | No | Support setting take profit while placing an order. Only supports type: TAKE_PROFIT_MARKET/TAKE_PROFIT |
| `clientOrderId` | string | No | Customized order ID for users, with a limit of characters from 1 to 40. The system will convert this field to lowercase. |
| `closePosition` | string | No | `true` closes the entire position on trigger. Supported only for `STOP_MARKET` and `TAKE_PROFIT_MARKET`; `quantity` and `stopPrice` remain mandatory. Do not combine with `reduceOnly`. |
| `activationPrice` | float64 | No | Used with TRAILING_STOP_MARKET or TRAILING_TP_SL  orders, default as the latest price(supporting different workingType) |
| `stopGuaranteed` | string | No | `true`: enable guaranteed stop-loss/take-profit; `false` (default): disable; `cutfee`: enable with VIP fee discount |
| `timeInForce` | string | No | Time in force: `GTC`, `IOC`, `FOK`, `PostOnly` |
| `positionId` | int64 | No | Not required in regular Hedge Mode. Required only when closing a position in Separate Isolated mode. |

> Other new order parameters follow the same rules as Place Order (§1).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `cancelResult` | string | Cancel result: `SUCCESS` or `FAILED` |
| `newOrderResult` | string | New order result: `SUCCESS` or `FAILED` |
| `cancelOrderId` | int | ID of the cancelled order |
| `newOrderId` | int | ID of the new order |

---

### 25. Batch Cancel and Replace Orders (batchCancelReplace)

`POST /openApi/swap/v1/trade/batchCancelReplace`

Rate limit: 2/s per UID.

Batch atomic operation: simultaneously cancels multiple open orders and submits multiple new orders. Each operation executes independently; partial failures do not affect other orders.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `batchOrders` | string | Yes | A batch of orders, string form of LIST<OrderRequest> |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `result` | array | List of results for each operation; same fields as Cancel and Replace response |

---

## VII. TWAP Orders

### 26. Place TWAP Order

`POST /openApi/swap/v1/twap/order`

Rate limit: 2/s per UID.

Place a Time-Weighted Average Price (TWAP) order that splits a large order into smaller child orders executed at regular intervals.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `side` | string | Yes | Buying and selling direction SELL, BUY |
| `positionSide` | string | Yes | `LONG` or `SHORT` |
| `priceType` | string | Yes | `constant` (price interval) or `percentage` (slippage) |
| `priceVariance` | string | Yes | Price difference in USDT (constant) or slippage percentage (percentage) |
| `triggerPrice` | string | Yes | Trigger price limiting execution of strategy child orders (for buys, orders execute only when market price is at or below this price; for sells, at or above) |
| `interval` | int64 | Yes | Time interval between split child orders, range `5`–`120` seconds |
| `amountPerOrder` | string | Yes | Maximum quantity for a single split child order |
| `totalAmount` | string | Yes | Total order quantity across all split child orders |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `mainOrderId` | string | TWAP main order ID |

---

### 27. Cancel TWAP Order

`POST /openApi/swap/v1/twap/cancelOrder`

Rate limit: 2/s per UID.

Cancel an active TWAP order.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mainOrderId` | string | Yes | TWAP order ID to cancel |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `mainOrderId` | string | Cancelled TWAP order ID |

---

### 28. Query TWAP Open Orders

`GET /openApi/swap/v1/twap/openOrders`

Rate limit: 2/s per UID.

Query currently active TWAP orders.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. BTC-USDT; omit for all |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `mainOrderId` | string | TWAP main order ID |
| `symbol` | string | Trading pair |
| `side` | string | `BUY` or `SELL` |
| `positionSide` | string | `LONG` or `SHORT` |
| `priceType` | string | `constant` or `percentage` |
| `priceVariance` | string | Price variance value |
| `triggerPrice` | string | Trigger price |
| `interval` | int64 | Interval in seconds |
| `amountPerOrder` | string | Quantity per child order |
| `totalAmount` | string | Total volume |
| `executedQty` | string | Executed quantity |
| `status` | string | Order status |

---

### 29. Query TWAP Historical Orders

`GET /openApi/swap/v1/twap/historyOrders`

Rate limit: 2/s per UID.

Query historical (completed/cancelled) TWAP orders.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. BTC-USDT; omit for all |
| `pageIndex` | int64 | Yes | Page number, min 1 |
| `pageSize` | int64 | Yes | Page size, max 1000 |
| `startTime` | int64 | Yes | Start time in milliseconds |
| `endTime` | int64 | Yes | End time in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `total` | int | Total number of records |
| `list` | array | Array of TWAP order objects (same fields as open orders plus completion info) |

---

### 30. TWAP Order Details

`GET /openApi/swap/v1/twap/orderDetail`

Rate limit: 2/s per UID.

Query detailed information about a specific TWAP order, including child order execution records.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `mainOrderId` | string | Yes | TWAP order ID |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `mainOrderId` | string | TWAP main order ID |
| `symbol` | string | Trading pair |
| `side` | string | `BUY` or `SELL` |
| `positionSide` | string | `LONG` or `SHORT` |
| `totalAmount` | string | Total volume |
| `executedQty` | string | Executed quantity |
| `status` | string | Order status |
| `childOrders` | array | Array of child order execution records |

---

## VIII. Multi-Assets Mode

### 31. Query Multi-Assets Mode

`GET /openApi/swap/v1/trade/assetMode`

Rate limit: 2/s per UID.

Query the current multi-assets mode setting.

**Parameters:** No additional parameters beyond [common parameters](#common-parameters).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `assetMode` | string | `singleAssetMode` or `multiAssetsMode` |

---

### 32. Switch Multi-Assets Mode

`POST /openApi/swap/v1/trade/assetMode`

Rate limit: 2/s per UID.

Switch between single-asset mode and multi-assets mode. Cannot switch when there are open positions or orders.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `assetMode` | string | Yes | `singleAssetMode` or `multiAssetsMode` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `assetMode` | string | Updated asset mode |

---

### 33. Query Multi-Assets Rules

`GET /openApi/swap/v1/trade/multiAssetsRules`

Rate limit: Not verified; do not infer a request rate from an IP group identifier.

Query multi-assets mode rules including supported margin assets and their discount rates. Public route (no signature required); **production only** (unavailable on VST demo).

**Parameters:** No additional parameters beyond [common parameters](#common-parameters).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `rules` | array | List of margin asset rules |

---

### 34. Query Multi-Assets Margin

`GET /openApi/swap/v1/user/marginAssets`

Rate limit: 2/s per UID.

Query margin assets and their valuations under multi-assets mode.

**Parameters:** No additional parameters beyond [common parameters](#common-parameters).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `assets` | array | List of margin asset details |

---

## IX. Additional Endpoints

### 35. All Orders (V2)

`GET /openApi/swap/v1/trade/fullOrder`

Rate limit: 5/s per UID.

Query all orders (open, filled, cancelled) with extended filter options. Supports pagination.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. BTC-USDT; omit for all pairs |
| `orderId` | int64 | No | Only return orders after this ID |
| `startTime` | int64 | No | Start time in milliseconds |
| `endTime` | int64 | No | End time in milliseconds |
| `limit` | int | Yes | Number of results, default 500, max 1000 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orders` | array | Array of order objects (no global sort — combines open orders and historical orders where historical orders are ascending by `orderId`; omitting `startTime` and `endTime` defaults to the last 7 days, max span 7 days; same fields as Query All Orders) |

---

### 36. Query Historical Transaction Details

`GET /openApi/swap/v2/trade/fillHistory`

Rate limit: 5/s per UID.

Query historical fill/transaction details with pagination support (retention: **past 7 days**, max **1000** records).

- **Historical Retention & Out-of-Range Behavior:** Returns records from up to the **past 7 days** and up to **1000** fills, sorted ascending by `filledTime`. If `startTs` is omitted or earlier than 7 days ago, it is automatically clamped to `now - 7 days` without error; querying a range entirely older than 7 days returns an empty array (`fill_history_orders: []`, `total: 0`). If `endTs > 0` and `startTs > endTs`, error `109400` is returned. For fills older than 7 days (up to the past 30 days), use `/openApi/swap/v2/trade/allFillOrders`.
- **Pagination:** Use `pageIndex` and `pageSize`, starting with `pageIndex=1` (`pageSize` default `100`, max `1000`). For subsequent pages, keep the time range and other filters unchanged and increment `pageIndex`.
- Do not send `lastFillId`, even with an empty value or `0`: its presence returns `100400`. Remove the parameter entirely and use page-number pagination instead.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT` or `BTC-USDC`; omit to query all symbols under `currency` |
| `currency` | string | No | Settlement currency: `USDT` (default) or `USDC` |
| `orderId` | int64 | No | If `orderId` is provided, only filled details for that `orderId` within the effective 7-day window are returned |
| `startTs` | int64 | No | Start timestamp in milliseconds (`startTs < filledTime <= endTs`; omitted or values older than 7 days ago are clamped to `now - 7 days` without error) |
| `endTs` | int64 | No | End timestamp in milliseconds (must be `>= startTs` else `109400`; omitted or future values default to current time) |
| `pageIndex` | int64 | No | 1-based page number, default `1` |
| `pageSize` | int64 | No | Page size (> 0), default `100`, max `1000` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `fill_history_orders` | array | Array of fill detail objects (ascending by `filledTime`) |
| `total` | int64 | Total matching records within the effective query window |

---

### 37. Query Position History

`GET /openApi/swap/v1/trade/positionHistory`

Rate limit: 5/s per UID.

Query closed position history with zero-based pagination: `pageIndex=0` is the first page and `pageIndex=1` is the second. Omitting `pageIndex` defaults to `0`. Keep the same symbol, time range and page size for subsequent pages. This differs from `fillHistory`, whose first page is `1`.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `currency` | string | No | `USDC` or `USDT` |
| `positionId` | int64 | No | Position ID; omit for all position histories of the pair |
| `startTs` | int64 | Yes | Start timestamp in milliseconds; maximum single query span with `endTs` is **90 days** (`0` defaults to `endTs - 90 days`, exceeding 90 days returns error `109400: the query range is more than ninety days`) |
| `endTs` | int64 | Yes | End timestamp in milliseconds; maximum single query span with `startTs` is **90 days** |
| `pageIndex` | int64 | No | Zero-based page number, default `0`; increment to `1`, `2`, etc. for later pages |
| `pageSize` | int64 | No | Page size, default `100`, max `1000` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `positionHistory` | array | Array of historical position objects (descending by `updateTime`, latest first; `avgClosePrice` is returned as `string`; `stopGuaranteed` is returned as `boolean`). This V1 response does not expose a `total` or `list` field. For the V2 endpoint using `startTime`/`endTime` and returning `data` directly as an array, see §43 (`/openApi/swap/v2/trade/positionHistory`) |

---

### 38. Isolated Margin Change History

`GET /openApi/swap/v1/positionMargin/history`

Rate limit: 5/s per UID.

Query the margin adjustment history for isolated-margin positions over the **last 30 days**.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `positionId` | string | Yes | Position ID |
| `startTime` | int64 | Yes | Start timestamp in milliseconds (supports querying the last 30 days only) |
| `endTime` | int64 | Yes | End timestamp in milliseconds |
| `pageIndex` | int64 | No | Page number (> 0), defaults to `1` if omitted |
| `pageSize` | int64 | No | Page size, default `10`, max `100` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `total` | int | Total records |
| `list` | array | Array of margin change records (descending by `time`, latest first) |

---

### 39. Position and Maintenance Margin Ratio

`GET /openApi/swap/v1/maintMarginRatio`

Rate limit: 5/s per UID.

Query the maintenance margin ratio tiers for a trading pair.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `tiers` | array | Array of margin ratio tier objects |

---

### 40. Automatic Margin Addition

`POST /openApi/swap/v1/trade/autoAddMargin`

Rate limit: 2/s per UID.

Enable or disable automatic margin addition for a position in hedge mode.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `positionId` | string | Yes | Position ID |
| `functionSwitch` | string | Yes | `true` to enable, `false` to disable |
| `amount` | string | Yes | Margin amount in USDT (required by backend) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `positionId` | string | Position ID |
| `amount` | string | Max auto-add margin amount |
| `functionSwitch` | string | Switch state (`true` or `false`) |

---

### 41. One-Click Reverse Position

`POST /openApi/swap/v1/trade/reverse`

Rate limit: 2/s per UID.

Reverse a position direction with one click. Supports immediate or trigger-based reversal.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `type` | string | Yes | `Reverse` (immediate) or `TriggerReverse` (planned) |
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `positionId` | string | Yes | Position ID to reverse (required by backend) |
| `triggerPrice` | string | No | Trigger price (required for `TriggerReverse`) |
| `workingType` | string | No | `MARK_PRICE` or `CONTRACT_PRICE` (required for `TriggerReverse`) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orderId` | int | Reverse order ID |

---

### 42. Apply VST

`POST /openApi/swap/v2/trade/getVst`

Rate limit: 5/s per UID.

Apply for or adjust Virtual Simulated Trading (VST) balance.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `adjustType` | string | No | `0` to increase, `1` to decrease |
| `amount` | int64 | No | Adjustment amount |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `balance` | string | Updated VST balance |

---

### 43. Query Position History (V2)

`GET /openApi/swap/v2/trade/positionHistory`

Rate limit: 5/s per UID.

Query historical perpetual contract position records under the current account (Master and Sub Accounts; API Key permission: **Read**).

- **Currency & Symbol Resolution:** `symbol` supports both `USDT` and `USDC` contracts (e.g. `BTC-USDT`, `BTC-USDC`). When `symbol` is provided, its suffix determines the settlement currency.
- **Time Window & Pagination:** Maximum single query span between `startTime` and `endTime` is **90 days** (exceeding 90 days returns `109400`). `pageIndex` is **zero-based** (`0` = first page, default `0`; `pageSize` default `100`, max `1000`).
- **Cumulative Accounting & Reconciliation Notes:**
  - `positionCommission`, `totalFunding`, `realizedProfit`, and `netProfit` are cumulative amounts for the historical position record. On repeated queries, replace the stored aggregate with the latest value or apply only the difference — do not repeatedly sum full totals.
  - `closeAllPositions=true` indicates only that the position is fully closed, not that all fees, funding, and accounting are final (subsequent fund flows may still be booked).
  - `totalFunding=0` alone does not guarantee no funding will be booked later; cross-check `/openApi/swap/v2/user/income`.
  - In One-way Mode, historical `positionId` can differ from the live open position ID; do not substitute a live `positionId` when filtering historical records.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase with hyphen, e.g. `BTC-USDT` or `BTC-USDC` |
| `startTime` | int64 | Yes | Start timestamp in milliseconds (max span with `endTime`: **90 days**) |
| `endTime` | int64 | Yes | End timestamp in milliseconds (max span with `startTime`: **90 days**) |
| `currency` | string | No | Settlement currency: `USDT` (default) or `USDC`; when `symbol` is provided, its suffix determines the settlement currency |
| `positionId` | int64 | No | Historical position record ID; omit to return all historical positions matching the filters |
| `pageIndex` | int64 | No | Zero-based page index, default `0` |
| `pageSize` | int64 | No | Page size (`> 0`), default `100`, max `1000` |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data` — array of historical position objects:**

| Field | Type | Description |
|-------|------|-------------|
| `positionId` | string | Historical position record ID |
| `symbol` | string | Trading pair, e.g. `BTC-USDT` or `BTC-USDC` |
| `positionSide` | string | Position direction: `LONG` or `SHORT` |
| `isolated` | bool | `true` = isolated margin; `false` = cross margin |
| `closeAllPositions` | bool | `true` when the position is fully closed (does not imply final accounting settlement) |
| `positionAmt` | string | Position quantity in base asset coins |
| `closePositionAmt` | string | Closed position quantity |
| `realizedProfit` | string | Cumulative realized PnL in settlement currency |
| `netProfit` | string | Net profit and loss |
| `avgPrice` | string | Average entry price |
| `avgClosePrice` | string | Average close price |
| `leverage` | int64 | Leverage multiplier (positive integer, e.g. `20`) |
| `positionCommission` | string | Cumulative trading commission for this historical position |
| `totalFunding` | string | Cumulative funding fee for this historical position |
| `openTime` | int64 | Position open timestamp in milliseconds |
| `updateTime` | int64 | Last update timestamp in milliseconds |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "positionId": "1800000000000000101",
      "symbol": "BTC-USDC",
      "isolated": false,
      "positionSide": "LONG",
      "openTime": 1720062873000,
      "updateTime": 1720062878000,
      "avgPrice": "58942.31",
      "avgClosePrice": "58930.00",
      "realizedProfit": "-0.04",
      "netProfit": "-0.16",
      "positionAmt": "33.0000",
      "closePositionAmt": "33.0000",
      "leverage": 20,
      "closeAllPositions": true,
      "positionCommission": "-0.11669358690000001",
      "totalFunding": "0.00000000000000001388"
    }
  ]
}
```

---

## Common Error Codes

Common error codes applicable to all endpoints:

| Code | Description |
|------|-------------|
| `100001` | Request signature verification failed. Verify the signature algorithm, parameter order, and API secret. |
| `100004` | The API key does not have the required trading permission. Enable it in the API Key management page. |
| `100410` | Request rate limit exceeded. Inspect `msg`: if `"Too many requests, please retry later"` (instant endpoint throttling, no unblock timestamp), reduce concurrency and retry with exponential backoff; if an unblock timestamp / HTTP `Retry-After` header is present (temporary block up to 300s), wait until the specified unblock time. |
| `100412` | Request is missing the signature parameter. Include a valid signature in your request. |
| `100413` | API Key is incorrect or missing. Ensure `X-BX-APIKEY` is set in the HTTP request header. |
| `100419` | The request IP is not in the API Key IP whitelist. Check IP whitelist settings. |
| `100421` | Null timestamp or timestamp mismatch with server time. Ensure your local clock is synchronized. |
| `100500` | System busy. Please retry later. |

Futures-specific error codes:

| Code | Description |
|------|-------------|
| `101204` | Insufficient margin to place the order. Add margin, lower leverage, or reduce order size. |
| `101206` | Account available balance is insufficient. Add funds and retry. |
| `101211` | Order price exceeds the allowed range (too high or too low). Adjust the price. |
| `101400` | Order parameter validation failed — amount below minimum, TP/SL price mismatch, duplicate clientOrderId, or pair suspended. |
| `101415` | This trading pair is suspended from opening positions or trading. Check announcements. |
| `101419` | Pending orders reached the upper limit. Cancel some pending orders first. |
| `101481` | The clientOrderId has already been used. Use a unique clientOrderId for each new order. |
| `101487` | Account has not activated or signed the required trading agreement / feature permission. |
| `103200` | Price / quotation service temporarily unavailable. Retryable with backoff. |
| `104103` | Cannot switch position mode while positions or pending orders exist. Close all first. |
| `106500` | Downstream RPC or backend service call failed. Retryable with backoff; reconcile write status before retrying. |
| `106551` | Internal history/query service temporarily unavailable. Retryable with backoff. |
| `109400` | Invalid request parameters — symbol format, missing fields, value range, timestamp, or position mode mismatch. |
| `109421` | Order lookup failed or the query does not support the order's current state. Inspect `msg`: `openOrder` also rejects non-`PENDING` records, even when an active conditional order is visible in `openOrders`. Do not infer a fill or cancellation from this code alone. |
| `109425` | The trading pair does not exist or is not supported. Call /openApi/swap/v2/quote/contracts to verify. |
| `109429` | Too many invalid requests in a short period; temporarily restricted. Wait until the unblock timestamp in `msg` and fix the root cause before retrying. |
| `109500` | Internal server error (retryable). For write operations (place/cancel order), query order status by `clientOrderId` / `orderId` before retrying to avoid duplicate execution. |
| `109702` | Internal downstream network or service timeout. Retryable with backoff; reconcile write status before retrying. |
| `110206` | TP/SL order count has reached the limit. Cancel open orders that are no longer needed before submitting new orders, subject to user confirmation. For USDT-M, check `maxNumOrder` in [Trading Rules](../swap-market/api-reference.md#13-trading-rules). |
| `110400` | The submitted order parameters do not meet the requirements. Verify price, quantity, etc. |
| `110500` | Order system busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
