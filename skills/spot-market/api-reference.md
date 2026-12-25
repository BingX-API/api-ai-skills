# BingX Spot Market Data — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** None (public endpoints) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

No API key or signature is required for public spot market data. Public spot market endpoints do not require a request `timestamp` (`common/symbols` and `v1/market/depth` accept optional `timestamp` and `recvWindow`; do not inject them globally).

- **Current Official Endpoints (§1–§10):** Use the eight `spot/v2/quote/*` endpoints together with `spot/v1/common/symbols` and `spot/v1/market/depth` for all new integrations.
- **Legacy / Historical Endpoints (§11–§18):** Earlier `spot/v1|v2/market|ticker/*` and `market/his/v1/*` routes remain available for backward compatibility and are documented in §11–§18 with their recommended replacements.

---

## Part I — Current Official Endpoints

## 1. Spot Trading Symbols

`GET /openApi/spot/v1/common/symbols`

Rate limit: 500/10s per IP.

Returns trading rules and listing/API status for all spot trading pairs, or for a single pair when `symbol` is provided. Response order is unordered; match client-side by `symbol`.

> **Pre-Trade Status Check:** Listing `status` and API buy/sell switches are independent conditions. Before buying, verify both `status=1` and `apiStateBuy=true`; before selling, verify trading `status` and `apiStateSell=true`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair in uppercase hyphenated format, e.g. `BTC-USDT`. Omit for all symbols |
| `timestamp` | int64 | No | Optional request timestamp in milliseconds |
| `recvWindow` | int64 | No | Optional request validity window in milliseconds |

**Response `data.symbols` — array of symbol objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `tickSize` | float64 | Minimum price increment |
| `stepSize` | float64 | Minimum quantity increment |
| `minQty` | float64 | Deprecated; derive via `minNotional / price` |
| `maxQty` | float64 | Deprecated; derive via `maxNotional / price` |
| `minNotional` | float64 | Minimum order notional value (quote asset) |
| `maxNotional` | float64 | Maximum order notional value (quote asset) |
| `maxMarketNotional` | float64 | Maximum notional amount allowed for a single market order |
| `status` | int64 | `0` offline, `1` online, `5` pre-open, `10` accessed, `25` suspended, `29` pre-delisted, `30` delisted |
| `apiStateBuy` | boolean | Whether API buy orders are enabled (check together with `status`) |
| `apiStateSell` | boolean | Whether API sell orders are enabled (check together with `status`) |
| `timeOnline` | int64 | Listing timestamp in milliseconds |
| `offTime` | int64 | Delisting timestamp in milliseconds |
| `maintainTime` | int64 | Maintenance timestamp in milliseconds |
| `displayName` | string | Display pair name |

---

## 2. Order Book

`GET /openApi/spot/v1/market/depth`

Rate limit: 500/10s per IP.

Returns current order book bids and asks for a specified trading pair.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | int64 | No | Number of levels per side. Default `20`, max `1000` |
| `timestamp` | int64 | No | Optional request timestamp in milliseconds |
| `recvWindow` | int64 | No | Optional request validity window in milliseconds |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `bids` | `[string, string][]` | `[price, quantity]` pairs, best bid first |
| `asks` | `[string, string][]` | `[price, quantity]` pairs, best ask first |
| `ts` | int64 | Order book snapshot timestamp (ms) |
| `lastUpdateId` | int64 | Latest order book update ID |

---

## 3. Order Book Aggregation

`GET /openApi/spot/v2/quote/depth`

Rate limit: 500/10s per IP.

