# BingX API Rate Limits

## Source Fields and IP Groups

The API documentation field `api.rate-limitation` specifies the documented UID request rate. The field `api.ip-rate-limitation` is an IP policy group identifier, not a requests-per-second value. Never append a requests-per-second unit to a group identifier.

The documentation changelog dated 2025-12-16 states that the former IP limits for account endpoint groups 2 and 3 were removed: the group-wide 2000 requests per 10 seconds and per-endpoint 300 requests per 10 seconds no longer apply.

Group 1 is displayed as 300 requests per 10 seconds (`300/10s` per IP) in the documentation renderer, not 1 request per second or 1 request per 10 seconds. Public market endpoint annotations across this skill collection use `300/10s per IP`.

Removal of the former group limits does not imply unlimited requests, exemption from other service protections, or verification of the live API configuration for every source IP.

## Endpoint Annotations

For `GET /openApi/swap/v2/trade/openOrders`:

```text
Rate limit: 5/s per UID.
```

The source IP group is 3. The former group-specific IP limits were removed as described above. A UID-only annotation does not assert that no other IP protection exists.

Other account endpoint annotations retain their existing UID rates while removing unsupported IP rates derived from groups 2 and 3. This correction does not independently revalidate every UID rate.

The following method/path pairs could not be matched exactly to the checked documentation source. Their current endpoint availability and limits still require verification; removed IP values must not be interpreted as an exemption:

- `GET /openApi/copyTrading/v1/swap/trace/currentTrack`
- `POST /openApi/copyTrading/v1/swap/trace/closeTrackOrder`
- `POST /openApi/cswap/v1/trade/order`
- `DELETE /openApi/cswap/v1/trade/allOpenOrders`
- `GET /openApi/swap/v1/trade/positionHistory`

Where no documented UID rate remains, the annotation explicitly says that the rate is not verified. Do not invent a numeric replacement.

## Two Scenarios of Error Code `100410`

Not every `100410` error requires waiting 300 seconds — always inspect `msg` and the HTTP `Retry-After` header:

- **Rate-limit windows**: UID-scoped signed endpoints are counted on a **1-second** window; IP-scoped endpoints are counted on a **10-second** window.
- **Scenario 1 — Instant Endpoint Throttling (No unblock timestamp)**: Short-term burst or concurrent traffic hitting endpoint-level instant throttling returns `{"code": 100410, "msg": "Too many requests, please retry later"}` (no unblock timestamp in `msg`). This is **not** a 300-second temporary ban — do not wait 300 seconds; reduce request concurrency and retry using **exponential backoff with jitter** (e.g., `200ms → 500ms → 1s → 2s`).
- **Scenario 2 — IP / UID Rate-Limit Throttling & Temporary Block (Scope-Distinguished + Universal `Retry-After`)**: Exceeding window quotas explicitly identifies the throttled scope in `msg` — `IP rate limit exceeded` for IP-scoped limits and `Account rate limit exceeded` for account UID-scoped limits (generic fallback: `rate limited`). When a per-endpoint temporary block (up to **300 seconds / 5 minutes**) is active, `msg` also includes the unblock timestamp in milliseconds and countdown (`IP rate limit exceeded. Please retry after <unblockAtMs> (in <seconds>s).` or `Account rate limit exceeded. Please retry after <unblockAtMs> (in <seconds>s).`). All `100410` responses uniformly return the standard HTTP `Retry-After` header (in seconds). Stop polling that endpoint immediately and retry only after `Retry-After` seconds or the specified unblock time.
- **Per-endpoint isolation**: Blocks are isolated per endpoint. Other endpoints under the same UID or IP remain unaffected.
- **Non-extending countdown**: Continuing to send requests during a 300-second cooldown **does not reset or extend** the penalty timer; the API keeps returning the remaining countdown. Clients must still pause immediately until unblocked to avoid network firewall protection (HTTP `418` / `403`).
- **Response headers**:
  - `X-RateLimit-Requests-Remain`: remaining requests in the current window.
  - `X-RateLimit-Requests-Expire`: remaining time until the current window expires (milliseconds, `ms`).
  - `Retry-After`: standard HTTP response header (seconds, `s`) uniformly returned on `100410` rate-limit responses (reflecting either the current window reset countdown or remaining temporary block duration).

## Continuous-Error Circuit Breaker (`109429`)

- **Trigger condition (zombie-request protection)**: Distinct from `100410` rate-limit throttling, `109429` is a **short-lived circuit breaker** triggered specifically when a client **continuously hits the exact same error code on the same endpoint over a time window with zero successful requests in between** (stuck/zombie retry loop).
- **Per-endpoint isolation**: The circuit breaker applies strictly to the specific failing API endpoint only; all other API endpoints under the same account or IP remain completely unaffected.
- **Normal traffic unaffected**: Occasional errors or normal calls interspersed with successful responses will not trigger `109429`.
- **Recovery**: Inspect the underlying error code and unblock timestamp (`can retry after time: <ms>`) in `msg`, stop retrying immediately, fix the root cause (e.g. filter paused/delisted symbols or fix invalid parameters), and resume only after the unblock timestamp.

