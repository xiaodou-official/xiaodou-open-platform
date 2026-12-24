# API 参考

> docId：`XD-OP-03` ｜ version：`1.0.0` ｜ status：`PUBLISHED`

商家服务端 API。所有路径都相对于你的 `<BASE_URL>`。

## 1. 通则：哪些规则对所有端点生效？

**请求头（六头成组，缺一即 `400`）**

| 头 | 说明 |
| --- | --- |
| `X-XD-App-Id` | 应用标识（`xdop_` + 16 位字母数字） |
| `X-XD-Timestamp` | 秒级时间戳（强校验时间窗；≤10 位数字） |
| `X-XD-Nonce` | 一次性随机串（防重放；同一 nonce 不可复用）。**16–64 位可见 ASCII**（`!` 到 `~`，不含空白与控制字符） |
| `X-XD-Key-Id` | 签名密钥标识（与你的公钥成对）；1–128 位可见 ASCII |
| `X-XD-Request-Id` | 请求级幂等标识（重试必须复用同一个值）；**8–128 位**，字符集 `A-Z a-z 0-9 . _ : -` |
| `X-XD-Sign` | Base64 签名值（RSA-SHA256；RSA-2048 约 344 字符）。**64–1024 位可见 ASCII**（`!` 到 `~`） |

> **头是「逐字比对」的**：上面的字符集与长度都是硬约束，越界与缺失返回**同一个** `400 OPEN_API_HEADER_INVALID`（错误体不会指出是哪一头；唯一例外：同名头重复的 `400` 会在 message 里点名该头——每个头只提交一次即可避开）——排障时先按本表逐头核形态，再怀疑签名。

**`Content-Type`**：**写方法（`POST`）必须带 `Content-Type: application/json`**（允许带 `charset` 参数；服务端会小写化并去掉 `;` 参数后比对）。这条对**没有请求体的两个端点**（重拉起、关单）同样成立——`GET` 可以不带。**`GET` 不带时，参与签名的是空行**（不是 `application/json`）：签名串里写的是「你实际发出的那个头」的规范化值，没发就是空——见 [安全红线 · 请求签名](./09-security-redlines.md)。
请求体本身：创建订单/创建退款是**严格模式**，多传 schema 之外的字段直接 `400`。重拉起端点可选携带 `subOpenid/subAppid`（**新渠道商户微信单**重拉起时 `subOpenid` 必填）与 `buyerId/buyerPhone`（商户单与**平台单支付宝**；平台单微信禁止），其余字段容忍忽略；关单/查单/退款查询没有请求体字段，请求体可省略（发了合法 JSON 也被忽略，但**非法 JSON、重复键、超出 64KB 仍会 `400`/`413`**）。

**响应头**

- `X-XD-Request-Id`：请求身份回显——**验签通过之后的每一道拒绝都带**（含重放预检、限流、状态机、支付机构拒绝），排障时先看它。
- **三道更早的拒绝不带这个响应头**，此时 `requestId` 只在错误体里返回，按**实际发生顺序**是：① **请求体门卫拒绝（`400`/`413`：非法 JSON、重复键、超出 64KB 上限）**；② **来源 IP 判定失败（`403`）**；③ **六头缺失或形态非法（`400`）**——因为回显本身就是「六头已通过形态校验」之后才做的事。（`Content-Type` 不是 `application/json` 的 `400` 属于**第三道之后**，带这个头。）
- `X-XD-Response-Sign` / `-Key-Id` / `-Timestamp` / `-Nonce`：响应签名四头，验签方法见 [安全红线](./09-security-redlines.md)。**鉴权链之前的拒绝（来源 IP、请求体门卫、六头形态、验签失败、重放）不带这四个头**——验签只在四头齐备时强制，缺头不等于被篡改。**另有一种不带的情况**：平台签名密钥不可用时的 `503`（错误体 `requestId` 为空串，请改取响应头 `X-XD-Request-Id`）。
- **路径或方法写错时拿到的不是本文档描述的信封**：未挂载到开放平台路由的路径/方法由平台通用兜底处理（信封形状与本文档不同）。遇到「`code` 看起来不像 `OPEN_API_*`」的响应，先核对路径与方法拼写。

**信封**

