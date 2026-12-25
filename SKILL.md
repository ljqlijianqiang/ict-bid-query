---
name: ict-bid-query
display_name: 标讯助手-ICT标局
display_name_en: Bid Notice Search
description: 检索与查看全国招投标标讯，覆盖全行业。用户询问某地区某行业的招标公告、中标结果、采购单位、预算金额，或要按关键词、时间、金额筛选标讯、查看公告详情、正文、附件、原文来源时使用。
description_zh: ICT领域招投标数据服务助手，支持按地区、行业、关键词、时间、金额等多维度检索标讯信息，查看标讯详情、正文、附件与原文链接。
description_en: Search nationwide tender and award notices across all industries, filter by region, industry, keyword, date and budget, and view structured details, full text, attachments and original sources.
version: 1.0.0
author: ICT标局
examples_zh: ["近一个月陕西省500万元以上的信息化招标项目有哪些？", "帮我查中国移动近一个月的中标公告", "查一下「陕西省政务云」相关标讯的详情和原文链接"]
examples_en: ["What IT tender projects in Shaanxi have a budget of over 5 million yuan in the past month?", "Help me find China Mobile's award notices from the past month.", "Find the details and original source link for tender notices related to Shaanxi Government Cloud."]
---

# 标讯助手-ICT标局

通过标讯开放接口，帮用户检索全国各行业的招标、中标、更正、采购意向等公告，并查看单条公告的结构化详情、正文、附件和原文链接。

## 适用场景

- 「陕西最近有哪些服务器采购招标？」
- 「帮我查 2026 年 10 月以来中国移动的中标公告」
- 「预算 500 万以上的政务云招标有哪些？」
- 「这条标讯的项目编号、招标单位和中标单位是谁？」
- 「把这条公告的正文、附件或原文链接给我」

不适用：企业工商信息、投标文件制作、非标讯类数据查询。

## 前置配置

1. 需要一枚 API Key（形如 `ict_xxxxxxxx`）。优先从环境变量 `ICT_API_KEY` 读取；用户在对话中直接给出时直接使用。
2. 服务地址：`https://www.ulilink.com/api`，下文路径均相对该地址。
3. 没有 Key 时，明确告知用户需要先在工作台创建，不要编造或复用示例 Key。
4. Key 属于敏感凭据，不要在回复中回显完整 Key，不要写入文件。
5. 调用收费接口需要账户有积分余额；余额不足会返回 `40201`，引导用户到工作台充值积分包。

### 获取 API Key

- 登录 ICT 标讯工作台，在「AI 开放平台 → API Key 管理」中创建 API Key。Key 默认即可调用全部 AI 接口，无需选择或勾选权限。
- Key 明文仅在创建和轮换时展示一次，之后无法找回；遗失时请轮换，不要重复创建。

## 计费

| 接口 | 积分/次 |
| --- | --- |
| `POST /openapi/ai/v1/bids/search` 标讯检索 | 1 |
| `POST /openapi/ai/v1/bids/detail` 标讯详情 | 1 |
| `POST /openapi/ai/v1/bids/content` 公告正文 | 2 |
| `POST /openapi/ai/v1/bids/attachments` 公告附件 | 3 |
| `POST /openapi/ai/v1/bids/source` 溯源链接 | 10 |
| `GET /openapi/ai/v1/meta/*`、`GET /openapi/ai/v1/ping` | 免费 |

- 调用前预扣积分，调用失败自动全额退回，无需用户申请。
- 同一 `X-Request-Id` 在 10 分钟内重试会直接回放首次结果并跳过扣费；超过 10 分钟复用同一 ID 会返回 `40001`，新请求必须生成新的 `X-Request-Id`。调用失败不缓存，可复用原 ID 重试。
- 详情已包含结构化字段，只有用户明确要正文/附件/原文链接时才调用对应收费接口，避免无谓扣费。

## 调用约定

请求头：

| 请求头 | 必填 | 说明 |
| --- | --- | --- |
| `X-Api-Key` | 是 | 用户凭据 |
| `X-Request-Id` | 否 | 自定义请求追踪 ID，建议每次生成一个；服务端会原样回传，排障时提供它 |
| `Content-Type` | POST 必填 | `application/json` |

响应统一包装：

```json
{ "success": true, "code": 200, "message": null, "data": {} }
```

- **HTTP 状态码恒为 200**，成功与失败都靠 `body.code` 判断：`200` 成功，其余为错误码。
- 失败时 `success=false`，`message` 是可直接展示给用户的中文原因。
- 限流响应会带 `Retry-After`、`X-RateLimit-Limit`、`X-RateLimit-Remaining`、`X-Quota-Limit`、`X-Quota-Remaining`。

