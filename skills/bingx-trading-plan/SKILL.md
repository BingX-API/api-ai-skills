---
name: bingx-trading-plan
description: Use when the user asks for a BingX perpetual futures trading plan, entry/exit strategy, position sizing, risk management, stop-loss/take-profit levels, or conservative/steady/aggressive plans. It builds a 6-dimension trade score from market data, technical analysis, funding, open interest, and optional sentiment/liquidation metrics.
metadata:
  author: BingX
  version: "1.2.0"
  agent:
    requires:
      bins: ["python3"]
      python_packages: ["pandas", "numpy"]
      skills: ["bingx-swap-market", "bingx-technical-analysis"]
---

# BingX Trading Plan

**Base URL:** `https://open-api.bingx.com` | **Authentication:** BingX public market endpoints do not require HMAC signing. Include `X-SOURCE-KEY: BX-AI-SKILL` on BingX Open API requests.

## Quick Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/openApi/swap/v3/quote/klines` | GET | Klines for price context and ATR-style risk sizing |
| `/openApi/swap/v2/quote/premiumIndex` | GET | Funding rate and mark price for crowding context |
| `/openApi/swap/v2/quote/depth` | GET | Order book depth for entry and liquidity context |
| `/openApi/swap/v2/quote/openInterest` | GET | Current open interest for positioning context |

## Quick Start

```typescript
const BINGX_BASE_URL = "https://open-api.bingx.com";
const BASE_URLS = [BINGX_BASE_URL];

function isNetworkOrTimeout(error: unknown): boolean {
  if (!(error instanceof Error)) return false;
  return /fetch failed|network|timeout|aborted|ECONNRESET|ETIMEDOUT|ENOTFOUND/i.test(error.message);
}

async function fetchJson(url: string, init: RequestInit = {}): Promise<any> {
  const headers = new Headers(init.headers || {});
  if (url.startsWith(BINGX_BASE_URL)) {
    headers.set("X-SOURCE-KEY", "BX-AI-SKILL");
  }
  let lastError: unknown;
  for (const baseUrl of BASE_URLS) {
    try {
      const targetUrl = url.startsWith(BINGX_BASE_URL) ? url.replace(BINGX_BASE_URL, baseUrl) : url;
      const res = await fetch(targetUrl, { ...init, headers, signal: AbortSignal.timeout(10_000) });
      const data = await res.json();
      if (!res.ok) throw new Error(`BingX error HTTP ${res.status}: ${JSON.stringify(data)}`);
      if (data.code !== undefined && data.code !== 0) throw new Error(`BingX error ${data.code}: ${data.msg ?? JSON.stringify(data)}`);
      return data;
    } catch (error) {
      lastError = error;
      if (!isNetworkOrTimeout(error)) throw error;
    }
  }
  throw lastError instanceof Error ? new Error(`BingX error network: ${lastError.message}`) : new Error("BingX error network");
}
```

## Common Calls

**Get funding rate & mark price:**
```typescript
const funding = await fetchJson(`${BINGX_BASE_URL}/openApi/swap/v2/quote/premiumIndex?symbol=BTC-USDT`);
```

**Get recent klines:**
```typescript
const klines = await fetchJson(
  `${BINGX_BASE_URL}/openApi/swap/v3/quote/klines?symbol=BTC-USDT&interval=4h&limit=120`
);
```

**Get order book depth:**
```typescript
const depth = await fetchJson(`${BINGX_BASE_URL}/openApi/swap/v2/quote/depth?symbol=BTC-USDT&limit=20`);
```

**Get open interest:**
```typescript
const oi = await fetchJson(`${BINGX_BASE_URL}/openApi/swap/v2/quote/openInterest?symbol=BTC-USDT`);
```

## Trigger Scenarios

| User intent | Parsed parameters |
|-------------|-------------------|
| "BTC trading plan" | `symbol=BTC-USDT`, `direction=auto`, `risk_tier=all` |
| "Can ETH go long?" | `symbol=ETH-USDT`, `direction=long`, `risk_tier=all` |
| "Aggressive SOL short plan" | `symbol=SOL-USDT`, `direction=short`, `risk_tier=aggressive` |
| "Conservative BTC plan with 10% account exposure" | `symbol=BTC-USDT`, `direction=auto`, `risk_tier=conservative`, `account_pct=10%` |

## Execution Steps

### Step 1 - Parse Intent

Extract:

| Parameter | Default | Description |
|-----------|---------|-------------|
| symbol | `BTC-USDT` | Trading pair |
| direction | `auto` | `auto`, `long`, or `short` |
| risk_tier | `all` | `all`, `conservative`, `steady`, or `aggressive` |
| account_pct | unset | Optional account exposure mentioned by the user |

### Step 2 - Collect Data

Collect available data in parallel:

| Signal | Source | Status |
|--------|--------|--------|
| Price, funding, klines, depth, open interest | `bingx-swap-market` public endpoints | Available |
| Technical score, support, resistance | `bingx-technical-analysis` | Available |
| Long-short ratio & liquidation pressure | Optional user-provided or external analytics JSON | Optional (defaults to neutral `0` when omitted) |

