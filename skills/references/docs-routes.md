# BingX Open API — Official Documentation URLs & Route Index

Authoritative mapping from BingX Open API guides, REST endpoints, and WebSocket streams to their live documentation page URLs on **https://developers.bingx.com**.

> **Agent Rule:** When a user asks where an endpoint, rule, FAQ, changelog, or Broker page lives in the official docs, ALWAYS look up the exact `docId` or `view` below and construct the exact URL. Never guess or fabricate a `docId`.

---

## URL & Route Rules

- **Domain:** `https://developers.bingx.com`
- **Language Path (`{lang}`):**
  - English: `en` -> `https://developers.bingx.com/api-docs/en`
  - Chinese: `zh-TW` -> `https://developers.bingx.com/api-docs/zh-TW` (Note: `/api-docs/zh-CN` automatically routes to `/api-docs/zh-TW`)

### Top-Level Portal Views

| Page / Section | English URL | Chinese URL |
|----------------|-------------|-------------|
| **API Documentation Home** | `https://developers.bingx.com/api-docs/en?view=docs` | `https://developers.bingx.com/api-docs/zh-TW?view=docs` |
| **Specific Guide / Endpoint Page** | `https://developers.bingx.com/api-docs/en?view=docs&id=<docId>` | `https://developers.bingx.com/api-docs/zh-TW?view=docs&id=<docId>` |
| **AI Skills Hub** | `https://developers.bingx.com/api-docs/en?view=skills` | `https://developers.bingx.com/api-docs/zh-TW?view=skills` |
| **API Broker Program & Application** | `https://developers.bingx.com/api-docs/en?view=broker` | `https://developers.bingx.com/api-docs/zh-TW?view=broker` |

---

## Skill to Documentation Entry Mapping

| Skill | Official Documentation Entry (English) |
|-------|----------------------------------------|
| `bingx-swap-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=swap-v2-quote-ticker` |
| `bingx-swap-trade` | `https://developers.bingx.com/api-docs/en?view=docs&id=swap-v2-trade-order-post` |
| `bingx-swap-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=swap-v3-user-balance` |
| `bingx-swap-ws-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=swap-ws-Swap-BTC-USDT-trade` |
| `bingx-swap-ws-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=swap-ws-listenkey-post` |
| `bingx-spot-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-v2-market-depth` |
| `bingx-spot-trade` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-v1-trade-order-post` |
| `bingx-spot-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-v1-account-balance` |
| `bingx-spot-wallet` | `https://developers.bingx.com/api-docs/en?view=docs&id=api-v3-capital-deposit-hisrec` |
| `bingx-spot-ws-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-ws-trade` |
| `bingx-spot-ws-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-ws-listenkey-post` |
| `bingx-coinm-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=cswap-v1-market-contracts` |
| `bingx-coinm-trade` | `https://developers.bingx.com/api-docs/en?view=docs&id=cswap-v1-trade-order-post` |
| `bingx-coinm-ws-market` | `https://developers.bingx.com/api-docs/en?view=docs&id=cswap-ws-trade` |
| `bingx-coinm-ws-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=cswap-ws-account-update` |
| `bingx-copytrade-spot` | `https://developers.bingx.com/api-docs/en?view=docs&id=copyTrading-v1-spot-trader-sellOrder-post` |
| `bingx-copytrade-swap` | `https://developers.bingx.com/api-docs/en?view=docs&id=copyTrading-v1-swap-trace-currentTrack` |
| `bingx-fund-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=spot-v1-account-balance` |
| `bingx-sub-account` | `https://developers.bingx.com/api-docs/en?view=docs&id=wallets-v1-capital-innerTransfer-apply-post` |
| `bingx-agent` | `https://developers.bingx.com/api-docs/en?view=docs&id=agent-v1-account-inviteAccountList` |
| `bingx-broker` | `https://developers.bingx.com/api-docs/en?view=broker` |
| `bingx-standard-trade` | `https://developers.bingx.com/api-docs/en?view=docs&id=contract-v1-balance` |
| `bingx-announcement` | `https://developers.bingx.com/api-docs/en?view=docs&id=content-v1-announcement` |
| `bingx-faq` | `https://developers.bingx.com/api-docs/en?view=docs&id=sign-faq` |
| Strategy & Analysis Skills (`bingx-technical-analysis`, `bingx-rsi-bottom-hunter`, `bingx-maker-entry`, `bingx-trade-review`, `bingx-dynamic-sl-tp`, `bingx-sentiment-dashboard`, `bingx-trading-plan`) | `https://developers.bingx.com/api-docs/en?view=skills` |

---

## Core Guides, Rules, FAQ & Changelog

