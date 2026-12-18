# TRIZ 40 Principles

*Paper 1 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — RCT (N=400): general intellectual humility rises through scaffolded Socratic LLM dialogue and persists two weeks. Secular evidence the human soil can be worked; it does not touch the commandment itself.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — RLVR that rewards abstention ("I don't know") alongside correctness; a hard test for the pretence of knowledge.
- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — LLMs report higher intellectual humility than experts yet stay inconsistent. Declared humility is not the thing.

## Goal

Forty fix patterns drawn from your own life, not TRIZ's list.

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — TRIZ^a: 40 principles + contradiction matrix as structured, explainable search directions for LLM-agent evolution; every step traced from contradiction to principle to code.
- **Calderhead et al. (2026-07-31), [arXiv:2607.29119](https://arxiv.org/abs/2607.29119)** — 40 principles applied to the HARMONI/ELT design-review process; replaces infrequent formal review with modular continuous review.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — IdeaForge: TRIZ, Design Thinking and SCAMPER agents writing contradictions, principles and analogies into one knowledge graph.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Learn TRIZ | Read the classic 40 (Altshuller) + one modern list | Study Altshuller, Mann's updated matrix, Oxford/IDEATION TRIZ, ASQ TRIZ material, Su-Field, ARIZ | Can state the method in one page |
| 2. Mine your own record | 50 fixes from journal + failure log, 2 weeks | Full PKM sweep: 00PKMSystems, 101PortfolioLifestyle, receipts, health/training logs, postmortems | 50+ raw fixes, each dated |
| 3. Add out-of-domain cases | Skim 2 sources (ASQ/AIAG FMEA cases, 8D reports) | Patent search (Google Patents / USPTO), NASA/ASRS incident reports, medical checklists, military after-action, software postmortems, martial-arts drilling | Each principle seen in ≥2 domains |
| 4. Code & group | Affinity diagram, sticky-note pass | Grounded theory constant comparison; LLM clustering with human review; interrelationship diagram | Duplicates collapsed; groups named |
| 5. Cut to 40 | Keep the 40 highest-frequency | Rank by frequency × leverage; force-spread so no two say the same thing; seed 10 now, add 30 as evidence arrives | Every principle = verb + one sentence + test |
| 6. Validate | Apply to one new problem | Cold re-application on held-out incidents; second person runs it; re-score next month | Used in a real fix, logged |

### Annotated bibliography

- **Szczepanik & Chudziak (2025-06-23), [arXiv:2506.18783](https://arxiv.org/abs/2506.18783)** — TRIZ Agents: role-specialized LLM agents with tools walk the TRIZ steps; diverse solutions on an engineering case.
- **Jiang et al. (2024-03-13), [arXiv:2403.13002](https://arxiv.org/abs/2403.13002)** — AutoTRIZ: LLM pipeline runs TRIZ reasoning to a structured solution report; validated on textbook cases and a battery thermal case.
- **Shafqat et al. (2026-08-13), [arXiv:2608.12741](https://arxiv.org/abs/2608.12741)** — Knowledge Synthesis Review: decompose synthesis into screening, extraction, analysis, synthesis; route each task to the best system with continuous expert validation.

## Where the material comes from

| Source | What to take |
|---|---|
| Altshuller / TRIZ texts | The 40 patterns and the patent logic behind them |
| Patent databases | Cross-domain analogies, one row per abstracted move |
| ASQ CQE BoK | Design for X, DFSS, robust design, poka-yoke, corrective action |
| ASQ / AIAG-VDA FMEA handbook | Failure modes that suggest fix patterns |
| Own journal + failure log | Closed fixes — the primary evidence |
| Postmortems (software, aviation, medical) | Fixes other people already paid for |
| Receipts / health / training logs | Cost and body evidence |
| Martial arts / homestead logs | Reuse, restraint, maintenance patterns |

### Annotated bibliography

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — single GPT-4 prompt extracts contradictions and assigns them to the 39 TRIZ parameters from patent text; off-the-shelf LLM is a serious alternative to rule-based extraction.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — TRIZ-RAGNER: dense retrieval over a TRIZ knowledge base + cross-encoder + structured prompt for improving/worsening parameter NER; F1 84.2, +7.3 points over prompt-only.
- **Zheng et al. (2026-08-15), [arXiv:2608.15193](https://arxiv.org/abs/2608.15193)** — Valhalla: five-layer knowledge state (File-Resource-Entity-Relationship-Graph) keeping source identity and provenance; governance for what agents may modify.
- **Hou & Tan (2025-06-25), [arXiv:2506.20156](https://arxiv.org/abs/2506.20156)** — Irec: dynamic knowledge graph of past learning history, recalled just-in-time; a model for mining your own record.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — LLM-agent disagreement flags ambiguous code definitions; hybrid workflow has humans revise the ambiguous codes rather than trusting automatic revision.

## The table

| # | Principle | Ask when | Pass test |
|---|---|---|---|
| 1 | *example* | ... | ... |
| 2 | *example* | ... | ... |
| … | rows 3–40, same shape | … | … |

### Annotated bibliography

- **Lee et al. (2026-06-19), [arXiv:2606.21378](https://arxiv.org/abs/2606.21378)** — TRIZ principles injected into LLM CAD prompting generate multiple design alternatives; 4.0–14.7% mass reduction with structural integrity kept.
- **Chen et al. (2024-08-12), [arXiv:2408.05897](https://arxiv.org/abs/2408.05897)** — TRIZ-GPT: step-by-step reasoning + evaluation-validated prompts turn a concrete problem into TRIZ form and invent solutions; case study in mechanical engineering.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — graph schema records each contradiction, principle and candidate claim as entities so the table stays traceable.

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — PinPatch: agents learn from failure by outcome-supervised credit, not verbalized self-diagnosis; ordering repairs by the LLM's own diagnosis is no better than random.
- **Wang et al. (2026-12-09), [arXiv:2612.15433](https://arxiv.org/abs/2612.15433)** — test-time training from failure alone (CoRed) improves solvability without fine-grained reward.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore on a decade of Microsoft incidents: a one-step better postmortem quality composite is associated with 34% lower incident rate next quarter.
