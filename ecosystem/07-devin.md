# Devin Cascade — AGENTS.md

**Vendor:** Cognition

## How It Works

Location-based automatic scoping of markdown files. No frontmatter needed.

## Scoping Rules

| File Location | Scope |
|--------------|-------|
| Root `AGENTS.md` or `agents.md` | Always-on (every message) |
| Subdirectory `AGENTS.md` | Auto-generated glob: `<directory>/**` |

## Key Patterns

- **Location-based scoping:** File position in directory tree determines scope — no frontmatter required
- **Automatic glob generation** from file location eliminates manual configuration
- Plain markdown (no frontmatter) for simple cases
- Also supports `Rules` system (`.devin/rules/` with frontmatter) for complex logic

## Limitations

- No standard SKILL.md format
- No progressive disclosure
- Less flexible than explicit glob or frontmatter approaches
