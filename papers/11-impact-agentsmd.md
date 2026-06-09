# On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents

**Lulla, Mohsenimofidi, Galster, Zhang, Baltes, Treude**
**arXiv:2601.20404** — [abs](https://arxiv.org/abs/2601.20404) · [pdf](https://arxiv.org/pdf/2601.20404) · [html](https://arxiv.org/html/2601.20404v2)
**Submitted:** 28 Jan 2026 (v1) · **Revised:** 30 Mar 2026 (v2)
**Venue:** Journal Ahead Workshop (JAWs) 2026, Rio de Janeiro
**Subjects:** cs.SE, cs.AI, cs.ET, cs.HC
**ACM Classes:** D.2.3 (Coding Tools and Techniques), D.2.8 (Metrics)

---

## 1. The Problem

AI coding agents (Codex, Claude Code) are increasingly autonomous. They navigate repos, read files, and submit PRs. But their behavior depends heavily on context — and developers are starting to provide that context via **AGENTS.md** files: READMEs-for-agents that specify architecture, build commands, conventions, and constraints.

Adoption is massive: **60,000+ repositories** now have an AGENTS.md file.

But does it *actually help*? Prior work described the files' content and evolution (Chatlatanagulchai et al. 2025, Mohsenimofidi et al. 2026). No one had tested whether they change agent behavior in measurable ways. This paper closes that gap.

**Research Question:**
> Does the presence of an AGENTS.md file in the repository root reduce the resources required by an autonomous AI coding agent to complete a development task?

**Operationalized as:**
- Wall-clock time-to-completion (seconds)
- Token consumption (input, cached input, output, total)

---

## 2. Study Design

### Agent
- **OpenAI Codex** using `gpt-5.2-codex` — production-grade coding agent, the very tool for which AGENTS.md was first created.
- Lightweight Python wrapper for automation (code in online appendix).

### Repository Sampling (4-stage filter)

| Stage | Filter | Repos remaining |
|-------|--------|-----------------|
| 1 | Start: corpus from Mohsenimofidi et al. 2026 | 132 |
| 2 | Only repos with a single AGENTS.md at root (avoid multiple/conflicting files) | 89 |
| 3 | Only files containing actionable content: conventions, architecture, project description (LLM-classified + manually verified) | 26 |
| 4 | Random sample for tractability | **10** |

### Pull Request Selection (5 criteria)

From each repo, up to 15 merged PRs meeting ALL of:
1. **Size:** additions + deletions ≤ 100 LOC
2. **Scope:** ≤ 5 modified files
3. **Status:** merged only
4. **Temporal:** created and merged **after** AGENTS.md was introduced in that repo
5. **Change type:** code files only (no docs, config, version bumps)

**Final dataset: 124 pull requests across 10 repositories.**

### Experimental Setup (Paired Design)

For each PR:
1. Check out repo to the **pre-merge commit** (before the PR was applied).
2. Extract the AGENTS.md exactly as it existed at that commit.
3. Generate a standardized GitHub-issue-style task description using a local LLM (prompted with the PR diff + file tree).
4. **Run twice:**
   - **With AGENTS.md** — snapshot includes the extracted file
   - **Without AGENTS.md** — same snapshot, AGENTS.md removed
5. All other files identical. Task input identical. Repository state identical.

**Environment:** Isolated Docker containers. Fresh container per repo. No state reuse between tasks.

### Metrics Collected

Per run:
- Input tokens, cached input tokens, output tokens, total tokens
- Wall-clock time to final output (seconds)
- Manual sanity check on 50 random outputs confirmed non-trivial code changes (not degenerate/aborted)

---

## 3. Results

### Full Data Table

| Metric | Without AGENTS.md | With AGENTS.md | Absolute Diff | Δ% | Significant? |
|--------|:-:|:-:|:-:|:-:|:-:|
| **Wall-Clock Time (s)** | | | | | |
| Mean | 162.94 | 129.91 | 33.03 | 20.27% | * |
| Median | 98.57 | 70.34 | **28.23** | **28.64%** | * |
| Std Dev | 182.24 | 136.84 | 45.40 | 24.91% | |
| **Output Tokens** | | | | | |
| Mean | 5,744.81 | 4,591.46 | 1,153.35 | 20.08% | * |
| Median | 2,925.00 | 2,440.00 | **485.00** | **16.58%** | * |
| Std Dev | 6,987.74 | 5,161.67 | 1,826.06 | 26.13% | |
| **Input Tokens** | | | | | |
| Mean | 353,010.01 | 318,651.51 | 34,358.50 | 9.73% | |
| Median | 116,609.00 | 120,587.00 | -3,978.00 | -3.41% | |
| Std Dev | 654,603.95 | 510,776.51 | 143,827.43 | 21.97% | |
| **Cached Input Tokens** | | | | | |
| Mean | 328,877.31 | 296,078.73 | 32,798.58 | 9.97% | |
| Median | 103,424.00 | 104,448.00 | -1,024.00 | -0.99% | |
| Std Dev | 632,622.27 | 494,157.89 | 138,464.38 | 21.89% | |
| **Total Tokens** | | | | | |
| Mean | 687,632.13 | 619,321.70 | 68,310.43 | 9.93% | |
| Median | 223,707.00 | 226,582.00 | -2,875.00 | -1.29% | |
| Std Dev | 1,293,176.16 | 1,009,338.80 | 283,837.36 | 21.95% | |

* `*` = statistically significant at p < 0.05 via Wilcoxon signed-rank test.

### Interpretation

**1. Wall-clock time drops 20–29% with AGENTS.md.**
Median improvement (28.64%) is larger than mean (20.27%), meaning the benefit is consistent across tasks — not driven by outliers. The spread also shrinks (std dev drops 25%), indicating more predictable runtimes.

**2. Output tokens drop 16–20% with AGENTS.md.**
The agent generates less text/code to finish the same task. The mean reduction (20.08%) is larger than the median (16.58%), suggesting AGENTS.md primarily trims very high-cost runs rather than uniformly reducing all runs. This hints at fewer iterations/retries.

**3. Input tokens show negligible median change.**
Mean input tokens drop ~10%, but median is essentially flat (+3.4K or −3.4%). The AGENTS.md file itself adds tokens (a few hundred), and this likely offsets any reduction in exploratory context requests. The benefit is concentrated in the high-end tail.

**4. Task completion is NOT degraded.**
The sanity check on 50 random outputs confirmed non-trivial, reasonable code changes in both conditions. Efficiency gains are not from skipping work.

**5. Variance decreases.**
Std dev drops across all metrics, meaning AGENTS.md makes agent behavior more predictable — valuable for cost estimation and scheduling.

---

## 4. How AGENTS.md Achieves This (Authors' Speculation)

The authors do not analyze execution traces but offer plausible mechanisms:

1. **Reduced exploratory navigation** — AGENTS.md describes repo structure upfront, so the agent doesn't need to discover conventions by reading random files.
2. **Fewer planning iterations** — conventions and architecture are pre-specified, reducing the agent's need to reason about approach.
3. **Fewer repeated model requests** — less back-and-forth inferring project norms from examples.
4. **Constrained search space** — explicit constraints (don't touch `config/`, use this test framework, etc.) narrow the solution space.

These are hypotheses. The authors flag trace analysis as future work.

---

## 5. The Research Roadmap

The paper is short (5 pages) and explicitly positions itself as a **first step**. Section 5 lays out a detailed agenda:

### Direction 1: Expand empirical scope
- More repositories, larger/more diverse PRs (>100 LOC, >5 files)
- Multiple agent systems (Claude Code, Gemini, Copilot, Cline)
- Multiple model families and configurations
- Replicate to assess robustness against agent stochasticity

### Direction 2: Beyond efficiency
- **Correctness evaluation** — compare agent output against the original merged PR (not just sanity check)
- **Maintainability** — is agent-written code readable and idiomatic?
- **Alignment with developer intent** — does the agent do what the developer wanted?
- **File property analysis** — does specificity, organization, or workflow guidance in the AGENTS.md correlate with outcomes? What makes a *good* AGENTS.md?
- **Execution trace analysis** — *why* does AGENTS.md reduce time/tokens? Measure planning iterations, exploration depth, retry counts.

---

## 6. The Tension with Gloaguen et al. (Evaluating AGENTS.md)

This paper must be read alongside **Gloaguen et al. (arXiv:2602.11988)** which found that context files **reduce task success rates** while increasing inference cost by >20%.

| Dimension | Lulla et al. (this paper) | Gloaguen et al. |
|-----------|--------------------------|-----------------|
| Finding | AGENTS.md reduces time (−29%) and output tokens (−17%) | AGENTS.md reduces success rate, increases cost |
| Metric | Efficiency (time, tokens) | Effectiveness (task success) |
| Agent | Codex (gpt-5.2-codex) | Multiple (Codex, Claude Code, etc.) |
| Tasks | Small PRs (≤100 LOC, ≤5 files) | Diverse SWE-bench-style tasks |
| Design | Paired within-task (same PR, ±AGENTS.md) | Between-task (different tasks per condition) |
| Message | "AGENTS.md helps efficiency" | "AGENTS.md hurts effectiveness" |

**Possible reconciliation:**
- AGENTS.md constrains the agent, narrowing its exploration → faster, cheaper, but more likely to miss creative solutions or misinterpret intent.
- Context files help on **well-defined, small-scope tasks** (bug fixes, simple features) but hurt on **open-ended, large-scope tasks** (architecture decisions).
- The quality of the AGENTS.md matters — a poorly written file might mislead, a good one guides.
- Different agents use context differently (Codex vs. Claude Code have different prompt construction and tool-use patterns).

This tension is itself a research opportunity: what's the crossover point where context files stop helping and start hurting?

---

## 7. Implications

### For Practitioners
- **Add an AGENTS.md to your repo.** Even a simple one. The median 29% time reduction and 17% token savings are substantial.
- **Start small.** Focus on build commands, conventions, and architecture. You don't need a perfect file — the paper shows benefit from real-world files of varying quality.
- **Be aware of the paradox.** For complex tasks, context files might reduce success. Consider task complexity when deciding how much guidance to provide.

### For Researchers
- The Gloaguen-vs-Lulla tension needs resolving. Controlled factorial studies varying task complexity, file quality, and agent type are the next step.
- Execution trace analysis is the missing piece — we need to see *what the agent does differently* with and without context files.
- The field needs a benchmark for context file quality — not just presence/absence.

### For Tool Builders
- Efficiency gains suggest context files should be a first-class feature, not an afterthought.
- Progressive loading (load metadata first, full content on activation) could maintain benefits while reducing input token overhead.
- Automatic AGENTS.md generation from repo analysis (Copilot already does this) could bootstrap adoption.

---

## 8. Key Quotes

> *"The presence of AGENTS.md is associated with a lower median runtime (Δ 28.64%) and reduced output token consumption (Δ 16.58%), while maintaining a comparable task completion behavior."*

> *"The AGENTS.md format has been adopted by more than 60,000 repositories to date."*

> *"The close alignment between mean and median improvements indicates that the reduction is not driven solely by a small number of extreme runs, but reflects a general shift toward faster task completion."*

> *"The larger reduction in mean output tokens compared to the median suggests that AGENTS.md primarily reduces token usage in a small number of very high-cost runs."*

> *"These findings position AGENTS.md as a practical repository-level mechanism for shaping agent behavior and motivate further investigation of its role in agent efficiency, alignment, and integration within software development workflows."*

---

## 9. How to Cite

```
@misc{lulla2026impact,
  title={On the Impact of AGENTS.md Files on the Efficiency of AI Coding Agents},
  author={Lulla, Jai Lal and Mohsenimofidi, Seyedmoein and Galster, Matthias and 
          Zhang, Jie M. and Baltes, Sebastian and Treude, Christoph},
  year={2026},
  eprint={2601.20404},
  archivePrefix={arXiv},
}
```

---

## 10. References Cited in This Paper

| Reference | Topic |
|-----------|-------|
| Chatlatanagulchai et al. 2025 (arXiv:2511.12884) | Empirical study of 2,303 context files — first characterization |
| Mohsenimofidi et al. 2026 (MSR 2026) | Context engineering for AI agents — taxonomy of AGENTS.md content |
| Sahoo et al. 2024 (arXiv:2402.07927) | Systematic survey of prompt engineering |
| Yang et al. 2024 (NeurIPS) | SWE-agent — agent-computer interface design |
| Jimenez et al. 2024 (arXiv:2310.06770) | SWE-bench — repository-level agent benchmark |
| Guo et al. 2026 (arXiv:2601.05777) | Cost-efficient termination for software engineering agents |
| He et al. 2025 (arXiv:2510.24367) | LLM-as-a-judge for software engineering |
| Fan et al. 2023 (ICSE-FoSE) | LLMs for software engineering survey |
| Venters et al. 2023 (IST) | Sustainable software engineering |
| Zhang et al. 2024 (ISSTA) | AutoCodeRover — autonomous program improvement |
| Chaparro et al. 2019 (ESEC/FSE) | Quality of bug report reproduction steps |
