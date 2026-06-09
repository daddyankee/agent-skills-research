# Claude Code — CLAUDE.md + SKILL.md

**Vendor:** Anthropic

## How It Works

Two-tiered file system:
- **CLAUDE.md** — project-level instructions (per-project or user-level)
- **SKILL.md** — self-contained capability packages in `.claude/skills/<name>/SKILL.md`

## Loading Order

Hierarchical merge (no override — all concatenated):
1. Managed policy (`/etc/claude-code/CLAUDE.md`)
2. User instructions (`~/.claude/CLAUDE.md`)
3. Project instructions (`./CLAUDE.md`)
4. Local overrides (`./CLAUDE.local.md` — gitignored)
5. Directory tree walk from filesystem root → CWD

## Key Patterns

- **Progressive disclosure** (3 levels): metadata (~100 tokens) → full instructions on activation → deep references on demand
- **`@path` imports** inside CLAUDE.md reference other files (up to 4 hops)
- **Auto-memory:** agent writes notes to per-repo file, re-injected every session
- **No algorithmic routing:** skill selection via LLM forward pass reading descriptions (no embeddings/classifiers)

## Limitations

- Static skills (agent cannot create or modify)
- No built-in security scanner
- No trust model
- No version field (in earlier implementations)
