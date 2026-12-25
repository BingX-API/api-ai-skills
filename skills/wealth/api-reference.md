# BingX Wealth (Dual-Currency Investment) — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "success", "data": ... }`

---

## 1. Dual-Currency Product List

`POST /openApi/wealth/v1/product/dual-currency/invest-asset-list`

Rate limit: 10/s per UID.

Queries available dual-currency investment products, duration buckets, strike prices, and reference APYs (Master and Sub Accounts; API Key permission: **Read**). Returned asset list is unordered.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pageIndex` | integer | No | Zero-based page index (`>= 0`) |
| `pageSize` | integer | No | Page size, default `10`, max `20` |
| `beginDuration` | integer | No | Minimum tenor in days |
| `endDuration` | integer | No | Maximum tenor in days (if both `beginDuration` and `endDuration` are omitted, all durations are returned) |
| `duration` | integer | No | Exact tenor in days |
| `investmentAsset` | string | No | Investment asset ticker, e.g. `BTC` or `USDT` |
| `exerciseAsset` | string | No | Target settlement/exercise asset ticker, e.g. `USDT` or `BTC` |
| `direction` | string | No | `CALL` (sell high) or `PUT` (buy low) |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `dualTitle` | string | Display title of the dual-currency product |
| `investmentAsset` | string | Investment currency committed |
| `exerciseAsset` | string | Target settlement currency if exercised |
| `direction` | string | `CALL` (sell high) or `PUT` (buy low) |
| `recommendVo` | object | Recommended product (`sku`, `productId`, `duration`, `timeDesc`, `strikePrice`, `apy`) |
| `subVos` | array | Grouped tenor buckets (`duration`, `desc`, `timeDesc`, `expiryTime`, `items[]`) |
| `subVos[].items[]` | object | Product SKU entries (`sku`, `productId`, `duration`, `strikePrice`, `targetDeviationPct`, `apy`, `soldOut`) |
| `durationRangeList` | array | Available tenor ranges (`lowerLimit`, `upperLimit`, `desc`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "success",
  "timestamp": 1702731523011,
  "data": {
    "dualTitle": "BTC Dual-Currency",
    "investmentAsset": "BTC",
    "exerciseAsset": "USDT",
    "direction": "CALL",
    "recommendVo": {
      "sku": "DUAL-BTC-USDT-CALL-8H",
      "productId": 1800000000000000300,
      "duration": 1,
      "timeDesc": "1D",
      "strikePrice": "77900",
      "apy": "0.352"
    },
    "subVos": [
      {
        "duration": 1,
        "desc": "1 Day",
        "timeDesc": "1D",
        "expiryTime": "1702800000000",
        "items": [
          {
            "sku": "DUAL-BTC-USDT-CALL-8H",
            "productId": 1800000000000000300,
            "duration": 1,
            "strikePrice": "77900",
            "targetDeviationPct": "0.025",
            "apy": "0.352",
            "soldOut": 0
          }
        ]
      }
    ],
    "durationRangeList": [
      {
        "lowerLimit": 0,
        "upperLimit": 7,
        "desc": "0-7 Days"
      }
    ]
  }
}
```

---

## 2. Dual-Currency Pre-Order Quote

`GET /openApi/wealth/v1/product/dual-currency/pre-order`

Rate limit: 10/s per UID.

