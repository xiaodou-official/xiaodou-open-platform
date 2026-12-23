# 接口工作流（端点 / 幂等 / 状态）

> 人读版：`docs/03-api-reference.md`、`docs/02-integration-guide.md`（**不在本 Skill 包内**：Skill 包只含 `skill/**` 与 `examples/**`，需要时从门户「开发者文档」页的「下载文档包」或公开仓的 `docs/` 取）。

Base URL 由平台下发（文档里写 `<BASE_URL>`；它是**纯 host、不含路径**，从门户「应用凭证」页复制），**不要硬编码 host**。下表与示例里的端点路径都**自带 `/api/open/v1` 前缀**——拼接时不要漏，也不要写两遍。

申报域名**不做归属验证也能开通与收款**——归属验证是**可选**的自助加固（DNS TXT 记录名 `_xiaodou-open-api.<域名>`，或站点根目录回源文件；解析商的「主机记录」栏只填主域名之前的前缀）——步骤与常见失败见 `docs/02-integration-guide.md` §2。

## 1. 七个生产端点（沙箱应用另有模拟支付）

| 端点 | 用途 | 成功 | 关键语义 |
| --- | --- | --- | --- |
| `POST /api/open/v1/payments` | 建单 | `201` / `200`（幂等重放） | 同号同摘要重放；异摘要 `409`；下发 `payUrl` + 支付宝单的 `qrCode` |
| `POST /api/open/v1/payments/{outTradeNo}/attempts` | 重拉起 | `201` / `200`（并发赢家） | **关旧建新**，新材料同批更换；需要新码只走这里。无请求体字段，但**必须带 `Content-Type: application/json`** |
| `GET /api/open/v1/payments/{outTradeNo}` | 查单 | `200` | **本地权威读**；`payUrl` 与 `qrCode` **恒为 null** |
| `POST /api/open/v1/payments/{outTradeNo}/close` | 关单 | `200` | 先与支付机构确认未支付才关。`200` 回执带 `closeState`：`CLOSE_REQUESTED`（通道已确认关闭）/ `CLOSE_PENDING`（通道已受理但仍在处理中，**不得释放库存**，稍后重试）/ `ALREADY_CLOSED`（本就已关闭）/ `UNKNOWN_KEPT`（结果不确定，**维持原状不判死**）/ `PROVIDER_PAID_CONFLICT`（关单过程中发现已支付，订单转成功）；**受理前**已判已支付 → `409`（错误体**不含** `closeState`）。`CLOSE_PENDING` 用**新的 `X-XD-Request-Id`** 重试（平台先查关单结果，不重复发关单）；两条路的正确动作相同：**先查单/等 `PAYMENT_CLOSED`，不要盲目重复关单**。无请求体字段，但**必须带 `Content-Type: application/json`** |
| `POST /api/open/v1/refunds` | 退款 | `201` / `200`（幂等重放） | 仅已支付订单；累计退款 ≤ 实付；按**下单时冻结的收款分配快照**发起回退（实际到账路径以支付服务方原交易与分账合同为准）——**缺快照 → `409` `OPEN_API_STATE_INVALID`**（该单不能自助退款：在门户「开放平台 → 交易流水」对应订单点「申请退款」提交工单，或带 `outTradeNo`/`requestId` 联系对接人；**不要换号重试**）；被拒 `502`；不确定 `UNKNOWN` |
| `GET /api/open/v1/refunds/{outRefundNo}` | 退款查询 | `200` | 只读本地权威状态 |
| `GET /api/open/v1/settlement/accounts` | 查到账账号与收款分配（只读） | `200` | **只读**：到账账号列表（主体名 / 商户号 / 银行名 / 卡尾号 4 位）＋当前收款方式与勾选顺序；`mode=RATIO` 时返回配置面 `routing.ratios`（2–4 个账号，每项 `0 < shareBps < 10000`、合计 10000bps），单笔生效腿按可用账号与 `unavailablePolicy` 决定；**设定面在商家后台**，无写参数、无请求体、无请求级幂等 |

响应信封：成功 `{requestId, ...业务字段}`；失败 `{code, message, requestId}`，**永不 2xx**。

