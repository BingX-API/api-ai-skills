# BingX OpenAPI FAQ & Diagnostics — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC SHA256 (for signed endpoints) — see [`references/authentication.md`](../references/authentication.md)

**Common parameters for signed endpoints:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |
| `recvWindow` | int64 | No | Request validity window in ms (`1`–`5000`, default `5000`) |

---

## 1. Query Server Time

### Endpoint

`GET /openApi/swap/v2/server/time`

Rate limit: see [`references/rate-limits.md`](../references/rate-limits.md) for global policy (per-IP throttling, `100410` backoff).

Public unauthenticated endpoint returning BingX server time in milliseconds. Use this to diagnose local clock drift when troubleshooting `109400` or expired-timestamp errors.

**Parameters:** No endpoint-specific parameters.

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `serverTime` | int64 | Current BingX server Unix timestamp in milliseconds |

---

## 2. Query Authenticated Account UID

### Endpoint

`GET /openApi/account/v1/uid`

Rate limit: 10/s per UID. API Key permission: **Read**.

Returns the authenticated account's display/profile short UID and account status. Compare `String(data.uid)` with `shortUid` in perpetual balance responses (`/openApi/swap/v3/user/balance`, see [`skills/swap-account/api-reference.md`](../swap-account/api-reference.md)) to verify account ownership.

**Parameters:** No endpoint-specific parameters (requires `timestamp`, optional `recvWindow`).

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | int64 | Account display/profile short UID (matches BingX Web/App UID and `balance.shortUid`) |
| `accountStatus` | int | Account status: `0` = Normal, `1` = Deregistered, `2` = Locked |

---

## 3. Query API Key Restrictions & Permissions

### Endpoint

`GET /openApi/v1/account/apiRestrictions`

Rate limit: 2/s per UID. API Key permission: **Read**.

Returns permission flags and IP whitelist status for the currently authenticated API Key. Useful for diagnosing `100413` or permission-denied errors.

> **Response Envelope Note:** On HTTP 200, this endpoint returns the payload JSON object **directly at root** without the standard `{ "code", "msg", "data" }` wrapper.

**Parameters:** No endpoint-specific parameters (requires `timestamp`, optional `recvWindow`).

**Response `data` (root JSON object):**

| Field | Type | Description |
|-------|------|-------------|
| `ipRestrict` | bool | Whether IP whitelist restriction is enabled |
| `createTime` | int64 | API Key creation timestamp in milliseconds |
| `enableReading` | bool | Read permission enabled |
| `enableSpotAndMarginTrading` | bool | Spot trading permission enabled |
| `enableWithdrawals` | bool | Withdrawal permission enabled |
| `enableInternalTransfer` | bool | Internal transfer permission enabled |
| `enableFutures` | bool | Futures trading permission enabled |
| `permitsUniversalTransfer` | bool | Universal transfer permission enabled |

---

## Reference Index

- Official FAQ knowledge base: [`references/faq.md`](../references/faq.md)
- Error codes catalog: [`references/error-codes.md`](../references/error-codes.md)
- Rate limits & circuit-breaker guide: [`references/rate-limits.md`](../references/rate-limits.md)
- Full official documentation URL & `docId` index: [`references/docs-routes.md`](../references/docs-routes.md)