Queries a live pre-order quote (`quoteId`), subscription amount limits, user/product remaining quotas, and available Fund/Spot balances for a specific SKU (Master and Sub Accounts; API Key permission: **Read**).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sku` | string | Yes | Product SKU code |
| `strikePrice` | string | Yes | Target strike price |
| `productId` | int64 | Yes | Numeric product ID |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `dualTitle` | string | Display title of the dual-currency product |
| `sku` | string | Product SKU |
| `productId` | int64 | Product ID |
| `investmentAsset` | string | Investment currency |
| `quotaAsset` | string | Quote asset |
| `exerciseAsset` | string | Settlement currency if exercised |
| `direction` | string | `CALL` or `PUT` |
| `duration` | integer | Tenor in days |
| `timeDesc` | string | Human-readable duration label |
| `purchaseEndTime` | string | Subscription cutoff timestamp (ms string) |
| `startCloseTime` | string | Interest accrual start timestamp (ms string) |
| `expiryTime` | string | Product expiry timestamp (ms string) |
| `settledTime` | string | Settlement timestamp (`expiryTime + 1h`, ms string) |
| `earnRate` | string | Period earn rate |
| `apy` | string | Reference APY |
| `strikePrice` | string | Strike price |
| `targetDeviationPct` | string | Price deviation percentage from strike price |
| `minAmount` | string | Minimum subscription amount |
| `maxAmount` | string | Maximum subscription amount |
| `wealthUserLimit` | string | Per-user investment limit |
| `userLimitLeft` | string | User remaining quota (`"-1"` = unlimited) |
| `productLeftQuota` | string | Product remaining quota |
| `availableAmount` | string | Available product quota |
| `fundAvailable` | string | Fund Account available balance |
| `spotAvailable` | string | Spot Account available balance |
| `investPrecision` | int64 | Investment amount decimal precision |
| `exercisePrecision` | int64 | Exercise price decimal precision |
| `expiryPrecision` | int64 | Expiry precision |
| `quoteId` | string | Quote ID required for placing the order |
| `bizCode` | integer | Business status: `0` = Normal, `1` = Abnormal |
| `msg` | string | Business status message (empty string on normal quote) |

---

## 3. Dual-Currency Place Order

`POST /openApi/wealth/v1/product/dual-currency/order`

Rate limit: 10/s per UID.

Subscribes to a dual-currency product using `sku`, `productId`, `strikePrice`, and `quoteId` obtained from the Pre-Order Quote endpoint (§2). Master and Sub Accounts; API Key permission: **Spot Trading**.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `amount` | string | Yes | Positive decimal subscription amount in `investmentAsset` |
| `sku` | string | Yes | Dual-currency SKU from `pre-order` |
| `productId` | int64 | Yes | Product ID from `pre-order` |
| `strikePrice` | string | Yes | Strike price from `pre-order` |
| `quoteId` | string | Yes | Quote ID from `pre-order` |
| `investmentAsset` | string | No | Investment asset ticker (e.g. `BTC` or `USDT`) |
| `exerciseAsset` | string | No | Target settlement asset ticker (e.g. `USDT` or `BTC`) |
| `selectAccounts` | array | No | Funding accounts array: `["FUND"]`, `["SPOT"]`, or `["FUND", "SPOT"]` |
| `settleTargetAccount` | string | No | Settlement target account: `FUND` (default, Fund Account) or `SPOT` (Spot Account) |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `orderNo` | string | Dual-currency subscription order number |
| `dualTitle` | string | Display title of the product |
| `investmentAsset` | string | Investment currency |
| `linkedAsset` | string | Linked asset |
| `exerciseAsset` | string | Settlement currency if exercised |
| `quotaAsset` | string | Quote asset |
| `amount` | string | Subscribed amount |
| `direction` | string | `CALL` or `PUT` |
| `strikePrice` | string | Strike price |
| `apy` | string | Reference APY |
| `sku` | string | Product SKU |
| `productId` | int64 | Product ID |
| `quoteId` | string | Quote ID |
| `startCloseTime` | string | Interest accrual start timestamp (ms string) |
| `expiryTime` | string | Expiry timestamp (ms string) |
| `settledTime` | string | Settlement timestamp (ms string) |
| `bizCode` | integer | `0` = Normal, `1` = Abnormal |
| `msg` | string | Status message |

**Example response:**

```json
{
  "code": 0,
  "msg": "success",
  "timestamp": 1702731523011,
  "data": {
    "orderNo": "1800000000000000001",
    "dualTitle": "BTC Dual-Currency",
    "investmentAsset": "BTC",
    "linkedAsset": "BTC",
    "exerciseAsset": "USDT",
    "quotaAsset": "USDT",
    "amount": "0.01",
    "sku": "DUAL-BTC-USDT-CALL-8H",
    "productId": 1800000000000000300,
    "quoteId": "1800000000000000301",
    "direction": "CALL",
    "strikePrice": "77900",
    "apy": "0.352",
    "startCloseTime": "1702735200000",
    "expiryTime": "1702800000000",
    "settledTime": "1702803600000",
    "bizCode": 0,
    "msg": ""
  }
}
```

---

## 4. Dual-Currency Position Query

`GET /openApi/wealth/v1/product/dual-currency/position`

Rate limit: 10/s per UID.

Queries active or settling dual-currency positions (Master and Sub Accounts; API Key permission: **Read**).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `orderNo` | string | No | Order number filter; omit or leave empty to return all positions |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data` — array of position objects:**

