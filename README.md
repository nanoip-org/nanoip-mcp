# NanoIP Platform MCP Server (Official Remote Control Plane)

[![Official MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-6366f1)](https://www.nanoip.net/tools/mcp)
[![OAuth 2.1](https://img.shields.io/badge/Auth-OAuth%202.1%20PKCE%20%2B%20PAT-10b981)](https://mcp.nanoip.net/.well-known/oauth-protected-resource)
[![Tools](https://img.shields.io/badge/Tools-14%20Production%20Tools-0ea5e9)](https://www.nanoip.net/tools/mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-nanoip-org-nanoip-mcp-380dbe26/badge.svg)](https://www.tensorblock.co/mcp/servers/github-nanoip-org-nanoip-mcp-380dbe26)


Official hosted **Remote Streamable HTTP MCP server** for [NanoIP](https://www.nanoip.net) — connect **ChatGPT, Claude, Claude Code, OpenAI Codex, Cursor, Antigravity, and VS Code** to inspect balances and proxy fleets, estimate prices with coupons, extract dynamic residential/mobile routes by carrier ASN (such as US AT&T `AS7018`), export static ISP proxies, and execute guarded two-step purchases or renewals under a shared 24-hour AI wallet cap.

- **Canonical Remote MCP Endpoint**: `https://mcp.nanoip.net/mcp`
- **OAuth 2.1 Protected Resource Metadata (RFC 9728)**: `https://mcp.nanoip.net/.well-known/oauth-protected-resource`
- **OAuth 2.1 Authorization Server Metadata (RFC 8414)**: `https://mcp.nanoip.net/.well-known/oauth-authorization-server`
- **Interactive Documentation & Setup Generator**: [https://www.nanoip.net/tools/mcp](https://www.nanoip.net/tools/mcp)
- **AI Access & Key Management Console**: [https://app.nanoip.net/dashboard/ai-access](https://app.nanoip.net/dashboard/ai-access)
- **Companion Local Data-Plane MCP (Open Source MIT)**: [`@nanoip/residential-mcp`](https://github.com/nanoip-org/nanoip-residential-mcp)

---

## Quickstart (60 Seconds)

### Method 1: Browser OAuth 2.1 (Recommended for Interactive Clients)

No API key or password in chat required. Supports RFC 9728 discovery, RFC 7591 Dynamic Client Registration (DCR), PKCE `S256`, and **30-day sliding access tokens with 90-day multi-session-safe refresh tokens** (parallel CLI/IDE windows never kick each other out).

#### Claude Code CLI
```bash
claude mcp add --transport http nanoip https://mcp.nanoip.net/mcp
# Then run /mcp in Claude Code to complete browser sign-in
```

#### OpenAI Codex CLI
```bash
codex mcp add nanoip --url https://mcp.nanoip.net/mcp
codex mcp login nanoip
```

#### Cursor (`.cursor/mcp.json`) / Antigravity (`~/.gemini/config/mcp_config.json`)
```json
{
  "mcpServers": {
    "nanoip": {
      "url": "https://mcp.nanoip.net/mcp"
    }
  }
}
```

#### ChatGPT & Claude Web
Add a custom MCP connector with URL `https://mcp.nanoip.net/mcp`, sign in on `app.nanoip.net`, and choose the exact scopes to grant.

---

### Method 2: Scoped Personal API Keys (`np_pat_`) for Headless Scripts

Generate up to 20 scoped Personal API Keys in [Dashboard → AI Tools](https://app.nanoip.net/dashboard/ai-access) and send Streamable HTTP JSON-RPC requests with `Authorization: Bearer np_pat_YOUR_API_KEY`:

```bash
curl -sS -X POST https://mcp.nanoip.net/mcp \
  -H "Authorization: Bearer np_pat_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_account_overview","arguments":{}}}'
```

---

## All 14 Production Tools

| Group | Tools | Required Scope | Safety |
| --- | --- | --- | --- |
| **Catalog & Pricing (3)** | `get_product_guide`, `browse_catalog`, `estimate_price` | `account:read` | Read-only |
| **Account & Billing (4)** | `get_account_overview`, `list_proxies`, `list_dynamic_accounts`, `list_orders_and_bills` | `account:read` | Read-only |
| **Static ISP Ops (1)** | `manage_static_proxy` (batch export up to 500/page, notes, auto-renew; deletion disabled) | `proxy:manage` | Controlled write |
| **Dynamic Extraction (1)** | `extract_or_manage_dynamic` (main-account extract, country-level carrier ASN targeting, sticky 60–7200s, `list_locations`, `list_asns`) | `proxy:manage` | Controlled write (`request_id` idempotent) |
| **Two-Step Commerce (5)** | `prepare_static_purchase`, `prepare_dynamic_purchase`, `prepare_static_renewal`, `confirm_order_or_renewal`, `create_topup` | `topup:create` / `wallet:pay` | Mandatory two-step + 24h cap / hosted checkout |

**Built-in MCP Resources (3)**: `nanoip://guide/products`, `nanoip://guide/proxy-setup`, `nanoip://agreements/current`  
**Built-in MCP Prompts (2)**: `choose_proxy_plan`, `renew_expiring_proxies`

---

## Financial & Security Guardrails

1. **Zero passwords or payment cards in chat** — OAuth happens on `app.nanoip.net` and Card/Alipay payments always happen on NanoIP's hosted checkout page.
2. **Least-privilege scopes** — `wallet:pay` is **off by default** and requires explicit Purchase Agreement consent.
3. **Rolling 24-hour AI wallet cap** — Shared across all OAuth apps and PATs (`$100.00` default, configurable `$1–$10,000` in Console). Over-limit orders gracefully become 2-hour hosted checkout payment links.
4. **Static renewal protection** — `prepare_static_purchase` warns when existing static IPs already exist in the same region; static proxy deletion is permanently disabled in MCP.
5. **Instant global revocation** — Disconnecting an app, deleting a PAT, or toggling `wallet:pay` off in Console takes effect on the very next request across all concurrent sessions.

---

## Control Plane vs. Data Plane (Dual-MCP Architecture)

- **NanoIP Platform MCP (`https://mcp.nanoip.net/mcp`)** — Remote Control Plane for account inspection, billing, two-step purchases/renewals, static ISP export, and dynamic route extraction.
- **[`@nanoip/residential-mcp`](https://github.com/nanoip-org/nanoip-residential-mcp)** — Open-source MIT local stdio Data Plane for SOCKS5H/HTTP Markdown web fetching, multi-geo comparison, geo search, and live RIPEstat BGP exit verification at `$0` Scraping-API markup.

## Links

- Documentation & Interactive Quickstart: [https://www.nanoip.net/tools/mcp](https://www.nanoip.net/tools/mcp)
- Machine-readable Markdown Docs: [https://www.nanoip.net/tools/mcp.md](https://www.nanoip.net/tools/mcp.md)
- Launch Guide: [https://www.nanoip.net/blog/nanoip-platform-mcp-server](https://www.nanoip.net/blog/nanoip-platform-mcp-server)
- Residential ASN Directory (1,390 ASNs across 33 countries): [https://www.nanoip.net/tools/residential-asn-directory](https://www.nanoip.net/tools/residential-asn-directory)
