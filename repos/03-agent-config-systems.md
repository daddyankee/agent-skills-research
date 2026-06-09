# Agent Configuration Systems

Repositories implementing markdown-based agent configuration.

| Repo | Stars | Description |
|------|-------|-------------|
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 39.9k ★ | 500+ `.cursor/rules/*.mdc` files organized by framework, language, domain. Largest collection of scopable agent rules. Each rule is markdown with file-glob scope. |
| [github/awesome-copilot](https://github.com/github/awesome-copilot) | 34.7k ★ | Community-contributed agents, instructions, skills, hooks, workflows for GitHub Copilot. Multi-format: AGENTS.md, copilot-instructions.md, .github/skills/, plugins, hooks. |
| [agentsmd/agents.md](https://github.com/agentsmd/agents.md) | 22.1k ★ | The AGENTS.md open format standard. Simplest approach: one markdown file. Community-driven since original OpenAI spec. |
| [spencerpauly/awesome-cursor-skills](https://github.com/spencerpauly/awesome-cursor-skills) | ~1.5k ★ | Curated SKILL.md files for Cursor covering analytics, auth, testing, error tracking. Shows skills can cover infrastructure concerns (PostHog, Sentry, Stripe), not just coding. |

## Key Pattern

The field is converging on two approaches: **single file** (AGENTS.md / .cursorrules) for simplicity, and **multi-file scoped rules** (.cursor/rules/, .github/skills/) for granularity. The single-file approach has empirical studies (papers 10-11); the multi-file approach doesn't yet.
