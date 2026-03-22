# memory-persistence-skill

> **Also available as part of [claude-code-skills](https://github.com/arturseo-geo/claude-code-skills)** — a collection of 12 production-tested skills for Claude Code.

> Built by **[Artur Ferreira](https://github.com/arturseo-geo)** @ **[The GEO Lab](https://thegeolab.net)**
> [X @TheGEO_Lab](https://x.com/TheGEO_Lab) · [LinkedIn](https://linkedin.com/in/arturgeo) · [Reddit](https://www.reddit.com/user/Alternative_Teach_74/)

![Licence](https://img.shields.io/badge/licence-MIT-green)
![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blueviolet)

Implement cross-session memory, persistent agent knowledge, and session continuity for Claude Code. Covers six memory patterns from simple CLAUDE.md injection to graph-based entity memory and MCP vector search.

## Install

```bash
git clone https://github.com/arturseo-geo/memory-persistence-skill.git ~/.claude/skills/memory-persistence
```

## File Structure

- `SKILL.md` — Core skill instructions: six memory patterns, retrieval strategies, anti-patterns, quick reference
- `references/patterns.md` — Memory architecture patterns: append-only log, key-value, graph-based, hybrid
- `references/claude-md.md` — CLAUDE.md as memory: file locations, size budget, router pattern, team vs. personal
- `references/hooks.md` — Stop, PreToolUse, PostToolUse hooks for auto-saving and auto-loading memory
- `references/retrieval.md` — Retrieval strategies: recency, type filter, importance threshold, decay scoring, semantic search, compaction
- `.github/ISSUE_TEMPLATE/bug-report.md` — Bug report template
- `.github/ISSUE_TEMPLATE/platform-update.md` — Claude Code update template
- `.github/pull_request_template.md` — Pull request template
- `CONTRIBUTING.md` — Contribution guidelines
- `SECURITY.md` — Security policy

## Memory Patterns Covered

| Pattern | Complexity | Best for |
|---|---|---|
| CLAUDE.md injection | Low | Stable facts, project config |
| Session summary files | Low | Resuming complex work |
| Append-only JSONL | Medium | Evolving agent knowledge |
| Graph-based memory | Medium | Entity relationships |
| Hooks (stop/pre/post) | Medium | Auto-save without user action |
| MCP memory servers | High | Production multi-user agents |

## Retrieval Strategies

| Strategy | Memory size |
|---|---|
| Load all | < 50 entries |
| Recency (tail -N) | < 200 |
| Type filter / key prefix | < 500 |
| Importance threshold | < 1000 |
| Decay scoring | < 1000 |
| Combined scoring | < 5000 |
| Semantic search (MCP) | 5000+ |

## Related Repos

- [claude-code-skills](https://github.com/arturseo-geo/claude-code-skills) — Full collection of 12 skills
- [mcp-wordpress-setup](https://github.com/arturseo-geo/mcp-wordpress-setup) — WordPress MCP server setup

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Claude Code evolves quickly — issues and PRs welcome.

## Acknowledgments

Built following the open-source best practice approach — reading community work for inspiration, writing original content, and crediting every source.

**Based on:**
- [Agent Skills specification](https://github.com/anthropics/skills) by Anthropic (Apache 2.0)

All skill content is original writing. No files were copied or adapted from any source.

## License

[MIT](LICENSE)
