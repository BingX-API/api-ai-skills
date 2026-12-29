# BingX Swap Market Data — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** None (no API key or signature) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Timestamp policy:** Public does not mean timestamp-free. Trading rules and historical trades require a current Unix millisecond `timestamp`, without an API key or signature. Contract information and server time do not list a request timestamp. Trading Schedule accepts only an optional `symbol`, with no `timestamp` or `recvWindow`. Other endpoints below accept optional `timestamp` and `recvWindow`; do not inject them globally.

Private trading and account APIs retain their authentication requirements.

---

## 1. Get Contract Info

`GET /openApi/swap/v2/quote/contracts`

Rate limit: 300/10s per IP.

Returns specifications for all available perpetual swap contracts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. BTC-USDT; omit for all |

**Response `data` — array of contract objects:**

| Field | Type | Description |
|-------|------|-------------|
| `contractId` | string | Unique contract identifier |
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `size` | string | Contract size (value per contract) |
| `quantityPrecision` | integer | Decimal places for order quantity |
| `pricePrecision` | integer | Decimal places for price |
| `feeRate` | string | Base fee rate (deprecated, use `makerFeeRate`/`takerFeeRate`) |
| `makerFeeRate` | float | Maker fee rate, e.g. `0.0002` = 0.02% |
| `takerFeeRate` | float | Taker fee rate, e.g. `0.0005` = 0.05% |
| `tradeMinLimit` | integer | Deprecated, use `tradeMinQuantity` |
| `tradeMinQuantity` | float | Minimum order quantity (in base asset), e.g. `0.0001` |
| `tradeMinUSDT` | float | Minimum order value (in USDT), e.g. `2` |
| `maxLongLeverage` | integer | Maximum leverage for long positions, e.g. `125` |
| `maxShortLeverage` | integer | Maximum leverage for short positions, e.g. `125` |
| `currency` | string | Settlement currency, e.g. `USDT` |
| `asset` | string | Base asset, e.g. `BTC` |
| `status` | integer | `1` = active, `0` = offline (for TradFi / non-crypto contracts, also check `tradingSchedule.marketStatus` for `pause` / `close` states) |
| `apiStateOpen` | string | API open position status: `"true"` or `"false"` |
| `apiStateClose` | string | API close position status: `"true"` or `"false"` |
| `brokerState` | string | Broker status: `"true"` or `"false"` |
| `launchTime` | integer | Launch time (ms timestamp) |
| `maintainTime` | integer | Maintenance time (ms timestamp, `0` = no maintenance) |
| `offTime` | integer | Offline time (ms timestamp, `0` = not offline) |

---

## 2. Order Book Depth

`GET /openApi/swap/v2/quote/depth`

Rate limit: 300/10s per IP.

Returns current order book bids and asks.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | integer | No | Default 20, optional value:[5, 10, 20, 50, 100, 500, 1000] |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `bids` | `[string, string][]` | `[price, quantity]` pairs, best bid first; quantity is in the contract's base-asset units, the same units as order `quantity` |
| `asks` | `[string, string][]` | `[price, quantity]` pairs, best ask first; same quantity units as `bids` |
| `bidsCoin` | `[string, string][]` | Base-asset bid levels; current responses return the same price/quantity levels as `bids` |
| `asksCoin` | `[string, string][]` | Base-asset ask levels; current responses return the same price/quantity levels as `asks` |
| `T` | integer | Response timestamp (Unix milliseconds); not a depth sequence number |

For BTC-USDT, quantity `0.01` means `0.01 BTC`, not contracts or USDT. Do not multiply an already base-asset quantity by `contracts.size` again. For bundled symbols, such as 1000PEPE, use that contract's asset unit consistently for price, depth and order quantity.

