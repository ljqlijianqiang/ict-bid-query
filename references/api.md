# 接口说明

Base URL：`https://www.ulilink.com/api`

所有接口共用：

| 请求头 | 必填 | 说明 |
| --- | --- | --- |
| `X-Api-Key` | 是 | 形如 `ict_` + 32 位字符 |
| `X-Request-Id` | 否 | 建议传，服务端原样回传；仅允许字母、数字、`.`、`_`、`:`、`-`，最长 64；同一 Key 下 10 分钟内重复使用会回放首次成功结果且不重复扣费 |

响应结构：

```json
{
  "success": true,
  "code": 200,
  "message": null,
  "data": {}
}
```

HTTP 状态码恒为 200，业务成败看 `code`。

---

## 1. 连通性自检

`GET /openapi/ai/v1/ping`

返回 `data`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| status | string | 固定 `ok` |
| keyPrefix | string | Key 前缀，用于确认用的是哪把 Key |
| scopes | string[] | 权限范围；正常创建 Key 后为空数组，表示不限制、可调用全部接口 |
| serverTime | string | 服务端时间 `yyyy-MM-dd HH:mm:ss` |

---

## 2. 地区字典

`GET /openapi/ai/v1/meta/regions`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| parentCode | number | 否 | 上级地区ID；不传返回省级 |
| keyword | string | 否 | 名称关键字，如「西安」；支持「西安市莲湖区」这类连续写法 |
| limit | number | 否 | 返回条数，默认 50，最大 200 |

`data` 为数组，元素：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| code | number | 地区ID（ICT标局系统主键，非行政区划编码），直接作为检索的 `regionCode` |
| name | string | 名称 |
| fullName | string | 全称 |
| level | number | 层级 |
| parentCode | number | 上级地区ID |
| hasChildren | boolean | 是否还有下级 |

---

## 3. 行业字典

`GET /openapi/ai/v1/meta/trades`

| 参数 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| parentId | number | 否 | 上级行业 ID；不传返回 ICT 顶级行业节点，传 ICT 顶级行业 ID 时返回其下一级 |
| keyword | string | 否 | 名称关键字，如「服务器」，在返回的 ICT 行业节点内过滤 |
| limit | number | 否 | 返回条数，默认 50，最大 200 |

`data` 为数组，元素：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | number | 行业树 ID，直接作为检索的 `tradeIds` 元素 |
| name | string | 名称 |
| parentId | number | 上级 ID，顶级为空 |
| hasChildren | boolean | 是否还有下级 |

---

## 4. 公告类型字典

`GET /openapi/ai/v1/meta/bid-types`

无参数。`data` 为数组，元素：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| value | string | 直接作为检索的 `bidType` 入参 |
| code | string | 类型编码前缀，如 `200` |
| name | string | 中文名称 |
| children | array | 子类型，结构同父级，`value` 可直接作为 `bidType` 入参 |

常用大类：

| value | 含义 |
| --- | --- |
| all | 全部（默认） |
| tender | 招标公告 |
| win | 中标公告 |
| single_source | 单一来源 |
| correction | 更正公告 |
| intention | 采购意向 |
| market | 市场调研 |
| contract | 合同公告 |

具体中文名与子类型以接口返回为准，不要在文档、代码里写死。

---

## 5. 标讯检索

`POST /openapi/ai/v1/bids/search`

检索范围是全网标讯，不限行业。**1 积分/次**。

请求体：

| 字段 | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| keyword | string | 空 | 关键词，最长 50 字 |
| searchType | number | 0 | 0 标题 1 正文 2 采购单位 |
| matchType | number | 0 | 0 模糊 1 精确 |
| startDate | string | 空 | `yyyy-MM-dd`；与 `endDate` 都不传时默认近 90 天 |
| endDate | string | 空 | `yyyy-MM-dd` |
| regionCode | number | 空 | 地区ID（ICT标局系统主键，非行政区划编码），可通过 `meta/regions` 获取；传上级地区ID会包含下级地区 |
| tradeIds | number[] | 空 | 行业树 ID 列表 |
| bidType | string | all | 见公告类型字典 |
| status | number | 空 | 信息状态：0-ICT标讯；不传查全网 |
| minAmount | number | 空 | 最小预算，单位元 |
| maxAmount | number | 空 | 最大预算，单位元 |
| purchaser | string | 空 | 采购单位，最长 100 字 |
| winner | string | 空 | 中标单位，最长 100 字 |
| agency | string | 空 | 代理机构，最长 100 字 |
| page | number | 1 | 1–50 |
| pageSize | number | 20 | 1–30 |
| sort | string | publishTime_desc | `publishTime_desc` / `budget_desc` / `budget_asc` / `relevance`（相关度需传 `keyword`） |

