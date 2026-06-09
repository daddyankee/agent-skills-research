# SKILL.md Ecosystem Repos

Repositories that implement or curate the SKILL.md agent skills format.

| Repo | Stars | Description |
|------|-------|-------------|
| [anthropics/skills](https://github.com/anthropics/skills) | 148k ★ | Official Anthropic skill catalog. Skills for PDF, DOCX, API integration. Definitive reference for the format. Apache 2.0. |
| [mattpocock/skills](https://github.com/mattpocock/skills) | 122k ★ | "Skills for Real Engineers." `/tdd`, `/grill-me`, `/diagnose`, `/prototype`. Each skill does one thing well. Small, composable, pragmatic. MIT. |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 49.3k ★ | Production-grade engineering workflow skills: `/spec`, `/plan`, `/build`, `/test`, `/review`, `/ship`. 23 skills with 7 slash commands. Gold standard for engineering workflow. MIT. |
| [openai/skills](https://github.com/openai/skills) | 21.7k ★ | OpenAI's skill catalog for Codex CLI. Three tiers: System (auto-load), Curated (install by name), Experimental. |
| [microsoft/skills](https://github.com/microsoft/skills) | 2.5k ★ | 174 domain-specific skills for Azure SDK, .NET, Python, TypeScript. Includes MCP configs, agent templates, symlink-based multi-agent setups. |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | 2.2k ★ | Supabase official skills for Postgres, Auth, Edge Functions. 18+ agent compatibility. Well-structured with release management and `.well-known` URI discovery. |
| [alexander-kastil/skills-collection](https://github.com/alexander-kastil/skills-collection) | ~2 ★ | 860+ aggregated skills from official sources + community. Broadest single collection. |

## Key Pattern

Best skills are **single-purpose, composable, and well-documented** with clear triggering conditions. The slash-command pattern (`/skill-name`) is the dominant UX.
