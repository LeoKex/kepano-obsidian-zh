---
name: kepano-bases-maintain
description: Maintain Obsidian Bases in the kepano Obsidian Chinese vault. Use when editing 模板/Bases/*.base, 分类/*.md Base embeds, .obsidian/types.json, filters, views, this-context queries, or property recall logic.
---

# Kepano Bases Maintain

Use this skill when changing the dynamic view layer.

## Model

- `分类/*.md` files are entry pages.
- `模板/Bases/*.base` files are YAML view definitions.
- Templates provide Properties.
- `.obsidian/types.json` defines property types.
- Views depend on consistent links, property names, and view names.

## Workflow

1. Identify the category page, Base file, templates, and property types involved.
2. Check current embeds such as `![[电影.base#Favorites]]`.
3. Change the smallest necessary Base YAML.
4. If renaming a view, update every `![[base#View]]` reference.
5. If adding a property to a view, confirm templates or existing notes use it.
6. Keep filters quoted when they contain YAML-special characters like `!`.

## Common Filters

```yaml
filters:
  and:
    - categories.contains(link("电影"))
    - '!file.name.contains("模板")'
```

Context-aware filters use `this`:

```yaml
- list(author).contains(this)
- file.hasLink(this)
- file.links.contains(this.file)
```

## Category Entry Pattern

```markdown
---
tags:
  - categories
---

![[分类名.base]]
```

Use a specific view only when the page should show a curated subset:

```markdown
![[电影.base#Favorites]]
```

## Do Not

- Do not treat `.base` files as Markdown notes.
- Do not rename views without updating embeds.
- Do not add fields that no template or note can populate unless intentionally preparing a new workflow.
- Do not replace Bases with Dataview.
- Do not reformat unrelated views.

## Verify

- `.base` YAML indentation is valid.
- Referenced properties exist in templates or `types.json`.
- Category embeds still point to existing Base/view names.
- Filters exclude templates when the view is for content notes.

For full context, read `AI使用手册/03 Bases 视图系统.md`.

