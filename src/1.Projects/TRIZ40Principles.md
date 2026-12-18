# TRIZ 40 Principles

*Paper 1 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — Randomized controlled experiment (N=400) where participants went through an LLM-mediated Socratic dialogue that moved from understanding intellectual humility to applying, analyzing, evaluating and generating self-relevant scenarios. Relative to a time-matched control, the intervention raised general intellectual humility, reduced rank-order stability and tripled the rate of reliable individual improvement. Effects persisted at a two-week follow-up with no detectable decay and generalized across political affiliation and baseline personality. It is secular evidence that the human soil can be worked, and it does not touch the commandment itself.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — Trains Granite-3.3-2B and Qwen-3-4B with reinforcement learning and verifiable rewards using a ternary scheme that rewards correctness, abstention ("I don't know") and wrong answers differently. Moderate abstention rewards roughly between −0.25 and 0.3 consistently reduced incorrect responses on MedMCQA and Hendrycks Math without severe accuracy degradation on multiple-choice tasks. Open-ended QA remained limited by insufficient exploration, partly mitigated by supervised abstention training. A hard test of the pretence of knowledge in a model and a useful mirror for the man.
- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — Mixed-methods audit comparing 35 humans (18 physicians, 17 psychologists) with seven LLMs on neurodevelopmental-disorder support decisions. Ratings of patients' functional level were not significantly associated with final support-eligibility decisions in either group, and LLMs reported higher intellectual humility than experts (U=241, p<.001) while that humility was unrelated to decision consistency. Both groups also interpreted "basic life needs" differently, mostly as biological survival and self-care. Declared humility is not the thing; behavior and definitions must be audited.

## Goal

