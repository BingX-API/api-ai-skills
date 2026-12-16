# BingX API Rate Limits

## Source Fields and IP Groups

The API documentation field `api.rate-limitation` specifies the documented UID request rate. The field `api.ip-rate-limitation` is an IP policy group identifier, not a requests-per-second value. Never append a requests-per-second unit to a group identifier.

The documentation changelog dated 2025-12-16 states that the former IP limits for account endpoint groups 2 and 3 were removed: the group-wide 2000 requests per 10 seconds and per-endpoint 300 requests per 10 seconds no longer apply.

Group 1 is displayed as 500 requests per 10 seconds in the documentation renderer, not 1 request per second. Existing group-1 annotations require a separate endpoint-by-endpoint audit; do not infer a live gateway limit from an identifier.

Removal of the former group limits does not imply unlimited requests, exemption from other service protections, or verification of the live gateway configuration for every source IP.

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
- `POST /openApi/cswap/v1/trade/allOpenOrders`
- `GET /openApi/swap/v1/trade/positionHistory`

Where no documented UID rate remains, the annotation explicitly says that the rate is not verified. Do not invent a numeric replacement.

## Temporary Block Penalty (`100410`)

- **Rate-limit windows**: UID-scoped signed endpoints are counted on a **1-second** window; IP-scoped endpoints are counted on a **10-second** window.
- **Fixed 300-second (5-minute) penalty**: Exceeding an endpoint's rate limit **once** within the window immediately writes a **300-second (5-minute)** temporary block in the gateway (both UID-scoped and IP-scoped limits use the same 300s duration), returning business code `100410`.
- **Per-endpoint isolation**: Blocks are isolated per endpoint. Other endpoints under the same UID or IP remain unaffected.
- **Non-extending countdown**: Continuing to send requests during the 300-second cooldown **does not reset or extend** the penalty timer; the gateway keeps returning the remaining countdown. Clients must still pause immediately until unblocked to avoid network firewall protection (HTTP `418` / `403`).
- **Response headers**:
  - `X-RateLimit-Requests-Remain`: remaining requests in the current window.
  - `X-RateLimit-Requests-Expire`: remaining time until the current window expires (milliseconds, `ms`).
  - `Retry-After`: remaining temporary block duration (seconds, `s`) when `100410` is active.

## Client Behavior

- Respect documented UID limits and any independently confirmed gateway limits.
- Do not configure IP token buckets from documentation group identifiers.
- On a `100410` rate-limit temporary block (fixed **300s / 5-minute** per-endpoint block; non-extending countdown), honor the standard HTTP `Retry-After` response header (seconds) and the unblock timestamp/countdown in `msg` (`Rate limit exceeded. Please retry after <unblockAtMs> (in <seconds>s).`); on a `109429` error-burst block, back off until `can retry after time: <ms>` in `msg`. Otherwise use bounded exponential backoff with jitter.
- Do not blindly retry order placement or other writes after an ambiguous response; reconcile order state first.
- Keep REST endpoint policies separate from WebSocket connection and subscription policies. REST group identifiers do not specify WebSocket frame rates.

## Verification Boundary

A reported test on 2026-10-09 made 12 queries at approximately four requests per second, all with HTTP 200 and business code 0. This is limited evidence for that account, source IP, and time window, not proof of unrestricted access. A rate of 25 requests per second was not tested.

The correction is based on documentation source semantics and its changelog. Confirm current production policy with the API owner before raising traffic rates.

## Validation

The repository quality validator requires endpoint rate annotations and rejects the legacy IP rate wording derived from groups 2 and 3 in skill Markdown. If a future independently verified policy genuinely uses either rate, update this regression guard together with the supporting evidence.
