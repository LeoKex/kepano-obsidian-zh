# Agent Header for Kepano Obsidian 中文 Vault

本仓库是 Steph Ango / kepano Obsidian vault 的中文化版本。目标不是整理文件夹，而是维护一个由 Markdown 文件、wikilinks、Properties、Templates 和 Bases 共同组成的可复刻知识系统。

## 读取优先级

1. 用户当前明确指令。
2. 本文件 `AGENTS.md`。
3. 与任务匹配的 `.ai/skills/*/SKILL.md`。
4. `AI使用手册.md` 与 `AI使用手册/05 AI 复刻协议.md`。
5. 作者原文与官方文档。

## 按场景使用 Skills

- 新建笔记、对象页、分类页：读 `.ai/skills/kepano-note-create/SKILL.md`。
- 修改 `.base`、分类入口、属性召回逻辑：读 `.ai/skills/kepano-bases-maintain/SKILL.md`。
- 导入网页、文章、书籍、电影、地点 metadata：读 `.ai/skills/kepano-web-clip/SKILL.md`。
- 维护日记、周回顾、月度/年度回顾、随机回顾：读 `.ai/skills/kepano-review-maintain/SKILL.md`。
- 审计链接、模板、字段、目录、Base 召回、secret 风险：读 `.ai/skills/kepano-vault-audit/SKILL.md`。

## 目录职责

- 根目录：原创想法、日志碎片、常青笔记、个人记录。
- `参考文献/`：外部对象，如书、电影、人物、地点、产品、游戏。
- `剪藏/`：别人写的文章、网页正文、外部摘录。
- `日记/`：`YYYY-MM-DD.md` 日期索引页，不是唯一写作处。
- `分类/`：分类入口页，只嵌入 Base，不存放内容正文。
- `模板/`：Markdown note templates。
- `模板/Bases/`：Obsidian `.base` YAML 视图定义。
- `附件/`：图片、PDF、音频、视频等非 Markdown 资源。

## 核心规则

- 不用主题文件夹组织知识；用 `categories`、`tags`、Properties、wikilinks 和 Bases。
- 新建内容流程：判断类型 → 选目录 → 套模板 → 填最少可查询 Properties → 加 `[[wikilink]]` → 验证对应 Base 可召回。
- 日期统一 `YYYY-MM-DD`。
- 未知字段留空；不要编造 `rating`、日期、坐标、ISBN、IMDB ID、价格。
- 用户主观评分写 `rating`；外部评分写 `scoreImdb`、`scoreRT`、`scoreGr` 等。
- 网页与剪藏必须保留来源 `url`，尽量保留 `author`、`published`、`topics`。
- `.base` 是 YAML，不是普通 Markdown；修改 view 名称时必须同步所有 `![[base#View]]` 嵌入。

## 禁止事项

- 不批量重构目录、文件名、字段名或格式。
- 不删除原本存在但与任务无关的内容。
- 不为了消除红链批量创建空文件。
- 不把 API key、token、cookie、密码或其他 secrets 写入仓库或 GitHub。
- 不把外部文章放进根目录；不把原创想法默认放进 `剪藏/`。

## 最小验收

完成任何修改前检查：文件位置正确；frontmatter 可读；至少一个主 `categories` 可被 Base 召回；内部实体已合理链接；来源 URL 已保留；无 secrets；无无关改动。

