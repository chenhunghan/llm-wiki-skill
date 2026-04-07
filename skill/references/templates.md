# Wiki Templates

Use these when initializing a new wiki. Adapt SCHEMA.md to the user's domain.

## SCHEMA.md

```markdown
# Wiki Schema

## Domain
[What this wiki covers — e.g., "AI/ML research", "personal health", "startup intelligence"]

## Conventions
- File names: lowercase, hyphens, no spaces (e.g., `transformer-architecture.md`)
- Every wiki page starts with YAML frontmatter:
  ---
  title: Page Title
  created: YYYY-MM-DD
  updated: YYYY-MM-DD
  type: entity | concept | comparison | query | summary
  tags: [tag1, tag2]
  sources: [raw/articles/source-name.md]
  ---
- Use [[wikilinks]] to link between pages
- When updating a page, always bump the `updated` date
- Every new page must be added to index.md
- Every action must be appended to log.md
```

## index.md

```markdown
# Wiki Index

> Every wiki page with a one-line summary, organized by category.

## Entities

## Concepts

## Comparisons

## Queries
```

## log.md

```markdown
# Wiki Log

> Append-only. Format: `## [YYYY-MM-DD] action | subject`
> Actions: ingest, update, query, lint, create, delete

## [YYYY-MM-DD] create | Wiki initialized
- Domain: [domain]
- Structure created with SCHEMA.md, index.md, log.md
```
