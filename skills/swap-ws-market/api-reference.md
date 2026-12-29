# BingX Swap WebSocket Market Data — API Reference

## Connection

**WebSocket URL:** `wss://open-api-swap.bingx.com/swap-market`

- All messages are GZIP compressed; client must decompress before parsing
- Server sends `Ping`; client must reply `Pong` to keep connection alive
- No authentication required for market data streams
- Maximum **600** concurrent WebSocket connections per IP

---

## Subscribe Market Depth Data

Push limited order book depth information.

### dataType Format

`{symbol}@depth{level}@{interval}`

Examples: `BTC-USDT@depth20@200ms`, `SOL-USDT@depth100@500ms`

BTC-USDT and ETH-USDT support 200ms push interval; other contracts use 500ms.

### Subscription Request

```json
{
  "id": "e745cd6d-d0f6-4a70-8d5a-043e4c741b40",
  "reqType": "sub",
  "dataType": "BTC-USDT@depth5@500ms"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-`. Depth level: 5, 10, 20, 50, 100. Interval: 200ms, 500ms |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| code | integer | Status code; `0` indicates success |
| dataType | string | Subscription channel identifier |
| ts | integer (int64) | Top-level Unix timestamp in milliseconds, assigned when the server constructs the message |
| data | object | Limited-depth payload containing only `asks` and `bids`; no `T` field |
| data.bids | array of string pairs | Bid side: `[[price, qty], ...]` sorted descending by price |
| data.asks | array of string pairs | Ask side: `[[price, qty], ...]` sorted ascending by price |

### Response Example

Illustrative message after GZIP decompression:

```json
{
  "code": 0,
  "dataType": "BTC-USDT@depth5@500ms",
  "ts": 1791849600123,
  "data": {
    "asks": [
      ["65001.0", "0.50"],
      ["65002.0", "0.80"],
      ["65003.0", "1.20"],
      ["65004.0", "0.60"],
      ["65005.0", "0.90"]
    ],
    "bids": [
      ["65000.0", "0.40"],
      ["64999.0", "0.70"],
      ["64998.0", "1.10"],
      ["64997.0", "0.30"],
      ["64996.0", "0.80"]
    ]
  }
}
```

### Timestamp Semantics

- `ts` is the server's Unix time in milliseconds when constructing the message. It is not the matching-engine time, the source order book's last-update time, or the exact network send time.
- Queuing, caching, and sending an already constructed message do not refresh `ts`.
- A newly constructed message gets a new `ts` even if the order book contents have not changed; a newer `ts` does not prove that the source order book changed.
- `client receive time - ts` alone cannot determine the age of the source order book data. The source data may already be old when the message is constructed; the difference also includes subsequent processing, queuing, caching, transport delays, and any client/server clock offset.
- With synchronized clocks, the difference measures only message construction to reception, not upstream delay before construction. There is no separate exact network-send timestamp in this message.
- These timestamp semantics apply only to this limited-depth channel, not to the `T` fields documented for other channels.

---

## Subscribe the Latest Trade Detail

Real-time push of trade details.

### dataType Format

`{symbol}@trade`

Example: `BTC-USDT@trade`

### Subscription Request

```json
{
  "id": "e745cd6d-d0f6-4a70-8d5a-043e4c741b40",
  "reqType": "sub",
  "dataType": "BTC-USDT@trade"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@trade`) |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| code | integer | `0` indicates success |
| dataType | string | `BTC-USDT@trade` |
| data | array of objects | Trade records; process every array element |
| data[].t | string | Trade ID, not a timestamp; preserve the full string without numeric conversion |
| data[].T | integer (int64) | Trade timestamp in milliseconds, distinct from `t` |
| data[].s | string | Symbol |
| data[].p | string | Trade price |
| data[].q | string | Trade quantity |
| data[].m | boolean | Is buyer the market maker |

### Response Example

Illustrative message after GZIP decompression:

