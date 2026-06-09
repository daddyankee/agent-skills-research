# On the Impact of AGENTS.md Files on AI Coding Agent Efficiency

**Authors:** Lulla, Mohsenimofidi, Galster, Zhang, Baltes, Treude
**Link:** [arXiv:2601.20404](https://arxiv.org/abs/2601.20404)
**Date:** Jan 2026

## Core Contribution

Complementary study to Gloaguen et al. Analyzes 10 repositories and 124 pull requests.

## Key Results

| Metric | Without AGENTS.md | With AGENTS.md |
|--------|------------------|----------------|
| Median runtime | baseline | **Δ −28.64%** (faster) |
| Output tokens | baseline | **Δ −16.58%** (less) |
| Task completion | comparable | comparable |

## Relationship to Gloaguen Paper

Together the two papers paint a nuanced picture:
- AGENTS.md **improves efficiency** (Lulla) — agents waste fewer tokens
- AGENTS.md **doesn't improve success** and may hurt it (Gloaguen) — broader exploration but not better outcomes
- Possible explanation: context files constrain search space (efficiency) but can mislead (accuracy)

## Why It Matters

Shows the AGENTS.md question isn't settled. The tension between these two results is itself a research opportunity.