- 成功：`{ "requestId": "...", ...业务字段 }`
- 失败：`{ "code": "...", "message": "...", "requestId": "..." }` —— 失败**永不**返回 2xx，`code` **只在总表内**（平台侧内部故障投影为 `503 OPEN_API_GUARD_UNAVAILABLE`，不会把内部码透给你）。
- `details` 字段**只在两个码上出现**：① **平台边缘腿**的来源 IP 拒绝（`403 OPEN_API_SOURCE_IP_REJECTED`）带 `details.reason`（七种取值见 [安全红线 · 请求来源](./09-security-redlines.md)），**不会回显**平台观测到的地址；② **限额越界**（`OPEN_API_LIMIT_EXCEEDED`，HTTP 状态见 [错误码与排障](./04-errors-and-troubleshooting.md) 总表）带**触发面**——订单/尝试腿=`details.scopes`（枚举见 [费率与限额](./07-fees-and-limits.md)），**退款累计腿**=`details.scope` 单值 `REFUND_CUMULATIVE` + `outRefundNo`。**应用白名单腿**的同一个 `403` 只有三字段。

**通用约定**：金额整数分（`Fen`）；创建订单/创建退款是**严格模式**——多传 schema 之外的字段直接 `400`；重拉起端点可选携带 `subOpenid/subAppid` 与 `buyerId/buyerPhone`（商户单与平台单支付宝；平台单微信禁止；未知字段容忍忽略），其余端点（查单、关单、退款查询）**不接受请求体**，带了也不会被解析（不要指望它报错）。错误码只取 [错误码与排障](./04-errors-and-troubleshooting.md) 的总表。**任何端点**都可能返回 `413`（请求体超过流式上限）；平台侧内部故障一律投影为 **`503 OPEN_API_GUARD_UNAVAILABLE`**（不会出现表外码，也不会有 `500`）；请求列字段约束见 [§2.9](#29-请求字段约束创建订单--创建退款)。

## 2. 有哪些端点？

### 2.1 `POST /api/open/v1/payments` — 创建支付订单（业务幂等）

| 项 | 值 |
| --- | --- |
| 成功 | `201`（新建）/ `200`（同 `outTradeNo` 同业务摘要 → 幂等重放，含 `replayed=true`） |
| 失败 | `400` `401` `403` `409` `422` `429` `502` `503` |
| 请求体 | `outTradeNo`、`channel`、`currency`、`subject`、**`payerClientIp`** 必填；`amountFen`（SELLER，缺省）或 `merchantAmountFen`（BUYER）二选一必填；`feeBearer`、**`tradeScope`（应用申报了两种经营形态时必填，见 §2.9）**、`description`、`attach`、`returnUrl`、`timeExpireSeconds` 可选；**新渠道商户微信单**可选 `subOpenid`（携带＝自管拉起；不携带＝平台桥接页）与 `subAppid`；商户单与**平台单支付宝**可选买家标识 `buyerId`/`buyerPhone`（仅摘要落库；平台单微信禁止） |

要点：

- **按单支付窗**（2026-11-16 起）：可传 `timeExpireSeconds`（300–86400 整数秒），首次建单冻结；显式值优先于平台配置与渠道缺省，**商户直连支付宝也可低于默认 2 小时**。不传时保持现役口径（商户支付宝 2h、商户微信 600s、平台单 1800s）。同 `outTradeNo` 重放时传不同值 → `409 OPEN_API_IDEMPOTENCY_CONFLICT`；不传则沿用已冻结窗口。
  - **它不是“二维码立即失效”的硬保证**：支付服务方的 `time_expire` 是业务超时，到期后仍可能完成支付；`CLOSED` 也可能被后续 `PAYMENT_SUCCEEDED` 提升。恢复库存请以 `expireAt` + 事件通知为准，并对迟到支付按原路退款处理。

- 同 `outTradeNo` 异业务摘要 → `409`（冲突），**不要换号重试**。
- **业务幂等重放**（同 `outTradeNo` 同业务摘要，响应含 `replayed=true`）返回的是**订单当前快照**：存在有效支付尝试时含有效 `payUrl`；尝试已终态/过期时 `payUrl` 为空并附 `nextAction=CREATE_ATTEMPT`，且**不回传过期支付材料**。注意与**请求级重放**区分：同 `X-XD-Request-Id` 重发拿到的是**首次响应原件**（当时的状态码与 body），**不等于当前状态**——拿当前状态走查单（见 [接入指南 §4](./02-integration-guide.md)）。
- 支付宝渠道在**下发响应**中另含 `qrCode`（官方收款码，服务端校验后下发）。
- **新渠道商户单**：`collectionMode=MERCHANT` 的商户由自己的商户号直收，支付宝/微信按商户已开通能力判定。**公众号 appid 与支付授权目录由平台统一配置并读回，商户无需绑定自己的公众号**。微信单有两种形态（详见 [§商户微信开通与拉起](./15-wechat-jsapi-setup.md)）：
  - **平台桥接（推荐）**：**不传** `subOpenid`。下单只落库、零当次外呼，下发 `payUrl`（平台收银页），买家在微信内打开后由平台完成服务号 OAuth 与 JSAPI 拉起，商户不需要公众号后台权限；
  - **商户自管**：传买家在**平台公众号**下的 `subOpenid`（`subAppid` 可选，传入时必须等于平台公众号 appid），下发响应另含 `jsapiParams`（`appId/timeStamp/nonceStr/package/signType/paySign`），由商户页面用 `WeixinJSBridge.invoke('getBrandWCPayRequest', jsapiParams)` 拉起。`subOpenid` **不落库**，每次重拉起都要重新提交。
  商户自有 appid 不能用于商户单（`422 OPEN_API_MERCHANT_APPID_INVALID`），平台配置未读回生效返回 `403 OPEN_API_MERCHANT_APPID_UNAVAILABLE`；桥接页只在「平台公众号 appid 已对该商户读回生效」时可用。旧渠道（平台收银页）行为不变。
- `returnUrl` **属于业务摘要**：同一个 `outTradeNo` 重试时必须**逐字复用它**——传不同值不是「被忽略」，而是 `409 OPEN_API_IDEMPOTENCY_CONFLICT`（摘要成员见 [§2.9](#29-请求字段约束创建订单--创建退款)）。它的目标在首次下单时冻结。
- `payerClientIp` 是**必填**字段：买家客户端的公网 IP，由**你的服务端转交**（填写合法公网 IPv4/IPv6，不要填内网或保留地址）。它用于风控提示，平台不会替你解析代理链；缺失或非法一律 `400`。

### 2.2 `POST /api/open/v1/payments/{outTradeNo}/attempts` — 重拉起支付尝试

| 项 | 值 |
| --- | --- |
| 成功 | `201`（新尝试）/ `200`（并发赢家投影） |
| 失败 | `400` `401` `403` `404` `409` `422` `429` `502` `503` |
| 请求体 | 可选：新渠道商户微信单可提交 `subOpenid`（携带＝当次直连派发；不携带＝桥接页 `payUrl`）与 `subAppid`；商户单与**平台单支付宝**可提交 `buyerId`/`buyerPhone`（平台单微信禁止）。`subOpenid`/`subAppid` 由其他订单携带返回 `422`；未知字段容忍忽略 |

要点：

- 语义是「**关旧建新**」：仅关闭处于进行中的旧尝试（状态不确定的尝试按纪律**不判死**），并创建新尝试。
- **关单处理中不得重拉起**：订单 `closeState=CLOSE_PENDING`（通道已受理关单但未确认）时，本端点返回 `409 OPEN_API_STATE_INVALID`，避免造出第二张可支付码。请先等关单确认（`PAYMENT_CLOSED` / 重试关单）或到期收敛。
- 返回的是**新材料**：`payUrl` 与 `qrCode` 同批更换，**旧码不可复用**；商户微信单另返回新的 `jsapiParams`。
- 需要新收款材料时**只用这个端点**，不要重复调用下单接口。
- 新渠道商户微信单的 `subOpenid` **不落库**：需要自管拉起时每次重拉起都要重新提交；不提交则返回桥接页 `payUrl`（零当次外呼）。

### 2.3 `GET /api/open/v1/payments/{outTradeNo}` — 查询订单

| 项 | 值 |
| --- | --- |
| 成功 | `200` |
| 失败 | `400` `401` `403` `404` `409` `429` `503` |

> 这里的 `409` 是**重放防护**（复用同一个 `nonce` 才会命中）；查询是只读的，没有状态机冲突。

要点：

- **本地权威读**：只读本地账本，不因查询刷量触发外部外呼，不改账、不重签收款材料。
- **`payUrl` 与 `qrCode` 恒为 `null`**：查询接口不重签材料；需要**新**收款材料时走**重拉起端点**——业务幂等重放只返回当前快照（有效尝试会重签 `payUrl`；尝试已终态/过期则 `payUrl` 为空并附 `nextAction=CREATE_ATTEMPT`）。
- 查无、跨应用、跨商家、引用畸形**统一返回中性 `404`**（这是防枚举设计，不要据此推断资源是否存在）。

### 2.4 `POST /api/open/v1/payments/{outTradeNo}/close` — 关闭订单

| 项 | 值 |
| --- | --- |
| 成功 | `200`（含 `closeState` + 订单快照） |
| 失败 | `400` `401` `403` `404` `409` `422` `429` `502` `503` |
| 请求体 | 无（写方法仍须 `Content-Type: application/json`） |

`closeState` 取值：`CLOSE_REQUESTED`（通道已**确认关闭**，订单终态 `CLOSED`，可释放库存）/ `CLOSE_PENDING`（通道已受理但仍在处理中，订单保持 `CREATED/PAYING`，**不得释放库存**，稍后重试）/ `ALREADY_CLOSED`（本就已关闭）/ `UNKNOWN_KEPT`（结果不确定，**维持原状不判死**）/ `PROVIDER_PAID_CONFLICT`（关单过程中发现已支付，订单转成功）。

> **`closeState` 只出现在 `200` 回执里**。若平台在**受理关单之前**就已判定该单已支付，走的是另一条路径：直接返回 `409` `OPEN_API_STATE_INVALID`，错误体只有 `code`/`message`/`requestId`，**不含 `closeState`**；`PROVIDER_PAID_CONFLICT` 只出现在「平台与支付机构在关单过程中同时收敛到终态」的并发场景，且以 `200` 回执返回。这两条路径的正确动作相同：**先查单确认终态，不要盲目重试关单**。`CLOSE_PENDING` 是例外：通道已受理但未确认，按下一节用新的请求 ID 重试是预期动作。

要点：关闭前平台会先与支付机构确认**未支付**才真正关闭；**已支付的订单不会被盲目关掉**。

> **关单不是“本地阻断”**：平台不会在支付机构明确“关单未完成”时把订单本地判死。渠道拒绝时返回 `409 OPEN_API_CLOSE_NOT_COMPLETED`，订单在 `expireAt` 前**仍可能可支付**；不要按已关闭处理，也不要高频重试。已经下发的官方收款码只有支付机构关单成功（或交易到期）才会失效——本地状态改不了它。

> **通道回「处理中」（P）不是关闭完成**：平台返回 `200` + `closeState=CLOSE_PENDING`，订单保持 `CREATED/PAYING`，不会产生 `PAYMENT_CLOSED`。请继续占用库存，并用**新的 `X-XD-Request-Id`** 重试关单端点——平台会先查关单结果，不会重复发关单；平台后台也会定时确认，确认关闭后才推 `PAYMENT_CLOSED`。收到 `PAYMENT_CLOSED` 或订单快照 `status=CLOSED` 后才可以释放库存。

> **未派发订单**（如微信 JSAPI 买家从未唤起、支付机构侧尚无该笔交易）按「未派发」判据**零外呼本地关闭**，返回 `200` + `closeState=CLOSE_REQUESTED`；不会把支付机构的「交易不存在」折成 `503 OPEN_API_GUARD_UNAVAILABLE`。已派发订单的关单语义不变。

### 2.5 `POST /api/open/v1/payments/{outTradeNo}/sandbox` — 沙箱模拟支付

| 项 | 值 |
| --- | --- |
| 成功 | `200`（订单快照 + `action`） |
| 失败 | `400` `401` `403` `404` `409` `422` `429` `503` |
| 请求体 | `action` 必填：`PAY_SUCCESS` / `PAY_FAILED` |

**只对沙箱应用开放**：不调用支付机构、不产生真实资金。`PAY_SUCCESS` 把订单推进 `SUCCEEDED`，并按同一 webhook 签名规则向**沙箱应用自己**配置的回调地址投递 `PAYMENT_SUCCEEDED`；`PAY_FAILED` 只把当前可推进的支付尝试置 `FAILED`（订单保持可支付，可重新发起尝试后再模拟）。同一订单重复 `PAY_SUCCESS` 幂等返回当前快照，不会重复投递 webhook。

正式应用调用返回 `422 OPEN_API_SANDBOX_APP_REQUIRED`；平台未开启沙箱时返回 `422 OPEN_API_SANDBOX_UNAVAILABLE`。沙箱订单只能查询、关闭、模拟退款，**不能转正式交易、不参与结算与对账**。

### 2.6 `POST /api/open/v1/refunds` — 创建退款（业务幂等）

| 项 | 值 |
| --- | --- |
| 成功 | `201`（受理）/ `200`（同 `outRefundNo` 同内容幂等重放） |
| 失败 | `400` `401` `403` `404` `409` `422` `429` `502` `503` |
| 请求体 | `outTradeNo`、`outRefundNo`、`refundAmountFen` 必填；`reason` 可选 |

要点：仅**支付成功**的订单可退；累计退款不得超过实付（失败的退款不占额度）；受理后被支付机构拒绝返回 `502`；传输不确定时状态为 `UNKNOWN`（**不判死**，等事件或退查收敛）。

### 2.7 `GET /api/open/v1/refunds/{outRefundNo}` — 查询退款

| 项 | 值 |
| --- | --- |
| 成功 | `200` |
| 失败 | `400` `401` `403` `404` `409` `429` `503` |

> 这里的 `409` 同样是**重放防护**（复用 `nonce`），与订单查询同一条链。

只读本地权威退款状态，不返回内部材料与摘要。返回投影中的 `replayed` 恒为 `true`（表示这是既有记录的投影），**不要**把它解读为「发生过幂等重放」。

### 2.8 `GET /api/open/v1/settlement/accounts` — 查询到账账号与收款分配

| 项 | 值 |
| --- | --- |
| 成功 | `200` |
| 失败 | `400` `401` `403` `429` `503` |
| 请求体 | 无 |

只读返回你的**到账账号列表**（主体名称、商户号、银行卡尾号 4 位）与**当前收款分配**（方式、参与账号与顺序）。比例分账（`mode=RATIO`）时同时返回配置面的 `ratios`（参与账号 2–4 个，每项 `0 < shareBps < 10000`，合计 10000bps）——它是配置快照，不是每单实时重算；单笔生效腿按该单可用账号与 `unavailablePolicy` 决定。收款方式的**设置**在商家后台完成，本接口只读、不接受任何写参数。**极简通道商家**（未绑定直连通道到账账户）返回的「空分配」形状（账号行 `eligible=false` / `inPool=false`、`routing.enabled=false`）属预期，不代表收款不可用，详见[到账账号与收款分配](./14-settlement-accounts.md)第 6 节。

### 2.9 请求字段约束（创建订单 / 创建退款）

下表是**逐字硬约束**（不是建议）：任何一条不满足返回 `400 OPEN_API_BODY_INVALID`——**不是** `422`。**唯一例外是 `tradeScope`**：它的取值形态非法（不在枚举内）仍是 `400`，但「取值合法却与应用申报的经营范围对不上」是 `422 OPEN_API_SCOPE_CHANNEL_MISMATCH`（见该行）。`422` 其余只用于通道链路与平台限额（见 [费率与限额](./07-fees-and-limits.md)）。

| 字段 | 约束 |
| --- | --- |
| `outTradeNo` / `outRefundNo` | **6–64 位**，字符集仅 `A-Z a-z 0-9 _ -`（**不能含点号**、空格、中文或其他符号）；同一笔重试必须逐字复用 |
| `amountFen` | **SELLER 模式必填**（缺省承担方），表示买家实付；整数分，最小 `1`（¥0.01）；**上限按本单实际到账账号的主体类型判定**（对公主体不设平台业务金额上限、实际以支付服务方额度为准；个人（小微）主体按平台默认档，另有单独约定时以约定为准），见 [费率与限额](./07-fees-and-limits.md)；更小的值、小数点、字符串、超出上限都会被拒（`400 OPEN_API_BODY_INVALID`，`details.field=amountFen`）。**BUYER 模式禁止出现** |
| `feeBearer` | `SELLER` / `BUYER`（大小写敏感、不 trim）；缺省 `SELLER`。BUYER 为灰度能力（2026-10-20 起已开通）：平台回滚或闸门关闭时返回 `422 OPEN_API_FEE_BEARER_DISABLED`；只影响新单，查单/退款/历史订单不受影响 |
| `tradeScope` | `PHYSICAL_FACE_TO_FACE`（实物当面交易）/ `CARD_VIRTUAL`（卡密虚拟物品交易），大小写敏感、不 trim。**应用申报了一种形态时可省（省即取该形态）；申报了两种时必填**——漏传返回 `422 OPEN_API_SCOPE_CHANNEL_MISMATCH`，传了未申报的值同样。它描述「卖什么」，与 `channel`（怎么收钱）是两个维度，换通道不能绕过。下单冻结、进业务摘要（改动即 `409`）。**建议固定传**：单申报传自己那一种、双申报按本单实际形态传，此后申报范围怎么变都不会再触发本码（门户当前没有「当前生效经营范围」的独立展示页）。要改申报范围本身走「应用配置变更」，提交即生效、不影响已建订单 |
| `merchantAmountFen` | **BUYER 模式必填**，商户定价/净额（整数分，最小 `1`）；服务端按买家实付反算并返回 `amountFen`。**SELLER 模式禁止出现** |
| `currency` | 固定 `CNY`（**大小写敏感**，`cny`/`RMB` 都会被拒） |
| `subject` | 必填，≤ **128** 字符 |
| `description` | 可选，≤ **256** 字符 |
| `attach` | 可选，≤ **256** 字符；按事件**原样回带**（首尾空白会被去掉） |
| `returnUrl` | 可选，绝对 **`https`**（不得带 userinfo、不得带 query/fragment），≤ **512** 字符 |
| `timeExpireSeconds` | 可选，**300–86400 的整数秒**；只影响首次建单并冻结（同 `outTradeNo` 重放不传沿用原窗、显式传不同值 `409`）；显式值优先于平台配置与渠道缺省，**商户直连支付宝可低于默认 2 小时**。**业务超时，不是主动关单**：到期后仍可能完成支付，恢复库存不能只依赖该字段 |
| `payerClientIp` | 必填，**合法公网** IPv4/IPv6——内网 / 保留段 / 文档示例段（`10/8`、`172.16/12`、`192.168/16`、`127/8`、CGNAT、`203.0.113/24` 等）一律拒绝 |
| `subOpenid` | 仅新渠道商户微信单：16–128 位 `A-Z a-z 0-9 _ -`；`WECHAT_H5` 商户单可选（不传＝平台桥接页）、支付宝/平台单禁止出现；不落库、不进日志/查询 |
| `subAppid` | 可选，`wx` + 16 位十六进制；如传必须等于**平台统一配置的公众号 appid**（商户自有 appid 一律拒绝） |
| `buyerId` | 可选：新渠道商户单、**平台单支付宝**；商户侧稳定买家 ID，1–128 位可见安全文本（无控制字符）；用于支付宝买家频次/跨卖家/同金额重复与店铺级/平台级黑名单（平台单支付宝不套新买家金额档）；平台单微信禁止出现；**不落明文**（只存 HMAC 摘要），不进日志/查询/响应 |
| `buyerPhone` | 可选：新渠道商户单、**平台单支付宝**；买家中国大陆手机号（可带 `+86`/空格/连字符，归一为后 11 位）；用于买家频次/跨卖家与平台级黑名单；国际号码不支持；平台单微信禁止出现；**不落明文**（只存 HMAC 摘要） |
| `refundAmountFen` | 整数分且 > `0`；同一订单累计不得超过实付（失败的退款不占额度） |
| `reason`（退款） | 可选，≤ **256** 字符 |

> **建议新渠道商户单与平台单支付宝尽量传 `buyerId`/`buyerPhone`**：不传不影响建单（强制买家标识模式除外），但平台单支付宝会退化为 `payerClientIp` 弱标识（仅频次/跨卖家/同金额重复，不做 D3；不套新买家金额档），商户单会降低买家频次/新买家档与店铺级/平台级黑名单的覆盖；平台只存 HMAC 摘要，不落明文。

**业务摘要成员**（决定「同号同内容 → 幂等重放」还是「同号异内容 → `409`」）：`channel`、`tradeScope`、`currency`、`subject`、`description`、`returnUrl`、`attach`，以及 **SELLER 的 `amountFen` / BUYER 的 `merchantAmountFen` 与 `feeBearer`**。**`payerClientIp` 不参与**——它可以在重试时按实际情况变化，不会触发 `409`。**`subOpenid`/`subAppid` 也不参与**——商户微信单重拉起时重新提交的 openid 不构成摘要漂移。**`buyerId`/`buyerPhone` 同样不参与**——同一 `outTradeNo` 重放返回原订单，首单的买家事实即冻结事实（平台单支付宝重拉起也优先复用首单买家事实）。SELLER 与 BUYER 互撞（同号）一律 `409`。

## 3. 数据模型长什么样？

### 3.1 订单快照（`OrderSnapshot`）

| 字段 | 说明 |
| --- | --- |
| `openOrderId` | 平台订单号 |
| `outTradeNo` | 你的订单号（幂等身份） |
| `status` | 订单状态（枚举见下） |
| `closedReason` | 关闭原因（可空） |
| `channel` / `tradeScope` | 通道 / 申报交易形态（下单时冻结） |
| `links` | 该单冻结的支付链集合（永不包含已作废链） |
| `amountFen` / `currency` | 买家实付（整数分）/ 币种 |
| `feeBearer` | 服务费承担方（`SELLER`/`BUYER`；历史订单按 `SELLER`） |
| `merchantAmountFen` | 商户定价/净额（历史订单回退 `feeProjection.merchantSettlementFen`） |
| `feeAmountFen` | 平台服务费（历史订单回退 `feeProjection.companyServiceFeeFen`） |
| `attach` | 你的附加数据（事件原样回带） |
| `expireAt` | 支付窗口截止（以服务端为准） |
| `payUrl` | 平台收银页地址（**非下发响应恒空**：查询与关单回执都是 `null`） |
| `qrCode` | 官方收款码（仅下发响应、仅支付宝渠道；查询与关单回执恒空） |
| `payUrlExpireHint` | 收款材料失效提示（UTC epoch 秒）。**取值跟随订单支付窗口 `expireAt`**，不是收银材料自身的寿命——需要新码一律走重拉起 |
| `nextAction` | 可支付但无有效尝试时引导重拉起（`CREATE_ATTEMPT`）；**只在需要时出现**，无该字段即不需要 |
| `latestAttempt` | 最近一次支付尝试的状态与到期时间（**仅查询投影**；关单回执里为 `null`），不含任何材料 |
| `feeProjection` | 该笔的费率投影（见 [费率与限额](./07-fees-and-limits.md)） |
| `replayed` / `unknown` | 是否幂等重放 / 状态是否不确定（**仅下单与重拉起响应**；查询/关单投影不含这两个字段）。`unknown` **只在为真时出现**，不要按「字段必在」解析 |

### 3.2 退款投影（`RefundProjection`）

`refundAttemptId`、`outRefundNo`、`outTradeNo`、`openOrderId`、`amountFen`、`state`、`reason`、`createdAt`、`updatedAt`、`replayed`、`unknown`。

### 3.3 事件体（`WebhookEventPayload`）

webhook 投递的事件体**只有**下表 16 个字段（全量、无隐藏字段；语义、可空边界与五类事件的完整示例见 [webhook 验签 §6](./05-webhook-verification.md#6-事件类型有哪些事件体长什么样)）：

| 字段 | 类型 | 一句话口径 |
| --- | --- | --- |
| `eventId` | string | 事件唯一标识与**幂等键**（`wev_` + 24 位小写十六进制，同一终态多条路径收敛同值） |
| `eventType` | string | 事件类型（5 值，枚举见下方合同镜像 `webhookEventType`） |
| `appId` | string | 产生事件的应用标识（`xdop_` 前缀） |
| `outTradeNo` | string | 商户单号（幂等身份） |
| `outRefundNo` | string / null | 商户退款单号；订单事件恒 `null`，退款事件必有 |
| `eventAmountFen` | integer | 本事件对应金额：支付成功=实付金额，关闭/失败=0，退款=该次退款金额 |
| `grossAmountFen` | integer | 关联订单总额（订单与退款事件都指同一笔订单；落账以此为准） |
| `status` | string | **事件主体自己**的状态：订单事件=订单状态，退款事件=退款状态 |
| `reason` | string / null | 订单关闭原因（仅 `PAYMENT_CLOSED` 可能非空，封闭词表 3 值）；其余恒 `null` |
| `occurredAt` | integer | 平台产生事件的时刻（UTC epoch 秒；补偿补齐的事件是补齐那一刻） |
| `stateVersion` | integer | 状态版本，保留字段（当前恒为 `0`，不要用它判新旧） |
| `attach` | string / null | 下单时的 `attach` 原样回带（≤256 字符；未传为 `null`） |
| `feeBearer` | string | 服务费承担方，恒为 `SELLER` 或 `BUYER`（add-only） |
| `merchantAmountFen` | integer / null | 商户定价/净额（订单冻结事实；极早期历史单可能 `null`） |
| `feeAmountFen` | integer / null | 平台服务费（订单冻结事实；极早期历史单可能 `null`） |
| `feeProjection` | object / null | 订单冻结的 7 键费率投影（见 `FeeProjection` 镜像与[费率与限额](./07-fees-and-limits.md)） |

## 4. 合同镜像（机器校验，勿手改）

下面两个块由门禁从接口合同与错误码总表派生，**与合同的任何不一致都会阻断候选**。改接口必须先改合同、再重生成镜像。

<!-- xd-contract-mirror:openapi -->
```json
{
  "paths": [
    "/payments",
    "/payments/{outTradeNo}",
    "/payments/{outTradeNo}/attempts",
    "/payments/{outTradeNo}/close",
    "/payments/{outTradeNo}/sandbox",
    "/refunds",
    "/refunds/{outRefundNo}",
    "/settlement/accounts"
  ],
  "channel": [
    "ALIPAY_H5",
    "WECHAT_H5"
  ],
  "tradeScope": [
    "PHYSICAL_FACE_TO_FACE",
    "CARD_VIRTUAL"
  ],
  "orderStatus": [
    "CREATED",
    "PAYING",
    "SUCCEEDED",
    "CLOSED",
    "FAILED",
    "UNKNOWN"
  ],
  "closedReason": [
    "EXPIRED",
    "CLOSE_REQUESTED",
    "PROVIDER_CLOSED",
    "MERCHANT_CLOSED"
  ],
  "refundState": [
    "REQUESTED",
    "PENDING",
    "SUCCEEDED",
    "FAILED",
    "UNKNOWN"
  ],
  "attemptState": [
    "PENDING",
    "ACCEPTED",
    "UNKNOWN",
    "PAID",
    "CLOSED",
    "FAILED"
  ],
  "link": [
    "ALIPAY_AGGREGATION_NATIVE",
    "WECHAT_JSAPI"
  ],
  "webhookEventType": [
    "PAYMENT_SUCCEEDED",
    "PAYMENT_CLOSED",
    "PAYMENT_FAILED",
    "REFUND_SUCCEEDED",
    "REFUND_FAILED"
  ],
  "fields": {
    "OrderSnapshot": [
      "amountFen",
      "attach",
      "channel",
      "closedReason",
      "currency",
      "expireAt",
      "feeAmountFen",
      "feeBearer",
      "feeProjection",
      "jsapiParams",
      "latestAttempt",
      "links",
      "merchantAmountFen",
      "nextAction",
      "openOrderId",
      "outTradeNo",
      "payUrl",
      "payUrlExpireHint",
      "qrCode",
      "replayed",
      "status",
      "tradeScope",
      "unknown"
    ],
    "RefundProjection": [
      "amountFen",
      "createdAt",
      "openOrderId",
      "outRefundNo",
      "outTradeNo",
      "reason",
      "refundAttemptId",
      "replayed",
      "state",
      "unknown",
      "updatedAt"
    ],
    "CreatePaymentRequest": [
      "amountFen",
      "attach",
      "buyerId",
      "buyerPhone",
      "channel",
      "currency",
      "description",
      "feeBearer",
      "merchantAmountFen",
      "outTradeNo",
      "payerClientIp",
      "returnUrl",
      "subAppid",
      "subOpenid",
      "subject",
      "timeExpireSeconds",
      "tradeScope"
    ],
    "CreateRefundRequest": [
      "outRefundNo",
      "outTradeNo",
      "reason",
      "refundAmountFen"
    ],
    "WebhookEventPayload": [
      "appId",
      "attach",
      "eventAmountFen",
      "eventId",
      "eventType",
      "feeAmountFen",
      "feeBearer",
      "feeProjection",
      "grossAmountFen",
      "merchantAmountFen",
      "occurredAt",
      "outRefundNo",
      "outTradeNo",
      "reason",
      "stateVersion",
      "status"
    ],
    "FeeProjection": [
      "companyServiceFeeFen",
      "companyServiceFeeRateBps",
      "merchantRateBps",
      "merchantSettlementFen",
      "ruleVersion",
      "thresholdFen",
      "tier"
    ]
  }
}
```
<!-- /xd-contract-mirror:openapi -->
