# 错误码与处置

> 人读版：`docs/04-errors-and-troubleshooting.md`（**不在本 Skill 包内**：Skill 包只含 `skill/**` 与 `examples/**`，需要时从门户「开发者文档」页的「下载文档包」或公开仓的 `docs/` 取）。

失败响应**永不 2xx**，信封 `{code, message, requestId}`（另有两个码带 `details`：`403 OPEN_API_SOURCE_IP_REJECTED` 的**平台边缘腿**带 `reason`，`422 OPEN_API_LIMIT_EXCEEDED` 带**触发面**——见下表对应行）。**判错只认 `code`**，`message` 只给人看；排障记录 `requestId`。

| code | HTTP | 一句话处置 |
| --- | --- | --- |
| `OPEN_API_HEADER_INVALID` | 400 | 六头缺失/重复/形态非法（**含 `Content-Type` 不是 `application/json`**）：按各头长度/字符集补全 |
| `OPEN_API_SIGNATURE_INVALID` | 401 | 验签失败（中性）：核对规范串、时间窗、nonce 唯一性、kid；`X-XD-App-Id` 须与门户凭证页逐字符一致（大写 `I`/数字 `1`、大写 `O`/数字 `0` 外观相近，手抄易混） |
| `OPEN_API_SOURCE_IP_REJECTED` | 403 | 出口 IP 判定失败。**两条腿**：① 平台边缘腿——信封带 `details.reason`（`PEER_NOT_TRUSTED`/`XFF_MISSING` 等七种），**加白名单无效**，走官网反馈；② 应用白名单腿——三字段信封，把出口加进门户白名单（含灾备）；你已自助关闭来源校验时不会出现这条腿。判定的是**平台边缘观测到的对端地址**，不是本机 `ifconfig` 看到的 |
| `OPEN_API_RISK_FROZEN` | 403 | 应用被风控冻结：新增下单/尝试被拒，存量不受影响 |
| `OPEN_API_APP_SUSPENDED` | 403 | 应用被暂停：**实际拿到的是 `401`**（应用非 ACTIVE 时密钥解析在鉴权阶段就中性失败，防枚举）——商家 API **全部**打不通，存量订单的查询/关单/退款同样打不通，转平台人工通道 |
| `OPEN_API_APP_REVOKED` | 403 | 应用被吊销（永久终态）：**实际拿到的是 `401`**（同上，防枚举），全部不可用 |
| `OPEN_API_MERCHANT_INACTIVE` | 403 | 商家准入非 ACTIVE：新增下单/尝试被拒 |
| `OPEN_API_BODY_INVALID` | 400 | 请求体非法（含**未知字段**——请求体是严格模式）；**单笔金额超出本单生效上限**（按主体类型与单独约定判定）也是本码，`details.field=amountFen` |
| `OPEN_API_PAYLOAD_TOO_LARGE` | 413 | 请求体超流式上限：精简字段 |
| `OPEN_API_REPLAY` | 409 | nonce 重放：每次请求用新 nonce |
| `OPEN_API_REQUEST_ID_CONFLICT` | 409 | 同 `requestId` 绑了不同请求体：重试要复用同一份 |
| `OPEN_API_IDEMPOTENCY_CONFLICT` | 409 | 同单号异内容：**先查单**，不要换号重下单 |
| `OPEN_API_RESOURCE_NOT_FOUND` | 404 | 中性不存在（含跨应用/跨商家） |
| `OPEN_API_STATE_INVALID` | 409 | 状态机非法迁移或终态冲突 |
| `OPEN_API_CLOSE_NOT_COMPLETED` | 409 | 关单未完成：通道未完成本次关单，订单仍可能可支付；稍后重试关单或等到期自动关闭，不要紧循环 |
| `OPEN_API_CHANNEL_UNAVAILABLE` | 422 | 通道链路未放行：**正常拒绝**，不要重试刷量 |
| `OPEN_API_MERCHANT_CHANNEL_UNAVAILABLE` | 409 | 商户单所选支付方式对该商家暂不可用：**可换支付方式重试**，平台未整体停服 |
| `OPEN_API_SETTLEMENT_NOT_READY` | 422 | 旧渠道收款账户未完成结算绑卡：联系平台完成开通后重试；存量查询/关单/退款不受影响 |
| `OPEN_API_MERCHANT_DEPOSIT_BLOCKED` | 409 | **已退役（2026-12 起不再返回）**：平台已全面停收保证金，此码不再返回，保留仅为历史码表语义 |
| `OPEN_API_MERCHANT_COMPLAINT_HOLD` | 409 | 商户存在未结案投诉的经营限制：联系平台处理；不要重复提交同一笔 |
| `OPEN_API_MERCHANT_SUB_OPENID_INVALID` | 422 | 商户微信单 `subOpenid` 形态非法，或支付宝单/平台单携带 `subOpenid/subAppid`；不传 `subOpenid` 是平台桥接形态，不是错误 |
| `OPEN_API_MERCHANT_APPID_UNAVAILABLE` | 403 | 平台微信配置尚未读回生效：等待门户「已开通」或联系对接人 |
| `OPEN_API_MERCHANT_APPID_INVALID` | 422 | `subAppid` 形态非法、使用了非平台统一配置的 appid，或与已绑定 appid 不一致 |
| `OPEN_API_MERCHANT_RISK_BLOCKED` | 409 | 商户单支付前风控拦截（中性文案）：不要原样循环重试；可换支付方式或核对订单/买家信息 |
| `OPEN_API_MERCHANT_BUYER_ID_INVALID` | 422 | `buyerId`/`buyerPhone` 形态非法，或平台单微信携带买家标识（平台单支付宝可选） |
| `OPEN_API_MERCHANT_BUYER_ID_REQUIRED` | 422 | 强制买家标识模式下商户支付宝单缺 `buyerId`/`buyerPhone`：补齐后重试 |
| `OPEN_API_CHANNEL_UNSUPPORTED` | 422 | 通道不受支持（预留词表位） |
| `OPEN_API_TEST_MODE_NOT_ALLOWED` | 422 | 生产应用不允许 `test=true`：测试单只能由沙箱应用或平台受控标注写入 |
| `OPEN_API_SANDBOX_UNAVAILABLE` | 422 | 沙箱环境未开启：沙箱应用暂不可下单 |
| `OPEN_API_SANDBOX_APP_REQUIRED` | 422 | 当前应用不是沙箱应用：模拟支付/退款端点只对沙箱应用开放 |
| `OPEN_API_SCOPE_CHANNEL_MISMATCH` | 422 | 下单 `tradeScope` 与应用申报经营范围对不上。**首位成因＝双申报应用漏传 `tradeScope`**（补传 `PHYSICAL_FACE_TO_FACE` 或 `CARD_VIRTUAL`）；其次＝传了未申报的形态（改值，或「应用配置变更」补申报，提交即生效）；空申报属平台侧缺陷（带 `requestId` 反馈）。**与通道无关**：换 `channel` 重试同样被拒 |
| `OPEN_API_FEE_BEARER_DISABLED` | 422 | 买家承担服务费未开放（灰度/回滚闸门关闭）：只挡新 BUYER 单，查单/退款/历史订单不受影响 |
| `OPEN_API_LIMIT_EXCEEDED` | 422 | 限额越界：信封带**触发面**——订单/尝试腿=`details.scopes`（数组）；**退款累计腿**=`details.scope` 单值 `REFUND_CUMULATIVE` + `outRefundNo`。先关掉在途未支付订单；限额无自助查询面，需调整走官网反馈渠道（附 `requestId`） |
| `OPEN_API_RATE_LIMITED` | 429 | 频率限流：指数退避 + 复用 `requestId`；额度窗口见响应头 `RateLimit-*` / `Retry-After` |
| `OPEN_API_CREATION_ABUSE_LIMITED` | 429 | 建单频率超限：退避重试（可复用同一单号；订单未创建），不要紧循环 |
| `OPEN_API_PROVIDER_REJECTED` | 502 | 支付机构拒绝：先查单核对状态，不要原样无限重试 |
| `OPEN_API_GUARD_UNAVAILABLE` | 503 | 平台守卫不可用（fail-closed）：退避重试，**不要绕过** |

