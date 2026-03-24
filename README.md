# memory-persistence-skill

> Built by **[Artur Ferreira](https://github.com/arturseo-geo)** · **[thegeolab.net](https://thegeolab.net)** · [𝕏 @TheGEO_Lab](https://x.com/TheGEO_Lab) · [LinkedIn](https://linkedin.com/in/arturgeo) · [Reddit](https://www.reddit.com/user/Alternative_Teach_74/)

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)
![Patterns](https://img.shields.io/badge/patterns-6-orange)
![Claude Code](https://img.shields.io/badge/Claude_Code-skill-blueviolet)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/arturseo-geo/memory-persistence-skill/blob/main/CONTRIBUTING.md)

Cross-session memory and persistent agent knowledge for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Covers 6 memory patterns from simple CLAUDE.md injection to graph-based entity memory and MCP vector search, plus 7 retrieval strategies scaled by memory size.

## Who This Is For

- **Claude Code users** tired of re-explaining context every session
- **Agent builders** who need persistent knowledge across conversations
- **Teams** who want shared project memory that survives compaction
- **Anyone building AI agents** who needs a reference for memory architectures

## What Makes This Different

Most memory guides cover one approach. This skill covers the full spectrum with clear guidance on when to use each:

- ✅ **6 memory patterns** — from zero-config CLAUDE.md to production MCP vector search
- ✅ **7 retrieval strategies** — scaled by memory size (50 entries → 5,000+)
- ✅ **Hooks integration** — auto-save memory on Stop, PreToolUse, PostToolUse events
- ✅ **Anti-pattern guide** — common mistakes that corrupt or bloat memory
- ✅ **Graph-based memory** — entity relationships, not just key-value storage
- ✅ **Production-tested** — patterns used daily across 5 production tools at The GEO Lab

## Memory Patterns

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
| Importance threshold | < 1,000 |
| Decay scoring | < 1,000 |
| Combined scoring | < 5,000 |
| Semantic search (MCP) | 5,000+ |

## Install

```bash
# Clone
git clone https://github.com/arturseo-geo/memory-persistence-skill.git ~/.claude/skills/memory-persistence

# Or install all 12 skills at once
git clone https://github.com/arturseo-geo/claude-code-skills.git
cp -r claude-code-skills/skills/memory-persistence ~/.claude/skills/
```

## File Structure

```
memory-persistence-skill/
├── SKILL.md                  — Core skill: 6 patterns, retrieval, anti-patterns, quick reference
├── references/
│   ├── patterns.md           — Memory architecture patterns: append-only, key-value, graph, hybrid
│   ├── claude-md.md          — CLAUDE.md as memory: locations, size budget, router pattern
│   ├── hooks.md              — Stop/PreToolUse/PostToolUse hooks for auto-save and auto-load
│   └── retrieval.md          — Retrieval strategies: recency, type filter, decay, semantic search
└── .github/                  — Issue templates and PR template
```

## Related Repos

- [claude-code-skills](https://github.com/arturseo-geo/claude-code-skills) — Full collection of 12 skills
- [context-engineering-skill](https://github.com/arturseo-geo/context-engineering-skill) — Companion skill for context window management

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. Claude Code evolves quickly — issues and PRs welcome.

---

Built and maintained by **[Artur Ferreira](https://github.com/arturseo-geo)** · **[thegeolab.net](https://thegeolab.net)** · [MIT License](LICENSE)