REST depth does not return `lastUpdateId`. It cannot supply a sequence baseline for `{symbol}@incrDepth`, and comparing REST and WebSocket responses does not establish that they represent the same book version. Follow the [incremental stream's initialization and recovery rules](../swap-ws-market/api-reference.md#how-to-maintain-incremental-depth-locally).

---

## 3. Recent Trades

`GET /openApi/swap/v2/quote/trades`

Rate limit: 300/10s per IP.

Returns the most recent public trades.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | integer | No | Documented default `500`, max `1000`. Current production observations return `1000` records both when omitted and when set to `1`; see the limitation below |

**Known limit behavior (production BTC-USDT, verified 2026-11-15):** the requested limit is not reliably enforced. Do not assume the returned count equals `limit` or infer a complete history from that count. This documents an observed server limitation, not a server-side fix or a guarantee for every symbol.

**Response `data` — array of trade objects:**

| Field | Type | Description |
|-------|------|-------------|
| `fillId` | string | Matching-trade identifier; preserve as a string and do not assume it is a unique deduplication key |
| `price` | string | Trade price |
| `qty` | string | Trade quantity |
| `quoteQty` | string | Quote asset quantity |
| `time` | integer | Trade timestamp (ms) |
| `ts` | integer | Trade timestamp (Unix milliseconds); current V2 maps it from the same trade-time source as `time` |
| `isBuyerMaker` | boolean | `true`: buyer is maker and seller is taker; `false`: buyer is taker |

Use `fillId` and `isBuyerMaker` for this V2 endpoint. The former `id` / `buyerMaker` descriptions do not match its current response; do not silently treat these names as interchangeable with other endpoints' fields. `qty` is base-asset quantity and `quoteQty` is quote-asset turnover.

---

## 4. Mark Price and Funding Rate

`GET /openApi/swap/v2/quote/premiumIndex`

Rate limit: 300/10s per IP.

Returns mark price, index price, and funding rate information, not a separate `premiumIndex` response field. Omit `symbol` to get all contracts.

This is the documented IP limit, not a guarantee of an exclusive per-endpoint quota.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |

**Response `data` (single object with `symbol`, or array when omitted):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `markPrice` | string | Current mark price |
| `indexPrice` | string | Current index price |
| `lastFundingRate` | string | Latest updated funding rate, as a decimal |
| `nextFundingTime` | int64 | Next funding settlement time as a Unix millisecond timestamp, not a countdown |
| `fundingIntervalHours` | int64 | Funding settlement cycle in hours: `1`, `2`, `4`, or `8` |
| `minFundingRate` | string | Lower funding rate limit as a decimal; `0.025` means 2.5% |
| `maxFundingRate` | string | Upper funding rate limit as a decimal; `0.025` means 2.5% |
| `updateTime` | int64 | Data update time as a Unix millisecond timestamp |

**Response example (illustrative, not current market data):**

```json
{
  "code": 0,
  "msg": "",
  "data": {
    "symbol": "BTC-USDT",
    "markPrice": "69836.0",
    "indexPrice": "69888.9",
    "lastFundingRate": "0.00010000",
    "nextFundingTime": 1773907200000,
    "fundingIntervalHours": 8,
    "minFundingRate": "-0.003000",
    "maxFundingRate": "0.003000",
    "updateTime": 1773878400000
  }
}
```

---

## 5. Funding Rate

`GET /openApi/swap/v2/quote/fundingRate`

Rate limit: 300/10s per IP.

Returns historical settled funding-rate records. It does not provide an estimated next-settlement funding rate or a `nextFundingTime` field. To query the next settlement time, use `premiumIndex.nextFundingTime`; a settlement time is not an estimated funding rate.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` (required by backend) |
| `startTime` | int64 | No | Start time in milliseconds |
| `endTime` | int64 | No | End time in milliseconds |
| `limit` | int32 | No | default: 100 maximum: 1000 |

**Response `data` — array of historical funding records (descending by `fundingTime`, latest first; omitting `startTime` and `endTime` returns the latest `100` settled records by default):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `fundingRate` | string | Settled funding rate for this record, as a decimal (e.g. `"0.0001"`) |
| `fundingTime` | integer | Historical settlement time (Unix milliseconds) |
| `markPrice` | string | Mark price associated with the historical funding record |

---

## 6. Kline / Candlestick Data

`GET /openApi/swap/v3/quote/klines`

Rate limit: 300/10s per IP.

Returns OHLCV candlestick data.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval. See values below. |
| `startTime` | integer | No | Start timestamp (ms). |
| `endTime` | integer | No | End timestamp (ms). |
| `limit` | integer | No | Number of candles. Default `500`. Max `1440` for `1m`; max `1000` for `3m`–`1M` (`1000` across all intervals on VST demo). |
| `timeZone` | string | No | Time zone offset: `0` (UTC+0, default) or `8` (UTC+8). |

**Valid `interval` values:**
`1m` `3m` `5m` `15m` `30m` `1h` `2h` `4h` `6h` `8h` `12h` `1d` `3d` `1w` `1M`

**Guaranteed Historical Lookback & Query Boundaries (descending order):**
- `1m`: last **360 days** (max `1440` per request; VST demo: last **14 days**, max `1000`)
- `3m` / `5m`: last **30 days** (max `1000`)
- `15m`: last **90 days** (max `1000`)
- `30m`: last **365 days** (max `1000`)
- `1h`: last **730 days** (max `1000`)
- `2h` / `4h` / `6h` / `8h` / `12h`: last **1095 days** (3 years, max `1000`)
- `1d` / `3d` / `1w` / `1M`: **since symbol listing** (max `1000`)
- Queries outside the available lookback window return `HTTP 200` with `{"code": 0, "msg": "", "data": []}`. Switch to a coarser interval (e.g., `1h` or `1d`) for longer historical lookbacks.
- **Rate Limit & `100410` Scenarios (`300/10s` per IP):** Distinguish the two `100410` responses — `{"code": 100410, "msg": "Too many requests, please retry later"}` indicates instant endpoint throttling (no unblock timestamp, not a 300s ban; reduce concurrency and retry with exponential backoff + jitter), whereas `IP rate limit exceeded` (or `IP rate limit exceeded. Please retry after <ms> (in <s>s).` during a temporary block up to 300s) with HTTP `Retry-After` (in seconds) indicates an IP rate limit; wait for `Retry-After` seconds or until the specified unblock time.

**Response `data` — array of candle objects:**

| Field | Type | Description |
|-------|------|-------------|
| `open` | string | Opening price |
| `high` | string | Highest price |
| `low` | string | Lowest price |
| `close` | string | Closing or latest price within the candle |
| `volume` | string | Base-asset traded quantity within the candle |
| `time` | integer | Candle opening time in Unix milliseconds |

Read these six named fields, not positional array indices. This endpoint does not return `closeTime`, quote-asset volume, trade count, or taker-volume fields. The currently forming candle may be returned; a successful response does not by itself certify candle finality or a publication delay.

---

## 7. Open Interest

`GET /openApi/swap/v2/quote/openInterest`

Rate limit: 300/10s per IP.

Returns the total open interest for a specified contract symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `openInterest` | string | Total open interest notional value in quote currency (USDT/USDC, i.e. USD-denominated notional value); no separate contract multiplier — do not multiply again by contract face value or price |
| `symbol` | string | Trading pair |
| `time` | integer | Timestamp (ms) |

---

## 8. 24h Ticker Price Change Statistics

`GET /openApi/swap/v2/quote/ticker`

Rate limit: 300/10s per IP.

Returns 24-hour rolling window price statistics. Omit `symbol` to get all contracts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |

**Response `data` (single object or array):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `priceChange` | string | Price change over 24h |
| `priceChangePercent` | string | Price change percentage over 24h |
| `lastPrice` | string | Latest trade price |
| `lastQty` | string | Quantity of last trade |
| `openPrice` | string | Opening price 24h ago |
| `highPrice` | string | Highest price in 24h |
| `lowPrice` | string | Lowest price in 24h |
| `volume` | string | Base asset volume in 24h |
| `quoteVolume` | string | Quote asset volume in 24h |
| `openTime` | integer | Start of 24h window (ms) |
| `closeTime` | integer | End of 24h window (ms) |
| `askPrice` | string | Current best ask price |
| `askQty` | string | Current best ask quantity |
| `bidPrice` | string | Current best bid price |
| `bidQty` | string | Current best bid quantity |

---

## 9. Best Bid/Ask Price (Book Ticker)

`GET /openApi/swap/v2/quote/bookTicker`

Rate limit: 300/10s per IP.

Returns the best (top-of-book) bid and ask price and quantity. Omit `symbol` to get all contracts.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT |

**Response `data` (single object or array):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `bidPrice` | string | Best bid price |
| `bidQty` | string | Best bid quantity |
| `askPrice` | string | Best ask price |
| `askQty` | string | Best ask quantity |
| `time` | integer | Timestamp (ms) |

---

## 10. Historical Trades

`GET /openApi/swap/v1/market/historicalTrades`

Rate limit: 300/10s per IP.

Query historical transaction records for a trading pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` (required by backend) |
| `timestamp` | int64 | Yes | Current Unix time in milliseconds; no signature required |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `fromId` | int64 | No | Starting trade ID (currently not effective; endpoint returns latest trades) |
| `limit` | int | No | Number of results, default 500, max 1000 (returns up to latest 1000 records per request) |

**Response `data` (array):**

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Transaction ID |
| `price` | string | Transaction price |
| `qty` | string | Transaction quantity |
| `quoteQty` | string | Turnover |
| `time` | int64 | Transaction time (ms) |
| `isBuyerMaker` | bool | Whether the buyer is the maker |

---

## 11. Mark Price Kline/Candlestick Data

`GET /openApi/swap/v1/market/markPriceKlines`

Rate limit: 300/10s per IP.

Query mark price kline/candlestick data.

This is the documented IP limit, not a guarantee of an exclusive per-endpoint quota.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT |
| `interval` | string | Yes | time interval, refer to field description |
| `startTime` | int64 | No | Start time in milliseconds |
| `endTime` | int64 | No | End time in milliseconds |
| `limit` | int64 | No | Default `500`. Max `1440` for `1m`; max `1000` for `3m`–`1M`. |
| `timeZone` | string | No | Time zone offset: `0` (UTC+0, default) or `8` (UTC+8). |

**Response `data` (array of candle objects, not positional arrays):**

| Field | Type | Description |
|-------|------|-------------|
| `open` | string | Open mark price (decimal string on the wire) |
| `close` | string | Close mark price (decimal string on the wire) |
| `high` | string | High mark price (decimal string on the wire) |
| `low` | string | Low mark price (decimal string on the wire) |
| `volume` | string | Volume (decimal string on the wire) |
| `openTime` | int64 | Opening timestamp, unit milliseconds |
| `closeTime` | int64 | K-line timestamp, unit milliseconds |

The time fields are `openTime` and `closeTime`; this response does not contain `time`.

**Guaranteed Historical Lookback & Query Boundaries:** Same per-interval guaranteed lookback windows as `/openApi/swap/v3/quote/klines` above (`1m`: 360d, `3m`/`5m`: 30d, `15m`: 90d, `30m`: 365d, `1h`: 730d, `2h`–`12h`: 1095d, `1d`–`1M`: since symbol listing). Out-of-range queries return `HTTP 200` with `{"code": 0, "msg": "", "data": []}`.

**Response example (illustrative structure, not current market data):**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "open": "0.7034",
      "close": "0.7065",
      "high": "0.7081",
      "low": "0.7033",
      "volume": "635494.00",
      "openTime": 1705820520000,
      "closeTime": 1705820520000
    }
  ]
}
```

---

## 12. Symbol Price Ticker

`GET /openApi/swap/v1/ticker/price`

Rate limit: 300/10s per IP.

Get the latest price for a symbol or all symbols.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | There must be a hyphen/ "-" in the trading pair symbol. eg: BTC-USDT. If omitted, returns all symbols |

**Response `data` (single object or array):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `price` | string | Latest price |
| `time` | int64 | Matching engine time (ms) |

---

## 13. Trading Rules

`GET /openApi/swap/v1/tradingRules`

Rate limit: 5/10s per IP.

Query trading rules and limits for a contract.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. BTC-USDT. Please use uppercase letters. If not provided, information for all trading pairs will be returned |
| `timestamp` | int64 | Yes | Current Unix time in milliseconds; no signature required |
| `recvWindow` | int64 | No | Request validity window in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `minSizeCoin` | string | Minimum order quantity in coin |
| `minSizeUsd` | string | Minimum order amount in USDT |
| `maxNumOrder` | string | Maximum open order count for this USDT-M contract, currently `"200"`; includes limit, market, trigger, trailing, take-profit, stop-loss, and trailing TP/SL orders. `STOP_MARKET` and `TAKE_PROFIT_MARKET` also count toward this limit. Use the returned value rather than hard-coding the limit. |
| `protectionThreshold` | string | Spread protection threshold |
| `buyMaxPrice` | string | Upper limit ratio for limit buy price |
| `buyMinPrice` | string | Lower limit ratio for limit buy price |
| `sellMaxPrice` | string | Upper limit ratio for limit sell price |
| `sellMinPrice` | string | Lower limit ratio for limit sell price |
| `marketRatio` | string | Price tolerance ratio for market orders |

---

## 14. Get Server Time

`GET /openApi/swap/v2/server/time`

Rate limit: 10/s per IP.

Get the server timestamp.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `serverTime` | int64 | Server time in milliseconds |

---

## 15. Trading Schedule

`GET /openApi/swap/v1/quote/tradingSchedule`

Rate limit: 300/10s per IP.

Query scheduled trading intervals and current market status for non-crypto (TradFi) perpetual contracts. The limit is IP-based, not UID-based; whether the allowance is shared across endpoints is not confirmed. Do not assume an exclusive quota for this endpoint.

**Environment and authentication:** PROD only at `https://open-api.bingx.com`; VST is unsupported (HTTP 404). This public GET needs no API key, `timestamp`, `recvWindow`, or `signature`. Pass the optional parameter in the URL query string.

