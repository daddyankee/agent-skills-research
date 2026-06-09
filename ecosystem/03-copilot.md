# GitHub Copilot — Custom Instructions

**Vendor:** GitHub / Microsoft

## How It Works

Multi-location instruction files with glob-pattern scoping.

## Three Instruction Types

| Type | Path | Scope |
|------|------|-------|
| Repository-wide | `.github/copilot-instructions.md` | All requests in repo |
| Path-specific | `.github/instructions/<name>.instructions.md` | `applyTo` glob patterns |
| Agent compatibility | `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` | Anywhere in project |

## Priority

Personal > Repository > Organization instructions.

## Key Patterns

- **`applyTo` glob frontmatter** for path-specific scoping
- **`excludeAgent` field** — exclude from code-review or cloud-agent
- **Auto-generation** — Copilot can generate instructions from repo analysis
- Structured YAML frontmatter for targeting specific agent types

## Limitations

- No full skill system (no SKILL.md natively)
- No progressive disclosure
- No agent-managed creation
