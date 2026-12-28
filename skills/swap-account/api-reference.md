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

## 6. Query Position Share Templates

`GET /openApi/swap/v1/user/positionShareTemplates`

Rate limit: 5/s per UID.

Returns official background templates available for perpetual position share cards (Master and Sub Accounts; API Key permission: **Read**).

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `profitStatus` | string | No | Optional profit status filter: `PROFIT` or `LOSS`. Omit to return templates for both `PROFIT` and `LOSS` |

**Response `data` — array of template objects:**

| Field | Type | Description |
|-------|------|-------------|
| `templateId` | string | Background template ID, usable as `templateId` in `positionShareData` and `positionShareImage` |
| `profitStatus` | string | Applicable profit status: `PROFIT` or `LOSS` |
| `materialUrl` | string | Official background material image URL |
| `isDefault` | bool | Whether this template is the default for its `profitStatus` |
| `sortOrder` | int | Display sort order starting from `0` (ascending) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "templateId": "1001",
      "profitStatus": "PROFIT",
      "materialUrl": "https://static-app.bb-os.com/share/template-profit-1.png",
      "isDefault": true,
      "sortOrder": 0
    }
  ]
}
```

---

## 7. Query Position Share Data

`GET /openApi/swap/v1/user/positionShareData`

Rate limit: 5/s per UID.

Returns formatted PnL, prices, holding duration, referral info, and matching background templates for an open position or a fully closed position from the **past 90 days** (API Key permission: **Read**).

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase hyphenated format, e.g. `BTC-USDT` or `BTC-USDC` |
| `positionId` | int64 | Yes | Position ID (positive integer; supports open positions and full-close positions from the past 90 days) |
| `templateId` | string | No | Optional background template ID (`1`–`64` alphanumeric, `_`, or `-` chars) matching the position's profit status; defaults to the default template when omitted |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `positionId` | string | Position ID |
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `marginCoin` | string | Margin/settlement currency, e.g. `USDT` or `USDC` |
| `positionSide` | string | Position side: `LONG` or `SHORT` |
| `marginMode` | string | Margin mode: `CROSSED` or `ISOLATED` |
| `leverage` | int32 | Contract leverage multiplier |
| `positionStatus` | string | `OPEN` or `CLOSED` |
| `profitStatus` | string | `PROFIT` or `LOSS` |
| `entryPrice` | string | Average entry price formatted to contract precision |
| `refPrice` | string | Reference price (last/mark price for open positions; average close price for closed positions) |
| `refPriceType` | string | `LAST_PRICE`, `MARK_PRICE`, or `CLOSE_PRICE` |
| `pnlAmount` | string | Raw PnL amount decimal string |
| `pnlAmountFormatted` | string | Formatted PnL amount with sign and currency (e.g. `"+240.00 USDT"`) |
| `pnlRate` | string | Raw ROI percentage numeric string without `%` (e.g. `"25.26"`) |
| `pnlRateFormatted` | string | Formatted ROI percentage string (e.g. `"+25.26%"`) |
| `holdingSeconds` | int64 | Holding duration in seconds |
| `holdingTime` | string | Formatted holding duration text (empty string if unavailable) |
| `snapshotTime` | int64 | Snapshot timestamp in milliseconds |
| `nickname` | string | Account display nickname |
| `avatarUrl` | string | Account avatar URL |
| `referralCode` | string | Referral code |
| `shareUrl` | string | Invite/share URL |
| `isVip` | bool | Whether VIP styling applies |
| `vipDesc` | string | VIP badge description |
| `communityName` | string | Community display name |
| `templateId` | string | Selected template ID |
| `materialUrl` | string | Selected template background URL |
| `templates` | array | Available templates sorted by `sortOrder` ascending |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "positionId": "1800000000000000101",
    "symbol": "BTC-USDT",
    "marginCoin": "USDT",
    "positionSide": "LONG",
    "marginMode": "CROSSED",
    "leverage": 20,
    "positionStatus": "OPEN",
    "profitStatus": "PROFIT",
    "entryPrice": "95000.0",
    "refPrice": "96200.0",
    "refPriceType": "LAST_PRICE",
    "pnlAmount": "240.00",
    "pnlAmountFormatted": "+240.00 USDT",
    "pnlRate": "25.26",
    "pnlRateFormatted": "+25.26%",
    "holdingSeconds": 5400,
    "holdingTime": "1h 30m",
    "snapshotTime": 1764842400000,
    "nickname": "demo_user_001",
    "avatarUrl": "https://static-app.bb-os.com/avatar/demo.png",
    "referralCode": "ABCDEF",
    "shareUrl": "https://bingx.com/invite/ABCDEF",
    "isVip": false,
    "vipDesc": "",
    "communityName": "",
    "templateId": "1001",
    "materialUrl": "https://static-app.bb-os.com/share/template-profit-1.png",
    "templates": [
      {
        "templateId": "1001",
        "profitStatus": "PROFIT",
        "materialUrl": "https://static-app.bb-os.com/share/template-profit-1.png",
        "isDefault": true,
        "sortOrder": 0
      }
    ]
  }
}
```

