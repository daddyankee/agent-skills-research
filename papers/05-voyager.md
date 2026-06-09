# Voyager: An Open-Ended Embodied Agent with LLMs

**Authors:** Wang, Xie, Jiang, Mandlekar, Xiao, Zhu, Fan, Anandkumar
**Link:** [arXiv:2305.16291](https://arxiv.org/abs/2305.16291)
**Date:** May 2023

## Core Contribution

**Seminal work** on skill libraries for LLM agents. First demonstration of open-ended lifelong learning in an LLM agent.

## Key Findings

- **Automatic curriculum** — agent sets its own goals based on current capability
- **Ever-growing skill library** — skills stored as executable code, discovered and saved during play
- **Iterative prompting** — environment feedback refines skill execution
- Results in Minecraft:
  - 3.3× more items collected
  - Up to 15.3× faster tech tree progression
  - Learned 63 distinct skills over 500+ iterations

## Why It Matters

This is the origin paper for "skill libraries." Every subsequent skill system (SKILL.md, etc.) traces back to this concept. The automatic curriculum + skill accretion loop is the model for self-improving agents.
