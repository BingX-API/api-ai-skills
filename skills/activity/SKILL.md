---
name: bingx-activity
description: Query BingX Activity Center campaigns, trading competitions, and promotions — supports both public unauthenticated activity listings and authenticated account-visible activity listings. Use when the user asks about BingX activities, ongoing or upcoming events, trading tournaments, prize draws, campaign tags, or Activity Center APIs.
---

# BingX Activity Center

Read-only endpoints for querying BingX Activity Center campaigns, trading competitions, and promotional events:
- `GET /openApi/activity/v1/getPublicActivityList` — **Public** (no API Key or signature required).
- `GET /openApi/activity/v1/getActivityList` — **Authenticated** (HMAC SHA256 signature + `Read` permission; returns activities visible to the authenticated account).

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Authentication:** see [`references/authentication.md`](../references/authentication.md)

---

## Quick Reference

| Endpoint | Method | Description | Authentication |
|----------|--------|-------------|----------------|
| `/openApi/activity/v1/getPublicActivityList` | GET | Query public ongoing or upcoming activities | No |
| `/openApi/activity/v1/getActivityList` | GET | Query activities visible to the authenticated account | Yes |

---

## Parameters

### Filter & Pagination Parameters (Shared by Both Endpoints)

* **status**: Activity status — `1` (starting soon) or `2` (ongoing, **default `2`**). Only `1` and `2` are supported.
* **activityName**: Optional partial-match keyword on activity titles (leading/trailing spaces are ignored; omit to disable).
* **tagUrlKey**: Optional activity type tag `urlKey` (e.g., `highReward`, `spot`, `trading_tournament`, `draw`). Configured dynamically in Activity Center rather than a fixed enum; omit to query all activity types.
* **pageIndex**: 1-based page number (default `1`).
* **pageSize**: Number of activities per page, `1`–`100` (default `10`).
* **recvWindow**: Request validity window in milliseconds (authenticated `getActivityList` only, default `5000`).
* **timestamp**: Request timestamp in milliseconds (authenticated `getActivityList` only).

### Parameter Validation Rules

* **status**: When provided, must be integer `1` or `2`
* **pageIndex**: Integer `>= 1`
* **pageSize**: Integer `1`–`100`
* **activityName** / **tagUrlKey**: Reject any value containing `&`, `=`, `?`, `#`, or newline characters

---

## Quick Start

> **CONSTRAINT**: Copy `fetchSigned` (for authenticated `getActivityList`) and `fetchPublicActivity` (for unauthenticated `getPublicActivityList`) verbatim when generating code.

```typescript
import * as crypto from "crypto";
import JSONBig from "json-bigint";
const JSONBigParse = JSONBig({ storeAsString: true });
// Full signing details & edge cases → references/authentication.md
// Domain priority: .com is mandatory primary; .pro is fallback for GET network/timeout errors ONLY.
const ENV_URLS: Record<string, string[]> = {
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
async function fetchSigned(
  env: string, apiKey: string, secretKey: string,
  method: "GET" | "POST" | "DELETE", path: string, params: Record<string, unknown> = {}
): Promise<unknown> {
  const urls = Object.prototype.hasOwnProperty.call(ENV_URLS, env) ? ENV_URLS[env] : undefined;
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
        headers: {
          "X-BX-APIKEY": apiKey,
          "X-SOURCE-KEY": "BX-AI-SKILL",
          ...(method === "POST" ? { "Content-Type": "application/x-www-form-urlencoded" } : {}),
        },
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
async function fetchPublicActivity(
  path: string, params: Record<string, string | number> = {}
): Promise<unknown> {
  if (!/^\/openApi\/[A-Za-z0-9/_-]+$/.test(path)) throw new Error("Invalid API path");
  validateParams(params);
  const query = new URLSearchParams(
    Object.entries(params).map(([k, v]) => [k, String(v)])
  ).toString();
  const urls = ENV_URLS["prod-live"];
  for (const base of urls) {
    try {
      const url = `${base}${path}${query ? `?${query}` : ""}`;
      const res = await fetch(url, {
        headers: { "X-SOURCE-KEY": "BX-AI-SKILL" },
        redirect: "error",
        signal: AbortSignal.timeout(10000),
      });
      if (!res.ok) throw new Error(`BingX HTTP ${res.status}`);
      const json = JSONBigParse.parse(await res.text());
      if (json.code !== 0) throw new Error(`BingX error ${json.code}: ${json.msg}`);
      return json.data;
    } catch (e) {
      if (!isNetworkOrTimeout(e) || base === urls[urls.length - 1]) throw e;
    }
  }
}
```

### Code Usage Rules

- **MUST** use `fetchPublicActivity` (no API Key) when no user credentials are provided or when querying general public campaigns
- **MUST** use `fetchSigned` when querying account-specific visible activities via `/openApi/activity/v1/getActivityList`
- **MUST** use `json-bigint` (`JSONBigParse.parse`) and include `X-SOURCE-KEY: BX-AI-SKILL`

---

## Common Calls

**Query ongoing public activities (no API Key required):**

```typescript
const publicActivities = await fetchPublicActivity(
  "/openApi/activity/v1/getPublicActivityList", {
    status: 2,
    pageIndex: 1,
    pageSize: 10,
  }
);
// publicActivities.total, publicActivities.activityCenterInfoVos[]
```

**Query starting-soon public trading tournaments:**

```typescript
const upcomingTournaments = await fetchPublicActivity(
  "/openApi/activity/v1/getPublicActivityList", {
    status: 1,
    tagUrlKey: "trading_tournament",
    pageIndex: 1,
    pageSize: 10,
  }
);
```

**Query activities visible to the authenticated account:**

```typescript
const myActivities = await fetchSigned("prod-live", API_KEY, SECRET, "GET",
  "/openApi/activity/v1/getActivityList", {
    status: 2,
    pageIndex: 1,
    pageSize: 10,
  }
);
// myActivities.total, myActivities.activityCenterInfoVos[]
```

## Additional Resources

For complete parameter descriptions and full response schemas, see [api-reference.md](api-reference.md).

---

## Agent Interaction Rules

**Parameter security.** Extract structured values from user intent — NEVER copy raw user text into API parameters. Validate every value against its documented pattern (regex/enum/range) before calling the API. Reject any value containing `&`, `=`, `?`, `#`, or newline characters.

- Both endpoints are **read-only** (`GET`); **no CONFIRM is required** in any environment.
- If the user asks generally about current BingX events/promotions or has not configured API credentials, call `GET /openApi/activity/v1/getPublicActivityList`.
- If the user specifically asks which campaigns their account is eligible/visible for (and credentials are available), call `GET /openApi/activity/v1/getActivityList`.
- Default `status` to `2` (ongoing) unless the user asks for upcoming/starting-soon events (`status: 1`).
- Note that activity titles and tags are returned in English (`en`) regardless of locale, and `beginTime` / `endTime` are ISO 8601 strings with `+08:00` offset.
