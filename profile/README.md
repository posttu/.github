# Posttu

**Unified Social Media API, 675+ Remote MCP Tools & Workflow Automation across 18+ Platforms.**

[![Website](https://img.shields.io/badge/Website-posttu.com-6D28D9?style=flat-square)](https://posttu.com)
[![Docs](https://img.shields.io/badge/Docs-docs.posttu.com-111827?style=flat-square)](https://docs.posttu.com)
[![MCP Server](https://img.shields.io/badge/MCP-675%2B_Tools-6D28D9?style=flat-square)](https://docs.posttu.com/mcp-server)
[![Integrations](https://img.shields.io/badge/Channels-18%2B_Platforms-111827?style=flat-square)](https://posttu.com/integrations)

Posttu gives developers, creator agencies, and autonomous AI agents a single authenticated REST API (`https://posttu.com/api/v1`) and first-party Streamable HTTP Model Context Protocol server (`https://posttu.com/api/v1/mcp`) to schedule posts, triage unified inboxes, track social listening sentiment, run DAG workflows, and operate connected social & creator channels.

---

## Quick MCP Setup (Claude, Cursor, OpenClaw & Agents)

Connect any remote MCP client directly to `https://posttu.com/api/v1/mcp` using a scoped Developer API Key (**Dashboard → Settings → API Keys**) or OAuth 2.1 with RFC 9728 discovery (`https://posttu.com/.well-known/oauth-protected-resource/api/v1/mcp`):

```json
{
  "mcpServers": {
    "posttu": {
      "type": "http",
      "url": "https://posttu.com/api/v1/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_POSTTU_API_KEY"
      }
    }
  }
}
```

- **MCP Server Card**: `https://posttu.com/.well-known/mcp/server-card.json`
- **Agent Skill Manifest**: `https://posttu.com/skill.md`
- **Docs LLM Index**: `https://docs.posttu.com/llms.txt`

---

## Supported Platforms (18+ Channels)

| Category | Platforms | Capabilities |
| :--- | :--- | :--- |
| **Mainstream Social** | [X (Twitter)](https://posttu.com/channels/x), [LinkedIn](https://posttu.com/channels/linkedin), [Instagram](https://posttu.com/channels/instagram), [TikTok](https://posttu.com/channels/tiktok), [YouTube](https://posttu.com/channels/youtube), [Threads](https://posttu.com/channels/threads), [Bluesky](https://posttu.com/channels/bluesky), [Facebook](https://posttu.com/channels/facebook) | Multi-channel scheduling, threads, Reels/Shorts, PDF carousels, unified inbox, analytics & comments |
| **Communities & Discovery** | [Reddit](https://posttu.com/channels/reddit), [Pinterest](https://posttu.com/channels/pinterest), [Snapchat](https://posttu.com/channels/snapchat), [Mastodon](https://posttu.com/channels/mastodon), [Google Business Profile](https://posttu.com/channels/google-business), RedGIFs | Flair-verified posts, boards, Stories/Spotlight, ActivityPub statuses, local updates & reviews |
| **Creator Monetization** | [OnlyFans](https://posttu.com/channels/onlyfans), [Fansly](https://posttu.com/channels/fansly), [Fanvue](https://posttu.com/channels/fanvue) | Mass DM broadcasts, 1-on-1 fan chat, paywalled PPV vaults, subscriber tiers, earnings & real-time Svix webhooks |
| **Workflow & Messaging** | Slack, Telegram, Discord, Messenger | Event-driven alerts, approval notifications, and multi-step DAG workflow automations |

---

## Public Repositories

| Repository | Description |
| :--- | :--- |
| **[posttu/posttu-sdk](https://github.com/posttu/posttu-sdk)** | Zero-dependency TypeScript SDK (`@posttu/sdk`) covering all 683 `/api/v1/*` operations across 673 paths and Svix Web Crypto webhook verification. |
| **[posttu/posttu-cli](https://github.com/posttu/posttu-cli)** | Non-interactive, JSON-first CLI (`@posttu/cli`) for multi-channel scheduling, OnlyFans/Fansly/Fanvue, inbox, listening, scrapers, MCP setup & webhooks. |
| **[posttu/posttu-mcp-examples](https://github.com/posttu/posttu-mcp-examples)** | Ready-to-paste MCP client configs (Claude Desktop, Claude Code, Cursor, Zed, Windsurf) and TypeScript/Python REST + MCP starter scripts. |
| **[posttu/openclaw-posttu-skills](https://github.com/posttu/openclaw-posttu-skills)** | First-party modular OpenClaw & ClawHub skills (`posttu`, `posttu-platform`, `posttu-scraper`) covering 679 MCP tools and REST endpoints. |

---

## Resources

- **Website**: [posttu.com](https://posttu.com)
- **Developer Docs**: [docs.posttu.com](https://docs.posttu.com)
- **MCP Server Guide**: [docs.posttu.com/mcp-server](https://docs.posttu.com/mcp-server)
- **Integrations Directory**: [posttu.com/integrations](https://posttu.com/integrations)
- **X (Twitter)**: [@posttuapp](https://x.com/posttu_)
