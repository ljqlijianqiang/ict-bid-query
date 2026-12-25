# 调用示例

以下示例省略 `X-Api-Key` 的实际值，运行时应从环境变量 `ICT_API_KEY` 读取。`detail` / `content` / `attachments` / `source` 均按次扣积分，仅在用户明确需要时调用。

## 示例一：查某地区某类招标

用户：「陕西最近有哪些服务器相关的招标公告？」

1. 解析地区（免费）：

```bash
curl -s "https://www.ulilink.com/api/openapi/ai/v1/meta/regions?keyword=陕西" \
  -H "X-Api-Key: $ICT_API_KEY"
```

取返回中 `name=陕西省` 的 `code`（如 `610000`）。

2. 解析行业（免费）：

```bash
curl -s "https://www.ulilink.com/api/openapi/ai/v1/meta/trades?keyword=服务器" \
  -H "X-Api-Key: $ICT_API_KEY"
```

取最贴合的行业 `id`。

3. 检索（1 积分）：

```bash
curl -s -X POST "https://www.ulilink.com/api/openapi/ai/v1/bids/search" \
  -H "X-Api-Key: $ICT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: search-20261209-001" \
  -d '{
    "keyword": "服务器",
    "regionCode": 1,
    "tradeIds": [12345],
    "bidType": "tender",
    "startDate": "2026-08-18",
    "endDate": "2026-11-16",
    "page": 1,
    "pageSize": 20,
    "sort": "publishTime_desc"
  }'
```

返回 `data.total` 与 `data.list`，按「标题 / 发布时间 / 地区 / 采购单位 / 预算（元）/ 中标单位 / 信息梗概 / 站内详情链接」呈现前若干条，并说明总条数。

## 示例二：结果为空

用户：「帮我查西藏的量子计算机招标」

检索返回 `total=0`，`data.hint` 为：

> 未检索到符合条件的标讯。默认仅检索近90天，可传startDate/endDate扩大时间范围；关键词"量子计算机"可减少限定词或更换同义词；可移除regionCode或改用上级地区ID；……

处理：不要原样重复调用。可先去掉 `regionCode` 或把关键词缩短为「量子计算」重试一次；仍为空则如实告知，并引用 hint 说明可调整的方向。

## 示例三：查看标讯详情

用户：「第一条的项目编号、招标单位、中标单位和投标截止时间是什么？」

1. 从检索结果取 `id`。
2. 调详情（1 积分）：

```bash
curl -s -X POST "https://www.ulilink.com/api/openapi/ai/v1/bids/detail" \
  -H "X-Api-Key: $ICT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: detail-20261209-001" \
  -d '{"id":"2c9a8f7e193b4c6d"}'
```

3. 返回只含 17 个字段：

```json
{
  "success": true,
  "code": 200,
  "data": {
    "id": "2c9a8f7e193b4c6d",
    "regionName": "陕西省西安市",
    "title": "某单位服务器采购项目招标公告",
    "bidType": "招标公告",
    "project": "某单位服务器采购项目",
    "openTenderCode": "SXZB-2026-1120",
    "budget": 1200000.00,
    "tradeTag": "信息技术",
    "businessesType": ["算力设施", "人工智能", "大数据"],
    "purchaser": "某单位",
    "purchaserAddr": "陕西省西安市雁塔区……",
    "agency": "某招标代理有限公司",
    "bidWinners": ["某某科技有限公司"],
    "publishTime": "2026-11-20 10:00:00",
    "acqStartTime": "2026-11-20 09:00:00",
    "acqEndTime": "2026-11-27 17:00:00",
    "deliveryEndTime": "2026-12-05 09:30:00"
  }
}
```

4. 按用户问题取字段回答；字段为空时如实说明原文未披露，不要编造。

## 示例四：看公告正文

用户：「把这条公告的正文读给我。」

```bash
curl -s -X POST "https://www.ulilink.com/api/openapi/ai/v1/bids/content" \
  -H "X-Api-Key: $ICT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: content-20261209-001" \
  -d '{"id":"2c9a8f7e193b4c6d"}'
```

2 积分/次。返回 `data.fullText` 为纯文本全文；`code=40402` 表示该公告无正文，直接告知用户，不要重试。

## 示例五：读取公告附件

用户：「这条公告有哪些附件？」

```bash
curl -s -X POST "https://www.ulilink.com/api/openapi/ai/v1/bids/attachments" \
  -H "X-Api-Key: $ICT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: attach-20261209-001" \
  -d '{"id":"2c9a8f7e193b4c6d"}'
```

3 积分/次。`data` 为地址数组：

```json
["https://oss.ulilink.com/ict-file/2026/12/08/1570260263498756188.2130227457093345281.pdf"]
```

附件名称无法获取，只展示地址；`code=40403` 表示无附件。

## 示例六：获取溯源链接

用户：「这条标讯的原文在哪？」

```bash
curl -s -X POST "https://www.ulilink.com/api/openapi/ai/v1/bids/source" \
  -H "X-Api-Key: $ICT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Request-Id: source-20261209-001" \
  -d '{"id":"2c9a8f7e193b4c6d"}'
```

10 积分/次。返回 `sourceUrl`（原文链接）、`siteName`（来源网站）、`detailUrl`（站内详情）；`code=40404` 表示无原文链接，可改用 `detailUrl`。

## 示例七：积分不足

调用返回：

```json
{"success": false, "code": 40201, "message": "积分不足，请先充值积分包", "data": null}
```

处理：不重试。告知用户当前积分余额不足，需要到工作台充值积分包后再继续；本次调用未扣费。

## 示例八：配额超限

检索返回：

```json
{"success": false, "code": 42902, "message": "当日调用额度已用完", "data": null}
```

处理：不重试。告知用户当前 Key 当日额度已用完，次日自动恢复，或联系管理员调整配额。

## 示例九：自检

首次接入或连续报错时：

```bash
curl -s "https://www.ulilink.com/api/openapi/ai/v1/ping" \
  -H "X-Api-Key: $ICT_API_KEY"
```

`data.status=ok` 说明 Key 可用；同时核对 `keyPrefix` 是否是预期的那把 Key。`scopes` 为空数组表示不限接口，正常创建后即为此状态。
