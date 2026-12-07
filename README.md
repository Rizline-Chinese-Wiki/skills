# Rizline Chinese Wiki Agent Skills (`Rizline-Chinese-Wiki/skills`)

Official [Agent Skills](https://agentskills.io/) (`SKILL.md`) and Read-Only [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) integration guide for **[Rizline中文维基 (rizwiki.cn)](https://rizwiki.cn)**.

给外部 AI 助手（Antigravity、Claude Code、Cursor、Codex、Windsurf 等）提供检索、查询和核验 **Rizline中文维基** 词条与 `Songs` 曲目谱面数据库的能力，**完全免费、免配置浏览器、第一阶段严格只读**。

---

## 快速安装 / Quick Install

### 1. 通过 `skills.sh` CLI（推荐，支持 Antigravity / Claude Code / Cursor / Codex / Windsurf / OpenCode）

```bash
npx skills add Rizline-Chinese-Wiki/skills
```

仅列出仓库内可用技能：

```bash
npx skills add Rizline-Chinese-Wiki/skills --list
```

### 2. 通过 Claude Code Marketplace

```text
/plugin marketplace add Rizline-Chinese-Wiki/skills
```

### 3. 在线动态版本（始终随维基扩展与 Cargo 结构自动更新）

- 实时 `SKILL.md`：`https://rizwiki.cn/rest.php/aiwa/v1/skill.md`

---

## 连接只读 MCP 服务 / Connect Read-Only MCP

将该只读 MCP 服务端添加到你的客户端配置中（如 Antigravity、Cursor、Windsurf）：

```json
{
  "mcpServers": {
    "rizwiki": {
      "url": "https://rizwiki.cn/rest.php/aiwa/v1/mcp"
    }
  }
}
```

或使用 Claude Code CLI 一键添加：

```bash
claude mcp add --transport http rizwiki https://rizwiki.cn/rest.php/aiwa/v1/mcp
```

### 限流与进阶令牌（可选）

- **匿名直连（开箱即用）**：无需登录即可查询全站公开内容与 Cargo `Songs` 表（按 IP 限流 **30 次/分钟、300 次/小时**）。
- **个人只读令牌（更高配额）**：已注册维基账号的用户可在 [Special:AIAssistantSettings](https://rizwiki.cn/wiki/Special:AIAssistantSettings) 创建一个可随时吊销的只读令牌（`aiwa_mcp_...`，权限严格限定 `mcp:read`），配额提升至 **120 次/分钟、1500 次/小时**：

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

> 也兼容标准 MediaWiki OAuth 2.0 令牌（通过 `Authorization: Bearer <oauth2_token>` 传入）。

---

## 仓库目录 / Repository Layout

```text
.
├── README.md
├── LICENSE
├── .claude-plugin/
│   └── marketplace.json
└── skills/
    └── rizwiki/
        ├── SKILL.md
        └── references/
            ├── cargo-songs-schema.md
            └── mcp-and-api.md
```

## License

MIT — see [LICENSE](./LICENSE).
