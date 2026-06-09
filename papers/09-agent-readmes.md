# Agent READMEs: An Empirical Study of Context Files for Agentic Coding

**Authors:** Chatlatanagulchai, Li, Kashiwa, Reid et al.
**Link:** [arXiv:2511.12884](https://arxiv.org/abs/2511.12884)
**Date:** Nov 2025

## Core Contribution

First large-scale empirical study of agent context files (AGENTS.md, CLAUDE.md, etc.).

## Key Findings

- Analyzed **2,303 files from 1,925 repositories**
- Context files are complex, **evolving artifacts** with frequent small additions
- Content analysis across **16 instruction types**:

| Instruction Type | Prevalence |
|-----------------|-----------|
| Build/run commands | 62.3% |
| Implementation guidance | 69.9% |
| Architecture description | 67.7% |
| Security/performance reqs | **14.5%** |

- Highlights gap in non-functional guardrails (security, performance)

## Why It Matters

First empirical grounding for what developers actually put in context files. The security gap is notable — most context files don't constrain agent behavior on safety.
