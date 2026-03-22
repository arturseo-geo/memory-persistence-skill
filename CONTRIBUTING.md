# Contributing to memory-persistence-skill

Thank you for helping improve this skill. Memory persistence patterns evolve as Claude Code adds new features, and community contributions are the best way to keep this skill current.

## How to Contribute

### Reporting Issues

If you find incorrect information or a pattern that does not work:

1. Open an issue using the **Bug Report** template
2. Include which file and section has the problem
3. Describe what Claude did vs. what it should have done

### Claude Code Updates

If Claude Code changes behavior that affects memory patterns:

1. Open an issue using the **Claude Code Update** template
2. Link to the official changelog or documentation
3. Note which files in this repo need updating

### Adding New Patterns

To add a new memory pattern or retrieval strategy:

1. Add the pattern to the appropriate reference file in `references/`
2. Add a brief entry in `SKILL.md` under the relevant section
3. Include a working code example
4. Submit a PR with a clear description

## Pull Request Guidelines

- One pattern or topic per PR (keep changes focused)
- Include working code examples that can be tested
- Do not add promotional content or affiliate links
- Keep the same formatting style (Markdown tables, consistent headers)
- Test the skill with Claude Code if possible to verify it triggers correctly

## File Structure

| File | Purpose |
|---|---|
| `SKILL.md` | Main skill file — architecture overview, all six patterns, quick reference |
| `references/patterns.md` | Memory architecture patterns: append-only, graph, key-value, hybrid |
| `references/claude-md.md` | CLAUDE.md as memory: structure, size limits, router pattern |
| `references/hooks.md` | Stop, PreToolUse, PostToolUse hooks for auto-saving and auto-loading |
| `references/retrieval.md` | Retrieval strategies: recency, type filter, decay scoring, semantic search |

## Style Guide

- Use plain Markdown (no HTML)
- Tables for structured data (comparisons, limits, options)
- Bullet points for lists and notes
- Keep lines under 100 characters where practical
- Use `code` formatting for file names, commands, and exact values
- Bold for warnings and critical gotchas
- Include working code examples (Python or Bash) for every pattern

## Code of Conduct

Be respectful and constructive. This is a reference project — accuracy matters more than opinions. When in doubt, link to the source.
