# Evaluating AGENTS.md: Are Repository-Level Context Files Helpful?

**Authors:** Gloaguen, Mündler, Müller, Raychev, Vechev
**Link:** [arXiv:2602.11988](https://arxiv.org/abs/2602.11988)
**Date:** Feb 2026

## Core Contribution

Rigorous evaluation of AGENTS.md files across multiple coding agents and LLMs.

## Key Result

**Context files reduce task success rates** while increasing inference cost by **>20%.**

- Both LLM-generated and developer-provided context files encourage broader exploration
- This broader exploration does **not** translate to better outcomes
- Recommendation: put **only minimal requirements** in context files

## Why It Matters

Important counterpoint. The conventional wisdom is "more context = better." This paper suggests the opposite — context files can distract or misdirect agents. Must-read before designing a skill/context system.
