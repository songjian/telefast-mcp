<p align="center">
  <img src="./assets/telefast-bot-avatar-plane-pulse.png" alt="TeleFast MCP Logo" width="120" />
</p>

# TeleFast MCP Server

> **Remote Streamable HTTP MCP server for structured analytics across 1.4M+ public Telegram channels and groups — zero local install, zero Telegram accounts to maintain.**

[English](./README.md) · [简体中文](./README.zh-CN.md) · [MCP Guide](https://telefast.org/mcp?lang=en) · [Claim Free API Key](https://telefast.org/api-key?lang=en) · [Telegram Bot](https://t.me/telefast_api_bot?start=apikey)

---

## Why TeleFast MCP?

Analyzing Telegram at scale normally requires managing MTProto sessions, dodging FloodWaits, parsing raw posts, and maintaining historical snapshots. **TeleFast** exposes a hosted, stateless **Remote MCP Server** (`Streamable HTTP`, protocol `2025-11-25`) backed by **1.4M+ public Telegram channels and groups**, **23 read-only analytics tools**, and **6 built-in workflow playbooks**:

- **Zero local runtime** — connect directly to `https://api.telefast.org/mcp` from Claude Code, Cursor, Claude Desktop, Codex, or Pi Agent.
- **Built for real workflows** — sponsorship due diligence, fake-subscriber screening, competitor benchmarking, brand mention monitoring, topic trends, and global ban/censorship radars.
- **Privacy-first boundaries** — public channels/groups only; no private chats or personal user identities (group senders are strictly anonymized as `sender_alias`).
- **Free self-serve tier** — **2,000 requests/month** and **150 unique channels/month**, no credit card or password required.

---

## Quick Start (30 seconds)

### 1. Get a Free API & MCP Key

Pick whichever is faster for you (both share the same free tier: `2,000 req/mo`, `150 unique channels/mo`, `20 req/min`):

- **By Email (no password):** https://telefast.org/api-key?lang=en
- **By Telegram Bot:** https://t.me/telefast_api_bot?start=apikey (DM `/apikey`)

> One key (`tfk_...`) works for both the **Remote MCP Server** (`Authorization: Bearer <KEY>`) and the **REST API** (`x-api-key: <KEY>`).

### 2. Connect Your MCP Client

#### Claude Code (one-liner)

```bash
claude mcp add --transport http telefast https://api.telefast.org/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

#### Cursor / Claude Desktop / Codex / Pi Agent (JSON)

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

### 3. Try Asking Your AI

- *"Run TeleFast `channel_due_diligence` on `@durov` and summarize subscriber growth, 30-day views, ERR, ad density, and whether it accepts ads."*
- *"Find 8 English or Chinese AI/tech Telegram channels with 10K–200K subscribers growing fastest in the last 7 days, and flag any fake-subscriber risk."*
- *"Use `list_banned_channels` to list the top 10 largest public channels banned or restricted globally in the last 30 days, grouped by reason."*
- *"Check `list_tracked_topics` and pull a 14-day trend brief for `OpenAI` or `Claude`."*

---

## Real Output Examples

### Example 1: One-Call Sponsorship Due Diligence (`channel_due_diligence`)

Asking an agent to audit `@durov` returns a structured audit card in one tool call:

| Metric | Value |
| :--- | :--- |
| Subscribers | **9,690,229** (`-60,904` 7d / `-345,124` 30d) |
| 30-day avg views | **2,290,000** |
| Reach rate (ERR) | **23.63%** (`avg_post_views / member_count * 100`) |
| Organic interaction ER | **3.64%** (`(reactions + comments + forwards) / views * 100`) |
| Accepts commercial ads | `false` (flags single auto-detected post as self-mention of Fragment rather than paid sponsorship) |
| Compliance & fake-sub risk | Verified, zero restrictions, `fake_sub_risk: exempt` |

### Example 2: Niche Discovery + Fake-Subscriber Filtering (`discover_channels` + `get_channel_stats`)

Querying Chinese AI/tech channels (`10K–200K` subscribers) automatically surfaces healthy mid-tier channels (e.g. `A+` ads index `86–91`, `20%–49%` ERR) while flagging anomalous spikes (`fake_sub_risk: suspicious` due to unexplained `+124.5%` 30d surge and isolated mention graph).

### Example 3: Global Ban & Platform Enforcement Radar (`list_banned_channels`)

Querying `status="banned"` over a 30-day window returns globally restricted/banned public channels sorted by subscriber size (e.g. state media and regional legal blocks totaling `3.1M+` subscribers in the top 10), complete with `restriction_reasons` and `status_changed_at`.

---

## Built-in Prompt Playbooks (6)

Exposed automatically via MCP `prompts/list`:

| Playbook | Purpose |
| :--- | :--- |
| `channel_due_diligence` | One-call sponsorship & valuation audit card |
| `competitor_benchmark` | Peer & KOL benchmarking by language, category, and size band |
| `compliance_risk_scan` | Scam/fake, restriction, and connected-matrix risk scan |
| `brand_mention_radar` | Brand or handle mention volume and representative citing posts |
| `ban_policy_radar` | Platform ban & enforcement research by date, reason code, and language |
| `content_topic_brief` | Viral content & editorial topic briefing combining trends and scoped search |

---

## Available Tools (23 Public Read-Only Tools)

| Category | Tools |
| :--- | :--- |
| **Discovery & Rankings** | `resolve_channel`, `search_channels`, `discover_channels`, `get_rankings`, `list_categories`, `list_countries` |
| **Profiles, Trends & Audit** | `channel_due_diligence`, `get_channel_info`, `batch_channel_info`, `get_channel_stats`, `get_channel_history`, `get_channel_similar` |
| **Posts, Ads & Mentions** | `search_posts`, `get_post_detail`, `get_channel_posts`, `get_channel_ads`, `get_channel_mentions` |
| **Groups, Topics & Ban Radar** | `get_group_posts`, `get_group_senders`, `list_tracked_topics`, `get_topic_trend`, `list_banned_channels`, `get_usage` |

> Anonymous metadata discovery (`initialize`, `notifications/initialized`, `tools/list`, `prompts/list`) works without an API key for MCP registries and client inspectors. `tools/call` requires a valid Bearer / `x-api-key` credential.

---

## Free Tier, Data Boundaries & Privacy

- **Free Tier**: `2,000` requests/month, `150` unique channels/month, `20` req/min. Need higher quotas, on-demand channel tracking (`request_channel_tracking`), or priority group activity tracking? Reach out on Telegram: https://t.me/telefast_support.
- **Public Entities Only**: Covers public Telegram channels, groups, and bots with public usernames. No private chats or personal user profiles.
- **Anonymized Group Senders**: `get_group_senders` returns only salted aliases (`user_<12-hex>`) — never real Telegram user IDs, names, or personal `@usernames`.
- **Sync-Based Freshness**: Metrics reflect periodic sync snapshots (`last_info_synced_at`), not sub-second real-time streams.

---

## Links

- Public Directory & Rankings: https://telefast.org/?lang=en
- Remote MCP Quickstart: https://telefast.org/mcp?lang=en
- Free API & MCP Key (Email): https://telefast.org/api-key?lang=en
- Free API & MCP Key (Telegram Bot): https://t.me/telefast_api_bot?start=apikey
- OpenAPI / Swagger Docs: https://api.telefast.org/docs
- Support & Custom Quotas: https://t.me/telefast_support
