---
tags:
  - documentation
  - ai-guide
  - bases
created: 2026-06-09
source:
  - https://stephango.com/vault
  - https://help.obsidian.md/bases
  - https://help.obsidian.md/bases/views/map
---
# Bases 视图系统

## 摘要

Bases 是本 vault 的动态索引层。分类页并不手工列出笔记，而是嵌入 `.base` 文件，由 `.base` 根据 Properties 和链接关系动态生成列表。AI 若要复刻这个仓库，必须理解 Base 的 filter、properties、views 和 `this` 上下文。

## 1. Base 的基本结构

典型 `.base` 文件包含：

```yaml
filters:
  and:
    - categories.contains(link("电影"))
    - '!file.name.contains("模板")'
properties:
  file.name:
    displayName: Name
  note.rating:
    displayName: Rating
views:
  - type: table
    name: All
    order:
      - file.name
      - rating
```

含义：

- `filters` 定义进入这个 Base 的文件范围。
- `properties` 定义显示名或属性配置。
- `views` 定义一个 Base 中的多个视图。
- `order` 定义视图显示哪些列。
- `sort` 定义排序。
- `limit` 限制显示数量。

## 2. 分类页与 Base 的关系

分类页是入口壳，Base 是内容视图。

| 分类页 | 嵌入 Base | 作用 |
|---|---|---|
| `分类/电影.md` | `电影.base#Favorites`、`电影.base#Last seen` | 展示收藏电影和最近观看 |
| `分类/地点.md` | `地图.base`、`地点.base` | 展示地图和地点列表 |
| `分类/书籍.md` | `书籍.base` | 展示书籍、最高评分、作者、类型 |
| `分类/人物.md` | `人物.base` | 展示人物列表 |
| `分类/剪藏.md` | `剪藏.base` | 展示剪藏文章 |
| `分类/日志.md` | `日志.base` | 展示日志片段 |

AI 新增分类时，不能只建 `分类/新分类.md`；还应创建或复用对应 `.base`，并让分类页嵌入它。

## 3. 主集合 Base

主集合 Base 用 `categories` 过滤对象类型。

### 3.1 `电影.base`

全局过滤：

```yaml
filters:
  and:
    - categories.contains(link("电影"))
    - '!file.name.contains("模板")'
```

视图：

- `All`：全部电影。
- `To-watch`：`last` 和 `rating` 都为空，表示待看。
- `Favorites`：`rating > 6`，即 7 分电影。
- `Last seen`：`last` 非空，按最近观看排序。
- `Actor`：`list(cast).contains(this)`，在演员页上下文召回该演员参演电影。
- `Genre`：`list(genre).contains(this)`，在类型页上下文召回该类型电影。
- `Director`：`list(director).contains(this)`，在导演页上下文召回导演作品。
- `Soundtrack`：`list(music).contains(this)`，在音乐人/配乐上下文召回相关电影。
- `Theater`：`file.links.contains(this.file)`，通过正文链接召回与当前地点相关的电影。

### 3.2 `书籍.base`

作用：

- 按 `[[书籍]]` 分类召回书。
- 提供 `Books`、`Top rated`、`Author`、`Genre` 视图。
- 通过 `author` 和 `genre` 字段建立作者页、类型页与书籍之间的动态关系。

### 3.3 `地点.base` 与 `地图.base`

`地点.base` 提供地点列表、位置、类型、相关对象等表格视图。`地图.base` 使用坐标属性生成地图视图，需要 Obsidian Maps 插件支持。

地图相关字段：

```yaml
coordinates:
  - "lat"
  - "lng"
```

这与 Obsidian 官方 [Map view](https://help.obsidian.md/bases/views/map) 文档一致。

### 3.4 `剪藏.base`

作用：

- 召回 `categories` 包含 `[[剪藏]]` 的文章。
- 按作者聚合剪藏内容。
- 依赖 `author`、`published`、`created`、`topics`、`url` 等字段。

### 3.5 `人物.base`

作用：

- 召回 `categories` 包含 `[[人物]]` 的笔记。
- 人物笔记本身也常作为其他 Base 的 `this` 上下文。例如演员、作者、导演、嘉宾等关系可以从作品页回流到人物页。

## 4. 横向功能 Base

横向功能 Base 不只是对应某一类对象，而是提供跨库能力。

### 4.1 `日记.base`

过滤逻辑：

```yaml
filters:
  or:
    - file.name.contains(this.file.name)
    - created.toString().contains(this.file.name)
    - start.toString().contains(this.file.name)
    - end.toString().contains(this.file.name)
    - file.links.contains(this.file)
```

这说明日记页作为日期上下文，会召回：

- 文件名包含当天日期的笔记。
- `created` 等于当天的笔记。
- `start` 或 `end` 匹配当天的旅行/活动/项目。
- 正文链接到当天日记页的笔记。

### 4.2 `反向链接.base`

过滤逻辑：

```yaml
filters:
  and:
    - file.hasLink(this)
```

作用：

- 在任意对象页中嵌入时，列出链接到当前页的文件。
- 比 Obsidian 默认 backlinks 更适合做可排序表格。

### 4.3 `相关.base`

作用：

- 根据当前文件上下文生成相关内容视图。
- 适合嵌入对象页底部，帮助发现语义邻居。

### 4.4 `评分.base`

作用：

- 跨类别汇总所有 `rating > 0` 的对象。
- 可用于个人品味档案，例如高分电影、书、餐厅、产品、游戏。

### 4.5 `全部.base`

作用：

- 全库文件索引。
- 可用于调试文件是否被 Obsidian 识别。

### 4.6 `附件.base`

作用：

- 查看图片等非 Markdown 文件。
- 找出未使用附件。

## 5. `this` 上下文

`this` 是 Base 系统的关键。它指当前嵌入 Base 的页面。

例如 `电影.base` 的 `Actor` 视图：

```yaml
filters:
  and:
    - list(cast).contains(this)
```

当这个视图嵌入到 `[[Harrison Ford]]` 页面时，`this` 指 Harrison Ford，于是 Base 会召回 `cast` 包含 `[[Harrison Ford]]` 的电影。

这使一个 `.base` 文件能在多个页面复用，不需要为每个演员、作者、地点手工写列表。

## 6. Base 修改规则

AI 修改 `.base` 时必须遵守：

1. 保持 YAML 缩进。
2. 字符串中含 `!`、`:`、`#` 等特殊字符时要加引号。
3. 新增 filter 前先确认属性是否存在于模板或 `types.json`。
4. 新增 view 前先确认分类页是否需要嵌入该 view。
5. 不要把显示字段写成不存在的属性，除非是为了兼容作者原仓库已有字段。
6. 修改 Base 后，至少检查相关分类页是否仍能引用正确的 view 名称。

## 7. 新增 Base 的复刻模板

新增一个对象类型时，最小结构如下：

```yaml
filters:
  and:
    - categories.contains(link("新分类"))
    - '!file.name.contains("模板")'
properties:
  file.name:
    displayName: Name
  note.created:
    displayName: Created
  note.rating:
    displayName: Rating
views:
  - type: table
    name: All
    order:
      - file.name
      - created
      - rating
    sort:
      - property: file.name
        direction: ASC
```

然后在 `分类/新分类.md` 中嵌入：

```markdown
---
tags:
  - categories
---

![[新分类.base]]
```

