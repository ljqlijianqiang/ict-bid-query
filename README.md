# 标讯助手-ICT标局 / Bid Notice Search

Agent Skill for AI assistants (Kimi / Claude / Qwen Code / Codex 等)，基于 ICT 标局标讯开放接口，检索与查看全国各行业的招标、中标、更正、采购意向公告。

An [Agent Skill](https://agentskills.io) (SKILL.md open standard) that searches nationwide tender and award notices — filter by region, industry, keyword, date and budget, and view structured details, full text, attachments and original sources.

> 兼容 Agent Skills 开放标准，一次安装，多平台可用。  
> Compatible with the Agent Skills open standard — install once, use across platforms.

## 功能 / Features

- 🔍 **标讯检索**：按地区、行业、关键词、时间、金额多维度筛选招标/中标/更正/采购意向公告
- 📋 **结构化详情**：17 个字段（区域、项目名称、编号、金额、招标单位、中标单位、关键时间等）
- 📄 **公告正文 / 附件 / 原文链接**：按需获取，避免无谓扣费
- 🌐 **中英双语**：SKILL.md 内含中英文示例问法

## 前置条件 / Prerequisites

使用本技能需要一枚 ICT 标局 API Key（形如 `ict_xxxxxxxx`）：

- 登录 [ICT 标讯工作台](https://www.ulilink.com)，进入「AI 开放平台 → API Key 管理」创建
- Key 明文仅在创建/轮换时展示一次，遗失请轮换，勿重复创建
- 调用收费接口需账户有积分余额（余额不足返回 `40201`，可在工作台充值积分包）
- 建议将 Key 设置为环境变量 `ICT_API_KEY`；技能不会在回复中回显完整 Key

A valid API Key and point balance are required. Create your key in the Workbench → "AI Open Platform → API Key Management", or set it via the `ICT_API_KEY` environment variable.

## 计费 / Pricing

| 接口 / API                                              | 积分 / Points |
| ----------------------------------------------------- | ----------- |
| `POST /openapi/ai/v1/bids/search` 标讯检索                | 1           |
| `POST /openapi/ai/v1/bids/detail` 标讯详情                | 1           |
| `POST /openapi/ai/v1/bids/content` 公告正文               | 2           |
| `POST /openapi/ai/v1/bids/attachments` 公告附件           | 3           |
| `POST /openapi/ai/v1/bids/source` 溯源链接                | 10          |
| `GET /openapi/ai/v1/meta/*`、`GET /openapi/ai/v1/ping` | 免费 / Free   |

调用前预扣积分，失败自动全额退回；同一 `X-Request-Id` 10 分钟内重试回放首次结果不重复扣费。

Points are pre-deducted before each call and fully refunded on failure. Retries with the same `X-Request-Id` within 10 minutes replay the first result without extra charge.

## 安装 / Installation

### Kimi

**网页版 / App（粘贴 URL 安装）**：在 Kimi 对话或技能面板中，分享本仓库 URL（`https://github.com/ljqlijianqiang/ict-bid-query`），Kimi 会识别 SKILL.md 并完成安装；安装后在聊天框输入 `/` 选择技能即可调用。

**Kimi Work 桌面端（上传本地文件）**：下载本仓库 zip（Code → Download ZIP，或 `git clone` 后打包），在技能面板选择「上传本地技能文件」，上传 zip 或 SKILL.md。

**Kimi Code CLI**：

```bash
git clone https://github.com/ljqlijianqiang/ict-bid-query.git
mkdir -p ~/.kimi-code/skills
cp -r ict-bid-query ~/.kimi-code/skills/
# 使用：/skill:ict-bid-query 陕西最近的服务器采购招标
```

### Claude

**claude.ai（网页版）**：Settings → Capabilities 开启 Skills 后，将本仓库打包为 zip（确保 zip 内含 SKILL.md）上传。

**Claude Code / Claude Desktop**：

```bash
git clone https://github.com/ljqlijianqiang/ict-bid-query.git
mkdir -p ~/.claude/skills
cp -r ict-bid-query ~/.claude/skills/
```

安装后直接提问即可触发，例如："陕西最近有哪些服务器采购招标？"

### Qwen Code（千问）

```bash
git clone https://github.com/ljqlijianqiang/ict-bid-query.git
mkdir -p ~/.qwen/skills
cp -r ict-bid-query ~/.qwen/skills/
```

个人级安装对所有项目生效；也可放入项目目录 `.qwen/skills/` 随 git 与团队共享。输入 `/` 可在补全列表中看到技能，`/skills` 打开技能面板。

### 其他兼容平台

Codex CLI、Cursor、Gemini CLI 等支持 Agent Skills 开放标准的工具，将本目录拷贝到对应 skills 目录即可。更多技能目录见 [SkillsMP](https://skillsmp.com) / [TokRepo](https://tokrepo.com) / [LobeHub Skills](https://lobehub.com/skills)。

## 使用示例 / Example Prompts

中文：

- 「近一个月陕西省500万元以上的信息化招标项目有哪些？」
- 「帮我查中国移动近一个月的中标公告」
- 「查一下『陕西省政务云』相关标讯的详情和原文链接」

English:

- "What IT tender projects in Shaanxi have a budget of over 5 million yuan in the past month?"
- "Help me find China Mobile's award notices from the past month."
- "Find the details and original source link for tender notices related to Shaanxi Government Cloud."

## 文档结构 / Repository Layout

```text
ict-bid-query/
├── SKILL.md                  # 技能主文件（必需）
├── references/
│   ├── api.md                # 接口、参数、返回字段与计费说明
│   ├── error-codes.md        # 错误码与处理方式
│   ├── examples.md           # 典型问句的调用示例
│   └── PRIVACY.md            # 采集范围、审计记录与保留策略
└── README.md
```

## 常见错误 / Common Errors

| 错误码                 | 含义 / Meaning                                       |
| ------------------- | -------------------------------------------------- |
| `40101/40102/40103` | Key 无效 / 停用 / 过期（Invalid / disabled / expired key） |
| `40201`             | 积分余额不足（Insufficient points）                        |
| `40402/40403/40404` | 无正文 / 无附件 / 无原文链接                                  |
| `42901-42904`       | QPS / 日配额 / 并发超限 / 溯源月度 30 次用完                     |

完整错误处理见 [references/error-codes.md](references/error-codes.md)。

## 隐私与审计 / Privacy & Audit

调用审计记录（Key 前缀、接口、耗时、返回条数等）详见 [references/PRIVACY.md](references/PRIVACY.md)。API Key 属敏感凭据，技能不会将其写入文件或完整回显。

## 许可 / License

技能文档部分以 Apache 2.0 发布；标讯数据版权归 ICT 标局所有，使用受服务条款约束。  
Skill documents are released under Apache 2.0; tender data is provided by ICT标局 (ulilink.com) and subject to the Terms of Service.

# ict-bid-query
