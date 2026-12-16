# BingX Spot Market Data — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** None (public endpoints) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

No API key or signature is required for public spot market data. The current public API documentation requires no request `timestamp`: trading symbols (section 1) and order book depth v1 (section 2) list optional `timestamp` (Unix milliseconds) and `recvWindow`. Do not inject them globally. Private APIs retain their authentication requirements. The legacy paths in sections 3-10 still require a separate mapping review against the current API documentation.

---

## 1. Get Spot Trading Symbols

`GET /openApi/spot/v1/common/symbols`

Rate limit: 1/s per IP.

Returns specifications for all available spot trading pairs. Optionally filter by symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`. Omit for all symbols. |

**Response `data.symbols` — array of symbol objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `minQty` | float | Minimum order quantity (base asset) |
| `maxQty` | float | Maximum order quantity (base asset) |
| `minNotional` | float | Minimum order value (quote asset) |
| `maxNotional` | float | Maximum order value (quote asset) |
| `status` | integer | Symbol status: `1` = active, `0` = inactive |
| `tickSize` | float | Minimum price increment |
| `stepSize` | float | Minimum quantity increment |

---

## 2. Order Book Depth (v1)

`GET /openApi/spot/v1/market/depth`

Rate limit: 1/s per IP.

Returns current order book bids and asks for a trading pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | integer | No | Number of levels. Default `20`. Max `1000`. |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `bids` | `[string, string][]` | `[price, quantity]` pairs, best bid first |
| `asks` | `[string, string][]` | `[price, quantity]` pairs, best ask first |
| `ts` | integer | Timestamp (ms) |
| `lastUpdateId` | integer | Order book snapshot sequence ID |

---

## 3. Order Book Aggregation (v2)

`GET /openApi/spot/v2/market/depth`

Rate limit: 500/10s per IP.

Returns an aggregated order book with configurable price precision. Note: this endpoint uses underscore symbol format (e.g. `BTC_USDT`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in underscore format, e.g. `BTC_USDT` |
| `limit` | integer | No | Number of depth levels to return (optional, default `20`, max `1000`) |
| `type` | string | No | Precision type: `step0` (highest precision) through `step5` (lowest) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `bids` | `[string, string][]` | `[price, quantity]` pairs, best bid first |
| `asks` | `[string, string][]` | `[price, quantity]` pairs, best ask first |
| `ts` | integer | Timestamp (ms) |
| `lastUpdateId` | integer | Order book snapshot sequence ID |

---

## 4. Recent Trades

`GET /openApi/spot/v1/market/trades`

Rate limit: 1/s per IP.

Returns the most recent public trades for a symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | integer | No | Number of trades. Default `100`. Max `500`. |

**Response `data` — array of trade objects (descending by `id` and `time`, latest first):**

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | Trade ID |
| `price` | float | Trade price |
| `qty` | float | Trade quantity (base asset) |
| `time` | integer | Trade timestamp (ms) |
| `buyerMaker` | boolean | `true` if the buyer was the maker |

---

## 5. Kline / Candlestick Data (v2)

`GET /openApi/spot/v2/market/kline`

Rate limit: 500/10s per IP.

Returns OHLCV candlestick data for a symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval. See values below. |
| `startTime` | integer | No | Start timestamp (ms). |
| `endTime` | integer | No | End timestamp (ms). |
| `limit` | integer | No | Default `500`. Max per request varies by interval: `1440` (`1m`), `1200` (`3m`/`5m`/`2h`/`6h`), `1080` (`8h`), `720` (`12h`), `1000` (other intervals). |
| `isRawData` | boolean | No | Whether to return raw unadjusted kline data. |
| `timeZone` | string | No | Time zone offset: `0` (UTC+0) or `8` (UTC+8, **default `8`**). |

**Valid `interval` values:**
`1m` `3m` `5m` `15m` `30m` `1h` `2h` `4h` `6h` `8h` `12h` `1d` `3d` `1w` `1M`

**Response `data` — array of candles (each candle is an array):**

| Index | Description |
|-------|-------------|
| `[0]` | Open time (ms) |
| `[1]` | Open price |
| `[2]` | High price |
| `[3]` | Low price |
| `[4]` | Close price |
| `[5]` | Volume (base asset) |
| `[6]` | Close time (ms) |
| `[7]` | Quote asset volume |

**Guaranteed Historical Lookback & Query Boundaries (descending order):**
- `1m`: last **7 days** (max `1440`); `3m`: last **30 days** (max `1200`); `5m`: last **45 days** (max `1200`); `15m`: last **180 days** (max `1000`)
- `30m`–`12h`: last **360 days** (`30m`/`1h`/`4h` max `1000`, `2h`/`6h` max `1200`, `8h` max `1080`, `12h` max `720`)
- `1d`: last **365 days** (max `1000`); `3d`: last **1080 days**; `1w`: last **2500 days**; `1M`: **since symbol listing**
- Queries outside the supported range return business error **`code=100204`** (not an empty array). For older `1m`–`1d` history, use `/openApi/market/his/v1/kline` (§9).

---

## 6. 24h Ticker Price Change Statistics

`GET /openApi/spot/v1/ticker/24hr`

Rate limit: 500/10s per IP.

Returns 24-hour rolling window price statistics. Omit `symbol` to get all trading pairs.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair. Omit for all symbols. |

**Response `data` — array of ticker objects (unordered when `symbol` is omitted):**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `openPrice` | float | Opening price 24h ago |
| `highPrice` | float | Highest price in 24h |
| `lowPrice` | float | Lowest price in 24h |
| `lastPrice` | float | Latest trade price |
| `volume` | float | Base asset volume in 24h |
| `quoteVolume` | float | Quote asset volume in 24h |
| `openTime` | integer | Start of 24h window (ms) |
| `closeTime` | integer | End of 24h window (ms) |
| `bidPrice` | float | Current best bid price |
| `bidQty` | float | Current best bid quantity |
| `askPrice` | float | Current best ask price |
| `askQty` | float | Current best ask quantity |
| `priceChange` | string | Absolute price change over 24h |
| `priceChangePercent` | string | Price change percentage over 24h |

---

## 7. Symbol Price Ticker

`GET /openApi/spot/v2/ticker/price`

Rate limit: 500/10s per IP.

Returns the latest price (`TradePriceV2Vo`) for a symbol or all symbols.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`. Omit to query all symbols. |

