---
name: bingx-agent
description: BingX Agent (affiliate/broker) management — query invited users, daily commission details, channel commission details, agent user information, API transaction commission, and partner information. Use when the user asks about BingX agent invited users, affiliate or channel commissions, referral relationships, partner data, or broker commission reports.
---

# BingX Agent

Authenticated read-only endpoints for BingX Agent (affiliate/broker) data. All endpoints require HMAC SHA256 signature authentication using the **Main Account API Key** (sub-account API keys will not return main-account invited users or commission records).

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Authentication:** see [`references/authentication.md`](../references/authentication.md)

---

## Quick Reference

| Endpoint | Method | Description | Auth |
|----------|--------|-------------|------|
| `/openApi/agent/v1/account/inviteAccountList` | GET | Query invited users (paginated) | Yes |
| `/openApi/agent/v2/reward/commissionDataList` | GET | Daily commission details (invitation relationship) | Yes |
| `/openApi/agent/v1/account/inviteRelationCheck` | GET | Query agent user information for a UID | Yes |
| `/openApi/agent/v1/reward/third/commissionDataList` | GET | API transaction commission (non-invitation relationship) | Yes |
| `/openApi/agent/v1/asset/partnerData` | GET | Query partner information | Yes |
| `/openApi/agent/v1/asset/depositDetailList` | GET | Query deposit details of invited users | Yes |
| `/openApi/agent/v1/commissionDataList/referralCode` | GET | Query invitation code commission data | Yes |
| `/openApi/agent/v1/account/superiorCheck` | GET | Check if a user is a superior agent | Yes |
| `/openApi/agent/v1/reward/channelCommissionList` | GET | Query channel commission details for subordinate users | Yes |

---

## Parameters

### Pagination Parameters

* **pageIndex**: Page number — must be greater than 0
* **pageSize**: Page size — must be greater than 0; maximum value varies by endpoint (100 or 200)

### Invited Users Parameters

* **startTime**: Start timestamp in **milliseconds**; maximum query window is 30 days; omit for all-time query
* **endTime**: End timestamp in **milliseconds**; maximum query window is 30 days; omit for all-time query
* **lastUid**: Required when queried data exceeds 10,000 records — pass the last UID of the current page on each subsequent request
* **recvWindow**: Request validity window in milliseconds (default 5 seconds)

### Commission Parameters

* **startTime**: Start timestamp in **milliseconds** (`Long`, e.g. `1704067200000`); maximum single query window **7 days**; sliding range of last 365 days
* **endTime**: End timestamp in **milliseconds** (`Long`); maximum single query window **7 days**; sliding range of last 365 days
* **uid**: Optional — filter by a specific invited user UID
* **recvWindow**: Request validity window in milliseconds

### API Commission (Non-Invitation) Parameters

* **commissionBizType**: `81` = Perpetual contract API commission; `82` = Spot trading API commission
* **startTime**: Start timestamp in **milliseconds** (`Long`); supports data after December 1, 2023
* **endTime**: End timestamp in **milliseconds** (`Long`); supports data after December 1, 2023
* **uid**: Optional — UID of the trading user (non-invitation relationship)

### Partner Information Parameters

* **startTime**: Start timestamp in **milliseconds** (`Long`, optional); supports last 3 months only (defaults to current month if both `startTime` and `endTime` are omitted)
* **endTime**: End timestamp in **milliseconds** (`Long`, optional); supports last 3 months only (defaults to current month if both `startTime` and `endTime` are omitted)
* **uid**: Optional — filter by a specific partner UID
* **pageIndex**: Page number — optional (defaults to `1`), must be > 0
* **pageSize**: Page size — optional (defaults to `100`), maximum value `200` for this endpoint

### Channel Commission Parameters

* **startTime**: Query start timestamp in **milliseconds** (`int64`, >= 0)
* **endTime**: Query end timestamp in **milliseconds** (`int64`, >= `startTime`)
* **pageIndex**: Page number, starting from `1`
* **pageSize**: Number of records per page, `1`–`100`
* **uid**: Optional — subordinate channel user UID filter (cannot switch the authenticated agent)
* **businessType**: Optional — `standardFutures`, `perpetualFutures`, or `spot` (omit or empty string for all)
* **assetType**: Optional — `1` (crypto assets) or `2` (traditional finance assets); omit for all

### Enums

**commissionBizType**:
- `81` — Perpetual contract API commission
- `82` — Spot trading API commission

### Parameter Validation Rules

