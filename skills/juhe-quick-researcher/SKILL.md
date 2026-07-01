---
name: juhe-quick-researcher
description: '通过 Juhe（惯性聚合系统）MCP 工具快速搜索查询全网资讯。输出列表+要点+加速链接，不读全文。适用于查新闻、搜信息、找文章等场景。'
---

# Juhe Quick Researcher — 快速查询技能

利用 Juhe MCP 工具搜索查询全网聚合 RSS 内容。

> 工具参数见工具的 `.describe()`，MCP 协议自动暴露。

## 查询流程

```
urls_list(searchKey="关键词", limit=30) → 全局搜文章（首次 limit=30）
  → 若输出截断，用 bash + node 提取（见"数据处理"节）
  → 去重（按标题合并同事件）
  → 筛选高质量结果（有描述、近期、相关）
  → 若高质量结果不足 5 条 → 加大 limit（50/80）获取更多
  → 直接使用 title/description 输出，不调摘要接口
  → 输出结果列表 + 简要要点
```

**去重要求：** 输出时需注明"已去重，合并了 N 条重复报道"。

**注意：** 本 skill 不调用 `urls_get` 读全文，也不调 `url_ai_summary_get` 读摘要。直接使用 `urls_list` 返回的 title/description 填充结果。

## 数据处理

`urls_list` 返回的数据已扁平化，所有字段同级。若输出被截断，用以下脚本提取：

```bash
node -e "
const fs = require('fs');
const data = JSON.parse(fs.readFileSync('...path...', 'utf8'));
data.pageData.forEach(item => {
  console.log(JSON.stringify({
    id: item.id,
    title: item.title,
    description: (item.description || '').slice(0, 120),
    author: item.author,
    date: (item.rawDate || '').slice(0, 10),
    accelerateUrl: item.accelerateUrl || '',
    feedName: item.feed?.name || ''
  }));
});
"
```

## 输出格式

```
### 搜索结果：{关键词}

#### 要点
{1~3 条核心要点}

#### 文章列表
1. **{标题}** — {来源/作者}（{日期}）
   {摘要一句}
   🚀 {accelerateUrl}

2. **{标题}** — {来源/作者}（{日期}）
   {摘要一句}
   🚀 {accelerateUrl}
...
```

每条结果**必须附带 accelerateUrl**。

## 注意事项

1. **翻页**：`urls_list` 返回的 `cursorValue`/`cursorId` 传入下次调用即可翻页，首次不传
2. **limit 控制**：首次 limit=30，结果不足时逐步加大（50/80），仍不足则换同义词重搜。**单次 limit 不超过 80**
3. **去重**：相同事件的多个来源报道，只保留一条（优先权威源），输出时注明去重合并数量
4. **只读操作**：无文件冲突，可与其他 agent 并行
