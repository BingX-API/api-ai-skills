# BingX Activity Center — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Response:** `{ "code": 0, "timestamp": ..., "data": ... }`

---

## 1. Query Public Activity List

`GET /openApi/activity/v1/getPublicActivityList`

Rate limit: 100/10s per IP.

Queries public campaigns and promotional activities with pagination and optional status, tag, and title keyword filters. **No API Key or signature required.**

- `status`, `tagUrlKey`, and `activityName` filters can be combined.
- `status` defaults to `2` (ongoing); pass `1` for starting-soon activities (only `1` and `2` are supported).
- Leading and trailing spaces in `activityName` and `tagUrlKey` are ignored; omit either parameter to disable that filter.
- Activity content is returned in English (`en`) regardless of locale, sorted in campaign display priority order.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `status` | int | No | `1` = starting soon, `2` = ongoing (default `2`; only `1` and `2` supported) |
| `activityName` | string | No | Partial-match keyword on activity title |
| `tagUrlKey` | string | No | Activity type tag `urlKey` (e.g. `highReward`, `spot`, `trading_tournament`, `draw`); omit for all types |
| `pageIndex` | int | No | 1-based page number (default `1`) |
| `pageSize` | int | No | Page size, `1`–`100` (default `10`) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `total` | int | Total number of matching activities across all pages |
| `activityCenterInfoVos` | array | Activity items for the current page (`[]` when empty or page out of range) |
| `activityCenterInfoVos[].activityId` | long | Activity ID (`null` when unavailable) |
| `activityCenterInfoVos[].activityUrl` | string | Activity landing page URL (`null` when unavailable) |
| `activityCenterInfoVos[].title` | string | Activity title in English (`null` when unavailable) |
| `activityCenterInfoVos[].tags` | array | Display tag objects (`[{ "name": "..." }]`, or `[]` when none) |
| `activityCenterInfoVos[].beginTime` | string | Start time in ISO 8601 format with `+08:00` offset (`null` when unavailable) |
| `activityCenterInfoVos[].endTime` | string | End time in ISO 8601 format with `+08:00` offset (`null` when unavailable) |
| `activityCenterInfoVos[].activityCenterPcImg` | string | Desktop banner image URL (`null` when unavailable) |
| `activityCenterInfoVos[].activityCenterAppImg` | string | Mobile app banner image URL (`null` when unavailable) |

**Example response:**

```json
{
  "code": 0,
  "timestamp": 1792425600000,
  "data": {
    "total": 1,
    "activityCenterInfoVos": [
      {
        "activityId": 12345,
        "activityUrl": "https://bingx.com/en/events/",
        "title": "Trading Competition",
        "tags": [
          {
            "name": "Trading"
          }
        ],
        "beginTime": "2026-10-13T10:00:00.000+08:00",
        "endTime": "2026-10-31T23:59:59.000+08:00",
        "activityCenterPcImg": null,
        "activityCenterAppImg": null
      }
    ]
  }
}
```

---

## 2. Query Activity List (Account-Visible)

`GET /openApi/activity/v1/getActivityList`

Rate limit: 100/10s per IP.

Queries activities visible to the authenticated account with the same pagination, status (`1` or `2`), `tagUrlKey`, and `activityName` filters. Requires HMAC-SHA256 signature (`API Key permission: Read`).

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `status` | int | No | `1` = starting soon, `2` = ongoing (default `2`; only `1` and `2` supported) |
| `activityName` | string | No | Partial-match keyword on activity title |
| `tagUrlKey` | string | No | Activity type tag `urlKey` (e.g. `highReward`, `spot`, `trading_tournament`, `draw`) |
| `pageIndex` | int | No | 1-based page number (default `1`) |
| `pageSize` | int | No | Page size, `1`–`100` (default `10`) |
| `recvWindow` | int64 | No | Request validity window in milliseconds (default `5000`) |
| `timestamp` | int64 | Yes | Request timestamp in milliseconds |

**Response `data`:** Same `{ total, activityCenterInfoVos }` structure and 8 per-activity fields as §1.

---

## Common Error Codes

| Code | Description |
|------|-------------|
| `100001` | Signature verification failed (`getActivityList` only). |
| `100004` | Missing required `Read` API Key permission (`getActivityList` only). |
| `100400` | Invalid request parameter (e.g. unsupported `status` value outside `1` or `2`, or invalid `pageSize`). |
| `100410` | Request rate limit exceeded. Inspect `msg` for instant throttling vs unblock timestamp. |
| `100413` | Incorrect or missing `X-BX-APIKEY` (`getActivityList` only). |
| `100419` | Request IP not in API Key IP whitelist (`getActivityList` only). |
| `100421` | Null timestamp or clock drift beyond `recvWindow` (`getActivityList` only). |
| `100500` | System busy. Please retry later. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).
