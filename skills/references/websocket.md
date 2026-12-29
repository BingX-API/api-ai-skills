# BingX WebSocket 连接规范

本文档描述所有 BingX WebSocket skill 共用的连接规范，包括消息压缩、心跳机制、订阅格式和 Listen Key 生命周期管理。

---

## WebSocket 端点

| 产品线 | 行情数据（公开） | 账户数据（需 listenKey） |
|--------|-----------------|------------------------|
| USDT-M 永续合约 | `wss://open-api-swap.bingx.com/swap-market` | `wss://open-api-swap.bingx.com/swap-market?listenKey=<key>` |
| USDT-M 永续模拟盘（VST） | `wss://vst-open-api-ws.bingx.com/swap-market` | `wss://vst-open-api-ws.bingx.com/swap-market?listenKey=<key>` |
| 现货 | `wss://open-api-ws.bingx.com/market` | `wss://open-api-ws.bingx.com/market?listenKey=<key>` |
| 币本位永续合约 | `wss://open-api-cswap-ws.bingx.com/market` | `wss://open-api-cswap-ws.bingx.com/market?listenKey=<key>` |

### 连接、订阅与请求频率限制

| 限制项 | 限额 | 超限行为与返回错误 |
|--------|------|-------------------|
| 单 IP 最大连接数 | **600** 条 WebSocket 连接 | 新连接建立失败 |
| 单连接最大订阅 topic 数 | **200** 个 topic | 返回错误码 `80403`（`your topic num over max 200`），**连接保持不断开** |
| 单连接上行请求频率上限 | **300 次 / 10 秒**（含 `sub`/`unsub`；`Ping`/`Pong` 心跳不计入） | 超出请求被拒绝，**连接保持不断开**，每个 10 秒窗口最多回传 1 帧错误提示（错误码 `100410`）：`{"id":"","code":100410,"msg":"Too many requests on this WebSocket connection (limit: 300 requests per 10s), please slow down","dataType":"","data":null}` |

> 建连批量订阅或分批换订（`unsub` + `sub`）时请平缓控制发送节奏，避免 10 秒内单连接超过 300 条请求。

---

## GZIP 解压

所有 WebSocket 推送消息均经过 **GZIP 压缩**。客户端收到二进制帧后，必须先进行 GZIP 解压，再按 UTF-8 解码为字符串。

```typescript
import * as pako from "pako";

function decompress(data: ArrayBuffer): string {
  const decompressed = pako.ungzip(new Uint8Array(data));
  return new TextDecoder("utf-8").decode(decompressed);
}
```

---

## Ping/Pong 心跳

服务端会定期发送经过 GZIP 压缩的心跳消息，客户端收到后 **必须** 立即按对应格式回复，否则连接将被服务端断开：
- **U 本位永续（Swap）**：服务端发纯文本 `"Ping"`，客户端回复纯文本 `"Pong"`；
- **现货（Spot）与币本位（Coin-M）**：服务端发 JSON `{"ping":"<id>","time":"..."}`，客户端回复 `{"pong":"<id>","time":"..."}`（保留原 `ping` ID 及 `time` 字段）。

```typescript
ws.onmessage = (event) => {
  const text = decompress(event.data).trim();
  if (text === "Ping") {
    ws.send("Pong");
    return;
  }
  try {
    const obj = JSON.parse(text);
    if (obj && typeof obj === "object" && "ping" in obj) {
      const pong: Record<string, unknown> = { pong: obj.ping };
      if ("time" in obj) pong.time = obj.time;
      ws.send(JSON.stringify(pong));
      return;
    }
  } catch {
    // 非 JSON 帧继续交由业务处理
  }
  // 处理业务消息...
};
```

---

## 订阅消息格式

行情数据流需要通过发送 JSON 消息进行订阅/取消订阅。

### 订阅请求

```json
{
  "id": "unique-request-id",
  "reqType": "sub",
  "dataType": "BTC-USDT@trade"
}
```

### 取消订阅请求

```json
{
  "id": "unique-request-id",
  "reqType": "unsub",
  "dataType": "BTC-USDT@trade"
}
```

### 参数说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| id | string | 是 | 请求唯一标识符，可使用 UUID |
| reqType | string | 是 | `sub` 订阅 / `unsub` 取消订阅 |
| dataType | string | 是 | 订阅频道标识，格式为 `{symbol}@{channel}`，交易对中必须包含连字符 `-` |

### dataType 格式示例

- `BTC-USDT@trade` -- 逐笔成交
- `BTC-USDT@kline_1m` -- 1 分钟 K 线（现货使用 `1min`/`60min`/`1day` 等格式，见各产品 `api-reference.md`）
- `BTC-USDT@depth20@500ms` -- 20 档深度，500ms 推送（现货不带 `@interval` 后缀，如 `BTC-USDT@depth20`）
- `BTC-USDT@ticker` -- 24h 行情
- `BTC-USDT@lastPrice` -- 最新成交价
- `BTC-USDT@markPrice` -- 标记价格
- `BTC-USDT@bookTicker` -- 最优挂单
- `BTC-USDT@incrDepth` -- 增量深度

> **币本位合约**使用 `BTC-USD` 格式（非 `BTC-USDT`）。

