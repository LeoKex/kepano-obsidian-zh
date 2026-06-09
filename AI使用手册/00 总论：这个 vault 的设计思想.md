---
tags:
  - documentation
  - ai-guide
  - architecture
created: 2026-06-09
source:
  - https://stephango.com/vault
  - https://stephango.com/file-over-app
  - https://stephango.com/style
  - https://stephango.com/evergreen-notes
---
# 总论：这个 vault 的设计思想

## 摘要

这个 vault 不是一个传统“知识分类仓库”，而是一个以 Markdown 文件为底座、以链接和属性为关系层、以 Bases 为视图层的个人知识系统。Steph Ango 在 [How I use Obsidian](https://stephango.com/vault) 中把它描述为一种 bottom-up 的笔记方法：先捕捉真实生活与兴趣中的材料，再让结构从链接、属性、回顾和复用中自然长出来。

本地汉化版仓库继承了这个方法：正文、文件名和分类入口已中文化；但 YAML 属性名、部分属性值、标签和许多 wikilink 仍保留英文或原始语义，以维持 Obsidian Properties、Bases 和跨类别查询的稳定性。

## 1. 设计命题

本 vault 的核心命题可以写成：

> 文件是长期资产；Obsidian 是操作界面；模板提供输入秩序；Properties 提供结构化语义；Bases 提供动态视图；链接提供思想路径。

这个命题来自几篇作者原文的组合：

- [File over app](https://stephango.com/file-over-app)：数字作品要能长期保存，就必须是用户可控制、易读取、易迁移的文件。
- [How I use Obsidian](https://stephango.com/vault)：vault 只是文件夹，组织方式应服务于快速捕捉、低摩擦写作和后续涌现结构。
- [Style](https://stephango.com/style)：一致的个人规则能减少未来反复决策，例如统一日期格式、统一复数命名、统一标签习惯。
- [Evergreen notes](https://stephango.com/evergreen-notes)：常青笔记把想法变成可以被链接、组合、堆叠和复用的对象。

## 2. 与传统分类法的区别

传统知识库常见做法是“先设计树状分类，再把材料放进去”。这个 vault 反过来：

1. 先把材料写成普通 Markdown 文件。
2. 用 `[[wikilink]]` 捕捉它与其他对象的关系。
3. 用 YAML Properties 描述对象的可查询属性。
4. 用 `.base` 文件生成多个动态视图。
5. 在回顾中补充链接、合并重复概念、修正命名规则。

因此，文件夹不是主要分类系统。文件夹只回答“这类文件在系统中承担什么职责”；主题归属则由 `categories`、`tags`、`genre`、`topics`、`loc`、`author`、`director`、`maker` 等属性与链接回答。

## 3. 三层架构

### 3.1 文件层

文件层是本地 Markdown、图片和配置文件。它包括：

- 根目录个人笔记。
- `参考文献/` 中的外部对象笔记。
- `剪藏/` 中的外部文章。
- `日记/` 中的日期索引。
- `模板/` 中的 note templates。
- `模板/Bases/` 中的 `.base` 视图定义。
- `.obsidian/` 中的 Obsidian 配置。

这一层必须保持可读、可迁移、少魔法。

### 3.2 语义层

语义层由 wikilinks 和 Properties 构成：

- `[[电影]]`、`[[书籍]]`、`[[人物]]` 这类分类链接定义对象所属类别。
- `[[科幻]]`、`[[京都]]`、`[[斯蒂芬·安戈]]` 这类主题或实体链接定义语义关系。
- `created`、`last`、`published`、`start`、`end` 定义时间。
- `rating`、`year`、`pages`、`runtime`、`price` 定义数字属性。
- `genre`、`topics`、`loc`、`author`、`cast`、`maker` 定义多值关系。

语义层的目标不是让每篇笔记很“完整”，而是让后续查询、回顾和复刻时有足够稳定的索引。

### 3.3 视图层

视图层由 Obsidian Bases 承担。本仓库不依赖 Dataview 插件，而使用 Obsidian 内置 Bases：

- 分类页通过 `![[某某.base]]` 嵌入 Base。
- Base 通过 filter 选择文件。
- Base 通过 views 呈现不同列表，例如收藏、最近观看、作者视图、地点视图。
- Base 通过 `this` 让同一个视图在不同上下文里复用，例如演员页、导演页、类型页。

## 4. 系统气质

这个 vault 的气质是“低摩擦、可生长、可回顾”：

- 低摩擦：不用先想文件夹，把笔记写下来。
- 可生长：未创建链接也是有价值的未来路标。
- 可回顾：日记、月度、年度问题和随机漫游让材料重新浮现。
- 可复刻：模板、属性类型和 Base 视图把个人习惯固化为可执行结构。

## 5. 对 AI 的解释

AI 在维护这个 vault 时，不应把它理解成“文件夹整理任务”。正确理解是：

1. 新内容先判断它是“我写的”“外部对象”“别人写的”还是“系统管理文件”。
2. 再选择根目录、`参考文献/`、`剪藏/`、`日记/`、`模板/` 或 `分类/`。
3. 再选择对应模板。
4. 再填充最少但可查询的 Properties。
5. 再建立必要的 `[[wikilink]]`。
6. 最后确认对应 Base 能把它召回。

若 AI 只创建正文而不填 Properties，这个 vault 的视图层会失效。若 AI 只填 Properties 而不写链接，思想路径会断裂。两者必须同时维护。

