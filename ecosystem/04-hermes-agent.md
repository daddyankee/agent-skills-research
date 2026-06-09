# Hermes Agent — Skills System + SOUL.md

**Vendor:** Nous Research

## How It Works

Two separate subsystems: identity (SOUL.md) vs. capability (skills).

## SOUL.md

Durable persona file at `~/.hermes/SOUL.md`. Replaces built-in identity in system prompt. Defines tone, style, values. Not for project instructions (those go in AGENTS.md).

## Skills System

Directory: `~/.hermes/skills/<category>/<skill-name>/SKILL.md`

**Progressive disclosure (4 tiers — best in class):**

| Tier | What's loaded | When |
|------|--------------|------|
| 0 | Category names + counts | Session start |
| 1 | Name + description | On relevant context |
| 2 | Full SKILL.md + linked file list | On activation |
| 3 | Individual supporting file | On demand |

## Unique Features (not found elsewhere)

- **Agent self-improvement:** agent creates, edits, patches, deletes skills via `skill_manage()` tool
- **Security scanner** (`skills_guard.py`) — regex-based across 9 threat categories (80+ patterns)
- **Trust model:** builtin → trusted org → community → agent-created, each with different install policies
- **Platform filtering:** skills hidden on incompatible platforms
- **Conditional activation:** `fallback_for_toolsets`, `requires_toolsets` fields
- **Secrets management:** `required_environment_variables` with prompts for missing values
- **Config injection:** `metadata.hermes.config` for non-secret settings
- **Atomic writes** via tempfile + rollback on security scan failure
- **Slash command invocation** and session preloading (`--skill <name>`)
