# Cursor — .cursorrules / .cursor/rules/*.mdc

**Vendor:** Cursor (Anysphere)

## How It Works

Evolved from single `.cursorrules` file → directory of `.mdc` files with YAML frontmatter.

## File Format

```
.cursor/rules/<name>.mdc
```

```yaml
---
description: "TypeScript conventions"
alwaysApply: true
globs: ["src/components/**/*.tsx"]
---
```

## Four Activation Modes

| Mode | Frontmatter | When It Loads |
|------|-------------|--------------|
| Always Apply | `alwaysApply: true` | Every request |
| Apply Intelligently | `description` only | Agent decides relevance |
| Apply to Files | `globs: [...]` | When matching files in context |
| Manual | No flags | `@rule-name` invocation |

## Key Patterns

- **Glob-scoped conditional activation** — rules only load for relevant files (saves tokens)
- **Intelligent mode** — LLM decides relevance from description
- **Multi-file composition** — one rule per concern, composable
- Clean distinction between 4 rule types via frontmatter

## Limitations

- Full rule content loaded when activated (no progressive disclosure)
- No standard skill format (later adopted agentskills.io format)
- No agent-managed creation
