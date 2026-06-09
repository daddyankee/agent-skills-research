# agentskills.io — Open Standard Specification

**Publisher:** Anthropic (open standard)

## The Standard

Defines the SKILL.md format as an open, tool-agnostic standard at [agentskills.io](https://agentskills.io/).

## Directory Structure

```
<skill-name>/
├── SKILL.md        # Required
├── scripts/        # Optional
├── references/     # Optional
└── assets/         # Optional
```

## Required Frontmatter

| Field | Constraint |
|-------|-----------|
| `name` | lowercase, hyphens only, max 64 chars |
| `description` | max 1024 chars |

## Optional Frontmatter

`license`, `compatibility`, `metadata`, `allowed-tools` (experimental)

## Progressive Disclosure Model

3 levels: metadata → instructions → resources

## Adopted By

Claude Code, Codex CLI, Gemini CLI, GitHub Copilot (via VS Code), Cursor (partial), Hermes Agent, Cline, Windsurf, OpenCode

## What's NOT Standardized (tool-specific extensions)

- Claude Code's `context: fork` for subagent execution
- Codex's `openai.yaml` metadata
- Cursor's native discovery mechanism
- Hermes Agent's security scanning, trust model, platform filtering, self-improvement
