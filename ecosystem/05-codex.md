# OpenAI Codex — AGENTS.md

**Vendor:** OpenAI

## How It Works

Hierarchical override chain with per-directory instruction files.

## Discovery Precedence

1. **Global:** `~/.codex/AGENTS.override.md` → `~/.codex/AGENTS.md` (first non-empty)
2. **Project:** Walk from git root → CWD, checking `AGENTS.override.md` → `AGENTS.md` per directory
3. **Merge:** Concatenated root → current (later files override earlier)

## Key Patterns

- **`AGENTS.override.md`** — gitignored override file beside base AGENTS.md. Allows temporary overrides without deleting the base file.
- **Configurable fallback filenames** via `project_doc_fallback_filenames` in `config.toml`
- **Size limit:** `project_doc_max_bytes` (default 32 KiB)
- **Separate `CODEX_HOME`** env var for different profiles
- Stops searching at CWD (enables nested directory overrides)

## Limitations

- No SKILL.md support natively
- No progressive disclosure
- No agent-managed creation
- No security scanner
