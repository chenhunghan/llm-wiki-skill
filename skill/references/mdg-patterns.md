# mdg grep Patterns

Common search patterns for querying the wiki. `$WIKI` is the wiki root path.

## Basic Search

```bash
mdg grep "query terms" "$WIKI"
```

## Scoped Search

```bash
mdg grep "query terms" "$WIKI/entities/"
mdg grep "query terms" "$WIKI/concepts/"
mdg grep "query terms" "$WIKI/comparisons/"
```

## Useful Flags

```bash
# Context lines around matches
mdg grep -C 3 "query terms" "$WIKI"

# Recursive with line numbers
mdg grep -rn "query terms" "$WIKI"

# List matching files only
mdg grep -rl "query terms" "$WIKI"

# Count matches per file — find the most relevant page
mdg grep -rc "query terms" "$WIKI"

# Case-insensitive
mdg grep -ri "query terms" "$WIKI"

# Exact word boundary
mdg grep -rw "GPT" "$WIKI"

# Invert match — pages that DON'T mention something
mdg grep -rv "deprecated" "$WIKI/entities/"
```

## Lint Helpers

```bash
# Find all wikilinks
mdg grep -rn "\[\[" "$WIKI"

# Find pages referencing a specific entity
mdg grep -rl "[[entity-name]]" "$WIKI"
```

## Indexing

```bash
mdg index          # Build/update index
mdg index --force  # Full rebuild
mdg status         # Check index health
```
