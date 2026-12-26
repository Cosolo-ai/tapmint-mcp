# TapMint MCP Server (`ai.tapmint/tapmint`)

Remote MCP server for **TapMint** — preview and order custom lit counter totems, track local Google Maps rank, run digital loyalty cards, manage physical counter pieces, and inspect review insights from your AI assistant.

- **Endpoint:** `https://tapmint.ai/mcp` (Streamable HTTP · WorkOS OAuth 2.1 PKCE `S256` + DCR/CIMD)
- **Connect Guide & Tool Explorer:** `https://tapmint.ai/mcp`
- **Privacy Policy:** `https://tapmint.ai/privacy` · **Terms:** `https://tapmint.ai/terms`

## 1-Click Install

- **Cursor:** [Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tapmint&config=eyJ1cmwiOiJodHRwczovL3RhcG1pbnQuYWkvbWNwIn0=)
- **VS Code:** [Install in VS Code](vscode:mcp/install?%7B%22name%22%3A%22tapmint%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ftapmint.ai%2Fmcp%22%7D)
- **Goose:** [Install in Goose](goose://extension?type=streamable_http&url=https%3A%2F%2Ftapmint.ai%2Fmcp&id=tapmint&name=TapMint&description=Counter%20totems%2C%20Google%20reviews%20%26%20shop%20loyalty)
- **Replit:** Open **Integrations → MCP Servers → Add Custom MCP Server** and paste `https://tapmint.ai/mcp` (Streamable HTTP, OAuth 2.1 auto-discovered)
- **Claude Desktop / Claude Web:** Settings → Connectors → Add Custom Connector → `https://tapmint.ai/mcp`
- **Claude Code:**
  ```bash
  claude mcp add --transport http tapmint https://tapmint.ai/mcp
  ```
- **ChatGPT & Codex CLI:**
  ```bash
  codex mcp add tapmint --url https://tapmint.ai/mcp
  ```
- **Gemini CLI:**
  ```bash
  gemini extensions install https://github.com/Cosolo-ai/tapmint-mcp
  ```
- **Generic JSON (`mcpServers`):**
  ```json
  {
    "mcpServers": {
      "tapmint": {
        "url": "https://tapmint.ai/mcp"
      }
    }
  }
  ```

## 15 Orthogonal Annotated Verbs (0 Destructive)

| Verb | Mode | Purpose |
| :--- | :---: | :--- |
| `tapmint_explain` | Read-Only | Plans, catalog, colours, materials & limits |
| `tapmint_account` | Read-Only | Shop profile, plan status, balance, invoices & payouts |
| `tapmint_upgrade` | Read-Only | Plan pricing ladder, Stripe Checkout & Billing Portal links |
| `tapmint_stand` | Read-Only | Google Maps standing, neighbourhood rank & brand lookup |
| `tapmint_quote` | Read-Only | Deterministic piece, kit & country-currency quotes |
| `tapmint_metrics` | Read-Only | Scans, 14-day traffic, orders & ROI |
| `tapmint_insights` | Read-Only | Customer review takeaways, ratings & counter nudges |
| `tapmint_connect` | Write (Safe) | Shop profile, alerts, payouts, webhooks & team |
| `tapmint_preview` | Write (Safe) | Generate & verify personalized 3D counter piece previews |
| `tapmint_order` | Write (Safe) | Two-step (`confirm=True`) orders, tracking & cert verify |
| `tapmint_page` | Write (Safe) | Live shop scan page, loyalty card & media |
| `tapmint_pieces` | Write (Safe) | Physical pieces, repointing & Wallet passes |
| `tapmint_till` | Write (Safe) | Counter loyalty serves & suspended shelf treats |
| `tapmint_guests` | Write (Safe) | Opt-in guest book, export & `confirm=True` campaigns |
| `tapmint_growth` | Write (Safe) | One goal, one list to approve, the monthly report, schedules, friend referrals & review posts |

## Security & Billing Guarantee
- All 15 tools declare explicit boolean `ToolAnnotations` (`destructiveHint: false` on 100% of verbs).
- Every financial checkout opens a human-verified Stripe link in your browser (`who_pays: "human"`).
- All interactive `ui://tapmint/*` MCP App cards enforce zero-CDN CSP (`connect_domains: []`, `resource_domains: []`).