**码空间封闭**：平台侧内部故障到你这儿之前已中性化为表内 `503 OPEN_API_GUARD_UNAVAILABLE`（不会透内部码/原文）；若真收到表外码，按 `503` 语义处置并带 `requestId` + `code` 原文反馈。**`details` 只在两个码上出现**：边缘腿来源 IP 拒绝的 `reason`、限额越界的触发面（`scopes` 数组 / 退款腿单值 `scope`）。单笔金额超出**本单生效的单笔上限**（按本单实际到账账号的主体类型与单独约定判定）返回的是 `400 OPEN_API_BODY_INVALID`，不是 `422`。

## 高频误区

| 现象 | 误解 | 正解 |
| --- | --- | --- |
| 403 | 「签名不对」 | 签名错是 401；403 一律是**来源或应用/商家状态** |
| 422 | 「系统故障，重试」 | 未放行通道/申报不符/限额——重试不会变成功 |
| `422 SCOPE_CHANNEL_MISMATCH` | 「通道不对，换个 `channel` 重试」 | 判的是「卖什么」（`tradeScope`）不是「怎么收钱」；双申报应用漏传就补传，换通道照样被拒 |
| 409 | 「换个单号重发」 | **先查单**；换号会造成两笔真实订单 |
| 503 | 「换个路径绕过」 | 503 是安全地拒绝；退避重试即可 |
| 404 | 「资源真的不存在」 | 查单对跨应用/跨商家统一中性 404，防枚举 |