**Eligibility:** Only online or paused non-crypto contracts supported by Open API are included. Omit `symbol` to query all eligible contracts. Specifying a pre-listing, delisted, cryptocurrency, or otherwise unsupported contract returns `109419`.

**Fixed window:** 7 complete calendar days starting at 00:00 today in UTC+08:00, not 168 hours from the request time. No custom range is supported. Sending `startTime` or `endTime`, including an empty value or `0`, returns `109400`; remove the parameter entirely.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Eligible non-crypto contract, e.g. `NCSKMSFT2USD-USDT`; omit for all eligible contracts |

**Response `data` - always an array, including for a single symbol:**

| Field | Type | Description |
|-------|------|-------------|
| `data[].symbol` | string | Contract symbol |
| `data[].contractType` | string | `nonCryptoForex`, `nonCryptoCommodity`, `nonCryptoStock`, or `nonCryptoStockIndex` |
| `data[].marketStatus` | string | `open`: market open; `close`: market closed or in a Rebase halt, pre-open, or recovery phase; `pause`: manually paused by the platform |
| `data[].timeZone` | string | Fixed trading calendar time zone: `UTC+08:00` |
| `data[].updateTime` | int64 | Contract configuration update time in Unix milliseconds, not the request time; `0` if no update time is available |
| `data[].sessions` | array | Scheduled trading and non-trading intervals across the fixed 7-day window |
| `data[].sessions[].startTime` | int64 | Unix milliseconds, inclusive start |
| `data[].sessions[].endTime` | int64 | Unix milliseconds, exclusive end |
| `data[].sessions[].type` | string | `REGULAR`: scheduled trading; `NO_TRADING`: scheduled non-trading |