```json
{
  "code": 0,
  "dataType": "BTC-USDT@trade",
  "data": [
    {
      "t": "1800000000000000001",
      "q": "0.0162",
      "p": "121934.9",
      "T": 1759994162450,
      "m": false,
      "s": "BTC-USDT"
    }
  ]
}
```

Trade IDs can exceed JavaScript's safe integer range. `JSON.parse` preserves the quoted `t` value; do not convert it with `Number` or `parseInt`.

---

## Subscribe K-Line Data

Subscribe to candlestick/kline data for a trading pair.

### dataType Format

`{symbol}@kline_{interval}`

Example: `BTC-USDT@kline_1m`

### Supported Intervals

`1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `6h`, `8h`, `12h`, `1d`, `3d`, `1w`, `1M`

### Subscription Request

```json
{
  "id": "e745cd6d-d0f6-4a70-8d5a-043e4c741b40",
  "reqType": "sub",
  "dataType": "BTC-USDT@kline_1m"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-`. K-line interval type (see Supported Intervals above) |

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| code | int32 | Status code (`0` for success) |
| dataType | string | Subscribed stream name (e.g., `BTC-USDT@kline_1m`) |
| s | string | Trading pair symbol (e.g., `BTC-USDT`) |
| data | array | Array of K-line OHLCV objects (typically 1 element for the latest active candle) |
| data[].c | string | Latest close price for the active interval (updates live until candle closes) |
| data[].o | string | Open price |
| data[].h | string | High price |
| data[].l | string | Low price |
| data[].v | string | Cumulative volume in base asset |
| data[].T | int64 | Candle period open timestamp in milliseconds (aligned to interval boundary) |

### Push Payload Example

```json
{
  "code": 0,
  "dataType": "BTC-USDT@kline_1m",
  "s": "BTC-USDT",
  "data": [
    {
      "c": "95120.5",
      "o": "95100.0",
      "h": "95130.0",
      "l": "95095.0",
      "v": "12.4500",
      "T": 1735689600000
    }
  ]
}
```

### Push Cadence, Candle Close Detection & Reconnect Backfill

- **Live updates**: Updates are pushed whenever trades occur during the active candle interval; no frames are emitted when there is no market activity.
- **No boolean close flag**: The payload does not include an `isClosed` / `x` flag. Track `data[].T` as `prevT`; when a subsequent message arrives with `T > prevT`, the previous candle (`prevT`) has closed and its OHLCV values are final. During quiet periods with no trades right after a bar boundary, compare server time (`/openApi/swap/v2/server/time`) against `prevT + intervalMs` and optionally reconcile via REST.
- **Reconnect backfill & rate limits**: After reconnecting and re-subscribing, buffer incoming WS frames first, then backfill missing candles via `/openApi/swap/v3/quote/klines` (`startTime` overlapping 1–2 intervals earlier; `limit` defaults to `500`, max `1440` for `1m` and `1000` for `3m`–`1M`) and deduplicate by candle timestamp. When recovering multiple symbols concurrently, pace and batch REST requests smoothly (IP rate limit group 1) and apply exponential backoff with jitter on HTTP `429` or error `100410`.

---

## Subscribe to 24-Hour Price Changes

Push every 1 second.

### dataType Format

`{symbol}@ticker`

Example: `BTC-USDT@ticker`

### Subscription Request

```json
{
  "id": "24dd0e35-56a4-4f7a-af8a-394c7060909c",
  "reqType": "sub",
  "dataType": "BTC-USDT@ticker"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@ticker`) |

### Response Fields

| Field | Description |
|-------|-------------|
| dataType | `BTC-USDT@ticker` |
| data.s | Symbol |
| data.c | Latest price |
| data.L | Latest trade base-asset quantity |
| data.h | 24h high |
| data.l | 24h low |
| data.v | 24h volume |
| data.p | Price change |
| data.P | Price change percent |

---

## Subscribe to Latest Price Changes

Throttled push of latest trade price (pushed every `300ms`).

### dataType Format

`{symbol}@lastPrice`

Example: `BTC-USDT@lastPrice`

### Subscription Request

```json
{
  "id": "24dd0e35-56a4-4f7a-af8a-394c7060909c",
  "reqType": "sub",
  "dataType": "BTC-USDT@lastPrice"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@lastPrice`) |

### Response Fields

| Field | Description |
|-------|-------------|
| dataType | `BTC-USDT@lastPrice` |
| data.e | Event type: `lastPriceUpdate` |
| data.E | Unix millisecond timestamp for the price update |
| data.s | Symbol |
| data.c | Latest price |

This channel uses `data.E`, not `data.T`. Do not copy timestamp field names from other channels or interpret this timestamp as a cross-service order-book sequence baseline.

---

## Subscribe to Latest Mark Price Changes

Throttled push of mark price (pushed every `1000ms`).

### dataType Format

`{symbol}@markPrice`

Example: `BTC-USDT@markPrice`

### Subscription Request

```json
{
  "id": "24dd0e35-56a4-4f7a-af8a-394c7060909c",
  "reqType": "sub",
  "dataType": "BTC-USDT@markPrice"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@markPrice`) |

### Response Fields

| Field | Description |
|-------|-------------|
| dataType | `BTC-USDT@markPrice` |
| data.e | Event type (`markPriceUpdate`) |
| data.E | Event time (Unix timestamp in ms) |
| data.s | Symbol |
| data.p | Mark price |

---

## Subscribe to Book Ticker Streams

Push every `300ms`. Best bid and ask price/quantity.

### dataType Format

`{symbol}@bookTicker`

Example: `BTC-USDT@bookTicker`

### Subscription Request

```json
{
  "id": "24dd0e35-56a4-4f7a-af8a-394c7060909c",
  "reqType": "sub",
  "dataType": "BTC-USDT@bookTicker"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@bookTicker`) |

### Response Fields

| Field | Description |
|-------|-------------|
| dataType | `BTC-USDT@bookTicker` |
| data.s | Symbol |
| data.b | Best bid price |
| data.B | Best bid quantity |
| data.a | Best ask price |
| data.A | Best ask quantity |
| data.T | Timestamp (ms) |

---

## Incremental Depth Information

BTC-USDT and ETH-USDT push every 200ms; other trading pairs push every 800ms.

### dataType Format

`{symbol}@incrDepth`

Example: `BTC-USDT@incrDepth`

### Subscription Request

```json
{
  "id": "975f7385-7f28-4ef1-93af-df01cb9ebb53",
  "reqType": "sub",
  "dataType": "BTC-USDT@incrDepth"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID (UUID recommended) |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Symbol must contain `-` (e.g., `BTC-USDT@incrDepth`) |

### How to Maintain Incremental Depth Locally

These rules apply only to USDT-M `{symbol}@incrDepth`, not to limited-depth, Spot, or Coin-M channels.

1. After subscribing or resubscribing, wait until an `action=all` full snapshot (aggregated by contract price precision up to 1024 levels per side, not the unbounded matching-engine book) is actually received on the connection carrying the active subscription before initializing the local order book. A successful subscription acknowledgement is not a snapshot; do not initialize from `action=update` (discard any `action=update` arriving before that first `action=all`).
2. For `action=all` received during an active subscription on that connection (including initial snapshots and periodic idle refreshes), replace the entire local bid and ask sides with the levels in that message, removing any stale levels.
3. For `action=update`, apply messages in reception order. Delete a price level when its quantity is zero (including levels cleared or pushed outside the top-1024 window); otherwise add the level or replace its quantity. Quantities are updated absolute quantities, not deltas to add.
4. If the connection is interrupted, a `lastUpdateId` gap or rollback occurs, a message cannot be parsed, the client drops messages, or the local order book state becomes untrustworthy (e.g., `bestBid >= bestAsk`), stop using that state. Prefer establishing a new connection and subscribing; rebuild only after an `action=all` full snapshot is actually received on that new connection during its active subscription. Snapshot delivery is not guaranteed; without that snapshot, do not treat the book as synchronized. Do not reuse the old book while waiting for the new snapshot.
5. Stale snapshots from an old connection, messages received during unsubscription, and unsubscribe/subscribe acknowledgements do not establish recovery on the new connection. Do not treat any of them as successful recovery.

### Update ID and Recovery Limits

- Within a healthy active subscription after `action=all` initialization, the initial `action=all` full snapshot carries the current node-local `lastUpdateId` (`N`) and subsequent `action=update` (and periodic idle `action=all`) frames advance consecutively by `+1` (`N+1`, `N+2`, ...) in reception order. However, right at subscription startup an `action=update` may arrive just before the initial `action=all` with the same `lastUpdateId` (ignored by rule 1), and reconnecting or routing to another backend node resets `lastUpdateId` to an independent sequence range.
- The protocol provides no previous update ID, update ID range, or order book checksum, and USDT-M REST `/openApi/swap/v2/quote/depth` (up to 1000 levels) returns only response timestamp `T` without `lastUpdateId` and cannot be aligned with `{symbol}@incrDepth`. Therefore, while a post-initialization `lastUpdateId` discontinuity signals that the local book should be rebuilt, `lastUpdateId` alone does not provide cryptographic or checksum-level completeness proof across reconnects.
- Buffering a fixed number of incremental messages cannot guarantee recovery of missing data. Do not infer synchronization from a fixed-size buffer alone.
- The connection helper only forwards messages; the consumer is responsible for book state, discontinuity detection, invalidation, and rebuilding.

### Response Fields

| Field | Description |
|-------|-------------|
| code | `0` indicates success |
| dataType | `BTC-USDT@incrDepth` |
| data | Depth message payload; a subscription acknowledgement may instead have `data: null` |
| data.action | `all` (aggregated full snapshot, up to 1024 price levels per side) or `update` (incremental update) |
| data.lastUpdateId | Server-generated node-local depth update sequence ID (int64); starts at `N` on the initial `action=all` snapshot and increments consecutively (`N+1`, `N+2`, ...) during steady streaming after initialization, but may repeat at subscribe startup and resets across nodes on reconnect |
| data.bids | Bid levels as string pairs `[[price, qty], ...]`; absolute quantities, with zero deleting a level in an update |
| data.asks | Ask levels as string pairs `[[price, qty], ...]`; absolute quantities, with zero deleting a level in an update |
| data.time | Unix timestamp in milliseconds when the server constructs the message, not the matching event time |

### Response Examples

Illustrative full snapshot after GZIP decompression (not a subscription acknowledgement). Use it for initialization only on the connection carrying the active subscription; the payload alone does not identify a valid recovery:

```json
{
  "code": 0,
  "dataType": "BTC-USDT@incrDepth",
  "data": {
    "action": "all",
    "lastUpdateId": 393592630,
    "time": 1760002514779,
    "bids": [["121706.6", "16.8741"], ["121706.5", "1.1466"]],
    "asks": [["121706.8", "4.7697"]]
  }
}
```

Illustrative subsequent update (`lastUpdateId` advances consecutively from `393592630` to `393592631`). Replace the quantity at bid `121706.6`, delete bid `121706.5`, and add ask `121706.9`:

```json
{
  "code": 0,
  "dataType": "BTC-USDT@incrDepth",
  "data": {
    "action": "update",
    "lastUpdateId": 393592631,
    "time": 1760002514979,
    "bids": [["121706.6", "12.5000"], ["121706.5", "0.0000"]],
    "asks": [["121706.9", "0.0042"]]
  }
}
```

---

## Error Codes

WebSocket connections may encounter connection-level errors (network disconnects, heartbeat timeouts). For REST API error codes that may occur when querying market data via REST endpoints, see [Error Code Reference](../references/error-codes.md).
