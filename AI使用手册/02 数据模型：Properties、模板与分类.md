---
tags:
  - documentation
  - ai-guide
  - data-model
created: 2026-06-09
source:
  - https://stephango.com/vault
  - https://help.obsidian.md/properties
  - https://github.com/kepano/kepano-obsidian/blob/main/.obsidian/types.json
---
# 数据模型：Properties、模板与分类

## 摘要

本 vault 的“数据库”不是隐藏在某个插件里，而是分散在每个 Markdown 文件顶部的 YAML frontmatter 中。Properties 是对象可查询性的核心；模板保证新对象拥有稳定字段；分类页和 Bases 依赖这些字段生成动态视图。

## 1. Properties 的角色

Obsidian 官方文档说明，Properties 用来保存结构化数据，例如文本、链接、日期、数字、列表和标签。Steph 的方法把 Properties 当成“最低限度的对象元数据”：

- 它不替代正文。
- 它不要求每个字段都完整。
- 它必须足够稳定，能被 Bases 搜索、筛选和排序。

## 2. `types.json` 是属性类型表

本仓库的 `.obsidian/types.json` 规定了全库属性类型。AI 修改或新增字段时应优先遵守这里已有的类型。

| 属性 | 类型 | 作用 |
|---|---|---|
| `categories` | `multitext` | 主要分类，通常用 `[[分类页]]` |
| `tags` | `tags` | 标签，常青笔记使用 `0🌲` |
| `created` | `date` | 创建日期 |
| `last` | `date` | 最后阅读、观看、访问、使用日期 |
| `published` | `date` | 外部内容发布日期 |
| `start` / `end` | `date` | 旅行、活动、项目等时间范围 |
| `rating` | `number` | 1 到 7 的个人评分 |
| `year` | `number` | 作品年份 |
| `genre` | `multitext` | 类型、风格、题材 |
| `topics` | `multitext` | 文章或剪藏主题 |
| `loc` | `multitext` | 地理位置或地点关系 |
| `coordinates` | `multitext` | 地图坐标 |
| `author` | `multitext` | 作者 |
| `director` | `multitext` | 导演 |
| `cast` | 未显式列入 `types.json`，但模板使用 | 演员列表 |
| `maker` | 未显式列入 `types.json`，但模板使用 | 制造商、工作室、生产者 |
| `url` | 未显式列入 `types.json`，但模板使用 | 外部来源 |

## 3. `categories` 的双重性

`categories` 是这个 vault 最重要的字段。它既承载对象类型，也可能承载语义归属。

### 3.1 类型分类

用于让 Base 判断对象属于哪个主集合：

```yaml
categories:
  - "[[电影]]"
```

这会被 `电影.base` 的 filter 召回。

### 3.2 语义分类

部分样例中，`categories` 也会包含主题或上下文链接，例如 `[[科幻]]`、`[[Obsidian]]`、`[[凯文·凯利]]`。这体现了作者“用链接组织，而不是用文件夹组织”的原则。

### 3.3 AI 使用建议

为了复刻稳定，AI 至少要放入一个主类型分类，例如：

- 电影：`[[电影]]`
- 书籍：`[[书籍]]`
- 剪藏：`[[剪藏]]`
- 人物：`[[人物]]`
- 地点：`[[地点]]`
- 旅行：`[[旅行]]`
- 项目：`[[项目]]`

如果要加入主题关系，优先使用 `topics`、`genre`、`loc`、`author` 等专门字段；只有在原仓库习惯明显使用 `categories` 承载该关系时再加入。

## 4. 模板是对象类型的输入协议

模板定义 AI 新建文件时应填写哪些字段。它是“输入协议”，不是“展示样式”。

### 4.1 电影模板

```yaml
---
categories:
  - "[[电影]]"
cover:
genre: []
director:
cast: []
runtime:
rating:
year:
last: {{date}}
imdbId:
via:
---
```

作用：

