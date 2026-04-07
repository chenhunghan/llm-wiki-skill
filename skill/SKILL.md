---
name: llm-wiki
description: |
  Karpathy's LLM Wiki — a persistent, compounding knowledge artifact maintained entirely by the LLM.
  Drop in sources, query compiled knowledge with `mdg grep`, lint for contradictions and stale claims.
  Use this skill whenever the user mentions wiki, knowledge base, research notes, ingesting articles
  or papers, querying accumulated knowledge, maintaining interlinked markdown notes, or wants to build
  a personal/team knowledge system — even if they don't say "wiki" explicitly.
compatibility: Requires `mdg` CLI (markdown-grep). Install with `curl -fsSL https://raw.githubusercontent.com/chenhunghan/markdown-grep/main/install.sh | bash`
---

# LLM Wiki

A persistent, compounding knowledge artifact made of interlinked markdown files,
maintained entirely by the LLM. Based on
[Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

With RAG the LLM rediscovers knowledge from scratch on every question — nothing
is built up. The wiki flips this: knowledge is compiled once and kept current.
The connections between documents are as valuable as the documents themselves.

The human handles sourcing, exploration, and asking the right questions. The LLM
handles all the grunt work — summarizing, cross-referencing, filing, and
bookkeeping. The wiki stays maintained because the cost of maintenance is near zero.

## Wiki Location

```bash
WIKI="${LLM_WIKI_PATH:-$HOME/.llm-wiki}"
```

## Architecture

```
$WIKI/
├── SCHEMA.md        # Conventions, structure, domain config
├── index.md         # Content catalog — every page, one-line summary
├── log.md           # Append-only chronological action log
├── raw/             # Immutable sources (articles/, papers/, transcripts/, assets/)
├── entities/        # People, orgs, models, tools
├── concepts/        # Ideas, topics
├── comparisons/     # Side-by-side analyses
└── queries/         # Filed query results worth keeping
```

**Raw sources** — immutable. Read but never modify.
**The wiki** — LLM-owned markdown. Create, update, cross-reference freely.
**The schema** — `SCHEMA.md` defines structure and conventions for the domain.

See `references/templates.md` for SCHEMA.md, index.md, and log.md templates.

## Core Operations

### 1. Ingest

Drop a new source into the raw collection and integrate it.

1. Capture: URL via WebFetch → `raw/articles/`, local file → copy into `raw/`, paste → save to `raw/`
2. Discuss takeaways with the user
3. Write/update entity, concept, and summary pages with `[[wikilinks]]` across them
4. Update `index.md` and append to `log.md`
5. Run `mdg index` to update the search index
6. Report every file created or updated

A single source might touch 10-15 pages — this is the compounding effect. Ask
before mass-updating if an ingest would touch 10+ existing pages.

### 2. Query

Ask questions against the wiki. Search, read, synthesize, cite.

1. Read `index.md` to identify relevant pages
2. Search with `mdg grep` (see `references/mdg-patterns.md`)
3. Read the most relevant pages in full
4. Synthesize an answer from compiled knowledge
5. File substantial answers back as pages in `queries/` or `comparisons/`
6. Update `log.md`

### 3. Lint

Health-check the wiki for rot:

- **Contradictions** between pages on the same topic
- **Orphan pages** with no inbound `[[wikilinks]]`
- **Stale claims** — old `updated` dates relative to newer sources
- **Data gaps** — referenced `[[wikilinks]]` with no target page
- **Index completeness** — every page must appear in `index.md`

Report findings with file paths and suggested actions. Append to `log.md`.

### 4. Maintenance

Humans abandon wikis because the maintenance burden grows faster than the value.

- Keep `index.md` current — read it first for every query
- Keep `log.md` append-only — log every action with a date
- Run `mdg index --force` after bulk changes; `mdg status` to check health
- Watch `log.md` for patterns — frequent updates to the same page signals a need to restructure

## Pitfalls

- Never modify `raw/` — sources are immutable
- Always update `index.md` and `log.md` — this is the bookkeeping that makes everything work
- No orphan pages — every page links to at least one other
- Frontmatter required on every wiki page
- Keep pages scannable in 30 seconds; split deep dives into their own pages
