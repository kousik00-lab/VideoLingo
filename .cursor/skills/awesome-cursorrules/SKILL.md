---
name: awesome-cursorrules
description: Browse and apply Cursor project rules from the awesome-cursorrules catalog. Use when selecting, copying, or customizing .mdc rules for this project or when the user asks about Cursor rules, coding standards, or framework-specific guidance.
---

# Awesome Cursor Rules

Curated catalog of 250+ Cursor Project Rules (`.mdc` files) from [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules).

## Local Catalog

The full rule catalog is vendored at:

```
.cursor/skills/awesome-cursorrules/repo/rules/
```

Browse `repo/README.md` for the categorized index with links to every rule.

## When to Use

- User asks to add, update, or pick Cursor rules for a stack or language
- You need framework-specific coding standards (Python, Next.js, FastAPI, etc.)
- User references awesome-cursorrules or wants community Cursor rule templates
- Setting up or expanding `.cursor/rules/` for this project

## Workflow

1. Identify the target stack, language, or workflow from the user's request.
2. Search `repo/rules/` by filename or scan `repo/README.md` categories.
3. Read the matching `.mdc` file before applying it.
4. Copy chosen rules into `.cursor/rules/` and customize for this project.
5. Set `globs` and `alwaysApply` in frontmatter to match intended scope.

## Rule Format

Each rule file uses YAML frontmatter:

```yaml
---
description: One-line summary of what this rule helps Cursor do
globs: **/*.py
alwaysApply: false
---
```

- `description` — shown to Cursor and contributors
- `globs` — file patterns where the rule auto-attaches
- `alwaysApply: true` — only for universal project guidance

## VideoLingo Defaults

Rules already applied in this project:

| Rule | Scope |
|------|-------|
| `videolingo.mdc` | Project-specific conventions (always on) |
| `python-llm-ml-workflow.mdc` | Python / LLM / Streamlit work |

To add more rules, copy from `repo/rules/` into `.cursor/rules/` and adjust frontmatter.

## Categories (quick reference)

- **Language-Specific**: `python*.mdc`, `typescript*.mdc`, `java*.mdc`, …
- **Frontend**: `nextjs*.mdc`, `react*.mdc`, `vue*.mdc`, …
- **Backend**: `fastapi*.mdc`, `django*.mdc`, `flask*.mdc`, …
- **Testing**: `pytest*.mdc`, `playwright*.mdc`, …
- **Security**: `security-devsecops-ssdls-appsec.mdc`
- **Documentation**: `readme-best-practices*.mdc`, `how-to-documentation*.mdc`

## Guardrails

- Do not copy every rule — pick rules that match the active task or codebase area.
- Customize copied rules for VideoLingo conventions in `videolingo.mdc`.
- Prefer scoped rules (`alwaysApply: false` + specific `globs`) over blanket rules.
- Keep upstream attribution when copying from the catalog.
