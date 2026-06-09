# AIP: A Graph Representation for Learning and Governing Agent Skills

**Authors:** Blumenfeld & Webber
**Link:** [arXiv:2606.04781](https://arxiv.org/abs/2606.04781)
**Date:** Jun 2026

## Core Contribution

Models skills as **directed execution graphs** with schema-validated YAML. Turns skill improvement from fragile prose rewriting into a measurable tuning loop.

## The AIP Format

Skills become directed graphs with:
- Nodes = actions/steps
- Edges = control flow (sequence, condition, parallel)
- Schema-validated YAML (not free-text markdown)

## Key Results

| Metric | Prose baseline | AIP compiled | Improvement |
|--------|---------------|--------------|-------------|
| Task reward (Claude Sonnet) | 0.60 | 0.71 | +18% |
| Pass rate | 53% | 67% | +26% |

One case: a failure recovered from 0/5 to 5/5 by debugging the AIP graph.

## Why It Matters

Complementary to SSL. Where SSL parses existing SKILL.md into structure, AIP proposes a new YAML-native input format. Both show structured representations outperform free-text.
