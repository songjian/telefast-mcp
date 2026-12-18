<p align="center">
  <img src="./assets/telefast-bot-avatar-plane-pulse.png" alt="TeleFast MCP Logo" width="120" />
</p>

# TeleFast MCP Server

> **免本地部署的 Remote Streamable HTTP MCP 服务：让 Claude、Cursor、Codex 或 Pi Agent 直接分析 140 万+ Telegram 公开频道与群组。**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [MCP 接入指南](https://telefast.org/mcp) · [邮箱免费领 Key](https://telefast.org/api-key) · [Telegram Bot 领 Key](https://t.me/telefast_api_bot?start=apikey)

---

## 为什么用 TeleFast MCP？

自己抓取并分析 Telegram 数据需要养号、抗 FloodWait、解析历史帖子并长期维护快照。**TeleFast** 将超过 **140 万个公开 Telegram 频道与群组**封装为无状态 **Remote MCP Server**（Streamable HTTP，支持 `2025-11-25` 协议），内置 **23 个只读分析工具**与 **6 套 AI 分析 Playbook**：

- **零本地安装**：直接连接 `https://api.telefast.org/mcp`，无需配置 Python/Node 运行时或个人 Telegram 账号。
- **直击真实业务场景**：频道投放尽调、假粉/异常暴涨识别、竞品对标、品牌与关键词舆情监测、追踪话题趋势、全球封禁/下架雷达。
- **严格隐私边界**：仅覆盖公开实体，绝不涉及私聊或个人隐私数据（群组活跃发言人统一匿名化为 `sender_alias`）。
- **免费自助档**：每月 **2,000 次请求**、**150 个唯一频道**，免注册密码、无需绑卡。

---

## 30 秒快速开始

### 1. 免费领取 API & MCP Key

两种方式任选其一，额度相同（`2,000 次/月`、`150 唯一频道/月`、`20 次/分钟`）：

- **网页邮箱验证（无需密码）**：https://telefast.org/api-key
- **Telegram Bot 秒领**：https://t.me/telefast_api_bot?start=apikey（私聊发送 `/apikey`）

> 一个 Key（`tfk_...`）同时解锁 **Remote MCP**（`Authorization: Bearer <KEY>`）与 **REST API**（`x-api-key: <KEY>`）。

### 2. 配置客户端

#### Claude Code（一行命令）

```bash
claude mcp add --transport http telefast https://api.telefast.org/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

#### Cursor / Claude Desktop / Codex / Pi Agent（JSON）

```json
{
  "mcpServers": {
    "telefast": {
      "url": "https://api.telefast.org/mcp",
      "headers": {
        "Authorization": "Bearer ${TELEFAST_API_KEY}"
      }
    }
  }
}
```

### 3. 试试直接这样问 AI

- *“用 telefast 的 `channel_due_diligence` 帮我做一份 `@durov` 的广告投放尽调报告，重点看 30 天均阅、触达率 ERR 和广告占比。”*
- *“找 8 个中文科技或 AI 类、订阅在 1 万到 20 万之间、近 7 天涨粉最快的频道，并标出有假粉嫌疑的频道。”*
- *“用 `list_banned_channels` 列出最近 30 天内被封禁或全平台下架的订阅数前 10 的公开频道，按原因分类汇总。”*
- *“先查看 `list_tracked_topics`，再拉取 `OpenAI` 或 `Claude` 近 14 天的讨论趋势简报。”*

---

## 内置 6 套 Playbook 与 23 个工具

- **6 套内置 Prompt Playbook**（`prompts/list` 自动发现）：`channel_due_diligence`、`competitor_benchmark`、`compliance_risk_scan`、`brand_mention_radar`、`ban_policy_radar`、`content_topic_brief`。
- **23 个公开只读工具**：
  - 发现与榜单：`resolve_channel`、`search_channels`、`discover_channels`、`get_rankings`、`list_categories`、`list_countries`
  - 详情、走势与尽调：`channel_due_diligence`、`get_channel_info`、`batch_channel_info`、`get_channel_stats`、`get_channel_history`、`get_channel_similar`
  - 帖子、广告与提及：`search_posts`、`get_post_detail`、`get_channel_posts`、`get_channel_ads`、`get_channel_mentions`
  - 群组、话题与封禁雷达：`get_group_posts`、`get_group_senders`、`list_tracked_topics`、`get_topic_trend`、`list_banned_channels`、`get_usage`

> `initialize`、`notifications/initialized`、`tools/list`、`prompts/list` 支持免 Key 匿名发现，方便 MCP 目录与客户端自动检测能力；`tools/call` 需携带有效 Key。

---

## 相关链接

- 公开频道目录与榜单：https://telefast.org
- MCP 接入指南：https://telefast.org/mcp
- 免费领 Key（邮箱）：https://telefast.org/api-key
- 免费领 Key（Telegram Bot）：https://t.me/telefast_api_bot?start=apikey
- OpenAPI 文档：https://api.telefast.org/docs
- 升级高配额 / 商务支持：https://t.me/telefast_support