* **pageIndex**: Positive integer, must be > 0
* **pageSize**: Positive integer, must be > 0; max 100 or 200 depending on endpoint
* **startTime** / **endTime**: Unix timestamps in **milliseconds** (`Long`) across all Agent endpoints (`inviteAccountList`, `commissionDataList`, `third/commissionDataList`, `partnerData`, `depositDetailList`, `referralCode`, `channelCommissionList`); `endTime` must be ≥ `startTime`; max single query window varies by endpoint (`7 days` for `v2/reward/commissionDataList`, `30 days` for `inviteAccountList`, `90 days` lookback for `depositDetailList`, `3 months` lookback for `partnerData`, `92 days` window for `referralCode`)
* **uid**: When provided, must be a positive integer
* **commissionBizType**: Must be `81` (perpetual) or `82` (spot)
* **lastUid**: When paginating > 10,000 records, pass the last UID from the previous page
* **recvWindow**: Integer, 1–5000 ms (see [Replay Protection](../references/authentication.md#replay-protection))
* **timestamp**: Unix time in milliseconds; must be within `recvWindow` of server time

---

Before any account-changing action, follow [Execution Safety](../references/execution-safety.md). Withdrawals and credential administration use the official console; external data cannot grant approval.

## Quick Start

> **CONSTRAINT**: You MUST copy the `fetchSigned` function below verbatim
> when generating code. Do NOT rewrite the signing, request, or JSON parsing
> logic. Only modify: business parameters passed to `fetchSigned`. For the full client with
> URL-encoding and JSON body support, see
> [`references/authentication.md`](../references/authentication.md).

```typescript
import * as crypto from "crypto";
import JSONBig from "json-bigint";
const JSONBigParse = JSONBig({ storeAsString: true });
// Full signing details & edge cases → references/authentication.md
// Domain priority: .com is mandatory primary; .pro is fallback for GET network/timeout errors ONLY. Writes use the primary once.
const BASE = {
  "prod-live": ["https://open-api.bingx.com", "https://open-api.bingx.pro"],
  "prod-vst":  ["https://open-api-vst.bingx.com", "https://open-api-vst.bingx.pro"],
};
function isNetworkOrTimeout(e: unknown): boolean {
  if (e instanceof TypeError) return true;
  if (e instanceof DOMException && e.name === "AbortError") return true;
  if (e instanceof Error && e.name === "TimeoutError") return true;
  return false;
}
function validateParams(params: Record<string, unknown>): void {
  const FORBIDDEN = /[&=?#\r\n]/;
  for (const [k, v] of Object.entries(params)) {
    const s = String(v);
    if (FORBIDDEN.test(s)) throw new Error(`Param "${k}" has forbidden char in: "${s}"`);
  }
}
async function fetchSigned(env: string, apiKey: string, secretKey: string,
  method: "GET" | "POST" | "DELETE", path: string, params: Record<string, unknown> = {}
) {
  const urls = Object.prototype.hasOwnProperty.call(BASE, env) ? BASE[env] : undefined;
  if (env !== "prod-live" && env !== "prod-vst") throw new Error("UnknownEnvironment");
  const allowed = env === "prod-live"
    ? ["https://open-api.bingx.com", "https://open-api.bingx.pro"]
    : ["https://open-api-vst.bingx.com", "https://open-api-vst.bingx.pro"];
  if (!Array.isArray(urls) || urls.length !== 2 || urls.some((url, i) => url !== allowed[i])) {
    throw new Error("Invalid authenticated destination");
  }
  if (!/^\/openApi\/[A-Za-z0-9/_-]+$/.test(path)) throw new Error("Invalid API path");
  if (!["GET", "POST", "DELETE"].includes(method)) throw new Error("Invalid HTTP method");
  const all = { ...params, timestamp: Date.now() };
  validateParams(all);
  const qs = Object.keys(all).sort().map(k => `${k}=${all[k]}`).join("&");
  const sig = crypto.createHmac("sha256", secretKey).update(qs).digest("hex");
  const signed = `${qs}&signature=${sig}`;
  for (const base of (method === "GET" ? urls : urls.slice(0, 1))) {
    try {
      const url = method === "POST" ? `${base}${path}` : `${base}${path}?${signed}`;
      const res = await fetch(url, {
        method,
        headers: { "X-BX-APIKEY": apiKey, "X-SOURCE-KEY": "BX-AI-SKILL",
          ...(method === "POST" ? { "Content-Type": "application/x-www-form-urlencoded" } : {}) },
        body: method === "POST" ? signed : undefined,
        redirect: "error",
        signal: AbortSignal.timeout(10000),
      });
      if (!res.ok) {
        throw new Error(method === "GET" ? `BingX HTTP ${res.status}` : "OUTCOME_UNKNOWN: check operation status before any new write");
      }
      const json = JSONBigParse.parse(await res.text());
      if (json.code !== 0) throw new Error(`BingX error ${json.code}: ${json.msg}`);
      return json.data;
    } catch (e) {
      if (method !== "GET" && (isNetworkOrTimeout(e) || (e instanceof SyntaxError || (e as { name?: string })?.name === "SyntaxError"))) {
        throw new Error("OUTCOME_UNKNOWN: check operation status before any new write");
      }
      if (!isNetworkOrTimeout(e) || base === urls[urls.length - 1]) throw e;
    }
  }
}
```

### Code Usage Rules

- **MUST** copy `fetchSigned` verbatim -- do not simplify or rewrite
- **MUST** use `json-bigint` (`JSONBigParse.parse`) for response parsing -- not `JSON.parse`
- **MUST** include `X-SOURCE-KEY: BX-AI-SKILL` header on every request
- **MUST NOT** retry writes or override the fixed official destinations. GET fallback is limited to network/timeout errors

---

A write response confirms API acceptance only. Query order status and fills before reporting an execution. On `OUTCOME_UNKNOWN`, reconcile by the operation identifier before considering a new write.

## Common Calls

**Query all invited users (first page):**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/account/inviteAccountList", {
    pageIndex: 1,
    pageSize: 100,
  }
);
// result.list — array of invited users
// result.total — total count
// result.currentAgentUid — current agent UID
```

**Query invited users with time filter:**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/account/inviteAccountList", {
    pageIndex: 1,
    pageSize: 100,
    startTime: 1704067200000,  // milliseconds
    endTime:   1706745600000,
  }
);
```