| Section | Title | `docId` | English URL |
|---------|-------|---------|-------------|
| Cookbooks & Quickstarts | 5-Minute USDT-M Perpetual Order Quickstart | `cookbook-swap-order` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-swap-order` |
| Cookbooks & Quickstarts | Maintaining a Local OrderBook (Snapshot + Incremental Depth) | `cookbook-orderbook` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-orderbook` |
| Cookbooks & Quickstarts | Private WebSocket Lifecycle (ListenKey, Gzip & Heartbeat) | `cookbook-ws-private` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-ws-private` |
| Cookbooks & Quickstarts | VST Demo Trading Zero-Risk Integration Guide | `cookbook-vst-demo` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-vst-demo` |
| Cookbooks & Quickstarts | Non-Crypto (TradFi Stocks / Gold / Forex) Perpetual Guide | `cookbook-tradfi` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-tradfi` |
| Cookbooks & Quickstarts | USDT-M Perpetual Programmatic Reconciliation Guide (Fills × Positions × Income) | `cookbook-swap-reconciliation` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-swap-reconciliation` |
| Cookbooks & Quickstarts | Quantitative Order Idempotency, Protective SL/TP & Private WebSocket Reliability | `cookbook-quant-reliability` | `https://developers.bingx.com/api-docs/en?view=docs&id=cookbook-quant-reliability` |
| Basics, FAQ & WebSocket Rules | Basics | `sign-basic` | `https://developers.bingx.com/api-docs/en?view=docs&id=sign-basic` |
| Basics, FAQ & WebSocket Rules | WebSocket rules | `sign-ws-rules` | `https://developers.bingx.com/api-docs/en?view=docs&id=sign-ws-rules` |
| Basics, FAQ & WebSocket Rules | FAQ | `sign-faq` | `https://developers.bingx.com/api-docs/en?view=docs&id=sign-faq` |
| Basics, FAQ & WebSocket Rules | Error Code Reference | `error-codes` | `https://developers.bingx.com/api-docs/en?view=docs&id=error-codes` |
| Create API Key | Create an API key | `apikey-create` | `https://developers.bingx.com/api-docs/en?view=docs&id=apikey-create` |
| API Key Permissions | API key permissions | `apikey-permissions` | `https://developers.bingx.com/api-docs/en?view=docs&id=apikey-permissions` |
| Signature Authentication | Signature | `sign-auth` | `https://developers.bingx.com/api-docs/en?view=docs&id=sign-auth` |
| Rate Limits | Rate limit | `rate-limit` | `https://developers.bingx.com/api-docs/en?view=docs&id=rate-limit` |
| Changelog | Changelog | `changelog` | `https://developers.bingx.com/api-docs/en?view=docs&id=changelog` |

---

## Full Public Endpoint & WebSocket `docId` Index

To build a link for any row below, insert its `docId` into:

- English: `https://developers.bingx.com/api-docs/en?view=docs&id=<docId>`
- Chinese: `https://developers.bingx.com/api-docs/zh-TW?view=docs&id=<docId>`

### Swap

#### Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/swap/v2/server/time` | Query server time | `swap-v2-server-time` |
| GET | `/openApi/swap/v2/quote/contracts` | USDT-M Perp Futures symbols | `swap-v2-quote-contracts` |
| GET | `/openApi/swap/v2/quote/bookTicker` | Symbol Order Book Ticker | `swap-v2-quote-bookTicker` |
| GET | `/openApi/swap/v1/market/markPriceKlines` | Mark Price Kline/Candlestick Data | `swap-v1-market-markPriceKlines` |
| GET | `/openApi/swap/v1/ticker/price` | Symbol Price Ticker | `swap-v1-ticker-price` |
| GET | `/openApi/swap/v1/tradingRules` | Trading Rules | `swap-v1-tradingRules` |
| GET | `/openApi/swap/v1/quote/tradingSchedule` | Trading Schedule | `swap-v1-quote-tradingSchedule` |
| GET | `/openApi/swap/v2/quote/depth` | Order Book | `swap-v2-quote-depth` |
| GET | `/openApi/swap/v2/quote/trades` | Recent Trades List | `swap-v2-quote-trades` |
| GET | `/openApi/swap/v2/quote/premiumIndex` | Mark Price and Funding Rate | `swap-v2-quote-premiumIndex` |
| GET | `/openApi/swap/v2/quote/fundingRate` | Get Funding Rate History | `swap-v2-quote-fundingRate` |
| GET | `/openApi/swap/v3/quote/klines` | Kline/Candlestick Data | `swap-v3-quote-klines` |
| GET | `/openApi/swap/v2/quote/openInterest` | Open Interest Statistics | `swap-v2-quote-openInterest` |
| GET | `/openApi/swap/v2/quote/ticker` | 24hr Ticker Price Change Statistics | `swap-v2-quote-ticker` |
| GET | `/openApi/swap/v1/market/historicalTrades` | Query historical transaction orders | `swap-v1-market-historicalTrades` |

