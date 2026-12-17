# USDT-M Perpetual Programmatic Reconciliation Guide (Fills × Positions × Income)

Synced with the official BingX OpenAPI Cookbook (`/docs/cookbook-swap-reconciliation`). This reference defines the standard programmatic accounting and reconciliation workflow across USDT-M perpetual fills, closed positions, and ledger income records.

---

## 1. Timestamps, Retention Windows, and Pagination

All request and response timestamps (`startTime`, `endTime`, `startTs`, `endTs`, `filledTime`, `openTime`, `updateTime`, `time`) are **13-digit UTC Unix milliseconds**.

| Dataset | Endpoint | Retention / Max Span | Pagination & Limits | Primary Deduplication Key |
|---|---|---|---|---|
| Recent Fills | `GET /openApi/swap/v2/trade/fillHistory` | Last **7 days** (older `startTs` clamped to 7d ago) | `pageIndex` (default `1`) + `pageSize` (default `100`, max `1000`); `lastFillId` is **not** supported | `(symbol, orderId, tradeId)` |
| Historical Fills | `GET /openApi/swap/v2/trade/allFillOrders` | Up to **90 days** via rolling windows of ≤ **7 days** per call | `limit` (default `100`, max `1000`), `lastFillId` cursor, `tradingUnit` (`COIN` / `CONT`) | `(symbol, orderId, tradeId)` |
| Position History | `GET /openApi/swap/v1/trade/positionHistory` | `symbol` required; max **90 days** per query (default 90d if `startTs` omitted) | `pageIndex` (default `1`) + `pageSize` (default `100`, max `1000`) | `positionId` |
| Income Ledger | `GET /openApi/swap/v2/user/income` | Up to **90 days** (defaults to last **7 days** if both `startTime` & `endTime` omitted; returns `[]` if both > 90d ago) | `limit` (default `100`, max `1000`); Excel export at `GET /openApi/swap/v2/user/income/export` | `tranId` |

Valid `incomeType` values: `TRANSFER`, `REALIZED_PNL`, `FUNDING_FEE`, `TRADING_FEE`, `INSURANCE_CLEAR`, `TRIAL_FUND`, `ADL`, `SYSTEM_DEDUCTION`, `GTD_PRICE`.

---

## 2. Boundary-Safe Rolling Window Strategy

To prevent missing records that share identical millisecond timestamps across window edges:

1. Overlap consecutive rolling windows by **5 seconds**: `next_start_ms = last_seen_ts_ms - 5000`.
2. Deduplicate every dataset strictly by its unique primary key (`(symbol, orderId, tradeId)` for fills, `positionId` for positions, `tranId` for income).
3. Allow a **10-second tail buffer** (`endTime = window_end_ms + 10000`) when querying `/openApi/swap/v2/user/income` right after trade executions to absorb asynchronous ledger settlement.

---

## 3. Three-Table Cross-Check Invariants

> **Important**: Do **not** attempt a 1:1 join solely on `tradeId` between `fillHistory` / `allFillOrders` and `income`. Fill `tradeId` identifies an execution match, whereas ledger records in `income` follow an asynchronous accounting schema keyed by `tranId`.

Reconcile using three deterministic invariants:

1. **Per-Position P&L Identity**:
   `positionHistory.netProfit ≈ positionHistory.realisedProfit + positionHistory.positionCommission + positionHistory.totalFunding` (within rounding precision).
2. **Windowed Ledger Cross-Check**:
   Over `[openTime, updateTime + 10000ms]` for each `symbol`, compare summed `income` records (`REALIZED_PNL + TRADING_FEE + FUNDING_FEE + INSURANCE_CLEAR`) against closed-position net P&L plus open-position funding fees.
3. **Balance Conservation Check**:
   `Ending Balance (GET /openApi/swap/v3/user/balance) - Starting Balance ≈ Sum(all income records including TRANSFER) + Δ Unrealized P&L`.

---

## 4. Real-Time WebSocket + Scheduled REST Reconciliation

- Private WebSocket emits `ACCOUNT_UPDATE` with reason `m = "FUNDING_FEE"` upon funding fee settlement and `ORDER_TRADE_UPDATE` upon order fills.
- Use WebSocket events for low-latency live accounting, and run a scheduled REST three-table reconciliation job (e.g., hourly and daily at `00:05 UTC`) as the authoritative source of truth.
