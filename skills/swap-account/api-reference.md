# BingX Swap Account — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Common parameters** (apply to all endpoints below):

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| timestamp | int64 | Yes | Request timestamp in milliseconds |
| recvWindow | int64 | No | Request validity window in ms, max 5000 |

---

## 1. Query Account Balance

`GET /openApi/swap/v3/user/balance`

Rate limit: 5/s per UID.

Returns balance, equity, margin, and PnL summary for the perpetual futures account.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `currency` | string | No | Settlement currency: `USDT` or `USDC` (`VST` for demo trading). Omit to return all settlement currencies. For USDT-only perpetual accounts, passing `currency=USDT` is recommended. |

**Response `data` — array of balance objects:**

| Field | Type | Description |
|-------|------|-------------|
| `userId` | string | Long-format unique account ID (typically a 16–19 digit numeric string), mapped 1:1 to `shortUid` with a different numeric value; use `shortUid` when matching against the profile UID or `/openApi/account/v1/uid` |
| `asset` | string | Settlement asset, e.g. `USDT` |
| `balance` | string | Total wallet balance |
| `equity` | string | Net equity (balance + unrealized PnL) |
| `unrealizedProfit` | string | Total unrealized profit and loss |
| `realizedProfit` | string | Total realized profit and loss |
| `availableMargin` | string | Available margin for new orders |
| `usedMargin` | string | Margin currently in use |
| `frozenMargin` | string | Frozen/reserved margin |
| `shortUid` | string | Account short UID (string), matching the BingX profile UID and `data.uid` from `/openApi/account/v1/uid`; recommended for verifying account ownership |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "userId": "1800000000000000001",
      "asset": "USDT",
      "balance": "194.8212",
      "equity": "196.7431",
      "unrealizedProfit": "1.9219",
      "realizedProfit": "-109.2504",
      "availableMargin": "193.7609",
      "usedMargin": "1.0602",
      "frozenMargin": "0.0000",
      "shortUid": "10000001"
    }
  ]
}
```

---

## 2. Query Position Data

`GET /openApi/swap/v2/user/positions`

Rate limit: 10/s per UID.

Returns current open positions with PnL, liquidation price, leverage, and margin info.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`. Omit for all positions under the specified `currency` (or all currencies if both are omitted). |
| `currency` | string | No | Settlement currency: `USDT` or `USDC` (`VST` for demo trading). Omit to query all settlement currencies. For USDT-only perpetual accounts, passing `currency=USDT` is recommended. |

**Response `data` — array of position objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `positionId` | string | Position ID |
| `positionSide` | string | Position direction: `LONG` or `SHORT` |
| `isolated` | bool | `true` = isolated margin mode; `false` = cross margin |
| `positionAmt` | string | Total position amount (in base asset) |
| `availableAmt` | string | Amount available to close |
| `unrealizedProfit` | string | Unrealized profit and loss |
| `realisedProfit` | string | Realized profit and loss |
| `initialMargin` | string | Initial margin used for this position |
| `liquidationPrice` | float64 | Estimated liquidation price |
| `avgPrice` | string | Average open price |
| `leverage` | int | Leverage multiplier |
| `positionValue` | string | Notional value of the position |
| `currency` | string | Settlement currency, e.g. `USDT` |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "positionId": "1735*****52",
      "symbol": "BNB-USDT",
      "currency": "USDT",
      "positionAmt": "0.20",
      "availableAmt": "0.20",
      "positionSide": "SHORT",
      "isolated": true,
      "avgPrice": "246.43",
      "initialMargin": "9.7914",
      "leverage": 5,
      "unrealizedProfit": "-0.0653",
      "realisedProfit": "-0.0251",
      "liquidationPrice": 294.17
    }
  ]
}
```

---

## 3. Query User Commission Rate

`GET /openApi/swap/v2/user/commissionRate`

Rate limit: 5/s per UID.

Returns the current user's taker and maker fee rates.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|

**Response `data.commission`:**

| Field | Type | Description |
|-------|------|-------------|
| `takerCommissionRate` | float64 | Taker fee rate (e.g. `0.0005` = 0.05%) |
| `makerCommissionRate` | float64 | Maker fee rate (e.g. `0.0002` = 0.02%) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "commission": {
      "takerCommissionRate": 0.0005,
      "makerCommissionRate": 0.0002
    }
  }
}
```

---

## 4. Query Fund Flow (Income)

`GET /openApi/swap/v2/user/income`

Rate limit: 5/s per UID.

Returns fund flow history for the perpetual futures account.

