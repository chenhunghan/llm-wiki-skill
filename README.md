# llm-wiki-skill

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for building and maintaining a persistent, compounding knowledge base as interlinked markdown files — based on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

Instead of RAG (which rediscovers knowledge from scratch on every query), the wiki compiles knowledge once and keeps it current. The LLM handles all the grunt work — summarizing, cross-referencing, filing, and bookkeeping.

## Install

```bash
npx skills add chenhunghan/llm-wiki-skill
```

### Prerequisites

This skill uses [`mdg`](https://github.com/chenhunghan/markdown-grep) (markdown-grep) for searching the wiki:

```bash
curl -fsSL https://raw.githubusercontent.com/chenhunghan/markdown-grep/main/install.sh | bash
```

## What it does

**Ingest** sources, **query** compiled knowledge with `mdg grep`, **lint** for contradictions and stale claims, and **maintain** the wiki's index and log.

## Credits

- Idea and architecture: [Andrej Karpathy](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- Wiki search: [`mdg`](https://github.com/chenhunghan/markdown-grep) (markdown-grep)

## License

Apache 2.0
