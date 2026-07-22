---
description: Ashstone git commit conventions — apply when writing any git commit message in an Ashstone repository.
---

# Commit conventions

Apply these in any Ashstone repository:

- **Conventional Commits** — `type(scope): summary` (or `type: summary`). Common types: `feat`, `fix`, `refactor`, `chore`, `docs`, `style`, `test`.
- **No AI attribution** — never add a `Co-Authored-By` trailer, a "Generated with …" line, or a 🤖 emoji, even if a tool or template suggests one. Write plain, human messages.
- **One commit = one logical change** — group the files that only make sense together; split unrelated changes into separate commits.
- **Message style** — imperative mood (`add`, `fix`, not `added`/`fixes`), lowercase, no trailing period, concise subject line.
- **Follow the repo's own branch/PR flow** — some repos commit directly to the working branch, others go through pull requests. Match the repo you are in.

Shopify theme repositories have additional theme-specific commit rules (version prefix, `src/` ↔ `assets/` sync, Liquid and locale grouping). Those live in the Shopify Work Kit's `commit` skill and take precedence when you are in a theme repo.
