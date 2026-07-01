# Juhe Skills

Juhe（惯性聚合系统）相关的 AI 编码 agent skills，需配合 Juhe MCP 服务使用。

AI agent skills for the Juhe (Inertial Aggregation System), requires the Juhe MCP service.

## Skills

| Skill | 说明 | Description |
|-------|------|-------------|
| **juhe-deep-researcher** | 通过 Juhe MCP 工具进行深度调研分析，四档可选：轻量分析、标准分析、深度分析、旗舰调研 | Deep research via Juhe MCP. 4 tiers: Lite, Standard, Deep, Flagship |
| **juhe-quick-researcher** | 快速搜索查询全网资讯，输出列表+要点+加速链接，不读全文 | Quick search across the web, output list + highlights + accelerate links |

## Prerequisites / 前置条件

使用前需要先配置 Juhe MCP 服务。Configure the Juhe MCP service first.

### 1. 获取 API 密钥 / Get API Key

在 [juhe.plus](https://juhe.plus) 注册获取 `X-Secret-Key`。

Register at [juhe.plus](https://juhe.plus) to get your `X-Secret-Key`.

### 2. 配置 MCP / Configure MCP

在 `opencode.json` 中添加 / Add to your `opencode.json`:

```jsonc
{
  "mcp": {
    "juhe": {
      "type": "remote",
      "url": "https://juhe.plus/mcp",
      "headers": {
        "X-Secret-Key": "你的密钥 / your key"
      }
    }
  }
}
```

也支持 Claude Code、Cursor 等支持 MCP 协议的工具，配置方式类似。

Also works with Claude Code, Cursor, and other MCP-compatible tools.

### 3. 安装 Skills / Install Skills

```bash
npx skills add Boluo2101/juhe-skills
```

## Available MCP Tools / 可用 MCP 工具

配置完成后，agent 可自动调用以下工具。Once configured, the agent can call these tools automatically:

- `juhe_feeds_search` — 搜索订阅源 / Search feeds
- `juhe_feeds_get` — 获取订阅源详情 / Get feed details
- `juhe_urls_list` — 搜索文章列表 / Search articles
- `juhe_urls_get` — 获取文章全文 / Get full article content
- `juhe_collection_list` — 查询收藏 / List collections
- `juhe_memory_search` — 搜索云记忆 / Search cloud memos
- `juhe_trending` — 今日热搜 / Trending today
- `juhe_trending_by_keyword` — 关键词热度趋势 / Keyword trend
- `juhe_quota_my` — 查询配额 / Query quota
- 更多参见 Juhe API 文档 / See Juhe API docs for more