Returns an aggregated order book depth grouped by configurable price precision steps (`step0`–`step5`). Uses standard uppercase hyphenated `symbol` format (`BTC-USDT`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase hyphenated format, e.g. `BTC-USDT` |
| `type` | string | Yes | Aggregation precision step: `step0` (default/highest precision) through `step5` (`10` to `100000` times precision) |
| `limit` | int64 | No | Query depth levels. Default `20`, up to `1024` levels returned |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `bids` | `[string, string][]` | Buy depth `[price, quantity]` pairs, best bid first |
| `asks` | `[string, string][]` | Sell depth `[price, quantity]` pairs, best ask first |
| `ts` | int64 | Snapshot timestamp in milliseconds |

---

## 4. Recent Trades List

`GET /openApi/spot/v2/quote/trades`

Rate limit: 500/10s per IP.

Retrieves the most recent public market trades for a specified symbol.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | int64 | No | Number of trades. Default `100`, max `500` |

**Response `data` — array of trade objects:**

| Field | Type | Description |
|-------|------|-------------|
| `id` | int64 | Transaction / trade ID |
| `price` | float64 | Execution price in quote currency |
| `qty` | float64 | Executed quantity in base asset |
| `time` | int64 | Trade timestamp in milliseconds |
| `buyerMaker` | boolean | `true` if the buyer was the maker |

---

## 5. Historical Trades

`GET /openApi/spot/v2/quote/historicalTrades`

Rate limit: 500/10s per IP.

Returns historical public trades for a specified symbol, with optional pagination backward/forward from a trade ID (`fromId`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `limit` | int64 | No | Number of trades. Default `100`, max `1000` |
| `fromId` | string | No | The last recorded `tid` cursor |

**Response `data` — array of historical trade objects:**

| Field | Type | Description |
|-------|------|-------------|
| `tid` | string | Trade ID |
| `t` | int64 | Trade timestamp in milliseconds |
| `ms` | int32 | Trade side: `1` = Buy, `2` = Sell |
| `s` | string | Trading pair symbol, e.g. `BTC-USDT` |
| `p` | float64 | Trade price |
| `v` | float64 | Trade quantity |

---

## 6. Kline / Candlestick Data

`GET /openApi/spot/v2/quote/klines`

Rate limit: 500/10s per IP.

Returns OHLCV candlestick data for a specified symbol. Defaults to `500` candles in descending time order with `timeZone=8` (UTC+8).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval: `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d`, `3d`, `1w`, `1M` |
| `startTime` | int64 | No | Start timestamp in milliseconds |
| `endTime` | int64 | No | End timestamp in milliseconds |
| `timeZone` | int32 | No | Time zone offset: `0` (UTC+0) or `8` (UTC+8, **default `8`**) |
| `limit` | int64 | No | Default `500`. Max per request varies by interval: `1440` (`1m`), `1200` (`3m`/`5m`/`2h`/`6h`), `1080` (`8h`), `720` (`12h`), `1000` (other intervals) |

**Response `data` — array of 8-element candle arrays:**

| Index | Type | Description |
|-------|------|-------------|
| `[0]` | int64 | `openTime` — Kline start time (ms) |
| `[1]` | float64 | `open` — Opening price |
| `[2]` | float64 | `high` — Highest price |
| `[3]` | float64 | `low` — Lowest price |
| `[4]` | float64 | `close` — Closing price |
| `[5]` | float64 | `volume` — Trading volume in base asset |
| `[6]` | int64 | `closeTime` — Kline close time (ms) |
| `[7]` | float64 | `quoteVolume` — Trading volume in quote asset |

**Guaranteed Historical Lookback & Query Boundaries (descending order):**
- `1m`: last **7 days** (max `1440`); `3m`: last **30 days** (max `1200`); `5m`: last **45 days** (max `1200`); `15m`: last **180 days** (max `1000`)
- `30m`–`12h`: last **360 days** (`30m`/`1h`/`4h` max `1000`, `2h`/`6h` max `1200`, `8h` max `1080`, `12h` max `720`)
- `1d`: last **365 days** (max `1000`); `3d`: last **1080 days**; `1w`: last **2500 days**; `1M`: **since symbol listing**
- Queries outside the supported range return business error **`code=100204`** (not an empty array). For older `1m`–`1d` history, query Historical K-line (`quote/historicalKlines`, §7).

---

## 7. Historical K-line

`GET /openApi/spot/v2/quote/historicalKlines`

Rate limit: 500/10s per IP.

Returns extended historical candlestick data (fixed to UTC+8 buckets; `timeZone` parameter is not supported).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair in uppercase, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval (same enum as §6) |
| `startTime` | int64 | No | Start timestamp in milliseconds. When `startTime` is provided, candles return in **ascending** time order and advance by `startTime + limit * interval` |
| `endTime` | int64 | No | End timestamp in milliseconds (used for descending queries when `startTime` is omitted) |
| `limit` | int64 | No | Number of candles. Default `500`, max `1000` (values `> 1000` return a parameter error) |

**Response `data` — array of 8-element candle arrays (same element positions `[0]`–`[7]` as §6):**

| Index | Description |
|-------|-------------|
| `[0]`–`[7]` | `[openTime, open, high, low, close, volume, closeTime, quoteVolume]` |

**Guaranteed Historical Lookback & Query Boundaries (fixed UTC+8):**
- `1m` / `3m` / `5m` / `15m`: **365+ days** (available from `2025-01-01` onward)
- `30m` / `1h` / `2h` / `4h` / `6h` / `8h` / `12h`: **730+ days** (available from `2024-02-24` onward)
- `1d`: available from **`2024-01-01` (UTC+8)** onward
- `3d` / `1w` / `1M`: last **720 days** (~2 years; for older `3d`/`1w`/`1M` history, use `/openApi/spot/v2/quote/klines` §6)
- Queries outside the valid historical window return business error **`code=100204`**.

---

## 8. 24hr Ticker Price Change Statistics

`GET /openApi/spot/v2/quote/ticker`

Rate limit: 500/10s per IP.

Returns 24-hour rolling window price change statistics. Omit `symbol` to return statistics for all symbols.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`. Returns data for all symbols if omitted |

**Response `data` — array of 24hr ticker objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `openPrice` | float64 | Opening price 24h ago |
| `highPrice` | float64 | Highest price in the last 24h |
| `lowPrice` | float64 | Lowest price in the last 24h |
| `lastPrice` | float64 | Latest trade price |
| `priceChange` | float64 | Absolute price change over the last 24h |
| `priceChangePercent` | string | Percentage price change over the last 24h (e.g. `"2.91%"`) |
| `volume` | float64 | Base asset trading volume in 24h |
| `quoteVolume` | float64 | Quote asset trading volume in 24h |
| `openTime` | int64 | Start of 24h ticker window (ms) |
| `closeTime` | int64 | End of 24h ticker window (ms) |
| `bidPrice` | float64 | Best bid price |
| `bidQty` | float64 | Best bid quantity |
| `askPrice` | float64 | Best ask price |
| `askQty` | float64 | Best ask quantity |

---

## 9. Symbol Price Ticker

`GET /openApi/spot/v2/quote/price`

Rate limit: 500/10s per IP.

Returns the latest market price for a specified symbol, or all symbols when `symbol` is omitted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`; omit to return all symbols |

**Response `data` — array of price ticker objects:**

| Field | Type | Description |
|-------|------|-------------|
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `timestamp` | int64 | Latest trade/event timestamp in milliseconds |
| `price` | string | Latest trade price |

---

## 10. Symbol Order Book Ticker

`GET /openApi/spot/v2/quote/bookTicker`

Rate limit: 500/10s per IP.

Returns the best bid and best ask price and quantity on the order book for a specified symbol, or all symbols when `symbol` is omitted.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`; omit to return all symbols |

**Response `data` — array of book ticker objects:**

| Field | Type | Description |
|-------|------|-------------|
| `time` | int64 | Data update timestamp in milliseconds |
| `symbol` | string | Trading pair, e.g. `BTC-USDT` |
| `bidPrice` | string | Best bid price |
| `bidQty` | string | Best bid quantity |
| `askPrice` | string | Best ask price |
| `askQty` | string | Best ask quantity |

---

## Part II — Legacy / Historical Endpoints

> **Migration Guidance:** Sections 11–18 document historical Spot market routes retained for backward compatibility. Prefer the corresponding `/openApi/spot/v2/quote/*` endpoints in §3–§10 for all new code.

## 11. [Legacy] Query Aggregated Depth

`GET /openApi/spot/v2/market/depth`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/depth` (§3) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` (historically also accepted `BTC_USDT`) |
| `type` | string | Yes | Depth aggregation precision step: `step0` through `step5` |
| `limit` | int64 | No | Depth limit, default `20`, max `1000` |

**Response `data`:** Returns `{ bids, asks, ts, lastUpdateId }` (`[price, quantity]` string pairs).

---

## 12. [Legacy] Query Recent Trades

`GET /openApi/spot/v1/market/trades`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/trades` (§4) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | int64 | No | Number of trades, default `100`, max `500` |

**Response `data`:** Array of `{ id, price, qty, time, buyerMaker }` objects (descending by `id` and `time`).

---

## 13. [Legacy] Query Historical Trades

`GET /openApi/market/his/v1/trade`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/historicalTrades` (§5) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `limit` | int64 | No | Number of trades, default `500`, max `1000` |
| `fromId` | string | No | Trade ID cursor |

**Response `data`:** Array of `{ tid, t, ms, s, p, v }` objects (`t` in ms, `ms` maker/side flag `1` or `2`).

---

## 14. [Legacy] Query Klines

`GET /openApi/spot/v2/market/kline`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/klines` (§6) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval (`1m`–`1M`, same enum as §6) |
| `startTime` | int64 | No | Start timestamp in milliseconds |
| `endTime` | int64 | No | End timestamp in milliseconds |
| `limit` | int64 | No | Default `500`, max `1440` (same per-interval caps and retention boundaries as §6; out-of-range returns `100204`) |
| `isRawData` | boolean | No | Whether to return raw unadjusted kline data (default `false`) |
| `timeZone` | int64 | No | Time zone offset in hours: `0` or `8` (default `8`) |

**Response `data`:** Array of 8-element candle arrays `[openTime, open, high, low, close, volume, closeTime, quoteVolume]`.

---

## 15. [Legacy] Query Historical Klines

`GET /openApi/market/his/v1/kline`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/historicalKlines` (§7) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | Trading pair, e.g. `BTC-USDT` |
| `interval` | string | Yes | Candle interval (`1m`–`1M`, same enum and historical boundaries as §7; out-of-range returns `100204`) |
| `startTime` | int64 | No | Start timestamp in milliseconds (returns ascending advancing by `startTime + limit * interval` when provided) |
| `endTime` | int64 | No | End timestamp in milliseconds |
| `limit` | int64 | No | Default `500`, max `1000` (fixed UTC+8) |

**Response `data`:** Array of 8-element candle arrays `[openTime, open, high, low, close, volume, closeTime, quoteVolume]`.

---

## 16. [Legacy] Query 24h Ticker

`GET /openApi/spot/v1/ticker/24hr`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/ticker` (§8) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`; omit for all symbols |

**Response `data`:** Array of 24hr ticker objects (same fields as §8).

---

## 17. [Legacy] Query Latest Price

`GET /openApi/spot/v2/ticker/price`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/price` (§9) for new integrations.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`; omit for all symbols (returns `timestamp=0` when omitted) |

**Response `data`:** Array of `{ symbol, timestamp, price }` objects.

---

## 18. [Legacy] Query Book Ticker

`GET /openApi/spot/v1/ticker/bookTicker`

Rate limit: 500/10s per IP.

> **Legacy Endpoint:** Prefer `/openApi/spot/v2/quote/bookTicker` (§10) for new integrations. Note that this legacy endpoint returns `bidVolume` / `askVolume` (plus `eventType`), whereas `/openApi/spot/v2/quote/bookTicker` returns `bidQty` / `askQty`.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | No | Trading pair, e.g. `BTC-USDT`; omit for all symbols |

**Response `data`:** Array of `{ eventType, time, symbol, bidPrice, bidVolume, askPrice, askVolume }` objects.

---

## Common Error Codes

Common errors for public market requests. Authentication errors belong to private APIs; if a public request receives one, verify the endpoint and routing instead of adding credentials or a signature.

| Code | Description |
|------|-------------|
| `100410` | Request rate limit exceeded. Inspect `msg`: if `"Too many requests, please retry later"`, use exponential backoff; if an unblock timestamp is present, wait until the specified unblock time. |
| `100421` | Null timestamp or timestamp mismatch with server time. Ensure your local clock is synchronized. |
| `100500` | System busy or query failed. Please retry later. |

Spot-specific error codes:

| Code | Description |
|------|-------------|
| `100202` | Account balance is insufficient. Add funds and retry. |
| `100204` | Requested data not found — symbol does not exist, no data in queried time range, or time span outside supported lookback window. |
| `100400` | Request parameter error or resource not found — missing required parameter, invalid symbol format, invalid interval, or order does not exist. |
| `100404` | Order does not exist. The order may have been filled or cancelled. |
| `100440` | Order price deviates too much from market price, triggering price protection. Adjust the price. |
| `100441` | Account is abnormal or advanced identity verification is required. Complete KYC or contact support. |
| `100490` | Spot trading pair is offline. Check status via `/openApi/spot/v1/common/symbols`. |
| `101402` | This account does not support trading of this pair. Verify account permissions and pair status. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
