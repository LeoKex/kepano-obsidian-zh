---
name: kepano-review-maintain
description: Maintain review workflows in the kepano Obsidian Chinese vault. Use for Unique Notes, daily notes, weekly todos, monthly or yearly reviews, 40 questions, decade questions, random revisit, and lightweight maintenance of old notes.
---

# Kepano Review Maintain

Use this skill to support reflection without outsourcing understanding.

## Principles

- AI assists organization; the user supplies judgment.
- Daily notes are date indexes, not the only place for writing.
- Weekly todos stay simple: one weekly list, roll over or drop unfinished items.
- Random revisit is for rediscovery, link repair, and light cleanup.

## Unique Notes

Use root-level timestamp notes for fragments:

```text
YYYY-MM-DD HHmm.md
```

Use `模板/日志模板.md` and set `created` when applicable.

## Daily Notes

Use `日记/YYYY-MM-DD.md`.

Minimal body:

```markdown
## 日记

![[日记.base]]
```

`日记.base` should recall notes by filename, `created`, `start`, `end`, or links to the date page.

## Weekly Todos

- Create one weekly note or section.
- Write todos from scratch first.
- Roll over unfinished items only if still important.
- Drop items that no longer matter.
- Do not introduce complex task systems unless requested.

## Periodic Reviews

- Monthly review: summarize recurring people, places, works, topics, projects.
- Yearly review: use the author’s 40-question pattern when requested.
- Decade review: use long-horizon identity and values questions when requested.
- Preserve uncertainty; do not invent interpretation.

## Random Revisit

When reviewing old notes:

1. Check missing `categories`.
2. Add obvious wikilinks.
3. Identify misplaced files.
4. Suggest merges or object pages.
5. Avoid broad rewrites.

## Verify

- Date format is `YYYY-MM-DD`.
- Review output links relevant notes.
- User opinions are not fabricated.
- Cleanup is surgical and reversible.

For full context, read `AI使用手册/04 日常工作流与维护节律.md`.