`data` 结构：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| total | number | 命中总数 |
| page | number | 当前页 |
| pageSize | number | 每页条数 |
| hasMore | boolean | 是否还有下一页 |
| list | array | 列表项，见下表 |
| hint | string | 仅在结果为空时返回，给出可执行的调整建议 |

列表项：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 标讯 ID，用于详情、正文、附件、溯源接口 |
| title | string | 标题 |
| bidType | string | 公告类型名称 |
| publishTime | string | 发布时间 `yyyy-MM-dd HH:mm:ss` |
| regionCode | number | 行政区划编码 |
| regionName | string | 行政区划名称 |
| purchaser | string | 采购单位 |
| agency | string | 代理机构 |
| budget | number | 预算金额，单位元；为空表示原文未披露 |
| summary | string | 信息梗概（正文纯文本），可能较长或为空 |
| bidWinners | string[] | 中标单位名称，招标阶段通常为空 |
| tradeTags | string[] | 行业标签 |
| detailUrl | string | ICT 标局站内详情页链接 |

---

## 6. 标讯详情

`POST /openapi/ai/v1/bids/detail`

请求体：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 检索结果中的 `id` |

**1 积分/次。** `data` 只包含以下 17 个结构化字段，不含正文、附件、联系人：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 唯一标志 |
| regionName | string | 区域 |
| title | string | 标题 |
| bidType | string | 类型（公告类型名称） |
| project | string | 项目名称 |
| openTenderCode | string | 项目编号 |
| budget | number | 金额（元） |
| tradeTag | string | 行业 |
| businessesType | string[] | 业务场景 |
| purchaser | string | 招标单位名称 |
| purchaserAddr | string | 招标单位地址 |
| agency | string | 招标代理机构 |
| bidWinners | string[] | 中标单位名称 |
| publishTime | string | 发布时间 `yyyy-MM-dd HH:mm:ss` |
| acqStartTime | string | 招标文件获取开始时间 `yyyy-MM-dd HH:mm:ss` |
| acqEndTime | string | 招标文件获取截止时间 `yyyy-MM-dd HH:mm:ss` |
| deliveryEndTime | string | 招标文件投递截止时间 `yyyy-MM-dd HH:mm:ss` |

详情需标讯存在且未下线：不存在或已下线返回 `40401`。需要正文、附件、原文链接时，分别调用下方接口。

---

## 7. 公告正文

`POST /openapi/ai/v1/bids/content`

请求体同上（`id`）。**2 积分/次。**

`data`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 标讯 ID |
| fullText | string | 公告正文纯文本（全文一次返回） |

无正文返回 `40402`。

---

## 8. 公告附件

`POST /openapi/ai/v1/bids/attachments`

请求体同上（`id`）。**3 积分/次。**

`data` 为字符串数组，元素是附件下载地址：

```json
["https://oss.ulilink.com/ict-file/2026/12/08/1570260263498756188.2130227457093345281.pdf"]
```

附件名称无法获取，只有地址。无附件返回 `40403`。

---

## 9. 溯源链接

`POST /openapi/ai/v1/bids/source`

请求体同上（`id`）。**10 积分/次。每账户每月限 30 次**（账户维度共享，与 Key 数量无关），超限返回 `42904`，次月自动恢复。

`data`：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| id | string | 标讯 ID |
| sourceUrl | string | 公告原文链接（发布网站） |
| siteName | string | 来源网站名称 |
| detailUrl | string | ICT 标局站内详情页链接 |

无原文链接返回 `40404`；当月 30 次用完返回 `42904`。

---

## 10. 计费、限额与响应头

| 接口 | 积分/次 |
| --- | --- |
| `bids/search` | 1 |
| `bids/detail` | 1 |
| `bids/content` | 2 |
| `bids/attachments` | 3 |
| `bids/source` | 10 |
| `meta/*`、`ping` | 免费 |

- 调用前预扣，调用失败自动全额退回。
- 同一 `X-Request-Id` 在 10 分钟内重复调用会直接返回首次成功结果，不重复扣费；超过窗口复用同一 ID 会返回 `40001`，新请求请生成新的 `X-Request-Id`。
- 失败调用不缓存，可复用原 `X-Request-Id` 重试。
- 余额不足返回 `40201`。

| 响应头 | 说明 |
| --- | --- |
| `X-Request-Id` | 服务端回传的请求 ID |
| `X-RateLimit-Limit` / `X-RateLimit-Remaining` | 每秒请求上限与剩余 |
| `X-Quota-Limit` / `X-Quota-Remaining` | 每日调用上限与剩余 |
| `Retry-After` | 429 时建议等待秒数 |

`meta/*` 与 `ping` 只占 QPS，不计入日配额；`bids/*` 同时占 QPS 与日配额。
