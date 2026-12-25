# Base URLs

All BingX OpenAPI endpoints share the same base URL prefix. Choose the environment that matches your use case.

## Environment Table

| Environment ID | Description | Base URL (Primary) | Base URL (Fallback) |
|----------------|-------------|---------------------|---------------------|
| `prod-live` | Production Live | `https://open-api.bingx.com` | `https://open-api.bingx.pro` |
| `prod-vst` | Production Simulated (Testnet) | `https://open-api-vst.bingx.com` | `https://open-api-vst.bingx.pro` |

### WebSocket Endpoints (Live & VST Demo)

| Product / Environment | Public Market Stream | Private Account Stream (requires ListenKey) |
|-----------------------|----------------------|---------------------------------------------|
| USDT-M Perpetual (`prod-live`) | `wss://open-api-swap.bingx.com/swap-market` | `wss://open-api-swap.bingx.com/swap-market?listenKey=<key>` |
| USDT-M Perpetual VST Demo (`prod-vst`) | `wss://vst-open-api-ws.bingx.com/swap-market` | `wss://vst-open-api-ws.bingx.com/swap-market?listenKey=<key>` |
| Spot (`prod-live`) | `wss://open-api-ws.bingx.com/market` | `wss://open-api-ws.bingx.com/market?listenKey=<key>` |
| Coin-M Perpetual (`prod-live`) | `wss://open-api-cswap-ws.bingx.com/market` | `wss://open-api-cswap-ws.bingx.com/market?listenKey=<key>` |

> **VST Demo Notes:** Generate and extend VST ListenKeys against `https://open-api-vst.bingx.com/openApi/user/auth/userDataStream` (do not reuse live ListenKeys or live WS endpoints). VST shares live API Keys and permissions with no separate VST-only toggle (enable **Read + Perpetual Futures** permissions; use a dedicated sub-account API Key + IP whitelist to prevent accidental live orders). Perpetual Futures VST and Standard Futures demo balances are separate accounts (`open-api-vst.bingx.com` operates on USDT-M Perpetual Demo only; claim funds via `POST /openApi/swap/v2/trade/getVst`). `assetMode` / `marginAssets` / `multiAssetsRules` / `cancelAllAfter` are live-only (`assetMode` returns HTTP 404 on VST), and `balance.userId` differs from `account/v1/uid` `data.uid` by design (verify via `String(data.uid) === balance.shortUid`). Rate limits are independent of live (`100410` triggers a 300s cooldown; respect `Retry-After`). On `100413`, verify key status/expiry, IP whitelist, and Perpetual Futures permission.

Select `prod-live` for real trading or `prod-vst` for simulation explicitly. Missing or unknown environments must fail before any request. Keep authenticated destinations fixed to the official URLs in this table and disable HTTP redirects.

## Domain Priority Constraint

**The `.com` domain is the mandatory primary endpoint. The `.pro` domain is a fallback ONLY for network-level failures.**

1. **Always call `.com` first** — every request must target the primary `.com` domain.
2. **Fallback for GET only** — a read-only GET may use `.pro` after a network error or timeout. Writes must use the primary once. On a timeout, interrupted response, invalid response or HTTP error for a write, report `OUTCOME_UNKNOWN` and reconcile the operation status before considering a new write. A lost response does not prove the operation failed.
3. **Never fallback on business errors** — if the `.com` domain responds with an HTTP status and a valid JSON body (even if `code !== 0`), that is a successful network round-trip. Do **not** retry with `.pro`; throw the business error immediately.

## TypeScript Helper

Use this constant in your code to switch environments easily. Each environment maps to an array of URLs — primary first, fallback second:

```typescript
const BASE_URLS: Record<string, string[]> = {
  "prod-live": ["https://open-api.bingx.com", "https://open-api.bingx.pro"],
  "prod-vst":  ["https://open-api-vst.bingx.com", "https://open-api-vst.bingx.pro"],
};

function getBaseUrls(env: string): string[] {
  if (env !== "prod-live" && env !== "prod-vst") throw new Error("UnknownEnvironment");
  return BASE_URLS[env];
}

function isNetworkOrTimeout(e: unknown): boolean {
  if (e instanceof TypeError) return true;
  if (e instanceof DOMException && e.name === "AbortError") return true;
  if (e instanceof Error && e.name === "TimeoutError") return true;
  return false;
}
```

## Official Documentation Portal

- **English Docs:** `https://developers.bingx.com/api-docs/en?view=docs`
- **Chinese Docs:** `https://developers.bingx.com/api-docs/zh-TW?view=docs`
- **AI Skills Hub:** `https://developers.bingx.com/api-docs/en?view=skills`
- **API Broker Program:** `https://developers.bingx.com/api-docs/en?view=broker`
- **Exact Page / Endpoint Route Index:** see [`docs-routes.md`](docs-routes.md)