---

## 8. Generate Position Share Image

`GET /openApi/swap/v1/user/positionShareImage`

Rate limit: 2/s per UID.

Renders and returns a **binary PNG image stream** (`Content-Type: image/png`, `1080x1350`) for an open position or a fully closed position from the **past 90 days** (API Key permission: **Read**). On business or validation error, returns JSON `{ "code": ..., "msg": "...", "data": null }` (`Content-Type: application/json`).

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase hyphenated format, e.g. `BTC-USDT` or `BTC-USDC` |
| `positionId` | int64 | Yes | Position ID (positive integer; supports open positions and full-close positions from the past 90 days) |
| `templateId` | string | No | Optional background template ID (`1`–`64` alphanumeric, `_`, or `-` chars) |
| `showPnlRate` | bool | No | Display PnL rate (ROI%): `true` (default) or `false` |
| `showPnlAmount` | bool | No | Display PnL amount: `true` (default) or `false` |
| `showPersonalInfo` | bool | No | Display avatar and nickname: `true` (default) or `false` |
| `showReferralCode` | bool | No | Display referral code and QR code: `true` (default) or `false` |
| `showVipInfo` | bool | No | Display VIP badge and gold theme: `true` (default) or `false` |
| `showHoldingTime` | bool | No | Display holding duration: `true` (default) or `false` |
| `showCommunityInfo` | bool | No | Display community info: `true` (default) or `false` |

**Response body:**

| Field | Type | Description |
|-------|------|-------------|
| `image` | binary | Raw PNG image bytes (`Content-Type: image/png`); inspect `Content-Type` header before parsing because error responses return `application/json` with `{ "code", "msg" }` |

---

## 9. Chart Supported Symbols

`GET /openApi/swap/v1/quote/chartSymbols`

Rate limit: 2/s per UID.

Queries perpetual trading pairs supported by the trading analytics chart endpoints (`openInterest/history`, `longShortRatio/history`, `liquidation/heatmap`, `liquidation/levels`, `liquidation/statistics`). Requires HMAC-SHA256 signature (`API Key permission: Read`). A single-symbol query still returns an array; unsupported or unknown pairs return `[]`.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair in uppercase, e.g. `BTC-USDT`; omit or pass empty string for all supported pairs |

