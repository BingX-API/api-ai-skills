# BingX Agent — API Reference

**Base URLs:** see [`references/base-urls.md`](../references/base-urls.md) | **Auth:** HMAC-SHA256 — see [`references/authentication.md`](../references/authentication.md) | **Response:** `{ "code": 0, "msg": "", "data": ... }`

**Common parameters** (apply to all endpoints below):

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| timestamp | int64 | Yes | Request timestamp in milliseconds |
| recvWindow | int64 | No | Request validity window in ms, max 5000 |

---

## 1. Query Invited Users

### Endpoint

`GET /openApi/agent/v1/account/inviteAccountList`

Rate limit: 20/s per UID.

Returns a paginated list of users invited by the current agent, with KYC, deposit, trade, and welfare status for each invitee.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pageIndex` | int | Yes | Page number, must be greater than 0 |
| `pageSize` | int | Yes | Page size, must be greater than 0, max `200` |
| `startTime` | long | No | Start timestamp in **milliseconds**. Maximum query window is 30 days. Omit together with `endTime` to query all data |
| `endTime` | long | No | End timestamp in **milliseconds**. Maximum query window is 30 days |
| `lastUid` | long | No | Required when queried data exceeds 10,000 records. Pass the last UID of the current page on each subsequent request; omit on the first request |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of `InvitedUser` objects (see below) |
| `total` | int | Total number of invited users |
| `currentAgentUid` | long | Current agent UID |

**`InvitedUser` object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | int64 | Invited user UID |
| `ownInviteCode` | string | Invitation code belonging to the invited user |
| `inviterSid` | int64 | Superior (parent agent) UID |
| `inviteCode` | string | Invitation code used by the superior |
| `registerDateTime` | int64 | Registration timestamp in milliseconds |
| `directInvitation` | boolean | `true` = direct invitation; `false` = indirect invitation |
| `kycResult` | boolean | `true` = KYC completed; `false` = KYC not completed |
| `deposit` | boolean | `true` = has deposited; `false` = has not deposited |
| `balanceVolume` | string | Net assets in USDT |
| `trade` | boolean | `true` = has traded (excludes trial/bonus fund trades); `false` = has not traded |
| `userLevel` | int | Customer level |
| `commissionRatio` | int | Commission percentage (unit: %) |
| `currentBenefit` | int | Welfare method: `0` = none, `1` = fee cashback, `2` = perpetual fee discount |
| `benefitRatio` | int | Transaction fee reduction percentage (unit: %) |
| `benefitExpiration` | int64 | Welfare expiration timestamp in milliseconds |

> **Empty Result Contract:** When no records match, `data` may be returned as `null` instead of `{ "list": [], "total": 0 }`. Handle `data == null` defensively.

---

## 2. Daily Commission Details (Invitation Relationship)

### Endpoint

`GET /openApi/agent/v2/reward/commissionDataList`

Rate limit: 20/s per UID.

Returns daily commission data per invited user broken down by business line (spot, perpetual swap, standard contract, copy trading, MT5).

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `startTime` | int64 | Yes | Start timestamp in **milliseconds** (`Long`, daily granularity). Maximum single query window is **7 days**; sliding lookback range of last **365 days** |
| `endTime` | int64 | Yes | End timestamp in **milliseconds** (`Long`, daily granularity). Must be > `startTime` with a maximum window of **7 days**; sliding lookback range of last **365 days** |
| `pageIndex` | int | Yes | Page number, must be greater than 0 |
| `pageSize` | int | Yes | Page size, must be greater than 0 and maximum 100 |
| `uid` | int64 | No | Query daily commission of a specific invited user by UID |
| `invitationCode` | string | No | Filter daily commissions of users associated with that invitation code |
| `businessType` | string | No | Business line filter: `perpetualFutures`, `standardFutures`, `spot`, `copyTradePro` (external copy trading), `mt5` |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of `CommissionData` objects (see below) |
| `total` | int | Total number of records |
| `currentAgentUid` | long | Current agent UID |

**`CommissionData` object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | Invited user UID |
| `commissionTime` | long | Commission settlement timestamp in milliseconds (daily granularity) |
| `tradingVolume` | string | Total trading volume across all business lines, in USDT |
| `commissionVolume` | string | Total commission rebate amount in USDT |
| `spotTradingVolume` | string | Spot trading volume converted to USDT |
| `swapTradingVolume` | string | Perpetual contract trading volume converted to USDT |
| `stdTradingVolume` | string | Standard contract trading volume converted to USDT |
| `extCopyTradingVolume` | string | Copy trading volume converted to USDT |
| `mt5TradingVolume` | string | MT5 trading volume converted to USDT |
| `spotCommissionVolume` | string | Spot commission rebate amount in USDT |
| `swapCommissionVolume` | string | Perpetual contract commission rebate amount in USDT |
| `stdCommissionVolume` | string | Standard contract commission rebate amount in USDT |
| `extCopyCommissionVolume` | string | Copy trading commission rebate amount in USDT |
| `mt5CommissionVolume` | string | MT5 commission rebate amount in USDT |

---

## 3. Query Agent User Information

### Endpoint

`GET /openApi/agent/v1/account/inviteRelationCheck`

Rate limit: 20/s per UID.

Looks up invitation relationship and account status for a specific user UID. Returns KYC, deposit, trade, welfare, and commission details.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `uid` | long | Yes | Invited user UID to query |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | int64 | Queried user UID |
| `existInviter` | boolean | `true` = has an inviter; `false` = no inviter |
| `inviteResult` | boolean | `true` = invitation relationship exists; `false` = no invitation relationship |
| `directInvitation` | boolean | `true` = direct invitation; `false` = indirect invitation |
| `inviterSid` | int64 | Superior (parent) UID |
| `registerDateTime` | int64 | Registration timestamp in milliseconds |
| `deposit` | boolean | `true` = has deposited; `false` = has not deposited |
| `kycResult` | boolean | `true` = KYC completed; `false` = KYC not completed |
| `balanceVolume` | string | Net assets in USDT |
| `trade` | bool | `true` = has traded (excludes trial/bonus fund trades); `false` = has not traded |
| `userLevel` | int | Customer level |
| `commissionRatio` | int | Commission percentage (unit: %) |
| `currentBenefit` | int | Welfare method: `0` = none, `1` = fee cashback, `2` = perpetual fee discount |
| `benefitRatio` | int | Transaction fee reduction percentage (unit: %) |
| `benefitExpiration` | long | Welfare expiration timestamp in milliseconds |

---


## 4. Query API Transaction Commission (Non-Invitation Relationship)

### Endpoint

`GET /openApi/agent/v1/reward/third/commissionDataList`

Rate limit: 20/s per UID.

Returns API trading commission data for users who are not under an invitation relationship with the agent. Only supports data after December 1, 2023.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `commissionBizType` | int | Yes | Commission business type: `81` = perpetual contract API commission; `82` = spot trading API commission |
| `startTime` | int64 | Yes | Start timestamp in **milliseconds** (`Long`). Only supports data after 2023-12-01 |
| `endTime` | int64 | Yes | End timestamp in **milliseconds** (`Long`). Only supports data after 2023-12-01 |
| `pageIndex` | int | Yes | Page number, must be greater than 0 |
| `pageSize` | int | Yes | Page size, must be greater than 0 and maximum 100 |
| `uid` | int64 | No | UID of the trading user (non-invitation relationship) |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of `ApiTransactionCommissionData` objects (see below) |
| `total` | int | Total number of records |

**`ApiTransactionCommissionData` object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | UID of the trading user (non-invitation relationship) |
| `commissionTime` | long | Commission settlement timestamp in milliseconds (daily granularity) |
| `tradeVolume` | string | API order amount converted to USDT |
| `commissionVolume` | string | Rebate commission amount in USDT |
| `commissionBizType` | int | `81` = perpetual contract; `82` = spot |

---

## 5. Query Partner Information

### Endpoint

`GET /openApi/agent/v1/asset/partnerData`

Rate limit: 20/s per UID.

Returns partner (sub-agent/broker) data including new referrals, first-time traders, deposit amounts, and commission ratios. Only supports querying the last 3 months.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `startTime` | int64 | No | Start timestamp in **milliseconds** (`Long`, daily granularity). Supports the latest 3 months; defaults to the current month when both `startTime` and `endTime` are omitted |
| `endTime` | int64 | No | End timestamp in **milliseconds** (`Long`, daily granularity). Supports the latest 3 months; defaults to the current month when both `startTime` and `endTime` are omitted |
| `pageIndex` | int | No | Page number (> 0), defaults to `1` if omitted |
| `pageSize` | int | No | Page size (> 0), defaults to `100` if omitted, maximum `200` |
| `uid` | int64 | No | Filter by a specific partner UID |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of `PartnerInformationData` objects (see below) |
| `total` | int | Total number of records |

**`PartnerInformationData` object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | int64 | Partner UID |
| `email` | string | Partner email (encrypted/masked) |
| `phone` | string | Partner phone number (encrypted/masked) |
| `referralType` | int | Invitation type: `1` = direct invitation; `2` = indirect invitation |
| `remarks` | string | Remarks/notes |
| `referrerUid` | int64 | Superior (parent) UID |
| `language` | string | Language preference |
| `newReferees` | int64 | Number of new invitees during the query period |
| `firstTrade` | int64 | Number of users who made their first trade during the query period |
| `branchDeposits` | string | Total channel deposit amount during the query period |
| `branchTrading` | int64 | Number of channel transactions during the query period |
| `branchTradingVol` | string | Total channel trading volume during the query period |
| `level` | int | Partner level |
| `commissionRatio` | string | Rebate/commission ratio |

---

## 6. Query Deposit Details of Invited Users

### Endpoint

`GET /openApi/agent/v1/asset/depositDetailList`

Rate limit: 20/s per UID.

Query deposit details for users invited by the agent.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `uid` | long | Yes | Inviting user UID (must be the parent user UID) |
| `bizType` | int | Yes | Business type: `1` = Deposit |
| `startTime` | int64 | Yes | Start timestamp in **milliseconds** (`Long`); only supports last 90 days |
| `endTime` | int64 | Yes | End timestamp in **milliseconds** (`Long`); only supports last 90 days |
| `pageIndex` | int64 | Yes | Page number, must be > 0 |
| `pageSize` | int64 | Yes | Page size, must be > 0, max 100 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of deposit detail objects |
| `total` | int | Total number of records |

**Deposit detail object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | Invited user UID |
| `inviteResult` | boolean | `true` = invitation relationship |
| `directInvitation` | boolean | `true` = direct invitation |
| `bizType` | int | `1` = Deposit |
| `bizTime` | long | Event time |
| `assetType` | int | Operation type breakdown |
| `assetTypeName` | string | Operation type name |
| `currencyName` | string | Currency |
| `currencyAmountVolume` | string | Amount |

---

## 7. Invitation Code Data

### Endpoint

`GET /openApi/agent/v1/commissionDataList/referralCode`

Rate limit: 20/s per UID.

Query commission data grouped by invitation/referral code.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `referralCode` | string | No | Invitation code; omit to query all |
| `directInvitation` | string | Yes | `true` = direct invitation; `false` = indirect invitation |
| `startTime` | int64 | No | Start timestamp in **milliseconds** (`Long`); supports last year; max query window 92 days; defaults to last 7 days if omitted |
| `endTime` | int64 | No | End timestamp in **milliseconds** (`Long`); supports last year. If neither `startTime` nor `endTime` is provided, defaults to the last 7 days |
| `pageIndex` | int64 | No | Page number, default 1 |
| `pageSize` | int64 | No | Page size, default 100, max 200 |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | List of referral code commission objects |
| `total` | int | Total number of records |

**Referral code commission object fields:**

| Field | Type | Description |
|-------|------|-------------|
| `referralCode` | string | Invitation code |
| `commissionRatio` | string | Commission percentage (%) |
| `friendEarn` | string | Friend cashback ratio (%) |
| `swapFeeDiscount` | string | Futures fee discount ratio (%) |
| `referralNum` | string | Number of invitees |
| `deposited` | string | Number of users who deposited |
| `traded` | string | Number of users who traded |
| `tradingVolume` | string | Transaction amount |
| `fee` | string | Fee |
| `offsetTradingFees` | string | Fee deduction |
| `payableTradingFees` | string | Actual transaction fee paid |
| `commission` | string | Your commission |

---

## 8. Superior Verification

### Endpoint

`GET /openApi/agent/v1/account/superiorCheck`

Rate limit: 20/s per UID.

Verify whether a specified UID has an invitation (superior) relationship with the current agent.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `uid` | long | Yes | The account UID to check |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `inviteResult` | boolean | `true` = invitation relationship exists |
| `directInvitation` | boolean | `true` = direct invitation; `false` = indirect |

---

## 9. Channel Commission Details

### Endpoint

`GET /openApi/agent/v1/reward/channelCommissionList`

Rate limit: 10/s per UID.

Queries channel commission details for subordinate users of the current agent, with pagination and optional business type, asset type, and subordinate UID filters. Requires a **Main Account API Key** with **Read** permission (sub-account API keys do not return main-account invited users or commission records).

- The authenticated API Key determines `currentAgentUid`; `uid` only filters subordinate channel users and cannot select a different current agent.
- `businessType` and `assetType` can be combined; omit either parameter to query all business types or asset types.
- Default sort order: descending by settlement time (newest channel commissions first).
- `list` is empty (`[]`) when no records match or `pageIndex` is out of range, while `total` remains accurate. Amounts and commission rates are returned as decimal strings.

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `startTime` | int64 | Yes | Query start time as a Unix timestamp in **milliseconds** (`>= 0`) |
| `endTime` | int64 | Yes | Query end time as a Unix timestamp in **milliseconds** (`>= startTime`) |
| `pageIndex` | int | Yes | Page number, starting from `1` |
| `pageSize` | int | Yes | Number of records per page, `1`–`100` |
| `uid` | long | No | Subordinate channel user UID; omit to query all subordinate channel users |
| `businessType` | string | No | Business line filter: `standardFutures`, `perpetualFutures`, or `spot`; omit or empty string for all |
| `assetType` | int | No | Asset type filter: `1` = crypto assets, `2` = traditional finance assets; omit for all |

**Response `data`:**

| Field | Type | Description |
|-------|------|-------------|
| `list` | array | Channel commission records for the current page |
| `total` | int | Total number of matching records |
| `currentAgentUid` | long | UID of the agent associated with the authenticated API Key |

**Channel commission item fields (`list[]`):**

| Field | Type | Description |
|-------|------|-------------|
| `uid` | long | Subordinate channel user UID |
| `tradingVolume` | string | Channel trading volume |
| `expectedTradingFees` | string | Trading fees receivable by the platform |
| `offsetTradingFees` | string | Trading fee deductions |
| `collectedTradingFees` | string | Trading fees actually collected by the platform |
| `commission` | string | Commission amount |
| `partnerCommissionRate` | string | Partner commission rate |

**Example response:**

```json
{
  "code": 0,
  "timestamp": 1792425600000,
  "data": {
    "list": [
      {
        "uid": 10000001,
        "tradingVolume": "10000",
        "expectedTradingFees": "10",
        "offsetTradingFees": "2",
        "collectedTradingFees": "8",
        "commission": "1.6",
        "partnerCommissionRate": "0.2"
      }
    ],
    "total": 1,
    "currentAgentUid": 10000001
  }
}
```

---

## Common Error Codes

Common error codes applicable to all endpoints:

| Code | Description |
|------|-------------|
| `100001` | Request signature verification failed. Verify the signature algorithm, parameter order, and API secret. |
| `100004` | The API key does not have the required trading permission. Enable it in the API Key management page. |
| `100410` | Request rate limit exceeded. Reduce request frequency and retry after the cooldown period. |
| `100412` | Request is missing the signature parameter. Include a valid signature in your request. |
| `100413` | API Key is incorrect or missing. Ensure `X-BX-APIKEY` is set in the HTTP request header. |
| `100419` | The request IP is not in the API Key IP whitelist. Check IP whitelist settings. |
| `100421` | Null timestamp or timestamp mismatch with server time. Ensure your local clock is synchronized. |
| `100500` | System busy. Please retry later. |

Agent-specific error codes:

| Code | Description |
|------|-------------|
| `80001` | Authentication failed — check API key and signature. |
| `80012` | Parameter error — check required fields and value ranges. |
| `80014` | Timestamp error — ensure timestamp is within valid window. |
| `100202` | Insufficient assets. Add funds and retry. |
| `100400` | Invalid request parameters — amount must be greater than 0, main account does not exist, or missing required parameter. |
| `100403` | The current account is not the main account. This endpoint is restricted to main accounts only. |

For the complete error code list, see [Error Code Reference](../references/error-codes.md).

---

## Notes

- All authenticated endpoints require `X-BX-APIKEY` header and HMAC SHA256 `signature` parameter.
- `startTime` and `endTime` are Unix timestamps in **milliseconds** (`Long`) across all Agent endpoints (`inviteAccountList`, `commissionDataList`, `third/commissionDataList`, `partnerData`, `depositDetailList`, `referralCode`, and `channelCommissionList`).
- **Empty Result Contract:** `inviteAccountList`, `commissionDataList`, `third/commissionDataList`, and `depositDetailList` may return `data: null` when no records match; clients should check for `data == null` before accessing `data.list`.
- Pagination uses `pageIndex` (1-based) and `pageSize` for all endpoints.
- For `inviteAccountList` with >10,000 total records, use the `lastUid` cursor: pass the last UID from the current page in each subsequent request.
