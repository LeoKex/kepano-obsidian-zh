---
name: kepano-web-clip
description: Import or normalize web clippings and external metadata in the kepano Obsidian Chinese vault. Use when saving articles, webpages, books, movies, places, IMDB, Goodreads, Google Maps, YouTube, arXiv, or other source-derived notes.
---

# Kepano Web Clip

Use this skill to preserve source material without confusing external metadata with personal notes.

## Decide Destination

| Source | Destination | Template |
|---|---|---|
| Article, essay, blog post | `剪藏/` | `模板/剪藏模板.md` |
| Book metadata | `参考文献/` | `模板/书籍模板.md` |
| Movie metadata | `参考文献/` | `模板/电影模板.md` |
| Place metadata | `参考文献/` | `模板/地点模板.md` or `模板/城市模板.md` |
| Product, recipe, video, game | `参考文献/` | matching object template |

## Required Metadata

- Always keep `url` for web sources.
- Preserve `author` when discoverable.
- Preserve `published` when clearly available.
- Set `created` to the clipping/import date.
- Add `topics` or `genre` as wikilink lists when useful.
- Keep original external IDs such as `imdbId` or `isbn` only when known.

## Rating Separation

- User rating: `rating`.
- IMDB score: `scoreImdb`.
- Rotten Tomatoes score: `scoreRT`.
- Goodreads score: `scoreGr`.

Never copy an external score into `rating`.

## Content Rules

- External article body belongs in `剪藏/`.
- Object metadata belongs in `参考文献/`.
- Keep source attribution visible in frontmatter.
- Link authors, works, people, places, topics, and categories.
- Use concise summaries if full content is unavailable or not appropriate to store.

## Do Not

- Do not invent missing metadata.
- Do not omit source URLs.
- Do not put copied article text in root.
- Do not overwrite user notes with clipped external content.
- Do not store login-only, private, or secret material unless explicitly requested and safe.

## Verify

- Destination matches source type.
- `url` is present for web sources.
- Main `categories` is present.
- External scores and user ratings are separated.
- No secrets, cookies, tokens, or private keys are saved.

For full context, read `AI使用手册/04 日常工作流与维护节律.md` and `AI使用手册/06 作者原文与资料索引.md`.