**Response `data` — array of chart support objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair supporting at least one analytics chart |
| `chartSupport` | object | Chart availability flags for the symbol |
| `chartSupport.liquidationHeatmap` | boolean | Whether `liquidation/heatmap` (§12) is supported |
| `chartSupport.liquidationLevels` | boolean | Whether `liquidation/levels` (§13) is supported |
| `chartSupport.openInterestHistory` | boolean | Whether `openInterest/history` (§10) is supported |
| `chartSupport.liquidationStatistics` | boolean | Whether `liquidation/statistics` (§14) is supported |
| `chartSupport.longShortRatio` | boolean | Whether `longShortRatio/history` (§11) is supported |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "symbol": "BTC-USDT",
      "chartSupport": {
        "liquidationHeatmap": true,
        "liquidationLevels": true,
        "openInterestHistory": true,
        "liquidationStatistics": true,
        "longShortRatio": true
      }
    }
  ]
}
```

---

## 10. Open Interest History

`GET /openApi/swap/v1/openInterest/history`

Rate limit: 2/s per UID.

Queries historical open interest time-series points and period change rates for a chart-supported perpetual pair (`API Key permission: Read`). Query `/openApi/swap/v1/quote/chartSymbols` first to check supported symbols. `points` are sorted by `time` ascending.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Query time range: `1h`, `4h`, `12h`, `1d`, `1w`, `1M`, `3M`, or `1y` (e.g. `1d`) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair symbol |
| `interval` | string | Requested time range, e.g. `1d` |
| `updateTime` | int64 | Data publication timestamp in milliseconds |
| `refreshSeconds` | int64 | Suggested client refresh interval in seconds (e.g. `300`) |
| `startTime` | int64 | Start timestamp covered by returned data (ms) |
| `endTime` | int64 | End timestamp covered by returned data (ms) |
| `pointInterval` | string | Sampling interval of history points (e.g. `1h`), if supplied |
| `openInterest` | string | Latest open interest in base asset quantity (e.g., BTC for `BTC-USDT`, no contract multiplier; empty string if unavailable) |
| `openInterestValue` | string | Latest open interest notional value in quote currency (USDT/USDC, i.e. USD-denominated notional value; do not multiply again by contract face value or price; empty string if unavailable) |
| `changes` | array | Interval change statistics (`interval`, `changeRate`) |
| `points` | array | Chronological data points (`time` in ms ascending, `openInterest` in base asset quantity, `price`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "interval": "1d",
    "updateTime": 1794960000000,
    "refreshSeconds": 300,
    "startTime": 1794873600000,
    "endTime": 1794960000000,
    "pointInterval": "1h",
    "openInterest": "1000",
    "openInterestValue": "63500000",
    "changes": [
      {
        "interval": "1d",
        "changeRate": "0.02"
      }
    ],
    "points": [
      {
        "time": 1794873600000,
        "openInterest": "980",
        "price": "63000"
      },
      {
        "time": 1794877200000,
        "openInterest": "1000",
        "price": "63500"
      }
    ]
  }
}
```

---

## 11. Long Short Ratio History

`GET /openApi/swap/v1/longShortRatio/history`

Rate limit: 2/s per UID.

Queries historical long/short ratio series (`ACCOUNT`, `USER`, and/or `POSITION`) for a chart-supported perpetual pair (`API Key permission: Read`). Series follow fixed order (`ACCOUNT`, `USER`, `POSITION`); `points` within each series are sorted by `time` ascending.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Query time range: `12h`, `1d`, `1w`, `1M`, `3M`, or `1y` (e.g. `1d`) |
| `ratioType` | string | No | Ratio dimension: `ACCOUNT`, `USER`, or `POSITION`. Omit to return all three series |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair symbol |
| `interval` | string | Requested time range, e.g. `1d` |
| `updateTime` | int64 | Data publication timestamp in milliseconds |
| `refreshSeconds` | int64 | Suggested client refresh interval in seconds (e.g. `300`) |
| `startTime` | int64 | Start timestamp covered by returned data (ms) |
| `endTime` | int64 | End timestamp covered by returned data (ms) |
| `pointInterval` | string | Sampling interval of history points (e.g. `1h`), if supplied |
| `series` | array | Ratio series objects (`ratioType`, optional `sourceScope`/`exchange`, and `points[]` with `time` and `ratio`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "interval": "1d",
    "updateTime": 1794960000000,
    "refreshSeconds": 300,
    "startTime": 1794873600000,
    "endTime": 1794960000000,
    "pointInterval": "1h",
    "series": [
      {
        "ratioType": "ACCOUNT",
        "points": [
          {
            "time": 1794873600000,
            "ratio": "1.2"
          }
        ]
      }
    ]
  }
}
```

---

## 12. Liquidation Heatmap

`GET /openApi/swap/v1/liquidation/heatmap`

Rate limit: 1/s per UID.

Queries the liquidation model intensity 2D heatmap (`timeAxis` x `priceAxis`) along with reference price candles (`API Key permission: Read`). `intensityUnit` is always `modelIntensity` (relative model intensity, not raw USD liquidation volume). `timeAxis` and `priceAxis` are ascending; `points` are `[timeIndex, priceIndex, intensity]` with zero-based indices sorted by `(timeIndex ASC, priceIndex ASC)`.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Query time range: `12h`, `1d`, `1w`, `1M`, `3M`, or `1y` (e.g. `1d`) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair symbol |
| `interval` | string | Requested time range, e.g. `1d` |
| `updateTime` | int64 | Data publication timestamp in milliseconds |
| `refreshSeconds` | int64 | Suggested client refresh interval in seconds (e.g. `300`) |
| `startTime` | int64 | Start timestamp covered by returned data (ms) |
| `endTime` | int64 | End timestamp covered by returned data (ms) |
| `klineInterval` | string | Candle interval included with the heatmap, e.g. `1h` |
| `timeAxis` | array | Ascending array of Unix millisecond timestamps |
| `priceAxis` | array | Ascending array of price level strings |
| `points` | array | Array of `[timeIndex, priceIndex, intensity]` tuples (zero-based indices into `timeAxis` and `priceAxis`) |
| `maxIntensity` | string | Maximum intensity value in `points` (upper bound for heatmap color scale) |
| `intensityUnit` | string | Always `modelIntensity` |
| `klines` | array | Ascending candle objects (`time`, `open`, `high`, `low`, `close`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "interval": "1d",
    "updateTime": 1794960000000,
    "refreshSeconds": 300,
    "startTime": 1794873600000,
    "endTime": 1794960000000,
    "klineInterval": "1h",
    "timeAxis": [1794873600000, 1794877200000],
    "priceAxis": ["63000", "64000"],
    "points": [[0, 0, "10.5"], [1, 1, "20"]],
    "maxIntensity": "20",
    "intensityUnit": "modelIntensity",
    "klines": [
      {
        "time": 1794873600000,
        "open": "63500",
        "high": "64000",
        "low": "63000",
        "close": "63800"
      }
    ]
  }
}
```

