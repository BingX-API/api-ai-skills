# Quantitative Order Idempotency, Protective SL/TP & Private WebSocket Reliability

Synced with the official BingX OpenAPI Cookbook (`/docs/cookbook-quant-reliability`). This reference documents production-grade reliability standards for multi-strategy and multi-subaccount USDT-M perpetual trading systems.

---

## 1. `clientOrderId` Rules & Formatting

- Always supply a unique lowercase `clientOrderId` (`1–40` characters: letters, digits, `_`, or `-`) on every order placement.
- USDT-M perpetual endpoints automatically normalize `clientOrderId` to **lowercase** for storage and responses.
- Within a single `POST /openApi/swap/v2/trade/batchOrders` call, every order item must carry a distinct `clientOrderId`.
- Recommended format: `<strategy>_<epoch_ms>_<seq>` (for example, `s1_1734400000123_01`).
- **Spot 2-hour query window**: On Spot (`GET /openApi/spot/v1/trade/query`), querying by `clientOrderId` is only supported within **2 hours** of order creation (requests beyond 2 hours return error code `100400`). Always persist the exchange-assigned `orderId` returned on order placement and query by `orderId` (or `GET /openApi/spot/v1/trade/historyOrders`) beyond 2 hours.

---

## 2. Deterministic Recovery After Ambiguous Placement Outcomes

If `POST /openApi/swap/v2/trade/order` encounters a network timeout, connection reset, or ambiguous server error (`109500`, `109702`, HTTP `5xx`), **never blindly replay the placement request**:

1. **Halt** new order submissions for that trading intent.
2. **Verify** via `GET /openApi/swap/v2/trade/order?symbol=<symbol>&clientOrderId=<lowercase_id>` using bounded backoff (e.g., `300ms → 800ms → 2000ms`), cross-checking private WebSocket `ORDER_TRADE_UPDATE` and `GET /openApi/swap/v2/trade/openOrders`.
3. **Branch on verified state**:
   - Found (`NEW`, `PARTIALLY_FILLED`, `FILLED`, `CANCELED`): reconcile local state to the exchange response; do not place a duplicate order.
   - Confirmed non-existent (e.g., error `109404` or `80016`) and no unexpected position change occurred: if entry is still desired, generate a **brand-new `clientOrderId`** before placing a new order.
   - Still indeterminate: hold writes and reconcile full `openOrders` + `positions`.

---

## 3. Protective SL/TP Orders & Partial-Fill Discipline

- **Attached vs. Standalone SL/TP**: Passing `stopLoss` / `takeProfit` JSON on `POST /openApi/swap/v2/trade/order` activates protection automatically upon fill. Standalone `STOP_MARKET` / `TAKE_PROFIT_MARKET` orders submitted after entry are **not atomic** with entry; explicitly monitor and bound the unprotected window.
- **Partial Fills**: Cross-check `ORDER_TRADE_UPDATE` and `GET /openApi/swap/v2/user/positions` (`positionAmt`) so protective order sizes match actual open exposure.
- **Safe Modification**: Place and verify the replacement protective order (or use a supported cancel-replace endpoint) before cancelling an existing protective order.
- **Position Mode Alignment**:
  - **Hedge Mode** (`dualSidePosition=true`): set `positionSide` to `LONG` or `SHORT` and omit `reduceOnly`.
  - **One-Way Mode** (`dualSidePosition=false`): set `positionSide=BOTH` and use `reduceOnly=true` or `closePosition=true` for closing/protective orders.

---

## 4. Dual-Connection Private WebSocket Failover & Shared `listenKey` Rule

- Each UID's `listenKey` is valid for **60 minutes**. Calling `POST /openApi/user/auth/userDataStream` while a valid `listenKey` already exists **reuses and extends that same `listenKey`**. Renew proactively every **25–30 minutes** via `PUT /openApi/user/auth/userDataStream?listenKey=<key>`.
- Multiple concurrent private WebSocket connections are supported per UID (enabling zero-downtime hot-standby rotation); every authenticated connection independently receives `ACCOUNT_UPDATE`, `ORDER_TRADE_UPDATE`, `ACCOUNT_CONFIG_UPDATE`, and `SNAPSHOT` events.
- **Critical Failover Rule**: When rotating or retiring an old standby connection, **close only the old WebSocket transport—do NOT call `DELETE /openApi/user/auth/userDataStream`** while another active connection shares the same `listenKey`. Calling `DELETE` revokes the shared `listenKey` for the UID and triggers `listenKeyExpired` on all remaining connections.

---

## 5. Continuity & Rate-Limit Isolation Best Practices

- Private streams do not carry a single global contiguous sequence ID across all event types, and `Ping`/`Pong` confirms transport liveness only. Deduplicate dual-stream events by `(e, E, orderId, status, cumQty)` and run an immediate REST snapshot sync (`/v3/user/balance`, `/v2/user/positions`, `/v2/trade/openOrders`, recent `fillHistory`) on every connect or reconnect.
- Order-execution endpoints and account-query endpoints belong to separate rate-limit groups. Maintain live account state via private WebSocket, stagger periodic REST fallback checks (every `60–300s`) across sub-accounts, and apply jittered exponential backoff on rate-limit responses.