#### Trading Analytics

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/swap/v1/quote/chartSymbols` | Chart Supported Symbols | `swap-v1-quote-chartSymbols` |
| GET | `/openApi/swap/v1/liquidation/heatmap` | Liquidation Heatmap | `swap-v1-liquidation-heatmap` |
| GET | `/openApi/swap/v1/liquidation/levels` | Liquidation Levels | `swap-v1-liquidation-levels` |
| GET | `/openApi/swap/v1/openInterest/history` | Open Interest History | `swap-v1-openInterest-history` |
| GET | `/openApi/swap/v1/liquidation/statistics` | Liquidation Statistics | `swap-v1-liquidation-statistics` |
| GET | `/openApi/swap/v1/longShortRatio/history` | Long Short Ratio History | `swap-v1-longShortRatio-history` |

#### Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/swap/v2/trade/order` | Place order | `swap-v2-trade-order-post` |
| POST | `/openApi/swap/v2/trade/batchOrders` | Place multiple orders | `swap-v2-trade-batchOrders-post` |
| POST | `/openApi/swap/v2/trade/order/test` | Test Order | `swap-v2-trade-order-test-post` |
| GET | `/openApi/swap/v1/trade/positionHistory` | Query position history | `swap-v1-trade-positionHistory` |
| GET | `/openApi/swap/v2/trade/openOrder` | Query pending order status | `swap-v2-trade-openOrder` |
| GET | `/openApi/swap/v2/trade/order` | Query Order details | `swap-v2-trade-order` |
| GET | `/openApi/swap/v2/trade/marginType` | Query Margin Type | `swap-v2-trade-marginType` |
| POST | `/openApi/swap/v2/trade/marginType` | Change Margin Type | `swap-v2-trade-marginType-post` |
| GET | `/openApi/swap/v2/trade/leverage` | Query Leverage and Available Positions | `swap-v2-trade-leverage` |
| POST | `/openApi/swap/v2/trade/leverage` | Set Leverage | `swap-v2-trade-leverage-post` |
| GET | `/openApi/swap/v2/trade/forceOrders` | User's Force Orders | `swap-v2-trade-forceOrders` |
| GET | `/openApi/swap/v2/trade/allOrders` | Query Order history | `swap-v2-trade-allOrders` |
| POST | `/openApi/swap/v2/trade/positionMargin` | Modify Isolated Position Margin | `swap-v2-trade-positionMargin-post` |
| GET | `/openApi/swap/v2/trade/allFillOrders` | Query historical transaction orders | `swap-v2-trade-allFillOrders` |
| POST | `/openApi/swap/v1/positionSide/dual` | Set Position Mode | `swap-v1-positionSide-dual-post` |
| GET | `/openApi/swap/v1/positionSide/dual` | Query position mode | `swap-v1-positionSide-dual` |
| POST | `/openApi/swap/v1/trade/cancelReplace` | Cancel an Existing Order and Send a New Order | `swap-v1-trade-cancelReplace-post` |
| POST | `/openApi/swap/v1/trade/batchCancelReplace` | Cancel orders in batches and place orders in batches | `swap-v1-trade-batchCancelReplace-post` |
| POST | `/openApi/swap/v2/trade/cancelAllAfter` | Cancel All After | `swap-v2-trade-cancelAllAfter-post` |
| POST | `/openApi/swap/v1/trade/closePosition` | Close position by position ID | `swap-v1-trade-closePosition-post` |
| GET | `/openApi/swap/v1/trade/fullOrder` | All Orders | `swap-v1-trade-fullOrder` |
| GET | `/openApi/swap/v1/maintMarginRatio` | Position and Maintenance Margin Ratio | `swap-v1-maintMarginRatio` |
| GET | `/openApi/swap/v2/trade/fillHistory` | Query historical transaction details | `swap-v2-trade-fillHistory` |
| GET | `/openApi/swap/v2/trade/positionHistory` | Query Position History | `swap-v2-trade-positionHistory` |
| GET | `/openApi/swap/v1/positionMargin/history` | Isolated Margin Change History | `swap-v1-positionMargin-history` |
| POST | `/openApi/swap/v2/trade/getVst` | Apply VST | `swap-v2-trade-getVst-post` |
| POST | `/openApi/swap/v1/twap/order` | Place TWAP Order | `swap-v1-twap-order-post` |
| GET | `/openApi/swap/v1/twap/openOrders` | Query TWAP Entrusted Order | `swap-v1-twap-openOrders` |
| GET | `/openApi/swap/v1/twap/historyOrders` | Query TWAP Historical Orders | `swap-v1-twap-historyOrders` |
| GET | `/openApi/swap/v1/twap/orderDetail` | TWAP Order Details | `swap-v1-twap-orderDetail` |
| POST | `/openApi/swap/v1/twap/cancelOrder` | Cancel TWAP Order | `swap-v1-twap-cancelOrder-post` |
| POST | `/openApi/swap/v1/trade/assetMode` | Switch Multi-Assets Mode | `swap-v1-trade-assetMode-post` |
| GET | `/openApi/swap/v1/trade/assetMode` | Query Multi-Assets Mode | `swap-v1-trade-assetMode` |
| GET | `/openApi/swap/v1/trade/multiAssetsRules` | Query Multi-Assets Rules | `swap-v1-trade-multiAssetsRules` |
| POST | `/openApi/swap/v1/trade/amend` | Modify Order | `swap-v1-trade-amend-post` |
| GET | `/openApi/swap/v1/user/marginAssets` | Query Multi-Assets Margin | `swap-v1-user-marginAssets` |
| POST | `/openApi/swap/v1/trade/reverse` | One-Click Reverse Position | `swap-v1-trade-reverse-post` |
| POST | `/openApi/swap/v1/trade/autoAddMargin` | Hedge mode Position - Automatic Margin Addition | `swap-v1-trade-autoAddMargin-post` |
| POST | `/openApi/swap/v2/trade/closeAllPositions` | Close All Positions | `swap-v2-trade-closeAllPositions-post` |
| DELETE | `/openApi/swap/v2/trade/order` | Cancel Order | `swap-v2-trade-order-delete` |
| DELETE | `/openApi/swap/v2/trade/batchOrders` | Cancel multiple orders | `swap-v2-trade-batchOrders-delete` |
| DELETE | `/openApi/swap/v2/trade/allOpenOrders` | Cancel All Open Orders | `swap-v2-trade-allOpenOrders-delete` |
| GET | `/openApi/swap/v2/trade/openOrders` | Current All Open Orders | `swap-v2-trade-openOrders` |

