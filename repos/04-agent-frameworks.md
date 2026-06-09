# Agent Frameworks with File-Based Definitions

Frameworks that use YAML/markdown files to define agent behavior.

| Repo | Stars | Description |
|------|-------|-------------|
| [microsoft/agent-framework](https://github.com/microsoft/agent-framework) | 11.2k ★ | Full agent framework with **declarative YAML agent definitions**. Skills from files/code, multi-agent orchestration. `declarative-agents/` directory with samples. |
| [evalstate/fast-agent](https://github.com/evalstate/fast-agent) | 3.8k ★ | CLI-first agent framework with MCP/skill support. Agents defined as Python decorators with workflow patterns (chain, parallel, router, orchestrator). Blends code-defined agents with SKILL.md. |
| [oracle/agent-spec](https://github.com/oracle/agent-spec) | 371 ★ | **Declarative YAML/JSON specification language** for agentic systems. Framework-agnostic — adapters for LangGraph, AutoGen, CrewAI. Most formal approach to YAML-defined agents. |
| [jim-schwoobel/awesome_ai_agents](https://github.com/jim-schwoobel/awesome_ai_agents) | 1.8k ★ | Comprehensive list of 1,500+ AI agent resources, tools, benchmarks, frameworks. Broadest reference. |

## Key Pattern

Two approaches emerging: **framework-native** (microsoft/agent-framework with its own YAML schema) vs. **agnostic specification** (oracle/agent-spec that translates between frameworks). The skill ecosystem is trending toward agnostic formats.
