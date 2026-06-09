# Cline — .clinerules/

**Vendor:** Cline (community)

## How It Works

Multi-format rule detection with conditional path-based activation.

## Rule Sources Detected

- `.clinerules/` (primary — all `.md` and `.txt` files combine)
- `.cursorrules` (inherited from Cursor)
- `.windsurfrules` (inherited from Windsurf)
- `AGENTS.md` and `~/.agents/AGENTS.md` (cross-tool standard)

## Conditional Rules

Via YAML frontmatter `paths` field:

```yaml
---
paths:
  - "src/components/**"
  - "src/hooks/**"
---
```

## Key Patterns

- **Multi-tool rule auto-detection** — reads Cursor, Windsurf, and AGENTS.md files without config
- **Toggle on/off** individual rules from Rules panel
- **Conditional activation** via `paths` glob in frontmatter
- **Global rules** per OS (e.g. `~/Documents/Cline/Rules` on macOS)
- Workspace rules > global rules for conflict resolution

## Limitations

- No skills system (no SKILL.md)
- No progressive disclosure
- No agent-managed creation
- Simpler flat file approach
