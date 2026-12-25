# BingX Trading Signal — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 (`application/json` body) — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "timestamp": ..., "data": ... }`

---

## 1. Create Signal

`POST /openApi/social/v1/swap/signal`

Rate limit: 1/s per UID (max 100 signals/day per UID).

Creates a USDT-M perpetual futures trading signal and returns its shareable `shortUrl`.

- **Account & Permission Requirements:** Restricted to **KOL accounts** with **Signal Publishing** permission enabled on the API Key.
- **Mandatory JSON Request Body:** All parameters — including `timestamp` and `signature` — **must** be sent in the JSON request body with `Content-Type: application/json`. Do **not** append parameters to the URL query string.

**Request Body Parameters (`application/json`):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `symbol` | string | Yes | USDT-M perpetual trading pair, e.g. `BTC-USDT` |
| `side` | string | Yes | Signal direction (lowercase): `long` or `short` |
| `entryPrice` | string | Yes | Target entry price decimal string aligned with symbol price precision |
| `tpPrice` | string | No | Take-profit price decimal string (only one TP price is supported) |
| `slPrice` | string | No | Stop-loss trigger price decimal string aligned with symbol price precision |
| `signalType` | string | No | Entry order type: `LIMIT` (default) or `MARKET` |
| `orderType` | string | No | Take-profit / stop-loss order type: `LIMIT` (default) or `MARKET` (applies only to TP/SL orders) |
| `leverage` | int | No | Leverage multiplier (default `20`) |
| `sizePct` | int | No | Percentage of available balance to use (e.g. `10` means `10%`) |
| `recvWindow` | int64 | No | Request validity window in milliseconds |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds (inside JSON body) |
| `signature` | string | Yes | Lowercase hex HMAC-SHA256 signature of ASCII-sorted `key=value` fields (inside JSON body) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `signalId` | string | Created signal ID |
| `shortUrl` | string | Shareable signal clone short URL |

**Example response:**

```json
{
  "code": 0,
  "timestamp": 1786690121277,
  "data": {
    "signalId": "1800000000000000301",
    "shortUrl": "https://bingx.com/signalclone/0H4Gzz"
  }
}
```

---

## Common Error Codes

| Code | Description |
|------|-------------|
| `100001` | Signature verification failed. Ensure `timestamp` and `signature` are inside the JSON body and computed over ASCII-sorted `key=value` pairs. |
| `100004` | Account is not an authorized KOL or the API Key lacks **Signal Publishing** permission. |
| `100400` | Invalid request parameters (`side` not lowercase `long`/`short`, price precision mismatch, or malformed JSON body). |
| `100410` | Rate limit exceeded (`1/s` or `100/day` signal quota reached). |
| `100412` | Missing `signature` field in JSON request body. |
| `100413` | Incorrect or missing `X-BX-APIKEY` request header. |
| `100419` | Request IP not in API Key IP whitelist. |
| `100421` | Null timestamp or clock drift beyond `recvWindow`. |
| `100500` | System busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
