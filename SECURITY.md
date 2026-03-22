# Security Policy

## Scope

This repository contains Claude Code skill files (Markdown instructions and reference data). It does not contain executable code, API keys, or authentication credentials.

## Reporting a Vulnerability

If you discover a security concern — for example, accidentally committed credentials, API keys, or sensitive data in any file — please report it privately:

1. **Do not** open a public issue
2. Email: arturseo-geo@users.noreply.github.com
3. Include: which file, what sensitive data, and how you found it

We will respond within 48 hours and remove the sensitive data immediately.

## What This Repo Should Never Contain

- API keys or tokens
- Account passwords or session cookies
- Personal data (emails, names, usage history)
- Private file paths containing usernames or system details
- Memory JSONL files with real project data
- Hook scripts containing hardcoded secrets

## Memory Security Considerations

When implementing memory persistence patterns from this skill:

- Never store secrets (API keys, passwords) in CLAUDE.md or memory.jsonl
- Add `.claude/memory.jsonl` to `.gitignore` if it may contain sensitive project details
- Review Stop hook output before committing — auto-extracted memories may capture sensitive context
- Use `.claude/CLAUDE.md` (gitignored) for personal notes, not project-root `CLAUDE.md` (committed)

## Supported Versions

| Version | Supported |
|---|---|
| Latest (main branch) | Yes |
| Older commits | Best-effort |