---

## Listen Key 生命周期

账户数据流需要通过 Listen Key 鉴权。Listen Key 通过 REST API 管理：

| 操作 | 方法 | 路径 | 说明 |
|------|------|------|------|
| 生成 | POST | `/openApi/user/auth/userDataStream` | 返回 listenKey，有效期 1 小时 |
| 延期 | PUT | `/openApi/user/auth/userDataStream` | 延长有效期至 60 分钟，建议每 30 分钟调用一次 |
| 删除 | DELETE | `/openApi/user/auth/userDataStream` | 主动删除 listenKey |

### 关键注意事项

- Listen Key **有效期 1 小时**，过期后连接将收到 `listenKeyExpired` 事件推送
- 同一 UID 重复调用 `POST /openApi/user/auth/userDataStream` 会复用并续期当前有效的同一个 `listenKey`；支持同一 UID 同时建立多条私有 WebSocket 连接（热备双连各自独立接收全部账户与订单推送）
- **热备切换注意**：下线旧连接时只需关闭旧 WebSocket 传输连接，**切勿在备用连接仍共享同一 `listenKey` 时调用 `DELETE /openApi/user/auth/userDataStream`**，否则会导致该 UID 下所有在线连接收到 `listenKeyExpired` 并断连
- 建议每 **25–30 分钟** 调用延期接口保活，重连后务必立即通过 REST 快照（`balance`/`positions`/`openOrders`）补齐状态（详见 [`quant-reliability.md`](quant-reliability.md) 与 [`swap-reconciliation.md`](swap-reconciliation.md)）
- 生成/延期/删除操作均需要 HMAC SHA256 签名鉴权（参见 [`authentication.md`](authentication.md)）
- 请求头必须携带 `X-BX-APIKEY`

---

## USDT-M Incremental Depth

For USDT-M `{symbol}@incrDepth`, follow the [channel-specific initialization and recovery rules](../swap-ws-market/api-reference.md#how-to-maintain-incremental-depth-locally). Initialize only from an actual `action=all` snapshot (up to 1024 aggregated levels per side) on the connection carrying the active subscription, discarding any pre-snapshot `action=update`; in normal streaming after initialization, subsequent `action=update` (and periodic idle `action=all`) frames advance `lastUpdateId` consecutively (`N -> N+1`). `lastUpdateId` is node-local (resets across nodes on reconnect, provides no predecessor ID or checksum, and cannot be aligned with Swap REST `/openApi/swap/v2/quote/depth`, which returns timestamp `T` without `lastUpdateId`). On disconnect or post-initialization `lastUpdateId` discontinuity, prefer a new connection and wait for its `action=all` snapshot; snapshot delivery is not guaranteed. Old-connection snapshots and acknowledgements do not establish recovery, and a fixed-size buffer cannot guarantee recovery.

These rules are not a shared sequencing contract for Spot or Coin-M. Consult each product's reference separately; do not extrapolate USDT-M behavior to other channels.

---

## TypeScript WebSocket Helper

> **约束**：生成代码时 MUST 原样复制以下 `connectBingXWS` 函数。
> 仅允许修改：(1) WSS URL，(2) 订阅频道参数。

```typescript
import * as pako from "pako";

function decompress(data: ArrayBuffer | string): string {
  if (typeof data === "string") return data;
  const bytes = new Uint8Array(data);
  if (bytes.length >= 2 && bytes[0] === 0x1f && bytes[1] === 0x8b) {
    return new TextDecoder("utf-8").decode(pako.ungzip(bytes));
  }
  return new TextDecoder("utf-8").decode(bytes);
}

function connectBingXWS(
  url: string,
  channels: string[],
  onMessage: (data: unknown) => void
): WebSocket {
  const ws = new WebSocket(url);
  ws.binaryType = "arraybuffer";

  ws.onopen = () => {
    for (const ch of channels) {
      ws.send(JSON.stringify({
        id: crypto.randomUUID(),
        reqType: "sub",
        dataType: ch,
      }));
    }
  };

  ws.onmessage = (event) => {
    const text = decompress(event.data as ArrayBuffer | string).trim();
    if (text === "Ping") {
      ws.send("Pong");
      return;
    }
    try {
      const parsed = JSON.parse(text);
      if (parsed && typeof parsed === "object" && "ping" in parsed) {
        const pong: Record<string, unknown> = { pong: (parsed as Record<string, unknown>).ping };
        if ("time" in parsed) pong.time = (parsed as Record<string, unknown>).time;
        ws.send(JSON.stringify(pong));
        return;
      }
      onMessage(parsed);
    } catch {
      onMessage(text);
    }
  };

  ws.onerror = (err) => console.error("WS error:", err);
  ws.onclose = (ev) => console.log("WS closed:", ev.code, ev.reason);

  return ws;
}
```

### 代码使用规则

- **MUST** 原样复制 `connectBingXWS` 和 `decompress` 函数
- **MUST** 设置 `ws.binaryType = "arraybuffer"` 以便 GZIP 解压
- **MUST** 处理 Ping/Pong 心跳
- **MUST NOT** 移除 GZIP 解压逻辑
- **MUST NOT** 使用文本模式接收消息