- `categories` 让它进入电影集合。
- `genre` 连接类型页，例如 `[[科幻]]`。
- `director` 和 `cast` 让导演页、演员页反向召回作品。
- `rating` 支持收藏和评分视图。
- `last` 支持最近观看视图。
- `imdbId` 支持与 Web Clipper 或外部数据库同步。

### 4.2 书籍模板

书籍模板包含 `author`、`genre`、`isbn`、`isbn13`、`pages`、`rating`、`topics`、`via`、`year` 等字段。

作用：

- 支持作者视图。
- 支持类型视图。
- 支持阅读记录和评分。
- 支持从 Goodreads 等外部来源剪藏 metadata。

### 4.3 剪藏模板

剪藏模板包含 `author`、`categories`、`created`、`published`、`tags`、`topics`、`url`。

作用：

- 区分剪藏内容与原创笔记。
- 保留来源链接。
- 保留作者和发布日期。
- 支持主题聚合。

### 4.4 地点模板

地点模板包含 `categories`、`created`、`last`、`loc`、`rating`、`type`；城市模板还包含 `coordinates`。

作用：

- 支持地点列表。
- 支持地图视图。
- 支持按地点类型、上级位置、访问时间筛选。

### 4.5 日记模板与日志模板

日记模板通常只标记 `tags`，并嵌入 `日记.base`。日志模板包含 `created` 和 `tags`，用于 Unique Note 碎片。

区别：

- 日记是日期索引。
- 日志是当天产生的具体想法或片段。

## 5. 7 分制评分

作者使用 1 到 7 的整数评分，而不是 5 分或 10 分。原因是他更需要区分好的体验：5、6、7 分别表达“不错”“优秀”“完美”。本地 Base 中凡是 `rating > 0` 的对象都可以进入评分相关视图。

AI 填写 `rating` 时必须保守：

- 不知道用户主观评价时留空。
- 不要根据外部评分自动填用户评分。
- 外部评分应使用如 `scoreImdb`、`scoreRT`、`scoreGr` 这类字段。

## 6. 日期规范

全库日期统一使用：

```text
YYYY-MM-DD
```

这来自作者的 [Style](https://stephango.com/style) 规则，也直接影响日记 Base 的匹配能力。AI 不应写 `2023/9/12`、`Sep 12, 2023` 或中文日期格式。

## 7. 属性与链接的配合

正确对象笔记应同时具备：

1. Properties：让机器和 Base 能查到。
2. Wikilinks：让人和图谱能沿关系探索。
3. 正文：让对象有语境、观点或摘录。

例如电影笔记：

```yaml
---
categories:
  - "[[电影]]"
genre:
  - "[[科幻]]"
director:
  - "[[Ridley Scott]]"
cast:
  - "[[Harrison Ford]]"
rating: 7
year: 1982
last: 2023-09-14
imdbId: tt0083658
---
```

如果只有正文，没有 `categories`，它不会进入 `电影.base`。如果只有 `categories`，没有 `director`、`genre`、`cast`，它进入电影列表，但无法被导演、类型、演员视图正确召回。

## 8. AI 新建笔记决策表

| 输入内容 | 放置位置 | 模板 | 必填字段 |
|---|---|---|---|
| 个人想法 | 根目录 | `日志模板` 或无模板 | `created`、`tags` |
| 常青想法 | 根目录 | `常青笔记模板` | `created`、`tags: 0🌲` |
| 电影 | `参考文献/` | `电影模板` | `categories: [[电影]]`、`year`、`director` 可选 |
| 书 | `参考文献/` | `书籍模板` | `categories: [[书籍]]`、`author` 可选 |
| 人物 | `参考文献/` | `人物模板` | `categories: [[人物]]` |
| 地点 | `参考文献/` | `地点模板` | `categories: [[地点]]`、`loc` 可选 |
| 网页文章 | `剪藏/` | `剪藏模板` | `categories: [[剪藏]]`、`author`、`url` |
| 日期页 | `日记/` | `日记模板` | 文件名 `YYYY-MM-DD.md` |
| 分类入口 | `分类/` | 手写入口 | `tags: categories`、嵌入 Base |