**沙箱应用（需平台审批开通）**：另有 `POST /api/open/v1/payments/{outTradeNo}/sandbox`，请求体 `action` 必填 `PAY_SUCCESS` / `PAY_FAILED`；只对沙箱应用开放，不调支付机构、不产生真实资金，`PAY_SUCCESS` 会按同一 webhook 签名规则投递 `PAYMENT_SUCCEEDED`。沙箱订单的退款仍走 `POST /api/open/v1/refunds`，由平台本地模拟；沙箱单不可转正式交易、不参与结算与对账。正式应用调用返回 `422 OPEN_API_SANDBOX_APP_REQUIRED`。

## 2. 幂等三层（按此实现）

| 层 | 键 | 行为 |
| --- | --- | --- |
| 请求级 | `X-XD-Request-Id` | 同 (appId, 方法, 路径, requestId) 绑一次请求体摘要；重放原样返回首次响应；异体 `409` |
| 业务级 | `outTradeNo` / `outRefundNo` | 同号同内容 → `200` + `replayed=true`；异内容 → `409` |
| 状态机 | 订单/退款状态 | 非法迁移 `409` |

**实现要点**：网络超时/5xx 重试时**复用同一个 `requestId` 与同一份请求体**，但 **nonce 必须换新**（同一个 nonce 在 10 分钟内复用会拿到 `409 OPEN_API_REPLAY`，永远走不到幂等重放）；`409` 的处置是**先查单**，不是换号重下单。**两层重放的语义不同，别混**：**请求级重放**（同 `requestId` 重发）返回的是**首次响应原件**（当时的状态码与 body——可能是 `201` 与当时下发的 `payUrl`，**不是当前快照**，别拿它当现状）；**业务级重放**（换新 `requestId`、同 `outTradeNo` 同业务摘要，响应含 `replayed=true`）返回的才是**订单当前快照**：存在有效支付尝试时含 `payUrl`；尝试已终态/过期时 `payUrl` 为空并附 `nextAction=CREATE_ATTEMPT`——需要新材料就调重拉起，这不是异常。**拿订单当前状态一律走查单。**

**请求头**：六头成组；所有 `POST` 都要带 `Content-Type: application/json`（允许 charset 参数），`GET` 可省——**省掉时签名串的 `CONTENT_TYPE` 行是空行**（不是 `application/json`）；各头长度/字符集是硬约束。**请求字段约束（建单/退款逐字硬约束，违反是 `400 OPEN_API_BODY_INVALID`）**：建单必填六项——`outTradeNo` / `channel` / `amountFen` / `currency` / `subject` / `payerClientIp`（`tradeScope` 双申报应用必填）；**商户单与平台单支付宝可选买家标识**——`buyerId`（1–128 位可见安全文本）与 `buyerPhone`（中国大陆手机号，归一后 11 位）商户单与平台单支付宝可传，**平台单微信携带即 `422 OPEN_API_MERCHANT_BUYER_ID_INVALID`**；平台只存 HMAC 摘要、不落明文、不进日志/查询/响应，且**不参与业务摘要**。不传不影响建单；商户支付宝单在平台开启强制买家标识模式时二选一必传（`422 OPEN_API_MERCHANT_BUYER_ID_REQUIRED`）。**建议商户单与平台单支付宝尽量传**——用于买家频次/跨卖家/同金额重复与店铺级/平台级黑名单（平台单支付宝不套新买家金额档）；`outTradeNo`/`outRefundNo` 6–64 位、字符集仅 `A-Z a-z 0-9 _ -`（**不能含点号**）；`amountFen` 整数分、最小 `1`（**上限按本单实际到账账号的主体类型判定**：对公主体不设平台业务金额上限，实际以支付服务方额度为准；个人（小微）主体按平台默认档）；`currency` 固定 `CNY`（大小写敏感）；`subject` ≤ 128、`description`/`attach`/退款 `reason` ≤ 256、`returnUrl` 绝对 `https` ≤ 512；`payerClientIp` 必须是**合法公网**地址（内网/保留段/文档示例段一律拒绝）。`channel` ∈ `ALIPAY_H5` / `WECHAT_H5`；`tradeScope` ∈ `PHYSICAL_FACE_TO_FACE` / `CARD_VIRTUAL`。**业务摘要成员**=`channel`/`tradeScope`/`amountFen`/`currency`/`subject`/`description`/`returnUrl`/`attach`（`payerClientIp` 不参与，可随重试变化）——`returnUrl` 在摘要内，改了再重试是 `409`。完整表与人读版见 `docs/03-api-reference.md` §2.9。

## 3. 状态与终态

