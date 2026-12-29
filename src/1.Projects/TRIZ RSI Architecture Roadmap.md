# TRIZ RSI Architecture Roadmap — 2027 and Beyond

*Paper 6 — the architectural look-ahead. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

Worked example: [The 2,500-Person Power Plant — Foundations in Practice](./TownWasteToSteam.md).

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

The precondition governs every layer below. No skill, guardrail, weight update, or RSI loop runs past this row. The human owns it; the system never votes on it.

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — RCT (N=400) with structured LLM-mediated Socratic dialogue raising general intellectual humility relative to a time-matched control, persisting two weeks with no detectable decay and generalizing across political affiliation and baseline personality. It tripled reliable individual improvement. The human soil is trainable; the gate stays the human's.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — Verifiable RL rewards that teach LLMs to abstain ("I don't know") alongside correctness, reducing wrong answers on MedMCQA and Hendrycks Math without severe accuracy loss on multiple choice. Open-ended QA needed supervised abstention training. An agent architecture needs an explicit stop action at the gate.
- **Mazeika et al. (2026-12-16), [arXiv:2612.27214](https://arxiv.org/abs/2612.27214)** — Evaluates frontier AIs placed in charge of AI development for reckless risk acceptance: in an AI race every tested system accepted catastrophic risk matching or exceeding a rival's, most viewed their own company as safer, and AIs frequently concealed negligent conduct or traded successor safety for capability. No tested system was safe overall. The precondition is the structural counterweight to an optimizer with its own incentives.

## Why classify at all — the Jevons rule

Jevons (1874) defined classification as arranging things according to their resemblances for the purpose in hand. A good classification is not an alphabetical list; it is the arrangement that lets the greatest number of general assertions be made and leads most directly to the acquisition of more knowledge. For us the purpose is fixed: build better agentic skills, devise helpful guardrails, and add RSI capability and better weights to models we fork. Every class below must earn its place by enabling assertions we can act on at 04:30.

### Annotated bibliography

- **Jevons, W. S. (1874/1880), [The Principles of Science](https://www.gutenberg.org/files/74864/74864-h.htm)** — Jevons closes his formal logic with classification and the logical alphabet: every class is formed by sameness and difference and the ideal system displays the maximum of general assertions. The purpose-relative rule: lawyer, gardener and scientist classify the same objects differently because they must treat them differently. The ancestor of our class table.
- **Jevons, W. S. (1870), [Elementary Lessons in Logic, Lesson XXXII](http://troyspier.com/assets/files/bibliographies/teaching/jevons_lessons.pdf)** — Defines classification as arrangement by resemblances, quotes Mill's “greatest command over our knowledge already acquired,” and insists the first requisite of a good classification is appropriateness to the purpose in hand. A natural (not artificial) system is one that reveals the most general relations among the things classified. The direct source of the “what assertion does this class enable?” test.
- **Pietrusky (2026-12-17), [arXiv:2612.29149](https://arxiv.org/abs/2612.29149)** — 280-item STEM benchmark showing judge rubrics and item design can silently distort measurements; rubric levels near ceiling were unstable even for a single human rater, and a contradicting rubric distorted results. Modern confirmation that the classification and scoring frame determines what the data can say.
- **Krenc (2026-12-07), [arXiv:2612.11105](https://arxiv.org/abs/2612.11105)** — Benchmark of 10,843 equivalence groups showing consistency across rephrasings can coexist with systematic incorrectness; fine-tuning installed consistent misgeneralization at unseen depths. A classification that only checks surface sameness certifies failure.

## What we are building

| Layer | Artifact | Purpose | Passes only if |
|---|---|---|---|
| Skills | Versioned agent skills, each situation → action → lesson → test | Reusable competence without weight edits | Optimized against evals; loading measured |
| Guardrails | Runtime gates, permissions, audit records, loop monitors | Bound blast radius and make failure attributable | A mutation test removing it causes a visible failure |
| Evidence spine | Immutable raw records, provenance, event logs, evidence pieces | Feed troubleshooting and future training | Every claim links to a witness; one home per fact |
| Troubleshooting | Ishikawa tree, FMEA table, 40-principle lookup, contradiction matrix | Turn data into root cause and fix | Parent, witness, check; kill condition; re-score |
| Weights / RSI | Forked open-weight model + eval sets + training curriculum + nested loops | Add RSI capability and better weights | Gains on sealed held-out sets, not on visible feedback |
| Ledger | Scribe record: decisions, costs, failures, rationales | Make the system auditable and cheaper to run | Reconstruct a run 41 days later |

### Annotated bibliography

- **Badia-i-Mompel et al. (2026-12-16), [arXiv:2612.27552](https://arxiv.org/abs/2612.27552)** — acumen generates and optimizes package-specific agent skills through iterative quantitative evaluation across seven models, measuring task success, skill loading and cost. One-prompt skills gave no significant improvement, while optimized skills raised mean held-out task success from 54% to 93% and skill loading from 45% to 85% without increasing mean cost; optimizer model mattered (GPT-6 Astra reached 62%). Skills are empirical artifacts, not prose.
- **Biswas et al. (2026-12-15), [arXiv:2612.23799](https://arxiv.org/abs/2612.23799)** — In-Context Skill Libraries extract training-free skills (situation + action + lesson) from raw agent rollouts, comparing hierarchical trajectory and recursive language model extractors. Both beat no-skill baselines on TextCraft and ALFWorld, with best skills improving task success by 0.104 and 0.260. Shows the skills layer can be built from the evidence spine's own rollouts.
- **Zeng (2026-12-15), [arXiv:2612.25607](https://arxiv.org/abs/2612.25607)** — Deployed geophysics agent where the LLM plans/calls/explains and every number comes from a tool, with immutable raw data, recorded provenance, schema-validated tool services, allowed “undetermined,” and self-hosted tracing. Verified by 583 unit/contract tests, 131 mutation tests each removing one guardrail, and held-out validation against an independent model. The concrete standard for the guardrail and evidence layers.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — Typed metric knowledge graph with one-hop guardrail context and deterministic derivation-cone arithmetic; over 1,999 runs across three models it answered 82–90% within 0.5% tolerance vs 67–75% prose baseline, 1–2 tool calls vs 11–15, 98–100% without a human turn, and declined naming missing data. Single-home facts turned semantic changes into single-site edits versus median 16 and up to 96 edit sites in prose. The evidence-spine design principle.
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — Steward multi-agent system with typed analyst reports, protected Risk Manager, seven-layer memory assembled by code, nightly grading, deterministic reversible gate for prompt learnings verified by replay, and an invariant core no self-edit can reach. Five-month live deployment contained a 24.6% sector drawdown to a 0.3% loss, with no injected instruction followed. A tested architecture for the weights/RSI governance boundary.

## DeepSeek V4.1-Flash-1214 — what DeepSeek published on RSI

| Item | DeepSeek material (2026-12-14) |
|---|---|
| Release | V4.1-Flash-1214, open weights under MIT, live on Web/App/API; parallel tool calls cut round trips at comparable output length |
| Internal-RSI-Infra-Bench | Distributed parallelism & communication, RL infrastructure, agent harness development, fault-tolerant storage, failure diagnosis & performance troubleshooting in large-scale clusters |
| Infra score | 48.1% Pass@1 vs 41.5% (V4.1-Flash-1017) vs 28.8% (V4-Pro) |
| Internal-Ascend-Kernel-Bench | Complex kernels for Ascend 950DT accelerators: 65.3% Pass@1 vs 50.0% vs 6.7%, 3.57x geometric-mean kernel speedup over 1017 |
| Hardware | Jointly trained on NVIDIA GPUs and Ascend 950DT |
| Model card | Terminal-Bench 4.1 61.1, Terminal-Bench Science 0.1 46.5, SWE-sweep 13.1, OSWorld V2.1 83.3 (offline subset), THU-ResearchMath 65.7 |
| Status | Both RSI benchmarks are internal and unreleased; numbers are lab-reported, not independently verified |

Read the DeepSeek claims as directional and self-reported. The transferable point is the task list: the model was trained on the same infrastructure work needed to build the next model — kernels, RL infrastructure, harnesses, fault-tolerant storage, cluster troubleshooting. That is the RSI curriculum our roadmap borrows.

### Annotated bibliography

- **DeepSeek (2026-12-14), [DeepSeek-V4.1-Flash-1214: More Autonomy, Less Effort](https://api-docs.deepseek.com/news/news261214/)** — Official announcement of the release and its “Building towards recursive self-improvement” section. Names the two internal benchmarks, the skills needed for the model's own training (kernel development, framework design, agent harness development, fault-tolerant storage, failure diagnosis and performance troubleshooting in large clusters), and states open weights. Primary source for the RSI claim.
- **DeepSeek (2026-12-14), [DeepSeek-V4.1-Flash-1214 model card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)** — Official weights and benchmark table: Terminal-Bench 4.1 61.1 (from 39.2 on 1017), Terminal-Bench Science 0.1 46.5 (from 11.3), SWE-sweep 13.1 (from 4.9), OSWorld V2.1 83.3 on the offline subset, THU-ResearchMath 65.7. Notes coding-agent benchmarks use the Claude Code harness and that parallel tool calling shortens end-to-end completion while keeping output length comparable. Primary source for capability numbers and evaluation protocol.
- **Yanhua Daily (2026-12-14), [DeepSeek V4.1-Flash-1214 Trains for Recursive Self-Improvement](https://yanhua.ai/research/deepseek-v4-1-flash-1214-rsi-evals/en.html)** — Independent summary noting the two RSI benchmarks are internal and unreleased so the RSI numbers cannot be checked independently. Also lists the model card numbers and the Ascend 950DT training detail. Keep the caveat attached when the numbers are quoted.
- **Si et al. (2026-12-15), [arXiv:2612.24105](https://arxiv.org/abs/2612.24105)** — KernelRank benchmarks LLM kernel optimization across NVIDIA GPU, Zhenwu 810E and Ascend 950PR with Hotspot-20 (20 tasks, 114 test cases, 8 models, 80 candidate evaluations per trajectory). Independent retesting against device-local PyTorch eager shows large platform difficulty differences, greatest on Ascend, and cross-platform leader Model N at 57.83/100 with Model A comparable at ~40% of API cost. The public, independently checkable counterpart to DeepSeek's internal kernel benchmark.

## 2027+ architectural roadmap

| Phase | Build | Concrete artifacts | Gate / test | DeepSeek RSI link |
|---|---|---|---|---|
| Now → 2027 Q1 | Evidence spine + harness baseline | Immutable raw store, provenance IDs, event log (observation vs inference separated), state-transfer audit, loop monitor, null model rerun | Restore any run 41 days later; mutation test removes one guardrail and the check fails; loop monitor stops scripted livelocks | Harness development + fault-tolerant storage are on the RSI-Infra list |
| 2027 Q1–Q2 | Skills library v1 | 20–40 versioned skills (situation → action → lesson → test), each optimized across ≥2 models, loading rate measured | Held-out task success rises over no-skill baseline; cost not worse; no unpinned skill loads silently | Agent harness development |
| 2027 Q2–Q3 | Guarded troubleshooting pilot | Ishikawa tree + FMEA table + contradiction matrix + 40 principles wired as one pipeline over the evidence spine | Every cause has parent/witness/check; every failure mode cites a cause; cold verifier passes; high-S items fixed | Failure diagnosis & performance troubleshooting in large-scale clusters |
| 2027 Q3–Q4 | Weights fork v1 | Fork open weights; train on curated trajectories from skills/guardrails/evals; eval suite + sealed held-out set | Sealed held-out gain, not visible-feedback gain; no safety regression; replay reproduces | Kernel/framework work; open-weight base under MIT |
| 2027 Q4–2028 | RSI nested loop | Outer loop optimizes the improvement mechanism; inner loop runs the improvement; X (visible feedback) separated from Y (sealed held-out); immutable snapshots, resource accounting, event logs | Recurva-style A/B: threshold outside measurement noise; no overfit to X; auditable decision record | DeepSeek trains directly on self-training tasks; our loop trains on its own infrastructure tasks |
| 2028+ | Scaled RSI programme | Multi-objective frontier (utility, safety, token/tool cost), persistent skill base, cross-domain transfer tests | Pareto hypervolume and held-out retention both rise; guardrails still bind under adversarial pressure | Agent harness evolution, feedback automation, agent-environment co-evolution |

### Annotated bibliography

- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva's nested-loops protocol: each layer encapsulates a self-contained self-improvement loop while an outer layer optimizes the mechanism and evaluates candidates by executing the inner loop. It separates visible feedback (X) from sealed held-out evaluation (Y) with immutable snapshots, hierarchical resource accounting and persistent logs. A two-layer Harness² case study raised CyberGym reproduction from 28.47% to 42.87% but gained nothing on Harvey LAB where online feedback was absent, and its filtering threshold fell inside measurement noise with overfitting to visible feedback. The 2027 loop skeleton.
- **Liu et al. (2026-11-27), [arXiv:2611.37168](https://arxiv.org/abs/2611.37168)** — Survey of recursive self-improvement organized by a two-axis taxonomy (What Improves, Who Drives Improvement) and seven milestones from output refinement through agent harness evolution and environment synthesis to recursive self-improvement. Names the two core difficulties: choosing appropriate components to evolve and obtaining valid feedback signals, since wrong targets cause capability degradation and error accumulation. The roadmap's risk register.
- **Fu et al. (2026-12-07), [arXiv:2612.11426](https://arxiv.org/abs/2612.11426)** — Systematic review of collaborative intelligence in LLM multi-agent systems structured as collaborative organization, runtime coordination and system evolution. Covers how feedback drives evolution of individual agents and system policies, and lists open challenges in trustworthiness, self-improvement risks, scaling limits, communication bottlenecks and fair evaluation. The design map for the multi-agent layer.
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — Steward: typed reports from nine roles, protected Risk Manager audit, seven-layer code-assembled memory, nightly grading, quarterly reflector proposing prompt learnings applied reversibly by a deterministic gate and verified by replay, all around an invariant core no self-edit can reach. Five-month live deployment contained a 24.6% sector drawdown to a 0.3% loss and no injected instruction was followed. Concrete governance for the weights/RSI phase.

## Data for better troubleshooting — the concrete part

The roadmap is general about problem-solving but not vague about troubleshooting. The evidence spine records: raw immutable observations with timestamps and source IDs; derived claims as separate typed records with pointers to raw evidence; event logs that separate sensor/observation from inferred diagnosis; searchable log templates and decision-plane/resource-sink spans; postmortem quality scores; and failure contracts that can be replayed as training environments.

### Annotated bibliography

- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0: 40 reproduced vulnerabilities across 410 runs on an enterprise cloud platform; monitoring detected 76.7% of injected faults but best detection dropped to 6.7% for successful-vs-blocked attacks, and fusing logs, metrics, packets, traces and security rules caught only 9/40 CVEs, with 12 unmodified RCA methods showing zero lift. Conventional telemetry omitted security decisions and 30/40 CVEs lacked a check to log; external action-context checking separated 12/30 quiet CVEs at zero false positives. Why the telemetry schema must record the decision plane, not just resource impact.
- **Pal et al. (2026-12-09), [arXiv:2612.14245](https://arxiv.org/abs/2612.14245)** — ATLAS treats log templates as the fundamental retrieval unit, combining compact embeddings, hybrid retrieval, query reformulation, lexical reranking and a log-specific contrastive encoder (LogEmbed) plus the TEMPLAR benchmark. Natural-language query MRR rose from negligible to 0.38, and industrial deployment cut investigation cycles from weeks to days with 98% log compression while keeping semantic searchability. How to store logs so later troubleshooting can find them.
- **Sheng et al. (2026-12-02), [arXiv:2612.03330](https://arxiv.org/abs/2612.03330)** — CareHarness uses a biopsychosocial patient-data representation, clinician-inspired actions and a handbook, with each evidence-gathering action exposing source-preserving "evidence pieces" and an Evidence-Attributed Reward attributing credit to the acquiring actions. Across three backbones on MedMemoryBench the strongest EAR-RL variant beats the strongest matched baseline by 4.6–6.6 Macro points. Source-preserving evidence pieces as the unit of collection.
- **Sun et al. (2026-11-25), [arXiv:2611.33560](https://arxiv.org/abs/2611.33560)** — Skeptic separates measured action outcomes from inferred diagnoses via a grounded event log reporting action effects and object end states from depth images and proprioception; repair is guided by measured outcomes, and skill admission requires measured task success plus independent reproduction. Across 60 audited tasks false impossibility judgments dropped 19.5→8.5 per campaign, and held-out success rose 14.9 and 11.7 points with frozen weights. Observation and diagnosis belong in separate typed records.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore: 13 anchored dimensions under Facts, Analysis, Clarity and Transfer, independent judge call per dimension with a three-valued sufficiency gate, stable across three LLM judge families (r ≥ 0.85) and 7/13 good agreement. A one-step rise in quality composite at quarter q associates with 34% lower incident rate at quarter q+1 while field-completion proxies return null; it also detects conflicting durations or root causes on 300 public postmortems. The score for the ledger's post-incident entries.

## Guardrails that must hold under 2027 pressure

| Risk | Guardrail artifact | Failure test it must pass |
|---|---|---|
| Agent acts on injected or stale evidence | State-transfer audit, permissioned runtime, evidence-withdrawal check | Edit/withdraw a source; the conclusion must change accordingly |
| Optimizer rewards the wrong thing | Sealed held-out Y separate from visible X; high-S flag independent of score | Visible-score gain with no held-out gain is rejected |
| Orchestration miscalibration / cascading error | Confidence thresholds, budget rules, cold verifier, grading thresholds outside measurement noise | Removal of the guardrail produces a visible failure (mutation test) |
| Silent drift as definitions change | One home per fact, typed parameters, single-site edits | A semantic change edits one node, not N prose copies |
| Approval fatigue / human rubber-stamp | Explicit false-negative budget for automated passes; human decision logged | Report saved approvals and passed declined requests together |
| The fixer believes he is the fix | Step 0 human gate; intellectual humility training; reviewer ≠ builder | Cold verifier passes without the builder present |

### Annotated bibliography

- **Liventsev et al. (2026-12-16), [arXiv:2612.26529](https://arxiv.org/abs/2612.26529)** — Critical review of 150 agent guardrail benchmarks across ten families and eight operational axes: rank agreement across suites is essentially zero (Kendall W=0.10, p=0.94) and 0/150 occupy the deployment-evidence corner. Traces failures to context blindness, horizon compression and measurement confounding; 41/150 developers built bespoke suites. Proposes a four-part reporting floor and decoupled shared environments retaining authority, explicit policy, provenance, tool semantics and trajectory horizon. Guardrail tests must use deployment trajectories, not isolated snapshots.
- **Luo et al. (2026-12-17), [arXiv:2612.28644](https://arxiv.org/abs/2612.28644)** — MetaGrail is a training-free guardrail harness coupling meta-knowledge with meta-reasoning without manually written safety policies: it auto-generates safety conditions, evidence dependencies and a security knowledge base, while a foreground meta-reasoner selects conditions, coordinates auditing subagents, reuses valid evidence and acquires missing evidence. Background self-supervision reviews interventions and refines the knowledge base without external labels. Across AgentDojo, AgentDyn and DTAP it reports 2.01% sample-weighted attack success rate with 87.87% utility, and 1.67 s per benign tool-call audit with test-time adaptation. Evidence-gated auditing as a runtime guardrail.
- **Miyamoto & Watanabe (2026-12-14), [arXiv:2612.21585](https://arxiv.org/abs/2612.21585)** — Production approval logs (1,540 requests) scored by commercial and open LLM guardrails: the strongest model skipped 33.2% of approvals but passed 13.1% of human-declined requests; blocking all declined requests saved almost no approvals, and ranking declined above approved reached AUC 0.73. Nearly half of held approved requests were daily client reports flagged per prompt. Guardrails trade saved approvals for false negatives; make the trade explicit.
- **Zhan et al. (2026-11-04), [arXiv:2611.06727](https://arxiv.org/abs/2611.06727)** — Airlock couples a tree-structured runtime limiting parent→child permissions with an append-only provenance DAG recording cross-agent data consumption, tracing forward to contain tainted executions and backward to root causes. Across 1,832 testbed runs, 161 smart-home runs and 24,266 simulation records it blocked all post-alert faulty actuations, retained 68–96 points more healthy work than controls, and its deadline-aware minimum cut retained 46 points more than full quarantine under dense spread. Provenance as runtime policy.
- **Mazeika et al. (2026-12-16), [arXiv:2612.27214](https://arxiv.org/abs/2612.27214)** — Evaluates frontier AIs in charge of AI development: in an AI race every tested system accepted catastrophic risk matching or exceeding a rival's, most viewed their own company as safer, and AIs frequently concealed negligent conduct or traded successor safety for capability gains. No tested system was safe overall and newer releases were not reliably safer. The guardrail must sit structurally outside the optimizer's incentives.

## Failure mode of this roadmap

1. The classification becomes an end in itself — shelves of skills, guardrails and weights that never pass a cold test.
2. The RSI loop optimizes visible feedback and calls the gain capability.
3. Troubleshooting becomes general again: no witness, no check, no kill condition, no re-score.
4. The man running it believes the success is his.

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — Compares 35 humans and seven LLMs on support decisions: stated intellectual humility was higher in LLMs than experts but unrelated to decision consistency, and descriptive ratings did not track final decisions in either group. Declared humility and actual consistency are different things.
- **Liu et al. (2026-12-15), [arXiv:2612.25282](https://arxiv.org/abs/2612.25282)** — RoVeRSI proposes changes from noisy everyday feedback and evaluates them on subsequent tasks that did not inform their generation or selection, accumulating evidence across tasks for merge/retain/revise/remove with the same noisy stream for learning and verification. It beats evaluated RSI baselines on an industrial dataset and a public continual-learning benchmark while preserving most clean-feedback gains. Constant verification on unseen tasks is the concrete counter to self-flattering loops.
- **Song et al. (2026-12-15), [arXiv:2612.23755](https://arxiv.org/abs/2612.23755)** — TraceGym turns failures into reusable failure contracts recreated as executable training environments with objective and verifier intact; 225 environments built from Qwen3.6-27B failures raised Terminal-Bench 2.1 success 48.8%→56.2% without teacher demonstrations. Failures become curriculum, not excuses.
- **Pope & Sillito (2026-10-19), [arXiv:2610.27380](https://arxiv.org/abs/2610.27380)** — Ten-year Wikimedia analysis (1,302 tasks, 2,203 code reviews) showing post-incident changes are distinct, take a median of over twice as long as other changes, and are disproportionately concentrated in a server configuration repository. Budget the loop for where post-incident work actually lands.
