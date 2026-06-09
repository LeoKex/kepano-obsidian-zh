---
name: kepano-note-create
description: Create or update notes in the kepano Obsidian Chinese vault. Use when adding personal notes, evergreen notes, reference objects, clippings, daily notes, category pages, templates, or deciding where a Markdown note belongs.
---

# Kepano Note Create

Use this skill to place and shape new Markdown notes so Bases can find them.

## Workflow

1. Classify the content before writing.
2. Choose the target directory by role, not topic.
3. Reuse the nearest template in `模板/`.
4. Fill only known Properties; leave unknown values blank.
5. Add useful `[[wikilink]]` relationships.
6. Confirm the corresponding Base can recall the note.

## Placement

| Content | Location | Template |
|---|---|---|
| Personal idea, journal fragment | root | `模板/日志模板.md` |
| Evergreen idea | root | `模板/常青笔记模板.md` |
| Book, movie, person, place, product, game | `参考文献/` | matching object template |
| External article or webpage text | `剪藏/` | `模板/剪藏模板.md` |
| Date index | `日记/YYYY-MM-DD.md` | `模板/日记模板.md` |
| Category entry | `分类/` | hand-written Base embed |
| New note template | `模板/` | follow nearby templates |

## Required Patterns

- Use `YYYY-MM-DD` for all dates.
- Use YAML lists for multi-value fields:
  ```yaml
  author:
    - "[[作者]]"
  ```
- Include a main `categories` link for objects:
  ```yaml
  categories:
    - "[[电影]]"
  ```
- Prefer links for people, works, places, companies, concepts, categories, and dates.
- Keep unresolved links when they are useful future objects.

## Do Not

- Do not create topic folders.
- Do not invent `rating`, dates, coordinates, IDs, prices, or source facts.
- Do not write external ratings into user `rating`; use `scoreImdb`, `scoreRT`, or `scoreGr`.
- Do not create empty files only to clear unresolved links.

## Verify

- File is in the correct role directory.
- Frontmatter is valid and minimal.
- `categories` points to an existing category when applicable.
- The matching `.base` filter can include the note.
- No secrets are present.

For full context, read `AI使用手册.md` and `AI使用手册/02 数据模型：Properties、模板与分类.md`.