Intervals are half-open `[startTime, endTime)` and returned in chronological order. Adjacent intervals of the same type may be merged; there is not necessarily one entry per day. All timestamps are Unix milliseconds, while `timeZone` defines the calendar used for the window.

`REGULAR` does not guarantee current tradability: also check `marketStatus` and other restrictions. An already-listed contract in a Rebase pre-open phase has `marketStatus=close`; this is not a pre-listing contract, which is excluded from this endpoint. `updateTime` is not a request timestamp or a guarantee that the market is currently open.

**Response example (structure only; current values must come from the actual response):**

```json
{
  "code": 0,
  "msg": "",
  "data": [
    {
      "symbol": "NCSKMSFT2USD-USDT",
      "contractType": "nonCryptoStock",
      "marketStatus": "open",
      "timeZone": "UTC+08:00",
      "updateTime": 1792045615000,
      "sessions": [
        {
          "startTime": 1793548800000,
          "endTime": 1794153600000,
          "type": "REGULAR"
        }
      ]
    }
  ]
}
```

**Endpoint-specific errors:**

| Code | Action |
|------|--------|
| `109400` | Remove `startTime` and `endTime`; use the fixed calendar window |
| `109419` | Check that the symbol is an eligible online or paused non-crypto contract supported by Open API |

---

## Common Error Codes

Common errors for public market requests. Authentication errors belong to private APIs; if a public request receives one, verify the endpoint and routing instead of adding credentials or a signature.

| Code | Description |
|------|-------------|
| `100410` | Request rate limit exceeded. Reduce request frequency and retry after the cooldown period. |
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
| `110206` | TP/SL order count has reached the limit. Cancel open orders that are no longer needed before submitting new orders, subject to user confirmation. For USDT-M, check `maxNumOrder` in [Trading Rules](#13-trading-rules). |
| `110400` | The submitted order parameters do not meet the requirements. Verify price, quantity, etc. |
| `110500` | Order system busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