- 订单：`CREATED` → `PAYING` → `SUCCEEDED`，或 `CLOSED` / `FAILED`；另有 `UNKNOWN`。
- 退款：`REQUESTED` → `PENDING` → `SUCCEEDED` / `FAILED`；另有 `UNKNOWN`。
- **终态只认**：查单结果，或经验签的事件。收银页打开/回跳/用户点完成**都不是**终态。
- **`UNKNOWN` 不判死**：不重新下单、不重发退款、不向买家报失败；等事件或查单收敛，长期不收敛挂「待核」队列。

## 4. 通道与申报

- `channel`：下单时冻结，不可改。
- `tradeScope`：`PHYSICAL_FACE_TO_FACE` / `CARD_VIRTUAL`。**双申报应用必填**（漏传＝首位成因），单申报可省（取该申报形态）；取值合法但不在应用申报内 → `422 OPEN_API_SCOPE_CHANNEL_MISMATCH`。它描述「卖什么」，与 `channel`（怎么收钱）正交——换通道不能绕过；下单冻结且进业务摘要（改动即 `409`）。**最省事：固定传**（单申报传自己那一种、双申报按本单实际形态传），此后申报范围怎么变都不再触发本码——门户没有「当前生效经营范围」展示页，别让代码去猜。改申报范围走门户「应用配置变更」，提交即生效。取值形态非法（不在枚举）是 `400 OPEN_API_BODY_INVALID`，不是 `422`。具体成因读错误响应 `message`：漏传与越界文案不同。
- 通道链路未放行 → `422 OPEN_API_CHANNEL_UNAVAILABLE`：这是**正常拒绝**，不要重试刷量。

## 5. 交付边界（常被写错）

- 平台负责收款与支付事实；**交付（卡密/发货/开通）由商家自建系统承担**。
- 收银页在买家点「**返回商家**」时 `303` 回你冻结的 `returnUrl`——那只是导航，**不是自动跳转**。按钮由收银页本次会话**首次观察到支付成功**时提供、凭证**一次性**：买家不点、刷新过页面、或此前已点击过一次时都不会（再）回跳；**扫码支付（手机付款、PC 收银页轮询）不受此限**，照常提供。凭证有效期 = 支付窗口（默认 600 秒，平台侧可调）+ 终态展示宽限 600 秒；超时后点击看到的是**中性提示页**（不是报错 JSON）——按「非终态」处理即可。`returnUrl` 落地页只做展示与轮询自己的服务端，**不要把交付内容放进 query**。
- **微信内（JSAPI）**：完成时微信接管完成页（收银页关闭）；买家经**微信支付记录中的「商家小票」**点「返回商家」回到同一个 `returnUrl`（平台侧配置，无需商家开通；同属导航，非终态）。

## 6. 最小可用骨架（伪代码）

```text
createOrder():
  requestId = uuid()                      # 与本次请求体绑定，重试复用
  resp = POST /api/open/v1/payments (六头签名, outTradeNo)
  if resp.status in (200, 201): return resp.snapshot
  if resp.code == OPEN_API_IDEMPOTENCY_CONFLICT: return queryOrder(outTradeNo)   # 先查单
  else: raise

queryOrder(outTradeNo):
  return GET /api/open/v1/payments/{outTradeNo}   # payUrl/qrCode 恒空，正常

reopen(outTradeNo):
  return POST /api/open/v1/payments/{outTradeNo}/attempts   # 只有这里能拿新码

onEvent(payload):                          # 见 webhook-verification.md
  tx = begin()                             # 去重与业务**同一事务**
  if tx.insertSeen(payload.eventId) 冲突: return success    # 重复投递（幂等）
  apply(payload)                           # 订单/退款状态迁移 + 交付动作
  tx.commit(); return success              # 任一步失败 → 回滚 → 回非 2xx，让平台重试
```

## 7. 最小建单体（可直接改）

请求（六头成组，签名见 `signature-spec.md`；`<BASE_URL>` 在门户「应用凭证」页复制）：

```http
POST <BASE_URL>/api/open/v1/payments
X-XD-App-Id / X-XD-Timestamp / X-XD-Nonce / X-XD-Key-Id / X-XD-Request-Id / X-XD-Sign
Content-Type: application/json
```