#### WebSocket Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| WS | `{symbol}@depth{level}@{interval}` | Subscribe to partial depth | `swap-ws-depth` |
| WS | `{symbol}@trade` | Subscribe to trades | `swap-ws-trade` |
| WS | `{symbol}@kline_{interval}` | Subscribe to klines | `swap-ws-kline` |
| WS | `{symbol}@ticker` | Subscribe to the 24h ticker | `swap-ws-ticker` |
| WS | `{symbol}@lastPrice` | Subscribe to the last price | `swap-ws-last-price` |
| WS | `{symbol}@markPrice` | Subscribe to the mark price | `swap-ws-mark-price` |
| WS | `{symbol}@bookTicker` | Subscribe to the book ticker | `swap-ws-book-ticker` |
| WS | `{symbol}@incrDepth` | Subscribe to incremental depth | `swap-ws-incr-depth` |
| WS | `ws:Swap:BTC-USDT@depth5@500ms` | Partial Order Book Depth | `swap-ws-Swap-BTC-USDT-depth5-500ms` |
| WS | `ws:Swap:BTC-USDT@trade` | Subscribe the Latest Trade Detail | `swap-ws-Swap-BTC-USDT-trade` |
| WS | `ws:Swap:BTC-USDT@kline_1m` | Subscribe K-Line Data | `swap-ws-Swap-BTC-USDT-kline_1m` |
| WS | `ws:Swap:BTC-USDT@ticker` | Subscribe to 24-hour price changes | `swap-ws-Swap-BTC-USDT-ticker` |
| WS | `ws:Swap:BTC-USDT@lastPrice` | Subscribe to latest price changes | `swap-ws-Swap-BTC-USDT-lastPrice` |
| WS | `ws:Swap:BTC-USDT@markPrice` | Subscribe to latest mark price changes | `swap-ws-Swap-BTC-USDT-markPrice` |
| WS | `ws:Swap:BTC-USDT@bookTicker` | Subscribe to the Book Ticker Streams | `swap-ws-Swap-BTC-USDT-bookTicker` |
| WS | `ws:Swap:BTC-USDT@incrDepth` | Incremental Depth Information | `swap-ws-Swap-BTC-USDT-incrDepth` |

#### WebSocket Account Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/user/auth/userDataStream` | Create a listen key | `swap-ws-listenkey-post` |
| PUT | `/openApi/user/auth/userDataStream` | Keep a listen key alive | `swap-ws-listenkey-put` |
| DELETE | `/openApi/user/auth/userDataStream` | Delete a listen key | `swap-ws-listenkey-delete` |
| WS | `wss://open-api-swap.bingx.com/swap-market?listenKey=` | Account and position update, ACCOUNT_UPDATE | `swap-ws-account-update` |
| WS | `wss://open-api-swap.bingx.com/swap-market?listenKey=` | Order update, ORDER_TRADE_UPDATE | `swap-ws-order-update` |
| WS | `wss://open-api-swap.bingx.com/swap-market?listenKey=` | Account configuration update, ACCOUNT_CONFIG_UPDATE | `swap-ws-config-update` |
| WS | `ORDER_TRADE_UPDATE` | Order update push | `swap-ws-Swap-U-6-websocket-1-` |
| WS | `ACCOUNT_UPDATE` | Account balance and position update push | `swap-ws-Swap-U-6-websocket-2-` |
| WS | `ACCOUNT_CONFIG_UPDATE` | Configuration updates such as leverage and margin mode | `swap-ws-Swap-U-6-websocket-3-` |

#### Account

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/swap/v3/user/balance` | Query account data | `swap-v3-user-balance` |
| GET | `/openApi/swap/v2/user/positions` | Query position data | `swap-v2-user-positions` |
| GET | `/openApi/swap/v2/user/income` | Get Account Profit and Loss Fund Flow | `income-usdc-compare` |
| GET | `/openApi/swap/v2/user/income/export` | Export fund flow | `swap-v2-user-income-export` |
| GET | `/openApi/swap/v2/user/commissionRate` | Query Trading Commission Rate | `swap-v2-user-commissionRate` |
| GET | `/openApi/swap/v1/user/positionShareTemplates` | Query Position Share Templates | `swap-v1-user-positionShareTemplates` |
| GET | `/openApi/swap/v1/user/positionShareData` | Query Position Share Data | `swap-v1-user-positionShareData` |
| GET | `/openApi/swap/v1/user/positionShareImage` | Generate Position Share Image | `swap-v1-user-positionShareImage` |

### Spot

#### Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/spot/v2/market/depth` | Query aggregated depth | `spot-v2-market-depth` |
| GET | `/openApi/spot/v1/market/trades` | Query recent trades | `spot-v1-market-trades` |
| GET | `/openApi/spot/v2/market/kline` | Query klines | `spot-v2-market-kline` |
| GET | `/openApi/spot/v1/ticker/24hr` | Query the 24h ticker | `spot-v1-ticker-24hr` |
| GET | `/openApi/spot/v2/ticker/price` | Query the last price | `spot-v2-ticker-price` |
| GET | `/openApi/spot/v1/ticker/bookTicker` | Query the book ticker | `spot-v1-ticker-bookTicker` |
| GET | `/openApi/market/his/v1/kline` | Query historical klines | `market-his-v1-kline` |
| GET | `/openApi/market/his/v1/trade` | Query historical trades | `market-his-v1-trade` |
| GET | `/openApi/spot/v1/common/symbols` | Spot trading symbols | `spot-v1-common-symbols` |
| GET | `/openApi/spot/v2/quote/historicalTrades` | Historical Trades | `spot-v2-quote-historicalTrades` |
| GET | `/openApi/spot/v2/quote/trades` | Recent Trades List | `spot-v2-quote-trades` |
| GET | `/openApi/spot/v1/market/depth` | Order Book | `spot-v1-market-depth` |
| GET | `/openApi/spot/v2/quote/klines` | Kline/Candlestick Data | `spot-v2-quote-klines` |
| GET | `/openApi/spot/v2/quote/ticker` | 24hr Ticker Price Change Statistics | `spot-v2-quote-ticker` |
| GET | `/openApi/spot/v2/quote/depth` | Order Book aggregation | `spot-v2-quote-depth` |
| GET | `/openApi/spot/v2/quote/price` | Symbol Price Ticker | `spot-v2-quote-price` |
| GET | `/openApi/spot/v2/quote/bookTicker` | Symbol Order Book Ticker | `spot-v2-quote-bookTicker` |
| GET | `/openApi/spot/v2/quote/historicalKlines` | Historical K-line | `spot-v2-quote-historicalKlines` |

