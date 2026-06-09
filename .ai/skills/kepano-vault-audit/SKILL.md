---
name: kepano-vault-audit
description: Audit the kepano Obsidian Chinese vault for structural consistency. Use when checking links, YAML frontmatter, categories, templates, Base recall, directory placement, unresolved links, unused attachments, or secret/key leakage risks.
---

# Kepano Vault Audit

Use this skill to inspect and report issues before changing content. Prefer suggestions over broad automatic rewrites.

## Audit Areas

1. Directory role: file belongs in root, `参考文献/`, `剪藏/`, `日记/`, `分类/`, `模板/`, `模板/Bases/`, or `附件/`.
2. Frontmatter: YAML starts and ends correctly; dates use `YYYY-MM-DD`.
3. Categories: object notes include a main `categories` wikilink.
4. Templates: new object shapes match existing templates.
5. Bases: filters and embeds can recall intended files.
6. Wikilinks: important entities are linked; unresolved links are intentional or noted.
7. Secrets: no API keys, tokens, cookies, passwords, private keys, or credentials.

## Checks

- List files missing frontmatter only when frontmatter is expected.
- Find content notes under `模板/` or `分类/` that look misplaced.
- Find external articles outside `剪藏/`.
- Find reference objects outside `参考文献/`.
- Find `.base` files outside `模板/Bases/`.
- Check `![[base#View]]` embeds against existing Base view names.
- Check high-risk secret strings before any Git operation.

## Reporting

Report in three groups:

- **Must Fix**: broken YAML, missing source for clippings, secret exposure, broken Base embeds.
- **Should Fix**: missing `categories`, likely misplaced files, inconsistent date format.
- **Optional**: style improvements, extra links, naming refinements.

## Do Not

- Do not mass-rename files.
- Do not delete existing dead code or notes unrelated to the task.
- Do not resolve every red link automatically.
- Do not stage, commit, or push unless explicitly requested.

## Verify

- Audit commands do not mutate tracked content.
- Findings include exact file paths.
- Recommendations map to vault rules or a specific skill.
- Secret findings are redacted in summaries.

For full context, read `AI使用手册/05 AI 复刻协议.md`.