```json
{
  "outTradeNo": "SHOP20261010A0001",
  "channel": "ALIPAY_H5",
  "tradeScope": "PHYSICAL_FACE_TO_FACE",
  "amountFen": 1000,
  "currency": "CNY",
  "subject": "示例商品",
  "payerClientIp": "<买家公网 IP（内网/保留段/文档示例段会被拒），仅作风控提示>"
}
```

- 必填六项缺一或越界 → `400 OPEN_API_BODY_INVALID`；`tradeScope` 只在双申报应用必填（单申报可省）。
- 成功 `201`（幂等重放 `200`）→ 响应含订单快照与 `payUrl`（支付宝单可能另有 `qrCode`）；收款页形态见 `terminal-matrix.md`。

## 8. 易支付协议兼容（已有插件，非 RSA2）

商家系统里已经装了易支付/彩虹支付类插件时，**不要按上面的 RSA2 七接口重写**，用协议兼容面。网关地址由卖家后台「易支付接口配置」页下发（**不是**「应用凭证」页的 `api.` Base URL）。

### 8.1 端点与方法

| 端点 | 方法 | 用途 | 返回 |
| --- | --- | --- | --- |
| `/submit.php` | GET / **POST 表单** | 建单（浏览器跳转语义） | `302` → 收银页 `payUrl` |
| `/mapi.php` | GET / POST | 建单（程序化） | JSON `{code:1, trade_no, payurl, qrcode}` |
| `/api.php` | GET / **POST 表单** | `act=order` 查单笔；`act=query` 查商户状态 | JSON（`status=1` 已支付） |

- 参数可放 query、`application/x-www-form-urlencoded` 表单体，或两处**同值镜像**；同键不同值按 `参数不合法` 400。JSON body 明确不支持。
- `act=orders` 批量、`act=change`、`qrcode.php` 明确不做。
- 金额 `money` 为元字符串（`1.1`/`1.10` 均可）；`out_trade_no` 6–64 位，仅 `A-Z a-z 0-9 _ -`；`notify_url`/`return_url` 必须是 **https 完整地址**。

### 8.2 签名（V1）

剔除 `sign`/`sign_type`/空值 → 按键名 ASCII 排序 → `键=值&键=值`（值不额外编码）→ **直接接商户密钥** → MD5 小写十六进制。通知与回跳也用同一算法签名。

### 8.3 支付结果

- **异步通知**：平台 **GET** 请求商家 `notify_url`，带 `trade_status=TRADE_SUCCESS`、`out_trade_no`、`trade_no`、`money`、`sign` 等；商家返回纯文本 `success`（大小写不敏感，`SUCCESS` 也接受；否则按退避重发，最多 8 次）。通知可能重复，按 `out_trade_no` 幂等。
- **同步回跳**：买家付完跳回 `return_url`（带同一套签名参数）；回跳不是支付终态，终态只认通知或 `api.php act=order`。
- **失败提示**：`submit.php` 失败为 HTTP 400 单行纯文本，`mapi.php` 为 `{code:-1,msg}`；按 `msg` 区分「未开通渠道 / 金额不合法 / 保证金未缴清（**已退役提示，2026-12 起不再返回**：平台已全面停收保证金）/ 暂停接单 / 渠道暂不可用（可重试）」。投诉限制是商户侧状态，不是平台故障。
- **退款**：本协议面不提供退款接口；在门户「开放平台 → 交易流水」提交退款申请工单，或联系对接人，由平台核实后原路退回。

### 8.4 已核对客户端（源码 / wire fixture，非真实首单）

| 客户端 | 建单 | 查单 | 备注 |
| --- | --- | --- | --- |
| 独角数卡 dujiaoka | GET `submit.php` | 一般不用 | 发卡站最常见 |
| V2Board | GET `submit.php` | 一般不用 | 不传 `type`，按默认支付方式 |
| [Sub2API](https://github.com/Wei-Shaw/sub2api) | POST `mapi.php` | POST `api.php`，参数同时放 query 与表单体 | 同值镜像放行 |
| [New API](https://github.com/QuantumNous/new-api)（go-epay v0.0.5） | POST `submit.php` 表单（`device=pc`） | 不主动查单 | `ServerAddress` 只填 https 基址（不要带 `/submit.php`，go-epay 会自动拼接；完整地址会双段 404）；通知/回跳支持 GET |

> 客户端只需填网关地址、商家 ID、商户密钥，不改代码。人读版见 `docs/13-epay-compat-integration.md`（不在 Skill 包内，需从门户或公开仓另取）。真实首单仍需按上线清单自测。