#### WebSocket Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| WS | `{symbol}@trade` | Subscribe to trades | `spot-ws-trade` |
| WS | `{symbol}@kline_{interval}` | Subscribe to klines | `spot-ws-kline` |
| WS | `{symbol}@depth{level}` | Subscribe to partial depth | `spot-ws-depth` |
| WS | `{symbol}@ticker` | Subscribe to the 24h ticker | `spot-ws-ticker` |
| WS | `{symbol}@lastPrice` | Subscribe to the last price | `spot-ws-last-price` |
| WS | `{symbol}@bookTicker` | Subscribe to the book ticker | `spot-ws-book-ticker` |
| WS | `{symbol}@incrDepth` | Subscribe to incremental depth | `spot-ws-incr-depth` |
| WS | `ws:Spot:BTC-USDT@trade` | Subscribe to Trade Detail | `spot-ws-Spot-BTC-USDT-trade` |
| WS | `ws:Spot:BTC-USDT@kline_1min` | K-line Streams | `spot-ws-Spot-BTC-USDT-kline_1min` |
| WS | `ws:Spot:BTC-USDT@depth5` | Subscribe Market Depth Data | `spot-ws-Spot-BTC-USDT-depth5-500ms-2` |
| WS | `ws:Spot:BTC-USDT@ticker` | Subscribe to 24-hour Price Change | `spot-ws-Spot-BTC-USDT-ticker` |
| WS | `ws:Spot:BTC-USDT@lastPrice` | Spot Latest Trade Price | `spot-ws-Spot-BTC-USDT-lastPrice` |
| WS | `ws:Spot:BTC-USDT@bookTicker` | Spot Best Order Book | `spot-ws-Spot-BTC-USDT-bookTicker` |
| WS | `ws:Spot:BTC-USDT@incrDepth` | Incremental and Full Depth Information | `spot-ws-Spot-BTC-USDT-incrDepth` |

#### WebSocket Account Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/user/auth/userDataStream` | Create a listen key | `spot-ws-listenkey-post` |
| PUT | `/openApi/user/auth/userDataStream` | Keep a listen key alive | `spot-ws-listenkey-put` |
| DELETE | `/openApi/user/auth/userDataStream` | Delete a listen key | `spot-ws-listenkey-delete` |
| WS | `wss://open-api-ws.bingx.com/market?listenKey=` | Order update, spot.executionReport | `spot-ws-execution-report` |
| WS | `wss://open-api-ws.bingx.com/market?listenKey=` | Account update, ACCOUNT_UPDATE | `spot-ws-account-update` |
| WS | `ws:Spot:spot.executionReport` | order update event | `spot-ws-Spot-spot-executionReport` |
| WS | `ws:Spot:ACCOUNT_UPDATE` | Subscription account balance push | `spot-ws-Spot-ACCOUNT_UPDATE` |

#### Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/spot/v1/trade/order` | Place order | `spot-v1-trade-order-post` |
| GET | `/openApi/spot/v1/trade/myTrades` | Query transaction details | `spot-v1-trade-myTrades` |
| GET | `/openApi/spot/v1/user/commissionRate` | Query Trading Commission Rate | `spot-v1-user-commissionRate` |
| POST | `/openApi/spot/v1/trade/cancelAllAfter` | Cancel All After | `spot-v1-trade-cancelAllAfter-post` |
| POST | `/openApi/spot/v1/oco/order` | Create an OCO Order | `spot-v1-oco-order-post` |
| POST | `/openApi/spot/v1/oco/cancel` | Cancel an OCO Order List | `spot-v1-oco-cancel-post` |
| GET | `/openApi/spot/v1/oco/orderList` | Query an OCO Order List | `spot-v1-oco-orderList` |
| GET | `/openApi/spot/v1/oco/openOrderList` | Query All Open OCO Orders | `spot-v1-oco-openOrderList` |
| GET | `/openApi/spot/v1/oco/historyOrderList` | Query OCO Historical Order List | `spot-v1-oco-historyOrderList` |
| POST | `/openApi/spot/v1/trade/batchOrders` | Place multiple orders | `spot-v1-trade-batchOrders-post` |
| POST | `/openApi/spot/v1/trade/cancel` | Cancel Order | `spot-v1-trade-cancel-post` |
| POST | `/openApi/spot/v1/trade/cancelOrders` | Cancel multiple orders | `spot-v1-trade-cancelOrders-post` |
| POST | `/openApi/spot/v1/trade/cancelOpenOrders` | Cancel all Open Orders on a Symbol | `spot-v1-trade-cancelOpenOrders-post` |
| POST | `/openApi/spot/v1/trade/order/cancelReplace` | Cancel an Existing Order and Send a New Order | `spot-v1-trade-order-cancelReplace-post` |
| GET | `/openApi/spot/v1/trade/query` | Query Order details | `spot-v1-trade-query` |
| GET | `/openApi/spot/v1/trade/openOrders` | Current Open Orders | `spot-v1-trade-openOrders` |
| GET | `/openApi/spot/v1/trade/historyOrders` | Query Order history | `spot-v1-trade-historyOrders` |

### CSwap

#### Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/cswap/v1/trade/order` | Place an order | `cswap-v1-trade-order-post` |
| POST | `/openApi/cswap/v2/trade/order` | Trade order | `cswap-v2-trade-order-post` |
| GET | `/openApi/cswap/v1/trade/allFillOrders` | Query Order Trade Detail | `cswap-v1-trade-allFillOrders` |
| DELETE | `/openApi/cswap/v1/trade/cancelOrder` | Cancel an Order | `cswap-v1-trade-cancelOrder-delete` |
| GET | `/openApi/cswap/v1/trade/openOrders` | Query all current pending orders | `cswap-v1-trade-openOrders` |
| GET | `/openApi/cswap/v1/trade/orderDetail` | Query Order | `cswap-v1-trade-orderDetail` |
| GET | `/openApi/cswap/v1/trade/orderHistory` | User's History Orders | `cswap-v1-trade-orderHistory` |
| GET | `/openApi/cswap/v1/trade/marginType` | Query Margin Type | `cswap-v1-trade-marginType` |
| POST | `/openApi/cswap/v1/trade/marginType` | Set Margin Type | `cswap-v1-trade-marginType-post` |
| POST | `/openApi/cswap/v1/trade/positionMargin` | Adjust Isolated Margin | `cswap-v1-trade-positionMargin-post` |
| GET | `/openApi/cswap/v1/user/commissionRate` | Query Trade Commission Rate | `cswap-v1-user-commissionRate` |
| GET | `/openApi/cswap/v1/trade/leverage` | Query Leverage | `cswap-v1-trade-leverage` |
| POST | `/openApi/cswap/v1/trade/leverage` | Modify Leverage | `cswap-v1-trade-leverage-post` |
| DELETE | `/openApi/cswap/v1/trade/allOpenOrders` | Cancel all orders | `cswap-v1-trade-allOpenOrders-delete` |
| POST | `/openApi/cswap/v1/trade/closeAllPositions` | Close all positions in bulk | `cswap-v1-trade-closeAllPositions-post` |
| GET | `/openApi/cswap/v1/user/positions` | Query Positions | `cswap-v1-user-positions` |
| GET | `/openApi/cswap/v1/user/balance` | Query Account Assets | `cswap-v1-user-balance` |
| GET | `/openApi/cswap/v1/trade/forceOrders` | Query force orders | `cswap-v1-trade-forceOrders` |

#### WebSocket Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| WS | `{symbol}@trade` | Subscribe to trades by symbol | `cswap-ws-trade` |
| WS | `{symbol}@lastPrice` | Subscribe to the last price | `cswap-ws-last-price` |
| WS | `{symbol}@markPrice` | Subscribe to the mark price | `cswap-ws-mark-price` |
| WS | `{symbol}@depth{level}` | Subscribe to partial depth | `cswap-ws-depth` |
| WS | `{symbol}@bookTicker` | Subscribe to the book ticker | `cswap-ws-book-ticker` |
| WS | `{symbol}@kline_{interval}` | Kline data | `cswap-ws-kline` |
| WS | `{symbol}@ticker` | Subscribe to the 24h ticker | `cswap-ws-ticker` |
| WS | `ws:CSwap:BTC-USD@trade` | Subscribe to Trade Details | `cswap-ws-CSwap-BTC-USD-trade` |
| WS | `ws:CSwap:BTC-USD@lastPrice` | Subscribe to the Latest Transaction Price | `cswap-ws-CSwap-BTC-USD-lastPrice` |
| WS | `ws:CSwap:BTC-USD@markPrice` | Subscribe to Mark Price | `cswap-ws-CSwap-BTC-USD-markPrice` |
| WS | `ws:CSwap:BTC-USD@depth5` | Subscribe to Limited Depth | `cswap-ws-CSwap-BTC-USD-depth5` |
| WS | `ws:CSwap:BTC-USD@bookTicker` | Subscribe to Best Bid and Ask | `cswap-ws-CSwap-BTC-USD-bookTicker` |
| WS | `ws:CSwap:BTC-USD@kline_1m` | Subscribe to Latest Trading Pair K-Line | `cswap-ws-CSwap-BTC-USD-kline_1m` |
| WS | `ws:CSwap:BTC-USD@ticker` | Subscribe to 24-Hour Price Change | `cswap-ws-CSwap-BTC-USD-ticker` |

#### WebSocket Account Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| WS | `wss://open-api-cswap-ws.bingx.com/market?listenKey=` | Account balance and position updates | `cswap-ws-account-update` |
| WS | `wss://open-api-cswap-ws.bingx.com/market?listenKey=` | Order update push | `cswap-ws-order-update` |
| WS | `wss://open-api-cswap-ws.bingx.com/market?listenKey=` | Leverage and margin-mode updates | `cswap-ws-config-update` |
| POST | `/openApi/user/auth/userDataStream` | Create a listen key | `cswap-ws-listenkey-post` |
| PUT | `/openApi/user/auth/userDataStream` | Keep a listen key alive | `cswap-ws-listenkey-put` |
| DELETE | `/openApi/user/auth/userDataStream` | Delete a listen key | `cswap-ws-listenkey-delete` |
| WS | `ACCOUNT_UPDATE` | Account balance and position update push | `cswap-ws-CSwap-7-websocket-1-` |
| WS | `ORDER_TRADE_UPDATE` | Order update push | `cswap-ws-CSwap-7-websocket-2-` |
| WS | `ACCOUNT_CONFIG_UPDATE` | Configuration updates such as leverage and margin mode | `cswap-ws-CSwap-7-websocket-3-` |

