# MuseRush MCP Server

> Official public metadata, connection configs, and client guides for the **MuseRush** hosted remote MCP server (`https://www.muserush.net/mcp`).
>
> **Note on repository scope**: This repository intentionally contains **only** MCP metadata, schemas, and client setup guides (MIT licensed). The MuseRush backend database and hosted runtime remain closed-source; delayed public dataset snapshots are published separately under CC BY 4.0 at [`diatomfoundry/muserush-open-data`](https://github.com/diatomfoundry/muserush-open-data).

<!-- Uncomment after Glama Connector listing is live:
[![MuseRush MCP connector](https://glama.ai/mcp/connectors/net.muserush/muserush/badges/score.svg)](https://glama.ai/mcp/connectors/net.muserush/muserush)
-->

---

## What MuseRush Provides

**MuseRush** ([`www.muserush.net`](https://www.muserush.net/)) is a source-verified multilingual knowledge base and **read-only hosted MCP server** (**21 tools**, **Streamable HTTP**) built for filmmakers, designers, musicians, writers, game creators, and AI-assisted artists.

Every contest AI-use rule, entry fee, deadline, and AI tool commercial-rights clause cites a **primary official source link** and an explicit **`rules_verified_at`** date. Unknown or conditional policies are never silently coerced into "AI allowed."

- **Zero Server-Side AI Guarantee**: MuseRush runs **no LLM inference on its servers**. Tools such as `mock_jury` return structured judging rubrics and persona scaffolds executed by **your own AI assistant**, so your creative drafts never leave your assistant.
- **Read-Only by Design**: All 21 tools are read-only (`mcp:read`). No destructive actions or third-party account mutations.

---

## Key Endpoints & Machine Discovery

| Surface | URL |
| --- | --- |
| **Remote MCP Endpoint (Streamable HTTP)** | `https://www.muserush.net/mcp` |
| **MCP Connect Guide & Docs** | `https://www.muserush.net/agent/` |
| **Static MCP Server Card** | `https://www.muserush.net/.well-known/mcp/server-card.json` |
| **OAuth 2.1 Protected Resource (RFC 9728)** | `https://www.muserush.net/.well-known/oauth-protected-resource/mcp` |
| **OAuth 2.1 Authorization Server (RFC 8414)** | `https://www.muserush.net/.well-known/oauth-authorization-server` |
| **LLM Discovery (`llms.txt` / `llms-full.txt`)** | [`llms.txt`](https://www.muserush.net/llms.txt) · [`llms-full.txt`](https://www.muserush.net/llms-full.txt) |
| **Public Feeds & Sitemap** | [`sitemap.xml`](https://www.muserush.net/sitemap.xml) · [`feeds/all.rss`](https://www.muserush.net/feeds/all.rss) · [`calendar.ics`](https://www.muserush.net/calendar.ics) |
| **Open Data Snapshots (CC BY 4.0)** | [`github.com/diatomfoundry/muserush-open-data`](https://github.com/diatomfoundry/muserush-open-data) |
| **API Style Note** | MuseRush exposes a native **MCP Streamable HTTP** interface and static JSON discovery card (no public OpenAPI/Swagger REST spec is published). |

### 6-Language Public Web Navigation (100% Free, No Account Required)

| Language | Home | Contests | AI Tools & Rights | Daily Radar | Connect Agent | Pricing |
| --- | --- | --- | --- | --- | --- | --- |
| **English (`en`)** | [`/`](https://www.muserush.net/) | [`/contests/`](https://www.muserush.net/contests/) | [`/tools/`](https://www.muserush.net/tools/) | [`/daily/`](https://www.muserush.net/daily/) | [`/agent/`](https://www.muserush.net/agent/) | [`/pricing/`](https://www.muserush.net/pricing/) |
| **简体中文 (`zh-CN`)** | [`/zh/`](https://www.muserush.net/zh/) | [`/zh/contests/`](https://www.muserush.net/zh/contests/) | [`/zh/tools/`](https://www.muserush.net/zh/tools/) | [`/zh/daily/`](https://www.muserush.net/zh/daily/) | [`/zh/agent/`](https://www.muserush.net/zh/agent/) | [`/zh/pricing/`](https://www.muserush.net/zh/pricing/) |
| **Français (`fr`)** | [`/fr/`](https://www.muserush.net/fr/) | [`/fr/contests/`](https://www.muserush.net/fr/contests/) | [`/fr/tools/`](https://www.muserush.net/fr/tools/) | [`/fr/daily/`](https://www.muserush.net/fr/daily/) | [`/fr/agent/`](https://www.muserush.net/fr/agent/) | [`/fr/pricing/`](https://www.muserush.net/fr/pricing/) |
| **Español (`es`)** | [`/es/`](https://www.muserush.net/es/) | [`/es/contests/`](https://www.muserush.net/es/contests/) | [`/es/tools/`](https://www.muserush.net/es/tools/) | [`/es/daily/`](https://www.muserush.net/es/daily/) | [`/es/agent/`](https://www.muserush.net/es/agent/) | [`/es/pricing/`](https://www.muserush.net/es/pricing/) |
| **Русский (`ru`)** | [`/ru/`](https://www.muserush.net/ru/) | [`/ru/contests/`](https://www.muserush.net/ru/contests/) | [`/ru/tools/`](https://www.muserush.net/ru/tools/) | [`/ru/daily/`](https://www.muserush.net/ru/daily/) | [`/ru/agent/`](https://www.muserush.net/ru/agent/) | [`/ru/pricing/`](https://www.muserush.net/ru/pricing/) |
| **العربية (`ar`, RTL)** | [`/ar/`](https://www.muserush.net/ar/) | [`/ar/contests/`](https://www.muserush.net/ar/contests/) | [`/ar/tools/`](https://www.muserush.net/ar/tools/) | [`/ar/daily/`](https://www.muserush.net/ar/daily/) | [`/ar/agent/`](https://www.muserush.net/ar/agent/) | [`/ar/pricing/`](https://www.muserush.net/ar/pricing/) |

---

## Quick Connect (Zero Local Install)

MuseRush runs remotely over **Streamable HTTP** — no local Node.js, Python, or Docker runtime is required.

### Authentication

An account is required for hosted MCP calls (Free plan: **$0/mo**, no credit card, **60 calls/month**). Choose either method:

1. **OAuth 2.1 + PKCE (`S256`)** — recommended for clients supporting MCP OAuth auto-discovery (`scope: mcp:read`, Dynamic Client Registration at `/.well-known/oauth-authorization-server`).
2. **Bearer API Key** — sign in at [`https://www.muserush.net/account/`](https://www.muserush.net/account/), create a key, and pass `Authorization: Bearer <YOUR_API_KEY>`.

---

### Claude.ai / Claude Desktop

- **Claude.ai (Web & Desktop Remote Connectors)**:
  1. Open **Settings → Connectors → Add custom connector**.
  2. Name: `MuseRush` · URL: `https://www.muserush.net/mcp`.
  3. Complete the one-click OAuth 2.1 sign-in prompt.
- **Claude Desktop (`claude_desktop_config.json`) via `mcp-remote` bridge** (for versions without native remote URL config):
  ```json
  {
    "mcpServers": {
      "muserush": {
        "command": "npx",
        "args": [
          "-y",
          "mcp-remote",
          "https://www.muserush.net/mcp",
          "--header",
          "Authorization: Bearer ${MUSERUSH_API_KEY}"
        ],
        "env": {
          "MUSERUSH_API_KEY": "YOUR_MUSERUSH_API_KEY"
        }
      }
    }
  }
  ```

### Claude Code CLI

```bash
claude mcp add --transport http muserush https://www.muserush.net/mcp
```

### Cursor

- **One-Click Install Deep-Link**:
  [`cursor://anysphere.cursor-deeplink/mcp/install?name=muserush&config=eyJ1cmwiOiJodHRwczovL3d3dy5tdXNlcnVzaC5uZXQvbWNwIn0%3D`](cursor://anysphere.cursor-deeplink/mcp/install?name=muserush&config=eyJ1cmwiOiJodHRwczovL3d3dy5tdXNlcnVzaC5uZXQvbWNwIn0%3D)
- **Manual `.cursor/mcp.json` (or `~/.cursor/mcp.json`)**:
  ```json
  {
    "mcpServers": {
      "muserush": {
        "url": "https://www.muserush.net/mcp"
      }
    }
  }
  ```
  *(If using a Bearer API key instead of OAuth, add `"headers": { "Authorization": "Bearer YOUR_MUSERUSH_API_KEY" }`.)*

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "muserush": {
      "serverUrl": "https://www.muserush.net/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MUSERUSH_API_KEY"
      }
    }
  }
}
```

### Antigravity (AGY)

Add to your Antigravity MCP config (`mcp_config.json`):

```json
{
  "mcpServers": {
    "muserush": {
      "serverUrl": "https://www.muserush.net/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_MUSERUSH_API_KEY"
      }
    }
  }
}
```

### Cline / VS Code / Other Streamable HTTP Clients

See [`llms-install.md`](./llms-install.md) for agent-readable setup instructions and [`.mcp.json`](./.mcp.json) for standard client auto-discovery.

### Verify Your Connection (Zero Quota Used)

Call the zero-quota `muserush_playbook` tool with:

```json
{ "topic": "overview" }
```

---

## 21 Read-Only MCP Tools

### Contests & Entry Eligibility (5)
| Tool | Description |
| --- | --- |
| `search_opportunities` | Search global creative contests & festivals with AI-use policy, fee, prize, deadline, and official link. |
| `get_deadlines` | List upcoming enterable contest deadlines within N days (default 30), soonest first, with rules freshness. |
| `check_ai_policy` | Inspect one contest's AI-use policy (`allowed`/`required`/`partial`/`unknown`), summary, `rules_verified_at`, and source URL. |
| `entry_check` | Pre-check whether a specific work + tool/plan stack + region complies with one contest's verified rules. |
| `get_winners` | Look up recorded past winners for one contest by `opportunity_id`. |

### AI Tool Pricing, Commercial Rights & Ecosystem (6)
| Tool | Description |
| --- | --- |
| `compare_tool_pricing` | Compare AI creative tool plans, pricing, commercial rights, watermarks, and output ownership. |
| `get_deals` | List active time-limited promotions, free credits, and creator deals (separated from evergreen free tiers). |
| `get_agent_tools` | Discover creative agent connectors (MCP servers, skills, CLIs) with verdict and setup details. |
| `get_addons` | Find AI creative add-ons and plugins with license and commercial status. |
| `get_assets` | Look up verified asset sources and item-level commercial usage rules. |
| `get_channels` | Check publishing platforms and their AI-generated content labeling/disclosure rules. |

### Daily Signals, Workflows & Knowledge Graph (8)
| Tool | Description |
| --- | --- |
| `get_daily_picks` | Daily Radar (`每日雷达`): dated inspiration picks + catalog updates. |
| `search_signals` | Search the published inspiration signal archive by query, tool, domain, or date. |
| `get_workflows` | Inspect production workflows behind winning works (filter by id, form, tool, or contest). |
| `get_agent_usecases` | Browse documented creator agent workflows and tool combinations. |
| `get_trends` | Retrieve dated creator trend cards with `as_of` metadata. |
| `get_sources` | Inspect curated creator signal sources by platform, tier, or field. |
| `get_related` | Traverse cross-linked contests, tools, workflows, winners, and deals for a record. |
| `get_route` | Recommend a structured learning/creation route by medium and experience level. |

### Pre-Submission Mock Review & Zero-Quota Guide (2)
| Tool | Description |
| --- | --- |
| `mock_jury` | Build a structured judging criteria & persona scaffold for your own AI assistant to run a mock review (zero server-side LLM inference). |
| `muserush_playbook` | Zero-quota workflow guide (`overview`, `multi_submit_schedule`, `rights_and_plan_audit`, `iterative_cut_doctor`). |

---

## Pricing (Transparent, Tax Included)

- **Public Web**: 100% free across 6 languages — no account required.
- **Free MCP Plan (`$0/mo`, no credit card)**: **60 MCP calls/month** (resets monthly on your signup date), up to 10 results/call, latest Daily Radar edition, all 12 general-format Mock Jury panels, and zero-quota `muserush_playbook`.
- **Pro Plan (`$9.90/mo` auto-renew or `$99/yr` annual, tax included)**: **3,000 MCP calls/month**, up to 25 results/call, full Daily Radar archive (50+ editions), contest-specific Mock Jury panels, My Works, and public creator profiles.

Full plan details: [`https://www.muserush.net/pricing/`](https://www.muserush.net/pricing/)

---

## Policies & Support

- **Support**: `support@muserush.net`
- **X / Twitter**: [`@muserush_net`](https://x.com/muserush_net)
- **Policies**: [Privacy](https://www.muserush.net/privacy/) · [Terms](https://www.muserush.net/terms/) · [Data & License](https://www.muserush.net/license/) · [Refunds](https://www.muserush.net/refund/)
- **Shell Repository License**: [MIT](./LICENSE)
