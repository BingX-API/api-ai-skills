# BingX Trading Plan API Reference

## Funding Rate

`GET /openApi/swap/v2/quote/premiumIndex`

Rate limit: 500/10s per IP.

**Base URL:** `https://open-api.bingx.com`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | No | Trading pair, for example `BTC-USDT` |

**Response data:** funding rate, mark price, index price, and next funding time.

## Klines

`GET /openApi/swap/v3/quote/klines`

Rate limit: 500/10s per IP.

**Base URL:** `https://open-api.bingx.com`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, for example `BTC-USDT` |
| interval | string | Yes | Kline interval |
| limit | int | No | Number of candles |
| startTime | int64 | No | Start timestamp in milliseconds |
| endTime | int64 | No | End timestamp in milliseconds |

**Response data:** array of kline objects with `open`, `high`, `low`, `close`, `volume`, and `time`.

## Depth

`GET /openApi/swap/v2/quote/depth`

Rate limit: 500/10s per IP.

**Base URL:** `https://open-api.bingx.com`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, for example `BTC-USDT` |
| limit | int | No | Depth limit |

**Response data:** bid and ask levels (`bids`, `asks`).

## Open Interest

`GET /openApi/swap/v2/quote/openInterest`

Rate limit: 500/10s per IP.

**Base URL:** `https://open-api.bingx.com`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| symbol | string | Yes | Trading pair, for example `BTC-USDT` |

**Response data:** current `openInterest`, `symbol`, and `time`.

## Optional Sentiment & Liquidation Input (`--sentiment-data`)

`scripts/scoring.py` accepts an optional JSON object via `--sentiment-data` (pass `{}` to evaluate sentiment and liquidation neutrally):

| Field | Type | Description |
|-------|------|-------------|
| `global_account_long_short_ratio` | number | Optional global account long/short ratio |
| `top_account_long_short_ratio` | number | Optional top account long/short ratio |
| `top_position_long_short_ratio` | number | Optional top position long/short ratio |
| `liqAbove` | number | Optional aggregated liquidation intensity above current price |
| `liqBelow` | number | Optional aggregated liquidation intensity below current price |
