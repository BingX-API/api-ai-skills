# BingX Swap WebSocket Account Data — API Reference

## Connection

**WebSocket URL:** `wss://open-api-swap.bingx.com/swap-market?listenKey=<key>`

- All messages are GZIP compressed; client must decompress before parsing
- Server sends `Ping`; client must reply `Pong` to keep connection alive
- **No channel subscription needed** — all events are pushed automatically after connecting with listenKey
- Listen Key valid for 1 hour; extend every 30 minutes via PUT REST API
- Maximum **600** concurrent WebSocket connections per IP

---

## Listen Key REST APIs

### Generate Listen Key

`POST /openApi/user/auth/userDataStream`

Rate limit: 2/s per UID

**Headers:**

| Header | Value | Required |
|--------|-------|----------|
| X-BX-APIKEY | Your API Key | Yes |
| X-SOURCE-KEY | BX-AI-SKILL | Yes |

**Response:**

```json
{
  "listenKey": "demo_listen_key_000000000000000000000000000000000000000000000000"
}
```

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `listenKey` | string | Listen Key for WebSocket authentication (valid for 60 minutes; pass `X-BX-APIKEY` header only, no `timestamp` or HMAC `signature` required; HTTP `200` success, `204` missing `X-BX-APIKEY`, `404` invalid API Key) |

### Extend Listen Key Validity

`PUT /openApi/user/auth/userDataStream`

Rate limit: 2/s per UID

Extends validity to 60 minutes from this call. Recommended: call every 30 minutes.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| listenKey | string | Yes | The listen key to extend |

**Response `data`:** Empty HTTP body (no HMAC `signature` required). HTTP status codes: `200` Success, `204` Missing `listenKey` parameter, `404` `listenKey` expired or does not exist.

### Delete Listen Key

`DELETE /openApi/user/auth/userDataStream`

Rate limit: 2/s per UID

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| listenKey | string | Yes | The listen key to delete |

**Response `data`:** Empty HTTP body (no HMAC `signature` required). HTTP status codes: `200` Success, `404` Missing or non-existent `listenKey`.

---

## listenKey Expired Push

Pushed when the current connection's listenKey expires. After receiving this, reconnect with a new listenKey.

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| e | string | Event type: `listenKeyExpired` |
| E | number | Event time (ms) |
| listenKey | string | The expired listenKey |

### Example

```json
{
  "e": "listenKeyExpired",
  "E": 1676964520421,
  "listenKey": "53c1067059c5401e216ec0562f4e9741f49c3c18239a743653d844a50c4db6c0"
}
```

---

## Account Balance and Position Update (ACCOUNT_UPDATE)

Pushed when account information changes (balance, positions). Not pushed if order status change doesn't affect account/positions.

### Subscription

N/A — Auto-pushed after connecting with listenKey. No explicit subscription needed.

### Trigger Reasons (field `m`)

- `DEPOSIT` — Deposit
- `WITHDRAW` — Withdrawal
- `ORDER` — Order fill
- `FUNDING_FEE` — Funding fee
- `UNKNOWN` — Fallback when the backend event type has no explicit mapping

### FUNDING_FEE Special Rules

- **Isolated position**: Pushes affected asset balance (`B`) and the affected position (`P`, with `pa` in coin units)
- **Cross position**: Pushes affected asset balance (`B`) and also pushes position info (`P`, with `pa` in coin units)

### Response Fields

> **Note:** `ACCOUNT_UPDATE` does **not** include a top-level `T` field (only `E` event time). Margin type `a.P[].mt` is strictly `"cross"` or `"isolated"` (never `"crossed"`).

| Field | Type | Description |
|-------|------|-------------|
| e | string | `ACCOUNT_UPDATE` |
| E | number | Event time (ms) |
| a.m | string | Trigger reason (`DEPOSIT`, `WITHDRAW`, `ORDER`, `FUNDING_FEE`, or fallback `UNKNOWN`) |
| a.B | array | Balance updates |
| a.B[].a | string | Asset name (e.g., `USDT`) |
| a.B[].wb | string | Wallet balance |
| a.B[].cw | string | Cross wallet balance |
| a.B[].bc | string | Balance change |
| a.P | array | Position updates |
| a.P[].s | string | Symbol |
| a.P[].pa | string | Position amount (in base coin units) |
| a.P[].ep | string | Entry price |
| a.P[].up | string | Unrealized PnL |
| a.P[].mt | string | Margin type (`cross` or `isolated`; never `crossed`) |
| a.P[].ps | string | Position side (`LONG`/`SHORT`/`BOTH`) |

---

