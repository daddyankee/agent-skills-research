# Ratchet: A Minimal Hygiene Recipe for Self-Evolving LLM Agents

**Authors:** Zhang, Cui, Wang, Li, Qiu, Zhu, He
**Link:** [arXiv:2605.22148](https://arxiv.org/abs/2605.22148)
**Date:** May 2026

## Core Contribution

Solves the problem that LLM-authored skills don't improve performance. Introduces lifecycle management as the bottleneck, not skill authoring.

## Key Finding

- LLM-authored skills deliver **+0.0pp** over baselines
- Human-curated skills deliver **+16.2pp**
- The bottleneck is **lifecycle management**, not skill authoring ability

## The Ratchet Recipe (4 hygiene mechanisms)

1. **Outcome-driven retirement** — delete skills that don't improve task outcomes
2. **Bounded active-cap** — limit how many skills are active at once (token budget)
3. **Meta-skill authoring guidance** — give the agent rules for writing better skills
4. **Pattern canonicalization** — normalize similar skills into canonical forms

**Results:** +0.328 rolling-mean gain on MBPP+ hard-100 benchmark.

## Why It Matters

Proves that more skills ≠ better performance. Skill quality and lifecycle management matter more than quantity. Directly relevant to building skill systems that don't degrade over time.