Forty fix patterns drawn from your own life, not TRIZ's list.

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — TRIZ^a combines TRIZ's 40 inventive principles and contradiction matrix with LLM-driven agent evolutionary search, so mutation is theory-guided rather than random or untyped. Functional information under a frozen reference contract is combined with TRIZ Ideality, and hard gates keep promotion distinct from metric improvement. In cybersecurity tests on PowerDuck GOOSE, CICIoT2023 and CIC-DDoS2019 the legacy experiments gained +2.88, +4.23 and +0.15 absolute F1 points; a 45-activity CICIoT2023 campaign raised macro-F1 from 0.8325 to 0.8483 but failed its frozen promotion gate. Every result stays traceable from contradiction identification and principle selection to code transformation and promotion decision.
- **Calderhead et al. (2026-07-31), [arXiv:2607.29119](https://arxiv.org/abs/2607.29119)** — Case study of the HARMONI integral field spectrograph for the ELT, where the UKATC team ran monthly TRIZ workshops on significant project problems. The paper applies the 40 inventive principles, thinking-in-time-and-scale, function analysis and size/time/cost analysis to the design-review process itself. The resulting proposal is a modular continuous review of specific subsystems as they mature, with informal stakeholder check-ins replacing infrequent formal meetings. It is a working example of using the principles on the process that produces the artifact, not only on the artifact.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — IdeaForge is a knowledge-graph-grounded multi-agent framework that combines TRIZ, Design Thinking and SCAMPER specialist agents over a persistent FalkorDB graph. Each agent contributes structured entities and relationships for contradictions, inventive principles, user needs, transformations, analogies and candidate claims. Claims independently supported by multiple methodologies are linked with CONVERGENT relationships and ranked by an InnovationScore based on convergent support, methodology diversity, claim strength and prior-art challenges. A legal technology case study reports more diverse and traceable candidates than single-methodology baselines.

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

- **Szczepanik & Chudziak (2025-06-23), [arXiv:2506.18783](https://arxiv.org/abs/2506.18783)** — TRIZ Agents proposes an LLM-based multi-agent system in which each agent has specialized capabilities and tool access and they collaborate through the TRIZ methodology. The agents are meant to model and simulate an inventive process with language agents navigating the TRIZ steps together. Evaluation is a selected engineering case study showing that agent collaboration produces diverse, inventive solutions. It is the clearest starting pattern for Role-based work: specialists with tools, one shared method.
- **Jiang et al. (2024-03-13), [arXiv:2403.13002](https://arxiv.org/abs/2403.13002)** — AutoTRIZ integrates large language models to automate and enhance the TRIZ methodology from a problem statement to a structured solution report. It is demonstrated through comparative experiments with textbook cases and a real battery thermal management system design. The authors argue the LLM framework is interpretable and extensible to other knowledge-based ideation methods such as SCAMPER, design heuristics and design-by-analogy. Useful as the "one agent does the whole TRIZ chain" baseline against which a role pipeline is measured.
- **Shafqat et al. (2026-08-13), [arXiv:2608.12741](https://arxiv.org/abs/2608.12741)** — The Knowledge Synthesis Review framework decomposes evidence synthesis into screening, extraction, analysis and synthesis and benchmarks LLM systems on each task against expert reference standards. Tested on a 244-document subset of a 1,893-document corpus across four source types (gold standard inter-rater agreement 92.2%, kappa 0.80), no system led on every task: Claude Sonnet 4 led screening accuracy (82.8%) and GPT-5 led recall (91.8%). Extraction exceeded 90% agreement for titles and sources but degraded on authors and references, and performance fell most in interpretive analysis and cross-source synthesis where expert judgment remained essential. The routed, human-validated workflow surfaced cross-source blind spots single-source synthesis missed.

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

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — Uses GPT-4 in a single prompt (via LangChain) to detect contradictions in patent text, extract the relevant sentences, summarize the contradiction, and assign the improving and worsening sides to the 39 abstract TRIZ engineering parameters. The authors note earlier finetuned BERT-like sentence classifiers worked for basic concepts like problems or solutions but struggled with the more complex abstraction of contradiction. Their results show off-the-shelf GPT-4 is a serious alternative to existing approaches. It is a working recipe for turning a public corpus into parameter-pair evidence.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — TRIZ-RAGNER reformulates TRIZ contradiction mining as semantic-level named entity recognition over patent sentences. It combines dense retrieval over a TRIZ knowledge base, cross-encoder reranking and structured LLM prompting to extract improving and worsening parameters, reducing semantic noise and hallucination. On the PaTRIZ dataset it reaches precision 85.6%, recall 82.9% and F1 84.2%, an absolute +7.3 F1 over the strongest prompt-enhanced GPT baseline. The lesson for a personal matrix is grounding in a fixed knowledge base, not raw model memory.
- **Zheng et al. (2026-08-15), [arXiv:2608.15193](https://arxiv.org/abs/2608.15193)** — Valhalla replaces flat knowledge graphs with a five-layer File-Resource-Entity-Relationship-Graph model that preserves source identity and provenance in the lower layers and task-oriented views in the top. A Router-Contract-Workflow service-governance architecture constrains how language models access, modify and extend knowledge states while keeping structural consistency and auditable boundaries. The prototype is validated on an antibody-design review task with 26 papers, 80 knowledge entities and 92 semantic relations. The transferable idea is source-preserving layering so an agent can reorganize knowledge without destroying where it came from.
- **Hou & Tan (2025-06-25), [arXiv:2506.20156](https://arxiv.org/abs/2506.20156)** — Irec frames "Insight Recall" as context-triggered retrieval of a person's own past insights, formalized with the Just-in-Time Adaptive Intervention framework. The prototype keeps a dynamic knowledge graph of learning history, uses hybrid retrieval plus LLM similarity assessment to surface relevant past insights when a new problem appears, and relies on a human-in-the-loop pipeline to construct the graph. An optional Guided Inquiry module runs a Socratic dialogue with an expert LLM using the current problem and recalled insights as context. This is a concrete architecture for mining your own record rather than starting from a blank page.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — Tests two LLM agents (Qwen 2.5 7B, Llama 3.1 8B) on qualitative coding and finds the codes with lower human inter-rater reliability are the ones on which agents disagree most. Codes whose definitions describe more than one indicator also attract more agent disagreement. Disagreement-guided codebook revision with Qwen 2.5 14B did not reliably improve agreement, and a frontier model pair (GPT-5.5, Claude Haiku 4.5) stayed below baseline after every revision, likely because their lower disagreement gave less signal. The proposed workflow is hybrid: agents flag ambiguous codes and humans revise them.

## The table

| # | Principle | Ask when | Pass test |
|---|---|---|---|
| 1 | *example* | ... | ... |
| 2 | *example* | ... | ... |
| … | rows 3–40, same shape | … | … |

### Annotated bibliography

- **Lee et al. (2026-06-19), [arXiv:2606.21378](https://arxiv.org/abs/2606.21378)** — A TRIZ-inspired text-to-CAD framework injects TRIZ principles into LLM prompting strategies to generate structurally diverse, editable CAD alternatives. Its three-stage pipeline (generation, enhancement, optimization) is evaluated through the first two stages on a chair design case, applying principles such as segmentation, anti-weight, dynamics and composite materials. Enhanced designs achieve 4.0–14.7% mass reduction while maintaining structural integrity. It shows the principle table working as a prompt menu for creative exploration, not just a post-hoc label.
- **Chen et al. (2024-08-12), [arXiv:2408.05897](https://arxiv.org/abs/2408.05897)** — TRIZ-GPT builds a case collection and a workflow that uses step-by-step reasoning and evaluation-validated prompt strategies to transform a concrete engineering problem into a TRIZ problem and generate inventive solutions. A mechanical engineering case study shows GPT-4 producing solutions that closely resonate with original solutions while suggesting more implementation mechanisms. The paper explicitly grapples with TRIZ's complexity and abstraction barrier, which is the same barrier a personal 40-principle list has to clear at 04:30. It is a template for writing prompts that force the model through the steps rather than skipping to answers.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — In IdeaForge each contradiction, principle and candidate claim is a typed graph entity, so the "table" is the knowledge graph rather than a row set. The graph schema, agent architecture, convergence pipeline and patent synthesis workflow are described in full. Experiments show graph-grounded multi-methodology synthesis yields more diverse and traceable candidates than single-methodology baselines. The practical suggestion for the 40-principle table is to give every entry an ID and link it to the incidents and transformations it came from.

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — PinPatch lets executable procedures induced from demonstrations do most of the acting while the LLM only decides, repairs or finishes. It learns from failure without verbalized self-diagnosis: probes on the frozen policy's hidden states, supervised only by episode outcomes, block actions that doom an episode and assign credit to the responsible procedure steps, and edits are kept only when re-execution confirms them. With Qwen2.5-7B on four AgentGym environments it beats prompting baselines with far fewer LLM calls and even a model fine-tuned on 8.6k expert trajectories. Ordering candidate repairs by the LLM's own diagnosis was no better than random, which is the quiet indictment: the story the agent tells about its failure is not the credit signal.
- **Wang et al. (2026-12-09), [arXiv:2612.15433](https://arxiv.org/abs/2612.15433)** — Asks how far test-time training can go when the model only sees failures and no fine-grained scalar reward. Controlled Redistribution (CoRed) treats failure-only TTT as reshaping the model's token-level predictive distribution across countdown, math and code tasks. On challenging math problems it lets Qwen3-4B-Instruct solve more problems within 4,096 attempts than the frozen base model and reduces attempts to the first correct solution. The loop works on outcomes, not on self-flattering explanations.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore assesses incident postmortem quality from a decade of Microsoft incident records using a 13-dimension anchored rubric under the Facts, Analysis, Clarity and Transfer pillars, scored in independent judge calls with a three-valued sufficiency gate. Across three LLM judge families the composite is stable (Pearson r ≥ 0.85) and 7 of 13 dimensions reach good agreement, while field-completion proxies track authoring convention rather than analysis quality. Within the same team, a one-step rise in quality composite at quarter q is associated with a 34% lower incident rate at quarter q+1, and proxies return null on the same data. The loop's quality is measurable and the measurement predicts the next failure.
