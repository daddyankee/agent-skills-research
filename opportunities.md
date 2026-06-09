# Research & Experiment Opportunities

Gaps in the current landscape where novel work is possible.

## 1. Self-Evolving Skill Libraries with Validation

**Problem:** Ratchet shows LLM-authored skills deliver +0.0pp. Hermes Agent allows agent self-improvement but without validation.

**Experiment:** Add test-driven validation loop: agent writes skill → runs it against test tasks → measures success → iteratively improves. Measure whether validated self-authored skills outperform unvalidated ones.

## 2. Skill Format Translation Layer

**Problem:** No tool converts between `.cursor/rules/*.mdc`, `copilot-instructions.md`, `SKILL.md`, `.clinerules`.

**Experiment:** Build a bi-directional converter. One source of truth, multiple output formats. Measure fidelity loss between formats.

## 3. Structured Skill Compiler (SKILL.md → AIP/SSL)

**Problem:** SSL and AIP papers show structured representations outperform prose. But no compiler exists to convert standard SKILL.md files into these formats.

**Experiment:** Build a compiler that reads any SKILL.md file and outputs AIP execution graphs. Measure whether compiled skills outperform prose versions across multiple agent platforms.

## 4. Resolving the AGENTS.md Paradox

**Problem:** Gloaguen found context files hurt success; Lulla found they improve efficiency. These conflict.

**Experiment:** Controlled study varying context file quality, token budget, task complexity, and agent model. Identify conditions where context files help vs. hurt.

## 5. Skill Composition Orchestrator

**Problem:** No system automatically chains multiple skills for complex tasks. Skills are invoked individually.

**Experiment:** Build an orchestration layer that detects skill dependencies, orders them optimally, and composes them. Measure multi-skill task completion vs. single-skill baselines.

## 6. Distributed Trust & Signing for Skills

**Problem:** 26.1% of community skills have vulnerabilities (Xu & Yan). ClawHavoc campaign showed real supply-chain attacks.

**Experiment:** Design a decentralized signing and verification system for skills. Agents verify cryptographic signatures before loading. Measure overhead vs. security benefit.

## 7. Location-Based vs. Frontmatter-Based Scoping

**Problem:** Devin uses location-based scoping (no frontmatter); Cursor uses frontmatter globs. No comparison exists.

**Experiment:** Controlled experiment comparing location-based vs. explicit glob-based skill activation. Measure token savings, discovery accuracy, and developer preference.