## Order Cancellation Rate Limit (Spot & USDT-M Perpetual)

In addition to request-frequency rate limits (`100410`), BingX enforces rolling **1-hour** order cancellation rate limits on both **Spot API** and **USDT-M Perpetual Futures API** (official announcement: `https://bingx.com/en/support/articles/39958644800537`):

- **Scope (Account-Level, NOT Per-Symbol)**: Counted and enforced **per account UID** across **all trading pairs** within each product line — **not per individual symbol** (Spot and USDT-M Perpetual are tracked independently of each other). Once triggered, the 10-minute restriction applies across all symbols under that account for the affected product line and order category.
- **Formula**: `Order Cancellation Rate = Number of Canceled Orders / Total Historical Completed Orders (Filled + Canceled)` across all symbols under the account over the past 1 hour.
- **Trigger thresholds** (both the 1-hour order count threshold AND cancellation rate `>= 99%` must be met):

| Order Type | Window | 1-Hour Order Count Threshold | Cancellation Rate Trigger | Restriction (10 Minutes) |
|---|---|---|---|---|
| **All Orders** | Past 1 hour | `>= 2,000` | `>= 99%` | Restricts all buy / open / add orders |
| **Limit** | Past 1 hour | `>= 500` | `>= 99%` | Restricts Limit buy / open / add orders |
| **Post Only (Maker)** | Past 1 hour | `>= 500` | `>= 99%` | Restricts Post Only buy / open / add orders |
| **IOC** | Past 1 hour | `>= 500` | `>= 99%` | Restricts IOC buy / open / add orders |
| **FOK** | Past 1 hour | `>= 500` | `>= 99%` | Restricts FOK buy / open / add orders |

- **Restriction & auto-recovery**: Once triggered, buying (Spot) or opening/adding positions (USDT-M Perpetual) for the affected order category is automatically restricted for **10 minutes** and lifted automatically once expired. Selling (Spot) and reducing/closing positions (Perpetual) remain unaffected.
- **Error codes**: Spot API returns `code: 100400` and USDT-M Perpetual API returns `code: 109400` with a reference to `https://bingx.com/en/support/articles/39958644800537` in `msg`.
- **Client guidance**: Auto-canceled `PostOnly`, `IOC`, and `FOK` orders count toward cancellation rate statistics. Pause new buy/open orders for the restricted category for 10 minutes instead of tight-loop retrying (continuous identical failures can also trigger `109429`), and tune quoting logic to improve fill ratios. Always refer to `https://bingx.com/en/support/articles/39958644800537` for the latest official thresholds.

## WebSocket Connection, Subscription & Request Rate Limits

- **Connection limit per IP**: Up to **600** WebSocket connections per IP; exceeding this limit causes new connection attempts to fail.
- **Subscription limit per connection**: Up to **200** topics per WebSocket connection; exceeding this limit returns error code `80403` (`your topic num over max 200`) while keeping the connection open.
- **Upstream request rate limit per connection**: Up to **300 requests per 10 seconds** per WebSocket connection (covers `sub` / `unsub` requests; `Ping` / `Pong` heartbeats are excluded). Excess requests are rejected without disconnecting, and at most one error frame is returned per 10-second window with error code `100410`:
  `{"id":"","code":100410,"msg":"Too many requests on this WebSocket connection (limit: 300 requests per 10s), please slow down","dataType":"","data":null}`
- **Client guidance**: Pace and batch subscribe/unsubscribe bursts smoothly so each connection stays within 200 active topics and 300 upstream requests per 10 seconds.

## Client Behavior

- Respect documented UID limits and any independently confirmed API limits.
- Do not configure IP token buckets from documentation group identifiers.
- On `100410`, inspect `msg` and `Retry-After` first: if `msg` is `Too many requests, please retry later` (no unblock timestamp), reduce concurrency and retry with bounded exponential backoff with jitter; if `msg` carries `IP rate limit exceeded` / `Account rate limit exceeded` (with optional `Please retry after <unblockAtMs> (in <seconds>s).`) or `Retry-After` is present, identify whether the shared egress IP or account UID hit the quota and wait for `Retry-After` seconds or until the specified unblock time before retrying. On a `109429` error-burst block, back off until `can retry after time: <ms>` in `msg`. Otherwise use bounded exponential backoff with jitter.
- Do not blindly retry order placement or other writes after an ambiguous response; reconcile order state first.
- Keep REST endpoint policies separate from WebSocket connection and subscription policies. REST group identifiers do not specify WebSocket frame rates.

## Verification Boundary

A reported test on 2026-10-09 made 12 queries at approximately four requests per second, all with HTTP 200 and business code 0. This is limited evidence for that account, source IP, and time window, not proof of unrestricted access. A rate of 25 requests per second was not tested.

The correction is based on documentation source semantics and its changelog. Confirm current production policy with the API owner before raising traffic rates.

## Validation

The repository quality validator requires endpoint rate annotations and rejects the legacy IP rate wording derived from groups 2 and 3 in skill Markdown. If a future independently verified policy genuinely uses either rate, update this regression guard together with the supporting evidence.
