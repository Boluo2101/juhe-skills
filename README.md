# Juhe Skills

Juhe（惯性聚合系统）相关的 AI 编码 agent skills。需要配合 Juhe MCP 服务使用。

## Skills

| Skill | Description |
|-------|-------------|
| **juhe-deep-researcher** | 通过 Juhe MCP 工具进行深度调研分析，四档可选：轻量分析、标准分析、深度分析、旗舰调研 |
| **juhe-quick-researcher** | 通过 Juhe MCP 工具快速搜索查询全网资讯，输出列表+要点+加速链接，不读全文 |

## Prerequisites

使用前需要先配置 Juhe MCP 服务。

### 1. 获取 API 密钥

~~在 [juhe.plus](https://juhe.plus) 注册获取 `X-Secret-Key`。~~ 目前为内测阶段，请联系作者获取密钥。

### 2. 配置 MCP

在 `opencode.json` 中添加：

```jsonc
{
  "mcp": {
    "juhe": {
      "type": "remote",
      "url": "https://juhe.plus/mcp",
      "headers": {
        "X-Secret-Key": "你的密钥"
      }
    }
  }
}
```

也支持 Claude Code、Cursor 等支持 MCP 协议的工具，配置方式类似。

### 3. 安装 Skills

```bash
npx skills add Boluo2101/juhe-skills
```

## Available MCP Tools

配置完成后，agent 可自动调用以下工具：

- `juhe_feeds_search` — 搜索订阅源
- `juhe_feeds_get` — 获取订阅源详情
- `juhe_urls_list` — 搜索文章列表
- `juhe_urls_get` — 获取文章全文
- `juhe_collection_list` — 查询收藏
- `juhe_memory_search` — 搜索云记忆
- `juhe_trending` — 今日热搜
- `juhe_trending_by_keyword` — 关键词热度趋势
- `juhe_quota_my` — 查询配额
- 更多工具参见 Juhe API 文档