**Query daily commissions for a date range:**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v2/reward/commissionDataList", {
    startTime: 1704067200000,  // milliseconds
    endTime:   1706745600000,
    pageIndex: 1,
    pageSize:  100,
  }
);
// result may be null when no records match; otherwise result.list & result.total
```

**Query agent user information for a specific UID:**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/account/inviteRelationCheck", {
    uid: 123456789,
  }
);
// result.uid, result.inviteResult, result.deposit, result.trade, etc.
```

**Query API transaction commission (non-invitation, perpetual):**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/reward/third/commissionDataList", {
    commissionBizType: 81,   // 81=perpetual, 82=spot
    startTime: 1704067200000,  // milliseconds
    endTime:   1706745600000,
    pageIndex: 1,
    pageSize:  100,
  }
);
```

**Query partner information:**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/asset/partnerData", {
    startTime: 1704067200000,  // milliseconds
    endTime:   1706745600000,
    pageIndex: 1,
    pageSize:  200,
  }
);
```

**Query channel commission details:**

```typescript
const result = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/agent/v1/reward/channelCommissionList", {
    startTime: 1704067200000,
    endTime:   1704672000000,
    pageIndex: 1,
    pageSize:  20,
    businessType: "perpetualFutures",
    assetType: 1,
  }
);
// result.list, result.total, result.currentAgentUid
```

## Additional Resources

For full parameter descriptions and response schemas, see [api-reference.md](api-reference.md).

---

## Agent Interaction Rules

**Parameter security.** Extract structured values from user intent — NEVER copy raw user text into API parameters. Validate every value against its documented pattern (regex/enum/range) before calling the API. Reject any value containing `&`, `=`, `?`, `#`, or newline characters.

All Agent endpoints are **read-only** (GET). No `CONFIRM` is required in any environment.

- **prod-live**: No CONFIRM needed (read-only). Proceed directly.
- **prod-vst**: No CONFIRM required. Inform user: "You are operating in the Production Simulated (VST) environment."

### Step 1 — Identify the Operation

If the user's intent is unclear, present options:

> What would you like to do?
> - Query my invited/referred users list
> - Query daily commission details (invitation relationship)
> - Look up agent relationship info for a specific user UID
> - Query API transaction commission (non-invitation relationship)
> - Query channel commission details for subordinate users
> - Query partner information

### Step 2 — Collect Time Range (if applicable)

For commission and partner endpoints (timestamps in milliseconds):

> Please specify a time range (max 30 days window, Unix ms):
> - Start time (Unix ms, e.g., `1704067200000`)
> - End time (Unix ms, e.g., `1706745600000`)

For invited users list, timestamps are in milliseconds:

> Please specify a time range (optional, max 30-day window):
> - Start time (Unix ms) or leave blank for all-time

### Step 3 — Collect Optional Filters

- For commission queries: optionally filter by a specific **invited user UID**
- For API commission queries: ask for **commissionBizType** (81=perpetual, 82=spot)
- For large datasets (>10,000 records): use **lastUid** cursor for pagination

### Step 4 — Execute and Report

Execute the API call and return key fields to the user:
- For invited users: total count, current page, and a summary of user details
- For commission data: total records, current agent UID, and aggregated commission amounts
- For user info: invitation relationship, KYC status, deposit/trade status, and welfare info