#### Market Data

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/cswap/v1/market/contracts` | Contract Information | `cswap-v1-market-contracts` |
| GET | `/openApi/cswap/v1/market/premiumIndex` | Mark Price & Current Funding Rate | `cswap-v1-market-premiumIndex` |
| GET | `/openApi/cswap/v1/market/openInterest` | Get Swap Open Interest | `cswap-v1-market-openInterest` |
| GET | `/openApi/cswap/v1/market/klines` | Get K-line Data | `cswap-v1-market-klines` |
| GET | `/openApi/cswap/v1/market/depth` | Query Depth Data | `cswap-v1-market-depth` |
| GET | `/openApi/cswap/v1/market/ticker` | Query 24-Hour Price Change | `cswap-v1-market-ticker` |

### Standard

#### Account

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/contract/v1/balance` | Query standard-futures balance | `contract-v1-balance` |
| GET | `/openApi/contract/v1/allPosition` | Query open positions | `contract-v1-allPosition` |

#### Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/contract/v1/allOrders` | Query order history | `contract-v1-allOrders` |

### Copy Trade

#### Perpetual Copy Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/copyTrading/v1/swap/trace/currentTrack` | Query current lead orders | `copyTrading-v1-swap-trace-currentTrack` |
| POST | `/openApi/copyTrading/v1/swap/trace/closeTrackOrder` | Close a lead order | `copyTrading-v1-swap-trace-closeTrackOrder-post` |
| POST | `/openApi/copyTrading/v1/swap/trace/setTPSL` | Traders set take profit and stop loss based on order numbers | `copyTrading-v1-swap-trace-setTPSL-post` |
| GET | `/openApi/copyTrading/v1/PFutures/traderDetail` | Personal Trading Overview | `copyTrading-v1-PFutures-traderDetail` |
| GET | `/openApi/copyTrading/v1/PFutures/profitHistorySummarys` | Profit Overview | `copyTrading-v1-PFutures-profitHistorySummarys` |
| GET | `/openApi/copyTrading/v1/PFutures/profitDetail` | Profit Details | `copyTrading-v1-PFutures-profitDetail` |
| POST | `/openApi/copyTrading/v1/PFutures/setCommission` | Set Commission Rate | `copyTrading-v1-PFutures-setCommission-post` |
| GET | `/openApi/copyTrading/v1/PFutures/tradingPairs` | Trader Gets Copy Trading Pairs | `copyTrading-v1-PFutures-tradingPairs` |

#### Spot Copy Trading

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/copyTrading/v1/spot/trader/sellOrder` | Trader sells spot assets based on buy order number | `copyTrading-v1-spot-trader-sellOrder-post` |
| GET | `/openApi/copyTrading/v1/spot/traderDetail` | Personal Trading Overview | `copyTrading-v1-spot-traderDetail` |
| GET | `/openApi/copyTrading/v1/spot/profitHistorySummarys` | Profit Summary | `copyTrading-v1-spot-profitHistorySummarys` |
| GET | `/openApi/copyTrading/v1/spot/profitDetail` | Profit Details | `copyTrading-v1-spot-profitDetail` |
| GET | `/openApi/copyTrading/v1/spot/historyOrder` | Query Historical Orders | `copyTrading-v1-spot-historyOrder` |

### Sub Account

#### Sub-Account Management

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/v1/account/apiRestrictions` | Query API key limits | `v1-account-apiRestrictions` |
| POST | `/openApi/wallets/v1/capital/deposit/createSubAddress` | Create a sub-account deposit address | `wallets-v1-capital-deposit-createSubAddress-post` |

### Agent

#### Agent / Affiliate

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/agent/v1/account/inviteAccountList` | Query Invited Users | `agent-v1-account-inviteAccountList` |
| GET | `/openApi/agent/v2/reward/commissionDataList` | Daily commission details | `agent-v2-reward-commissionDataList` |
| GET | `/openApi/agent/v1/account/inviteRelationCheck` | Query agent user information | `agent-v1-account-inviteRelationCheck` |
| GET | `/openApi/agent/v1/asset/depositDetailList` | Query the deposit details of invited users | `agent-v1-asset-depositDetailList` |
| GET | `/openApi/agent/v1/reward/third/commissionDataList` | Query API transaction commission (non-invitation relationship) | `agent-v1-reward-third-commissionDataList` |
| GET | `/openApi/agent/v1/asset/partnerData` | Query partner information | `agent-v1-asset-partnerData` |
| GET | `/openApi/agent/v1/commissionDataList/referralCode` | Invitation code data | `agent-v1-commissionDataList-referralCode` |
| GET | `/openApi/agent/v1/account/superiorCheck` | Superior verification | `agent-v1-account-superiorCheck` |
| GET | `/openApi/agent/v1/reward/channelCommissionList` | Channel Commission Details | `agent-v1-reward-channelCommissionList` |

### Common

#### Platform Announcements

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/content/v1/announcement` | Query announcements | `content-v1-announcement` |

#### Activity Center

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/activity/v1/getActivityList` | Query Activity List | `activity-v1-getActivityList` |
| GET | `/openApi/activity/v1/getPublicActivityList` | Query Public Activity List | `agent-activity-v1-getPublicActivityList` |

### Signal

#### Signal

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/social/v1/swap/signal` | Create Signal | `signal-social-v1-swap-signal-post` |

### Wallet