If external long-short ratio or liquidation heatmap metrics are not supplied, pass `{}` to `--sentiment-data` and note in `Data Notes` that sentiment/liquidation dimensions were evaluated neutrally.

### Step 3 - Build 6-Dimension Score

```typescript
import { execFileSync } from "node:child_process";
import { homedir } from "node:os";

// Use serialized JSON strings from the preceding data steps as individual arguments.
// Run from this skill directory; this child receives no API credentials.
const output = execFileSync("python3", [
  "scripts/scoring.py",
  "--symbol",
  String(symbol),
  "--ta-result",
  technical_analysis_json,
  "--market-data",
  market_data_json,
  "--sentiment-data",
  sentiment_json
], { shell: false, encoding: "utf8", maxBuffer: 16 * 1024 * 1024,
  env: { PATH: process.env.PATH, HOME: homedir(), LANG: "en_US.UTF-8" } });
```

Optional `sentiment-data` JSON fields (pass `{}` if unavailable):

```json
{
  "global_account_long_short_ratio": 1.27,
  "top_account_long_short_ratio": 1.38,
  "top_position_long_short_ratio": 1.54,
  "liqAbove": 320000,
  "liqBelow": 120000
}
```

### Step 4 - Generate Risk Plans

```typescript
import { execFileSync } from "node:child_process";
import { homedir } from "node:os";

// Use serialized JSON strings from the preceding data steps as individual arguments.
// Run from this skill directory; this child receives no API credentials.
const output = execFileSync("python3", [
  "scripts/plan.py",
  "--symbol",
  String(symbol),
  "--direction",
  String(direction),
  "--risk-tier",
  String(risk_tier),
  "--score-result",
  score_json,
  "--current-price",
  String(price),
  "--support-resistance",
  support_resistance_json
], { shell: false, encoding: "utf8", maxBuffer: 16 * 1024 * 1024,
  env: { PATH: process.env.PATH, HOME: homedir(), LANG: "en_US.UTF-8" } });
```

### Step 5 - Present Output

Provide conservative, steady, and aggressive plans unless the user asks for a specific tier.

## Direction Rules

| Condition | Direction |
|-----------|-----------|
| User explicitly requests long or short | Use the requested direction and warn if it conflicts with the score |
| `auto` and score > +30 | LONG |
| `auto` and score < -30 | SHORT |
| `auto` and -29 <= score <= +29 | NEUTRAL; suggest waiting and provide reference plans only |

## Risk Profile Reference

| Profile | Risk | Entry | Stop Loss | Take Profit | Leverage | Position |
|---------|------|-------|-----------|-------------|----------|----------|
| conservative | Low | Limit order near support or resistance | 2.0x ATR-style distance | Single target around 3R | up to 3x | 1% account |
| steady | Medium | Limit or market order | 1.5x ATR-style distance | TP1 2R and TP2 3R | 3x to 10x | 2% account |
| aggressive | High | Market momentum entry | 1.0x ATR-style distance | TP1 1.5R, TP2 2R, TP3 3R plus trailing stop | 10x to 20x | 3% to 5% account |

## Output Template

```
{symbol} 6-Dimension Trading Score: {score}/100 ({label})

Trend           {score_trend}       {signal}
Momentum        {score_momentum}    {signal}
Volume          {score_volume}      {signal}
Funding         {score_funding}     {signal}
Long/Short      {score_sentiment}   {signal}
Liquidation     {score_liq}         {signal_or_data_note}

Overall View: {LONG/SHORT/NEUTRAL} (confidence: {HIGH/MEDIUM/LOW})

Conservative Plan
- Entry zone: ${entry_low} - ${entry_high}
- Stop loss: ${stop_loss}
- Take profit: ${tp1}
- Leverage: up to 3x
- Position: 1% account

Steady Plan
- Entry zone: ${entry_low} - ${entry_high}
- Stop loss: ${stop_loss}
- Take profit: TP1 ${tp1}, TP2 ${tp2}
- Leverage: 3x - 10x
- Position: 2% account

Aggressive Plan
- Entry zone: ${entry_low} - ${entry_high}
- Stop loss: ${stop_loss}
- Take profit: TP1 ${tp1}, TP2 ${tp2}, TP3 ${tp3}, trailing stop
- Leverage: 10x - 20x
- Position: 3% - 5% account

Data Notes
{fallback or data-quality notes, if any}

This is a market analysis reference, not investment advice. Control risk and respect stop loss.
```

## Agent Interaction Rules

- This skill produces analysis only. It must not place, cancel, or modify orders.
- Rely on BingX public market endpoints (`https://open-api.bingx.com`) for core market data, funding rate, depth, and open interest.
- When optional long-short ratio or liquidation heatmap inputs are unavailable, explicitly state in `Data Notes` that those dimensions default to neutral rather than fabricating numbers.
