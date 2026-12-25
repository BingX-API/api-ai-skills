# BingX Spot WebSocket Account Data — API Reference

## Connection

**WebSocket URL:** `wss://open-api-ws.bingx.com/market?listenKey=<key>`

- All messages are GZIP compressed; client must decompress before parsing
- Server sends ping messages; client must reply `Pong` to keep connection alive
- **Explicit channel subscription required** — send subscribe messages for each event type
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

## Subscription: Order Update (spot.executionReport)

Pushed when a spot order is created, partially filled, fully filled, or canceled.

### Subscription Request

```json
{
  "id": "e745cd6d-d0f6-4a70-8d5a-043e4c741b40",
  "reqType": "sub",
  "dataType": "spot.executionReport"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Fixed value: `spot.executionReport` |

### Response Fields

> **Wire Types & Optional Fields:** Numeric fields `i`, `q`, `p`, `l`, `z`, `L`, `n`, `Z`, `Y`, `Q` are serialized as JSON numbers on the wire (use `json-bigint` to preserve large `i` precision). Client order ID `C` is omitted when empty.

| Field | Type | Description |
|-------|------|-------------|
| dataType | string | `spot.executionReport` |
| data.e | string | Event type (`executionReport`) |
| data.E | number | Event time (ms) |
| data.s | string | Symbol |
| data.S | string | Side (`BUY`/`SELL`) |
| data.o | string | Order type (`LIMIT`/`MARKET`) |
| data.q | number | Original quantity |
| data.p | number | Order price |
| data.x | string | Execution type (`NEW`/`TRADE`/`CANCELED`/`EXPIRED`) |
| data.X | string | Order status (`NEW`/`PARTIALLY_FILLED`/`FILLED`/`CANCELED`/`EXPIRED`) |
| data.i | number | Order ID |
| data.C | string | Client order ID (omitted when empty) |
| data.l | number | Last filled quantity |
| data.z | number | Cumulative filled quantity |
| data.L | number | Last fill price |
| data.n | number | Commission |
| data.N | string | Commission asset |
| data.Z | number | Cumulative quote asset transacted quantity |
| data.Y | number | Last quote asset transacted quantity |
| data.Q | number | Quote order quantity |
| data.T | number | Trade time (ms) |

---

## Subscription: Account Balance Update (ACCOUNT_UPDATE)

Pushed when account balance changes.

### Subscription Request

```json
{
  "id": "gdfg2311-d0f6-4a70-8d5a-043e4c741b40",
  "reqType": "sub",
  "dataType": "ACCOUNT_UPDATE"
}
```

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Subscription ID |
| reqType | string | Yes | `sub` to subscribe, `unsub` to unsubscribe |
| dataType | string | Yes | Fixed value: `ACCOUNT_UPDATE` |

### Trigger Reasons (field `m`)

- `DEPOSIT` — Deposit
- `WITHDRAW` — Withdrawal
- `ORDER` — Order fill
- `FUNDING_FEE` — Funding fee
- `WITHDRAW_REJECT` — Withdrawal rejected
- `ADJUSTMENT` — Adjustment
- `INSURANCE_CLEAR` — Insurance clear
- `ADMIN_DEPOSIT` — Admin deposit
- `ADMIN_WITHDRAW` — Admin withdrawal
- `MARGIN_TRANSFER` — Margin transfer
- `MARGIN_TYPE_CHANGE` — Margin type change
- `ASSET_TRANSFER` — Asset transfer
- `AUTO_EXCHANGE` — Auto exchange

### Response Fields

> **Important Semantics & Initial Snapshot Format:**
> - Immediately upon subscribing to `ACCOUNT_UPDATE`, the server pushes an initial snapshot with `a.m = "INIT"` as a **bare JSON payload** (no outer `{ code, dataType, data }` wrapper).
> - Both `wb` and `cw` represent **available balance** (excluding locked balance `lk`).

| Field | Type | Description |
|-------|------|-------------|
| e | string | Event type: `ACCOUNT_UPDATE` |
| E | number | Event time (ms) |
| T | number | Matching time (ms) |
| a.m | string | Trigger reason (includes `INIT` on initial subscription snapshot) |
| a.B | array | Balance updates |
| a.B[].a | string | Asset name (e.g., `USDT`, `BTC`) |
| a.B[].wb | string | Available wallet balance (excludes locked `lk`) |
| a.B[].cw | string | Available balance excluding isolated/locked funds (same available semantics as `wb`, excludes `lk`) |
| a.B[].lk | string | Locked balance |
| a.B[].bc | string | Balance change |

---

## System Event: Listen Key Expired (public.listenKeyExpired)

When the authenticated `listenKey` expires (after 60 minutes without extension), the server pushes a `public.listenKeyExpired` event before closing the account stream. Generate a new Listen Key via the Listen Key REST API above and reconnect.

---

## Error Codes

WebSocket connections may encounter connection-level errors (network disconnects, heartbeat timeouts). For REST API error codes that may occur when managing Listen Keys via `/openApi/user/auth/userDataStream`, see [Error Code Reference](../references/error-codes.md).