## Order Update (TRADE_UPDATE)

Pushed when an order is created, filled, or changes status.

### Subscription

N/A — Auto-pushed after connecting with listenKey. No explicit subscription needed.

### Order Direction

- `BUY` — Buy
- `SELL` — Sell

### Order Types

- `MARKET` — Market order
- `LIMIT` — Limit order
- `STOP` — Stop loss limit
- `STOP_MARKET` — Stop loss market
- `TAKE_PROFIT` — Take profit limit
- `TAKE_PROFIT_MARKET` — Take profit market
- `TRIGGER_LIMIT` — Trigger limit order
- `TRIGGER_MARKET` — Trigger market order
- `TRAILING_STOP_MARKET` — Trailing stop market
- `TRAILING_TP_SL` — Trailing TP/SL
- `LIQUIDATION` — Liquidation order

### Execution Types

- `NEW` — New order
- `TRADE` — Trade/fill
- `CANCELED` — Canceled
- `EXPIRED` — Expired
- `CALCULATED` — ADL or liquidation

### Order Status

- `NEW` — Active
- `PENDING` — Pending
- `PARTIALLY_FILLED` — Partially filled
- `FILLED` — Fully filled
- `CANCELED` — Canceled
- `EXPIRED` — Expired
- `FAILED` — Failed

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| e | string | `TRADE_UPDATE` (also `ORDER_TRADE_UPDATE`) |
| E | number | Event time (ms) |
| T | number | Order update time (ms) |
| o.s | string | Symbol |
| o.c | string | Client order ID |
| o.S | string | Side (`BUY`/`SELL`) |
| o.o | string | Order type |
| o.q | string | Original quantity |
| o.p | string | Order price |
| o.ap | string | Average fill price |
| o.x | string | Execution type (`NEW`, `TRADE`, `CANCELED`, `EXPIRED`, `CALCULATED`) |
| o.X | string | Order status (`NEW`, `PENDING`, `PARTIALLY_FILLED`, `FILLED`, `CANCELED`, `EXPIRED`, `FAILED`) |
| o.i | number | Order ID |
| o.td | int64 | Trade / fill ID |
| o.sg | string | Guaranteed stop-loss flag (e.g., `"true"` / `"false"`) |
| o.li | string (optional) | Parent order ID for a take-profit or stop-loss order; returned only when a related parent order exists. Preserve as a string |
| o.l | string | Last filled quantity |
| o.z | string | Cumulative filled quantity |
| o.L | string | Last fill price |
| o.n | string | Commission |
| o.N | string | Commission asset (hardcoded `"USDT"` by backend) |
| o.T | number | Order trade time (ms) |
| o.ps | string | Position side |
| o.rp | string | Realized profit |

### Parent Order Link Example

Illustrative subset of a TP/SL order update with a parent link:

```json
{
  "e": "TRADE_UPDATE",
  "E": 1758608899350,
  "T": 1758608899316,
  "o": {
    "s": "BTC-USDT",
    "o": "STOP_MARKET",
    "X": "NEW",
    "li": "1800000000000000001"
  }
}
```

The link is `o.li`, not a top-level field. Messages without a related parent omit it; absence is valid and must not cause a parse failure. Do not infer the link from `o.i` or convert `o.li` to a JavaScript number.

---

## Account Config Update (ACCOUNT_CONFIG_UPDATE)

Pushed once as an initial `SNAPSHOT` on connection, and thereafter only when leverage or margin mode changes (NOT pushed periodically every 5 seconds).

### Subscription

N/A — Auto-pushed after connecting with listenKey. No explicit subscription needed.

### Response Fields

| Field | Type | Description |
|-------|------|-------------|
| e | string | `ACCOUNT_CONFIG_UPDATE` (initial connect push uses `SNAPSHOT`) |
| E | number | Event time (ms) |
| ac.s | string | Symbol |
| ac.l | number | Long position leverage |
| ac.S | number | Short position leverage |
| ac.mt | string | Margin type (`cross`, `isolated`, or `separate_isolated`) |

---

## Account / Trading Restriction Notice (ForBiddenMsg)

Pushed when the account or API session encounters a trading restriction or risk-control ban.

| Field | Type | Description |
|-------|------|-------------|
| e | string | `ForBiddenMsg` |
| E | number | Event time (ms) |
| msg | string | Restriction reason / notice message |

---

## Error Codes

WebSocket connections may encounter connection-level errors (network disconnects, heartbeat timeouts). For REST API error codes that may occur when managing Listen Keys via `/openApi/user/auth/userDataStream`, see [Error Code Reference](../references/error-codes.md).