> - If neither `startTime` nor `endTime` is provided, only the **last 7 days** of data is returned.
> - If `incomeType` is not provided, all types are returned.
> - Only the **last 3 months** of data is retained.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT` |
| `incomeType` | string | No | Fund flow type (see enum below) |
| `startTime` | int64 | No | Start time in milliseconds (**inclusive**; filters at second-level precision—use whole-second timestamps ending in `000` for window pagination) |
| `endTime` | int64 | No | End time in milliseconds (**exclusive**; filters at second-level precision) |
| `limit` | int64 | No | Number of results. Default `100`, max `1000` |

**`incomeType` Enum:**

| Value | Description |
|-------|-------------|
| `TRANSFER` | Transfer |
| `REALIZED_PNL` | Realized profit and loss |
| `FUNDING_FEE` | Funding fee |
| `TRADING_FEE` | Trading fee |
| `INSURANCE_CLEAR` | Liquidation |
| `TRIAL_FUND` | Trial fund |
| `ADL` | Auto-deleveraging |
| `SYSTEM_DEDUCTION` | System deduction |
| `GTD_PRICE` | Guaranteed price |

**Response `data` — array of income records:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `incomeType` | string | Fund flow type |
| `income` | string | Amount. Positive = inflow, negative = outflow |
| `asset` | string | Asset, e.g. `USDT` |
| `info` | string | Remarks, varies by flow type |
| `time` | int64 | Timestamp in milliseconds |
| `tranId` | string | Transfer ID |
| `tradeId` | string | Original trade ID that triggered this flow |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "symbol": "LDO-USDT",
      "incomeType": "FUNDING_FEE",
      "income": "-0.0292",
      "asset": "USDT",
      "info": "Funding Fee",
      "time": 1702713615000,
      "tranId": "170***6*2_3*9_20***97",
      "tradeId": "170***6*2_3*9_20***97"
    }
  ]
}
```

---

## 5. Export Fund Flow

`GET /openApi/swap/v2/user/income/export`

Rate limit: 5/s per UID.

Exports fund flow records as an **Excel file** (binary response, not JSON).

> This endpoint returns a binary Excel file, not a JSON response. Handle accordingly (e.g. write to a `.xlsx` file).

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT` |
| `incomeType` | string | No | Fund flow type: `TRANSFER`, `REALIZED_PNL`, `FUNDING_FEE`, `TRADING_FEE`, `INSURANCE_CLEAR`, `TRIAL_FUND`, `ADL`, `SYSTEM_DEDUCTION`, `GTD_PRICE` |
| `startTime` | int64 | No | Start time in milliseconds (**inclusive**; second-level precision) |
| `endTime` | int64 | No | End time in milliseconds (**exclusive**; second-level precision) |
| `limit` | int | No | Number of results. Default `100`, max `1000` |

**Response:** Excel binary file (`.xlsx`). The HTTP response body is the file content directly. Omitting `startTime` and `endTime` exports the last 7 days by default (retention up to 3 months; timestamps older than 3 months are clamped or return empty).

**Example (download to file):**

```typescript
// Build the signed URL from the fixed official environment registry; never accept a caller-provided URL.
const target = new URL(url);
if (!["https://open-api.bingx.com", "https://open-api-vst.bingx.com"].includes(target.origin)
  || target.username || target.password || target.pathname !== "/openApi/swap/v2/user/income/export") {
  throw new Error("Invalid authenticated destination");
}
const res = await fetch(target, { redirect: "error", headers: { "X-BX-APIKEY": apiKey, "X-SOURCE-KEY": "BX-AI-SKILL" } });
if (!res.ok) throw new Error(`BingX HTTP ${res.status}`);
const buffer = await res.arrayBuffer();
fs.writeFileSync("fund_flow.xlsx", Buffer.from(buffer));
```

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
| `104103` | Cannot switch position mode while positions or pending orders exist. Close all first. |
| `109400` | Invalid request parameters — symbol format, missing fields, value range, timestamp, or position mode mismatch. |
| `109421` | The specified order does not exist — may have been filled, cancelled, or order ID is incorrect. |
| `109425` | The trading pair does not exist or is not supported. Call /openApi/swap/v2/quote/contracts to verify. |
| `109500` | Internal server error. If it persists, retry later or contact support. |
| `110206` | TP/SL orders reached the maximum limit. Cancel some existing TP/SL orders first. |
| `110400` | The submitted order parameters do not meet the requirements. Verify price, quantity, etc. |
| `110500` | Order system busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