---

## 13. Liquidation Levels

`GET /openApi/swap/v1/liquidation/levels`

Rate limit: 2/s per UID.

Queries liquidation model intensity distribution across price levels around `currentPrice` (`API Key permission: Read`). `points` are sorted by `price` ascending; `intensityUnit` is `modelIntensity`.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair symbol |
| `updateTime` | int64 | Data publication timestamp in milliseconds |
| `refreshSeconds` | int64 | Suggested client refresh interval in seconds (e.g. `300`) |
| `currentPrice` | string | Current reference price as a decimal string |
| `intensityUnit` | string | Always `modelIntensity` |
| `points` | array | Price-sorted level objects (`price`, `currentIntensity`, `cumulativeLong` [value below `currentPrice`, `"0"` at `currentPrice`, `null` above], `cumulativeShort` [value above `currentPrice`, `"0"` at `currentPrice`, `null` below]) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "updateTime": 1794960000000,
    "refreshSeconds": 300,
    "currentPrice": "63500",
    "intensityUnit": "modelIntensity",
    "points": [
      {
        "price": "63000",
        "currentIntensity": "10",
        "cumulativeLong": "10",
        "cumulativeShort": null
      },
      {
        "price": "63500",
        "currentIntensity": "0",
        "cumulativeLong": "0",
        "cumulativeShort": "0"
      },
      {
        "price": "64000",
        "currentIntensity": "20",
        "cumulativeLong": null,
        "cumulativeShort": "20"
      }
    ]
  }
}
```

---

## 14. Liquidation Statistics

`GET /openApi/swap/v1/liquidation/statistics`

Rate limit: 2/s per UID.

Queries historical long and short liquidation statistics and summary overview windows for a chart-supported perpetual pair (`API Key permission: Read`). `points` are sorted by `time` ascending.

**Request Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Query time range: `1h`, `4h`, `12h`, `1d`, `1w`, `1M`, `3M`, or `1y` (e.g. `1d`) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair symbol |
| `interval` | string | Requested time range, e.g. `1d` |
| `updateTime` | int64 | Data publication timestamp in milliseconds |
| `refreshSeconds` | int64 | Suggested client refresh interval in seconds (e.g. `300`) |
| `startTime` | int64 | Start timestamp covered by returned data (ms) |
| `endTime` | int64 | End timestamp covered by returned data (ms) |
| `pointInterval` | string | Sampling interval of history points (e.g. `1h`), if supplied |
| `overview` | array | Summary windows (`interval`, `longLiquidation`, `shortLiquidation`, `totalLiquidation`) |
| `points` | array | Chronological data points (`time` ascending, `longLiquidation`, `shortLiquidation`, `price`) |

**Example response:**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "interval": "1d",
    "updateTime": 1794960000000,
    "refreshSeconds": 300,
    "startTime": 1794873600000,
    "endTime": 1794960000000,
    "pointInterval": "1h",
    "overview": [
      {
        "interval": "1d",
        "longLiquidation": "100",
        "shortLiquidation": "200",
        "totalLiquidation": "300"
      }
    ],
    "points": [
      {
        "time": 1794873600000,
        "longLiquidation": "100",
        "shortLiquidation": "200",
        "price": "63500"
      }
    ]
  }
}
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