**Response `data` — array of V2 price ticker objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair |
| `timestamp` | integer | Latest price timestamp (ms) |
| `price` | string | Latest trade price |

---

## 8. Symbol Order Book Ticker (Best Bid/Ask)

`GET /openApi/spot/v1/ticker/bookTicker`

Rate limit: 500/10s per IP.

Returns the best (top-of-book) bid and ask price and quantity for a symbol or all symbols.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`. Omit to query all symbols. |

**Response `data` — array of order book ticker objects (unordered when `symbol` is omitted):**

| Field | Type | Description |
|-------|------|-------------|
| `eventType` | string | Data type identifier |
| `time` | integer | Timestamp (ms) |
| `symbol` | string | Trading pair |
| `bidPrice` | string | Best bid price |
| `bidVolume` | string | Best bid quantity |
| `askPrice` | string | Best ask price |
| `askVolume` | string | Best ask quantity |

---

## 9. Historical Klines

`GET /openApi/market/his/v1/kline`

Rate limit: 1/s per IP.

Returns historical candlestick data (available starting from `2024-01-01`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval. Same values as Klines (§5). |
| `startTime` | integer | No | Start timestamp (ms). When `startTime` is provided, results return in **ascending** order and advance by `startTime + limit × interval`. |
| `endTime` | integer | No | End timestamp (ms). Used for descending queries when `startTime` is omitted. |
| `limit` | integer | No | Number of candles. Default `500`. Max `1000` (values `> 1000` return a parameter error). |

**Response `data` — array of candles (same format as Klines §5):**

| Index | Description |
|-------|-------------|
| `[0]` | Open time (ms) |
| `[1]` | Open price |
| `[2]` | High price |
| `[3]` | Low price |
| `[4]` | Close price |
| `[5]` | Volume (base asset) |
| `[6]` | Close time (ms) |
| `[7]` | Quote asset volume |

**Guaranteed Historical Lookback & Query Boundaries (fixed UTC+8, no `timeZone` parameter):**
- `1m` / `3m` / `5m` / `15m`: **365+ days** (available from `2025-01-01` onward)
- `30m` / `1h` / `2h` / `4h` / `6h` / `8h` / `12h`: **730+ days** (available from `2024-02-24` onward)
- `1d`: available from **`2024-01-01` (UTC+8)** onward
- `3d` / `1w` / `1M`: last **720 days** (~2 years; for older `3d`/`1w`/`1M` history, use `/openApi/spot/v2/market/kline` §5)
- Queries outside the available historical window return business error **`code=100204`**.

---

## 10. Historical Trade Lookup

`GET /openApi/market/his/v1/trade`

Rate limit: 1/s per IP.

Returns older historical public trades (further back than Recent Trades endpoint).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | integer | No | Number of trades. Default `500`. Max `1000`. |
| `fromId` | string | No | The last recorded trade ID to fetch from. |

**Response `data` — array of historical trade objects (descending by `t` and `tid`, latest first):**

| Field | Type | Description |
|-------|------|-------------|
| `tid` | string | Trade ID |
| `t` | integer | Trade time (seconds) |
| `ms` | integer | Milliseconds component of trade time |
| `s` | string | Trading pair |
| `p` | float | Trade price |
| `v` | float | Trade volume |

---

## Common Error Codes

Common errors for public market requests. Authentication errors belong to private APIs; if a public request receives one, verify the endpoint and routing instead of adding credentials or a signature.

| Code | Description |
|------|-------------|
| `100410` | Request rate limit exceeded. Reduce request frequency and retry after the cooldown period. |
| `100421` | Null timestamp or timestamp mismatch with server time. Ensure your local clock is synchronized. |
| `100500` | System busy or query failed. Please retry later. |

Spot-specific error codes:

| Code | Description |
|------|-------------|
| `100202` | Account balance is insufficient. Add funds and retry. |
| `100204` | Requested data not found — symbol does not exist, no data in queried time range, or time span too wide. |
| `100400` | Request parameter error or resource not found — missing required parameter, invalid symbol format, invalid interval, or order does not exist. |
| `100404` | Order does not exist. The order may have been filled or cancelled. |
| `100440` | Order price deviates too much from market price, triggering price protection. Adjust the price. |
| `100441` | Account is abnormal or advanced identity verification is required. Complete KYC or contact support. |
| `100490` | Spot trading pair is offline. Check status via /openApi/spot/v1/common/symbols. |
| `101402` | This account does not support trading of this pair. Verify account permissions and pair status. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
