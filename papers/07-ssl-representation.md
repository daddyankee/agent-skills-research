# SSL: Scheduling-Structural-Logical Representation for Agent Skills

**Authors:** Liang, Wang, Liang, Liu
**Link:** [arXiv:2604.24026](https://arxiv.org/abs/2604.24026)
**Date:** Apr 2026

## Core Contribution

First structured representation for agent skill artifacts. Converts prose SKILL.md files into machine-actionable structures.

## The SSL Decomposition

- **Scheduling signals** — when and in what order skills should run
- **Scene-level execution structure** — step-by-step procedural breakdown
- **Logic-level evidence** — action dependencies and resource use

## Key Results

| Metric | Text baseline | SSL | Improvement |
|--------|--------------|-----|-------------|
| Skill Discovery MRR@50 | 0.649 | 0.729 | +12.3% |
| Risk Assessment F1 | 0.409 | 0.509 | +24.4% |

Uses an LLM normalizer to convert text skills to SSL representation.

## Why It Matters

Directly addresses the gap between human-readable SKILL.md and machine-actionable execution. Shows that structured parsing of skill files measurably improves both discovery and safety.