常见错误码：`40001` 参数错误、`40101/40102/40103` Key 无效/停用/过期、`40201` 积分余额不足、`40301` 无权限、`40401` 标讯不存在、`40402` 无正文、`40403` 无附件、`40404` 无原文链接、`42901/42902/42903` QPS/日配额/并发超限、`42904` 溯源链接当月30次用完、`50001` 服务异常。完整处理建议见 `references/error-codes.md`。

## 标准流程

1. **自检（首次调用或连续报错时）**：`GET /openapi/ai/v1/ping`，确认 Key 可用，返回 `status / keyPrefix / scopes`（`scopes` 为空表示不限接口）。
2. **解析字典**：不要猜地区编码、行业 ID、公告类型编码。
   - 地区：`GET /openapi/ai/v1/meta/regions?keyword=西安`
   - 行业：`GET /openapi/ai/v1/meta/trades?keyword=服务器`
   - 公告类型：`GET /openapi/ai/v1/meta/bid-types`
3. **检索**：`POST /openapi/ai/v1/bids/search`，拿列表与 `id`。
4. **详情**：`POST /openapi/ai/v1/bids/detail`，传检索结果里的 `id`，返回 17 个结构化字段（区域、标题、类型、项目名称、项目编号、金额、行业、业务场景、招标单位、招标代理机构、中标单位、各关键时间等），**不含正文和附件**。
5. **按需补充**（用户明确需要时再调）：
   - 正文全文：`POST /openapi/ai/v1/bids/content`，返回 `{id, fullText}`，2 积分/次
   - 附件下载地址：`POST /openapi/ai/v1/bids/attachments`，返回 URL 字符串数组，3 积分/次
   - 原文链接与来源网站：`POST /openapi/ai/v1/bids/source`，10 积分/次

字典与 ping 只占 QPS、不计积分，可以在对话中多次调用。

## 检索约束

- 不传 `startDate/endDate` 时默认只查近 90 天；用户问“最近/今年”时按需显式传时间范围。
- `keyword` 最长 50 字；关键词越长召回越低，优先用核心词（如「服务器」「政务云」），避免整句。
- `page` 最大 50，`pageSize` 最大 30；需要更多结果时缩小时间范围或增加筛选条件。
- 金额单位统一为**元**，`budget` 与 `minAmount/maxAmount` 都是元，不是万元。
- `sort` 可选 `publishTime_desc`（默认）、`budget_desc`、`budget_asc`、`relevance`（相关度，必须同时传 `keyword`）。
- `bidType` 默认 `all`；用户明确说“招标/中标/更正/意向”时传对应值。
- `status` 可选：`0` 只查 ICT 标讯；不传查全网（默认）。用户说“ICT相关/信息化相关”时传 `0`。
- 返回 `hasMore=false` 表示没有下一页；`total` 是命中总数。
- 结果为空时 `data.hint` 会给出可执行的调整建议，按 hint 调整后重试，不要原样重复调用。

## 结果呈现要求

- 列表默认给出：标题、发布时间、地区、采购单位、预算（标注“元”）、公告类型、中标单位（有则给）、信息梗概（有则给）、站内详情链接（`detailUrl`）。
- 详情按 17 个字段呈现，空值不要补 0、不要猜测：`regionName` 区域、`title` 标题、`bidType` 类型、`project` 项目名称、`openTenderCode` 项目编号、`budget` 金额（元）、`tradeTag` 行业、`businessesType` 业务场景、`purchaser` 招标单位名称、`purchaserAddr` 招标单位地址、`agency` 招标代理机构、`bidWinners` 中标单位名称、`publishTime` 发布时间、`acqStartTime`/`acqEndTime` 招标文件获取起止时间、`deliveryEndTime` 投标截止时间。
- 用户要正文时调正文接口，返回 `fullText` 纯文本；无正文返回 `40402`，如实告知，不要用详情字段拼凑正文。
- 附件接口只返回下载地址（无文件名），无附件返回 `40403`；不要把地址当文件名展示。
- 溯源链接返回原文 `sourceUrl`、来源网站 `siteName` 和站内详情 `detailUrl`；无原文链接返回 `40404`。
- 金额为空表示原文未披露，不要补 0，也不要换算成万元。
- 只使用接口返回的字段，不要编造项目编号、开标时间、中标金额等信息。
- 用户要“全部/所有”结果时，说明当前只展示前 N 条及总数，需要更多时缩小条件。

## 参考文档

- `references/api.md`：接口、参数、返回字段、字典与计费说明
- `references/error-codes.md`：错误码与处理方式
- `references/examples.md`：典型问句的调用示例
- `references/PRIVACY.md`：采集范围、审计记录字段与保留策略
