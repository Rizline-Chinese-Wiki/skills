# Rizline中文维基 — MCP Configuration & HTTP API Fallback

## 1. MCP Client Configuration

### Antigravity / Cursor / Windsurf / Generic Streamable HTTP Client
```json
{
  "mcpServers": {
    "rizwiki": {
      "url": "https://rizwiki.cn/rest.php/aiwa/v1/mcp"
    }
  }
}
```

With an optional Personal Read-Only Token (generated in `https://rizwiki.cn/wiki/Special:AIAssistantSettings` for `120 req/min`, `1500 req/hour`; MediaWiki OAuth 2.0 tokens also work via `Authorization: Bearer`):
```json
{
  "mcpServers": {
    "rizwiki": {
      "url": "https://rizwiki.cn/rest.php/aiwa/v1/mcp",
      "headers": {
        "X-AIWA-MCP-Token": "<YOUR_AIWA_MCP_TOKEN>"
      }
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add --transport http rizwiki https://rizwiki.cn/rest.php/aiwa/v1/mcp
```

## 2. Protocol Notes

- Transport: **Stateless Streamable HTTP (`POST` only)**. `GET /rest.php/aiwa/v1/mcp` intentionally returns `405 Method Not Allowed`.
- Supported MCP protocol versions: `2025-11-25`, `2025-06-18`, `2025-03-26`, `2024-11-05`.
- Strict read-only mode: all exported tools carry `readOnlyHint: true, destructiveHint: false`.
- Discovery manifest: `GET https://rizwiki.cn/rest.php/aiwa/v1/mcp/manifest`
- Live generated `SKILL.md`: `GET https://rizwiki.cn/rest.php/aiwa/v1/skill.md`

## 3. Direct MediaWiki HTTP API Fallback (No MCP Client)

When MCP is unavailable, use read-only MediaWiki HTTP endpoints (note: standard `/api.php` / `/rest.php/v1` endpoints may block bare script User-Agents; identify your client cleanly or use the MCP endpoint `/rest.php/aiwa/v1/mcp` which explicitly allows MCP/SDK clients):

- **Search pages (REST v1)**:
  `GET https://rizwiki.cn/rest.php/v1/search/page?q=<query>&limit=10`
- **Read page source (REST v1)**:
  `GET https://rizwiki.cn/rest.php/v1/page/<URL_ENCODED_TITLE>`
- **Action API search**:
  `GET https://rizwiki.cn/api.php?action=query&list=search&srsearch=<query>&format=json`
- **Cargo query (Action API)**:
  `GET https://rizwiki.cn/api.php?action=cargoquery&tables=Songs&fields=_pageName=Title,Artist,BPM_Val,IN_Lv&order_by=BPM_Val+DESC&limit=20&format=json`
