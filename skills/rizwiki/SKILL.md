---
name: rizwiki
description: "Query, rank, and fact-check Rizline中文维基 (https://rizwiki.cn) via its read-only MediaWiki MCP server, Cargo Songs/PageTags tables, Semantic MediaWiki, or direct MediaWiki API. Use whenever the user asks about Rizline songs, BPM, chart difficulties (EZ/HD/IN/AT/SP, mobile vs PC), note counts, chart designers, illustrators, Discs, version history, characters (角色), mechanics, events, tutorials, or lyrics."
metadata:
  site_url: "https://rizwiki.cn"
  mcp_endpoint: "https://rizwiki.cn/rest.php/aiwa/v1/mcp"
  manifest_url: "https://rizwiki.cn/rest.php/aiwa/v1/mcp/manifest"
  live_skill_url: "https://rizwiki.cn/rest.php/aiwa/v1/skill.md"
  access: read-only
  transport: streamable-http
---

# Rizline中文维基 (`rizwiki.cn`) — External Agent Skill

Use this skill to accurately look up, filter, compare, and verify information on **Rizline中文维基** (`https://rizwiki.cn`).

- **Read-Only MCP Endpoint** (stateless Streamable HTTP POST): `https://rizwiki.cn/rest.php/aiwa/v1/mcp`
- **Discovery Manifest**: `https://rizwiki.cn/rest.php/aiwa/v1/mcp/manifest`
- **Live Generated Skill**: `https://rizwiki.cn/rest.php/aiwa/v1/skill.md`

For full MCP setup snippets and non-MCP HTTP fallback commands, read `references/mcp-and-api.md`.
For the complete `Songs` Cargo table column reference and SQL query examples, read `references/cargo-songs-schema.md`.

---

## 1. Choose the Right Query Path First

| Question Type | Best Tool(s) | Why |
|---|---|---|
| Filter, rank, group, or compare songs (BPM, difficulty, note/hit/tap/drag/hold/line/combo/score/density, artist, illustrator, chart designer, Disc, PE/PC version, Rizline original) | `cargo_describe(table="Songs")` → `cargo_query` | Structured SQL queries over all 150+ songs in one fast call; far more accurate than full-text search. |
| Look up a specific song's trivia, unlock conditions, jacket details, or full infobox | `resolve_titles` / `search_wiki` → `read_page` | Gets authoritative wikitext (`{{SongInfobox}}`, `{{SongInfo}}`, prose sections). |
| Characters, version changelogs, guides, or lyrics | `search_wiki` with namespace filter (`3000`, `3002`, `3004`, `3400`) → `read_page` | Targets the exact custom namespace without noise. |
| Game mechanics, events, merchandise, editor docs, JSON schemas (`Songdata.json`, `Track_mapping.json`) | `search_wiki` → `extract_wikitext_structure` → `read_page` | Long reference pages are best inspected via outline/section range first. |
| Page tags / cross-category intersections | `cargo_query(tables="PageTags", ...)` or `list_category_members` | Clean set lookups. |
| Recent wiki updates or edit diffs | `recent_changes`, `list_revisions`, `diff_revisions` | Verifies when a value changed and who updated it. |

---

## 2. Site Map & Custom Namespaces

Key namespaces on `rizwiki.cn`:

- `0` `(Main)` — Songs, game mechanics (`机制`), events (`活动`), statistics (`统计数据`), editor/data docs (`Rizline Editor`, `Songdata.json`, `Track_mapping.json`)
- `3000` `角色` — Character pages
- `3002` `版本` — Mobile & PC version update pages (e.g. `版本:...`)
- `3004` `教程` — Guides and tutorials
- `3400` `Lyrics` — Song lyrics pages
- `10` `Template` — Core templates: `SongInfobox`, `SongInfo`, `SongNav`, `RizPlayer`, `Diff`, `Tag`, `Navbox`, `Infobox`
- `14` `Category` — Key categories: `曲目页面`, `版本介绍页面`, `Rizline独占曲目`, `Disc 1的曲目`, `以音乐作者归类曲目`, `以IN谱面难度归类曲目`
- `828` `Module` — Scribunto Lua modules

---

## 3. Cargo Query Best Practices (`Songs` & `PageTags`)

1. **Always verify exact case-sensitive field names**: If you need a field not listed in `references/cargo-songs-schema.md`, call `cargo_describe(table="Songs")` first.
2. **Always include `_pageName=Title`** in `fields` so every row maps to its exact wiki page title.
3. **Distinguish Mobile (PE) vs PC columns**:
   - Mobile columns: `PEVersion`, `EZ_Lv`, `HD_Lv`, `IN_Lv`, `AT_Lv`, `SP_Lv`, `*_Chart`, `*_Hit`, `*_Combo`, `*_Density`, `Max_Hit`, etc.
   - PC columns have `_PC` suffix: `PCVersion`, `EZ_Lv_PC`, `IN_Lv_PC`, `IN_Chart_PC`, `IN_Hit_PC`, `Max_Hit_PC`, etc.
4. **Numeric vs String fields**:
   - `BPM_Val`, `BPM_Min`, `BPM_Ave` are `Float` (use these for numeric sorting/filtering; `BPM` is a display `String`).
   - `Length_Sec`, `*_Hit`, `*_Tap`, `*_Drag`, `*_Hold`, `*_Line`, `*_Combo`, `*_Score`, `*_RizHit`, `OnlyOn`, `RizlineOriginal` are `Integer`.
   - `EZ_Lv`..`SP_Lv` are `String` (difficulty labels may include non-numeric special values).
5. **Respect public MCP limits**: `cargo_query` returns up to `50` rows per call (`offset <= 1000`, max 2 tables). Always set `order_by` when paginating.

---

## 4. Verification & Citation Rules

- **Never guess stats**: Every BPM, difficulty constant, note count, version number, or artist credit MUST come from a live tool/API response.
- **Check `wiki://site/info`** once per session if you suspect newly added Cargo tables or namespaces.
- **Read efficiently**: For long pages, run `extract_wikitext_structure` or `read_page(mode="outline")` before fetching full wikitext.
- **Cite clearly**: Include the exact page title, URL (`https://rizwiki.cn/wiki/<Title>`), and revision ID (`revid`) whenever quoting a page; for Cargo rankings, mention the `Songs` table and exact filter criteria used.

---

## 5. Fallback When MCP Is Unavailable

If your client cannot connect to MCP, use `references/mcp-and-api.md` to query `https://rizwiki.cn/rest.php/v1/` or `https://rizwiki.cn/api.php` directly (including `action=cargoquery`).
