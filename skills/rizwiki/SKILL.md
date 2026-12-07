---
name: rizwiki
description: "Query and verify information on Rizline中文维基 (https://rizwiki.cn) via its read-only MediaWiki MCP server or MediaWiki API. Rizline 节奏游戏中文维基，收录曲目谱面（Cargo Songs 表）、版本更新、角色、机制、活动与歌词资料。 Use whenever the user asks questions about Rizline中文维基, looks up wiki pages, checks templates/categories, or queries structured wiki tables."
metadata:
  site_url: "https://rizwiki.cn"
  mcp_endpoint: "https://rizwiki.cn/rest.php/aiwa/v1/mcp"
  manifest_url: "https://rizwiki.cn/rest.php/aiwa/v1/mcp/manifest"
  access: read-only
  transport: streamable-http
  generated_by: AIWritingAssistant
---

# Rizline中文维基 — External Agent Skill

Rizline 节奏游戏中文维基，收录曲目谱面（Cargo Songs 表）、版本更新、角色、机制、活动与歌词资料。

- **Wiki URL**: https://rizwiki.cn
- **Main Page**: `首页` | **Language**: `zh`
- **Read-Only MCP Endpoint** (Streamable HTTP, stateless POST): `https://rizwiki.cn/rest.php/aiwa/v1/mcp`
- **Discovery Manifest**: `https://rizwiki.cn/rest.php/aiwa/v1/mcp/manifest`

## 1. Connect via MCP (Recommended)

Add this server to Antigravity, Cursor, Windsurf, or any Streamable HTTP MCP client:

```json
{
    "mcpServers": {
        "rizwiki": {
            "url": "https://rizwiki.cn/rest.php/aiwa/v1/mcp"
        }
    }
}
```

Or add in Claude Code CLI:

```bash
claude mcp add --transport http rizwiki https://rizwiki.cn/rest.php/aiwa/v1/mcp
```

> **Authentication & Quotas**: Anonymous read-only access is enabled for public pages (rate-limited per IP). Registered wiki users can create a revocable read-only Personal MCP Token (`aiwa_mcp_...`) in `Special:AIAssistantSettings` and pass it via the `X-AIWA-MCP-Token` header for higher rate limits. MediaWiki OAuth 2.0 tokens are also accepted via `Authorization: Bearer <oauth2_token>`.

## 2. Recommended Research Workflow

1. **Discover site metadata once**: Read MCP resource `wiki://site/info` (and `wiki://site/conventions`) to inspect namespaces, extensions, and live structured tables.
2. **Locate target pages**: Use `search_wiki` (full-text or `match="title"`), `resolve_titles`, `list_category_members`, or `list_pages_with_prefix`.
3. **Structured queries (Cargo)**: Always call `cargo_describe` first to confirm exact case-sensitive field names, then query with `cargo_query` (include `_pageName=Title` in `fields`).
3. **Structured queries (Semantic MediaWiki)**: Discover exact property/category names with `smw_search_entities` or `smw_browse_property`, then query with `smw_ask`.
4. **Read efficiently & minimize round-trips**: On large pages, call `extract_wikitext_structure` or `read_page(mode="outline")` first, then read specific sections or line ranges. Prefer `read_page(titles=[...])`, `resolve_titles`, `get_file_info(filenames=[...])`, and JSON-RPC micro-batches (up to `5` requests when supported) to reduce HTTP round-trips.
5. **Cite strictly**: Include the exact page title, full URL, and revision ID (`revid`) for every factual answer; never fabricate values not verified on the wiki.

## 3. Available Read-Only MCP Tools

- **Core Wiki**: `search_wiki`, `read_page`, `resolve_titles`, `extract_wikitext_structure`, `grep_wiki_source`, `list_pages_with_prefix`, `list_category_members`, `what_links_here`, `templates_used_on`, `get_file_info`, `list_revisions`, `diff_revisions`, `recent_changes`
- **Cargo Tables**: `cargo_describe`, `cargo_query`
- **Semantic MediaWiki**: `smw_ask`, `smw_get_properties`, `smw_browse_property`, `smw_search_entities`
- **MCP Resources**: `wiki://site/info`, `wiki://site/conventions`, `wiki://page/{title}`

## 4. Key Namespaces

`0:(Main)`, `6:File`, `10:Template`, `14:Category`, `102:属性`, `108:概念`, `112:SMW/模式`, `200:UserWiki`, `202:User_profile`, `274:Widget`, `420:GeoJson`, `828:Module`, `3000:角色`, `3002:版本`, `3004:教程`, `3400:Lyrics`

## 5. Detected Cargo Tables

- **`PageTags`**: tags:String[]
- **`Songs`**: Title:Page, Image:String, Artist:String, Length:String, Length_Sec:Integer, BPM:String, BPM_Val:Float, BPM_Min:Float, BPM_Ave:Float, BPM_Type:String, PEVersion:String, PCVersion:String, OnlyOn:Integer, Disc:String, SPDisc:String, Cost:String, RizlineOriginal:Integer, Illustrator:String, UpdateDate:String, PreviewTime:String, PreviewTime_Start:Float, PreviewTime_End:Float, EZ_Lv:String, HD_Lv:String, IN_Lv:String (+128 more — call `cargo_describe`)

## Fallback Without MCP (Direct MediaWiki HTTP API)

If the agent environment cannot attach MCP servers, query the read-only MediaWiki API directly:

- **REST Search**: `GET https://rizwiki.cn/rest.php/v1/search/page?q=<query>&limit=10`
- **REST Page Source**: `GET https://rizwiki.cn/rest.php/v1/page/<Title>`
- **Action API Search**: `GET https://rizwiki.cn/api.php?action=query&list=search&srsearch=<query>&format=json`
- **Cargo Query API**: `GET https://rizwiki.cn/api.php?action=cargoquery&tables=<Table>&fields=_pageName=Title,<Fields>&limit=20&format=json`