#### Fund Account

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/spot/v1/account/balance` | Query Assets | `spot-v1-account-balance` |
| GET | `/openApi/account/v1/allAccountBalance` | Asset overview | `account-v1-allAccountBalance` |
| GET | `/openApi/api/v3/asset/transfer` | Asset transfer records | `api-v3-asset-transfer` |
| POST | `/openApi/api/asset/v1/transfer` | Asset Transfer New | `api-asset-v1-transfer-post` |
| GET | `/openApi/api/asset/v1/transfer/supportCoins` | Query transferable currency | `api-asset-v1-transfer-supportCoins` |
| GET | `/openApi/api/v3/asset/transferRecord` | Asset transfer records new | `api-v3-asset-transferRecord` |
| GET | `/openApi/fund/v1/account/balance` | Query Fund Account Assets | `fund-v1-account-balance` |
| GET | `/openApi/wallets/v1/capital/innerTransfer/records` | Main account internal transfer records | `wallets-v1-capital-innerTransfer-records` |

#### Sub-Account Management

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/wallets/v1/capital/innerTransfer/apply` | Main Account internal transfer | `wallets-v1-capital-innerTransfer-apply-post` |
| POST | `/openApi/subAccount/v1/create` | Create Sub-account | `subAccount-v1-create-post` |
| POST | `/openApi/subAccount/v1/updateStatus` | Freeze/Unfreeze Sub-Account | `subAccount-v1-updateStatus-post` |
| POST | `/openApi/account/v1/innerTransfer/authorizeSubAccount` | Authorize Sub-Account Internal Transfer | `account-v1-innerTransfer-authorizeSubAccount-post` |
| POST | `/openApi/wallets/v1/capital/subAccountInnerTransfer/apply` | Sub-account Internal Transfer | `wallets-v1-capital-subAccountInnerTransfer-apply-post` |
| GET | `/openApi/wallets/v1/capital/subAccount/deposit/address` | Query Sub-account Deposit Address | `wallets-v1-capital-subAccount-deposit-address` |
| GET | `/openApi/wallets/v1/capital/deposit/subHisrec` | Get Sub-account Deposit Records | `wallets-v1-capital-deposit-subHisrec` |
| GET | `/openApi/wallets/v1/capital/subAccount/innerTransfer/records` | Query Sub-account Internal Transfer Records | `wallets-v1-capital-subAccount-innerTransfer-records` |
| GET | `/openApi/account/transfer/v1/subAccount/asset/transferHistory` | Query Master and Sub-Account Transfer History | `account-transfer-v1-subAccount-asset-transferHistory` |
| POST | `/openApi/account/transfer/v1/subAccount/transferAsset/supportCoins` | Query Master and Sub-Account Transferable Amount | `account-transfer-v1-subAccount-transferAsset-supportCoins-post` |
| GET | `/openApi/v1/account/apiPermissions` | Query API KEY Permissions | `v1-account-apiPermissions` |
| POST | `/openApi/account/transfer/v1/subAccount/transferAsset` | Master and Sub-Account Asset Transfer Interface | `account-transfer-v1-subAccount-transferAsset-post` |
| GET | `/openApi/subAccount/v1/allAccountBalance` | Batch Query Sub-Account Asset Overview | `subAccount-v1-allAccountBalance` |
| GET | `/openApi/account/v1/uid` | Query Account UID | `account-v1-uid` |
| GET | `/openApi/subAccount/v1/list` | Query Sub-account List | `subAccount-v1-list` |
| GET | `/openApi/subAccount/v1/assets` | Query Sub-account Asset Account | `subAccount-v1-assets` |
| POST | `/openApi/subAccount/v1/apiKey/create` | Create Sub-account API Key | `subAccount-v1-apiKey-create-post` |
| GET | `/openApi/account/v1/apiKey/query` | Query API Key Information | `account-v1-apiKey-query` |
| POST | `/openApi/subAccount/v1/apiKey/edit` | Edit Sub-Account API Key | `subAccount-v1-apiKey-edit-post` |
| POST | `/openApi/subAccount/v1/apiKey/del` | Delete Sub-Account API Key | `subAccount-v1-apiKey-del-post` |

#### Wallet (Deposit & Withdrawal)

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| GET | `/openApi/api/v3/capital/deposit/hisrec` | Deposit records | `api-v3-capital-deposit-hisrec` |
| GET | `/openApi/api/v3/capital/withdraw/history` | Withdraw records | `api-v3-capital-withdraw-history` |
| GET | `/openApi/wallets/v1/capital/config/getall` | Query currency deposit and withdrawal data | `wallets-v1-capital-config-getall` |
| POST | `/openApi/wallets/v1/capital/withdraw/apply` | Withdraw | `wallets-v1-capital-withdraw-apply-post` |
| GET | `/openApi/wallets/v1/capital/deposit/address` | Main Account Deposit Address | `wallets-v1-capital-deposit-address` |
| GET | `/openApi/wallets/v1/capital/deposit/riskRecords` | Deposit risk control records | `wallets-v1-capital-deposit-riskRecords` |

### Wealth

#### Dual-Currency Investment

| Method | Path / Stream | Title | `docId` |
|--------|---------------|-------|---------|
| POST | `/openApi/wealth/v1/product/dual-currency/invest-asset-list` | Dual-Currency Product List | `wealth-v1-product-dual-currency-invest-asset-list-post` |
| GET | `/openApi/wealth/v1/product/dual-currency/pre-order` | Dual-Currency Pre-Order Quote | `wealth-v1-product-dual-currency-pre-order` |
| POST | `/openApi/wealth/v1/product/dual-currency/order` | Dual-Currency Place Order | `wealth-v1-product-dual-currency-order-post` |
| GET | `/openApi/wealth/v1/product/dual-currency/position` | Dual-Currency Position Query | `wealth-v1-product-dual-currency-position` |
| GET | `/openApi/wealth/v1/product/dual-currency/order-records` | Dual-Currency Order Records | `wealth-v1-product-dual-currency-order-records` |