| Field | Type | Description |
|-------|------|-------------|
| `orderNo` | string | Order number |
| `uid` | int64 | User UID |
| `dualTitle` | string | Product display title |
| `investmentAsset` | string | Investment currency |
| `exerciseAsset` | string | Target settlement currency if exercised |
| `quotaAsset` | string | Quote asset |
| `direction` | string | `CALL` or `PUT` |
| `strikePrice` | float64 | Strike price |
| `amount` | float64 | Investment amount |
| `apy` | float64 | Reference APY |
| `status` | integer | `2` Processing, `4` Cancelled, `5` Confirming shares, `6` Settling, `7` Settled, `9` Refunded |
| `createTime` | string | Creation timestamp in milliseconds |
| `expiryTime` | string | Expiry timestamp in milliseconds |

---

## 5. Dual-Currency Order Records

`GET /openApi/wealth/v1/product/dual-currency/order-records`

Rate limit: 10/s per UID.

Queries paginated dual-currency historical order and settlement records sorted descending by `createTime` (Master and Sub Accounts; API Key permission: **Read**).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `pageId` | integer | Yes | 1-based page number |
| `pageSize` | integer | Yes | Records per page (default `10`, max `100`) |
| `orderNo` | string | No | Optional order number filter |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `total` | int64 | Total matching records |
| `pages` | int64 | Total pages |
| `current` | int64 | Current page number |
| `size` | int64 | Page size |
| `records` | array | Order record objects (`orderNo`, `uid`, `status`, `investmentAsset`, `exerciseAsset`, `direction`, `amount`, `apy`, `strikePrice`, `settlePrice`, `settleAmount`, `settleAssetName`, `createTime`, `expiryTime`, `settledTime`, `duration`, `sku`, `productId`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "success",
  "timestamp": 1702731523011,
  "data": {
    "total": 1,
    "pages": 1,
    "current": 1,
    "size": 10,
    "records": [
      {
        "orderNo": "1800000000000000001",
        "uid": 10000001,
        "status": 7,
        "investmentAsset": "BTC",
        "exerciseAsset": "USDT",
        "direction": "CALL",
        "amount": 0.01,
        "apy": 0.352,
        "strikePrice": 77900,
        "settlePrice": 76500,
        "settleAmount": 0.01001,
        "settleAssetName": "BTC",
        "expiryTime": "1702800000000",
        "settledTime": "1702803600000",
        "createTime": "1702731523000",
        "duration": 1,
        "sku": "DUAL-BTC-USDT-CALL-8H",
        "productId": 1800000000000000300
      }
    ]
  }
}
```

---

## Common Error Codes

| Code | Description |
|------|-------------|
| `100001` | Request signature verification failed. Verify the signature algorithm, parameter order, and API secret. |
| `100004` | The API key does not have the required permission (`Read` for queries, `Spot Trading` for placing dual-currency orders). |
| `100202` | Insufficient available balance in the selected account (`FUND` / `SPOT`). |
| `100400` | Invalid request parameters (expired `quoteId`, out-of-range `amount`, or missing required field). |
| `100410` | Request rate limit exceeded. Inspect `msg` for instant throttling vs unblock timestamp. |
| `100413` | API Key is incorrect or missing (`X-BX-APIKEY`). |
| `100419` | Request IP is not in the API Key IP whitelist. |
| `100421` | Null timestamp or clock drift beyond `recvWindow`. |
| `100500` | System busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
