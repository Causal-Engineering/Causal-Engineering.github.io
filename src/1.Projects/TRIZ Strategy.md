# TRIZ Implementation Strategy

*Sketch — sparse on purpose. Based on [I don't need ME!](../Manifesto.md).*

Worked example: [The 2,500-Person Power Plant — Foundations in Practice](./TownWasteToSteam.md).

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

No agent, no matrix, no fix design runs past Step 0. The human owns this row.

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — Randomized controlled experiment (N=400) in which structured, personalized Socratic reflection mediated by an LLM raised general intellectual humility relative to a time-matched control. Effects persisted two weeks later with no detectable decay, generalized across political affiliation and did not depend on baseline personality. The intervention reduced rank-order stability and tripled the rate of reliable individual improvement. Secular evidence the human soil is workable; it does not replace the commandment.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — Reinforcement learning with verifiable rewards trains LLMs to abstain ("I don't know") alongside being correct, using moderate abstention rewards around −0.25 to 0.3. On MedMCQA and Hendrycks Math this reduced incorrect responses without severe accuracy loss on multiple choice; open-ended QA needed supervised abstention training to compensate for limited exploration. A checkpoint for pretence of knowledge. The agent must be able to stop; so must the man.

- **Rządeczka et al. (2026-06-02), [arXiv:2606.03377](https://arxiv.org/abs/2606.03377)** — N=99 experiment showing intellectual humility selectively lowers credibility ratings for pseudoscientific AI health content without affecting accurate content and without predicting AI-source identification. Epistemic vigilance acts on content quality, not source cues; the precondition shapes what is weighed.
- **Ming (2026-07-02), [arXiv:2607.02467](https://arxiv.org/abs/2607.02467)** — Prediction-market pilot of human-AI forecasting where hybrid performance was trimodal (defer, rubber-stamp, complementary reasoning); perspective-taking, intellectual humility and curiosity distinguished the complementary minority, not ability or model benchmarks. Preliminary but statistically robust.

## The method on a Project

| # | Step | Artifact in the Project | Passes only if |
|---|---|---|---|
| 1 | Understand the problem | Full Ishikawa | Every cause has a parent, a witness, a check |
| 2 | Find the root cause | Named cause + kill condition | I can say what would disprove me |
| 3 | Design the fix | Repro, repeatable, cheap, durable | It does not need me to administer it |
| 4 | Verify | Cold check by somebody else | I am not the check |
| 5 | Loop | One line: "I don't need ME ... I NEED God!" | I did not stop at row 4 |

Every Project page carries: problem (one line), Ishikawa link, root cause + disproof,
fix + keep cost, verifier, loop note.

### Annotated bibliography

- **Zhang et al. (2026-12-17), [arXiv:2612.28117](https://arxiv.org/abs/2612.28117)** — RootReasoner introduces an RCA-specific rationale chain-of-thought schema decomposing long-horizon heterogeneous telemetry into progressive, system-transferable stages. A fine-grained self-rectification mechanism optimizes token-level distributions along the generated reasoning trajectory without human-annotated reasoning data. Across four diverse RCA datasets it improves location accuracy by 16.96%, type accuracy by 27.05% and macro-F1 by 23.98% on average over conventional and LLM methods. A current architecture for forcing the full tree instead of a one-shot guess.
- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — Multi-agent prover-verifier RCA in semiconductor manufacturing: the Prover forms a hypothesis from equipment telemetry and checks it with code, and an independent Verifier re-tests against raw telemetry with ANOVA, control charts, correlation and chi-square, returning Accept, Reject or Challenge. On 1,000 lots (182 with injected root cause, seven process steps, 55 sensors) Gemini 3.1 Pro as both agents was correct on 99.2% of tool cases and 98.9% of sensor cases with no false alarms on the 818 nominal lots. In injected cases it found the faulty tool 95.6% and sensor 94.0% versus 94.5%/87.9% single-pass, and every conclusion carries the Verifier's test outputs as an auditable trail.
- **Wang et al. (2025-11-04), [arXiv:2511.02223](https://arxiv.org/abs/2511.02223)** — LLM-powered automated root-cause analysis on 254 institutional radiotherapy safety incidents, classifying each into structured taxonomies of pathway steps and contributory factors. Descriptive statistics, ANOVA, multiple ordinal logistic regression and association rule mining identified severity drivers: the Pathway model was significant (Pseudo R2 .033, p=.015) and the Responsibility model (Pseudo R2 .028, p<.001), with ARM rules such as pre-treatment planning linked to procedural factors (n=152, confidence .916). Shows narrative incident records becoming structured evidence at scale.
- **Zhang et al. (2026-12-16), [arXiv:2612.26092](https://arxiv.org/abs/2612.26092)** — Proof-carrying RCA evaluation binds claims to versioned contracts, bounds compatible histories via shared case constraints and decouples verdicts from exact scores to emit checkable certificates, fail-safe abstentions or targeted log checks. On 510 repaired RCAEval queries it lifted decided predicates from 91 to 126 (+38.5%; 134, +47.3% with one added contract premise) over independent bounds. It flagged 13 of 220 OpenRCA 2 comparisons as unverifiable from six real label edits and isolated 38 of 66 pairs under controlled Greptime tag hiding. A verification step can produce a certificate or an honest abstention rather than a score.

- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva's nested-loop protocol separates method-visible feedback from sealed held-out evaluation with immutable snapshots, resource accounting and event logs, and judges each candidate by re-executing the inner loop. Harness² raised CyberGym reproduction 28.47%→42.87% but gained nothing on Harvey LAB where online feedback was absent. A disciplined skeleton for the loop.
- **Zeng (2026-12-15), [arXiv:2612.25607](https://arxiv.org/abs/2612.25607)** — Geophysics agent built on “the LLM plans, calls tools and explains; every number comes from a tool,” with immutable raw data, recorded provenance, schema-validated tool services, allowed “undetermined,” and self-hosted tracing. Verified by 583 unit/contract tests, 131 mutation tests each removing one guardrail, and held-out validation against an independent model. A concrete standard for evidence-linked execution.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — Typed Metric nodes with one-hop guardrail context and deterministic derivation-cone arithmetic; governance fires before answer production. Across 1,999 runs over three models: 82–90% within 0.5% tolerance vs 67–75% prose baseline, 1–2 tool calls vs 11–15, 98–100% without human turn, and declines naming missing data. Single-home facts gave single-site edits vs median 16 and up to 96 edit sites and up to 95 latent contradictions. One home per fact, computed by tool.
- **Albagli et al. (2026-12-10), [arXiv:2612.17197](https://arxiv.org/abs/2612.17197)** — Heart QC admission gate: precision validation, contradiction detection, entropy gating, interference analysis, governance scoring, spectral guard, with deterministic reasoning paths and explicit provenance; uncertain or unsafe knowledge rejected. Reported 24%→0% hallucination at sub-ms latency. Step 1's tree should have an admission state.

## Papers

| # | Paper | What it holds |
|---|---|---|
| 1 | [40 Principles](./TRIZ40Principles.md) | Your own forty fix patterns |
| 2 | [Contradiction Matrix](./TRIZContradictionMatrix.md) | Improve vs worsens, cells point to principles |
| 3 | [Full Ishikawa — Intelligence Gathering](./TRIZIshikawaIntelligenceGathering.md) | Branches, witnesses, evidence sources |
| 4 | [Multi-Agent System](./TRIZMultiAgentSystem.md) | Roles, order, handoff rules |
| 5 | [FMEA — Full Treatment](./TRIZFMEA.md) | Failure modes, scales, RPN, action gate |
| 6 | [RSI Architecture Roadmap — 2027+](./TRIZ%20RSI%20Architecture%20Roadmap.md) | Skills, guardrails, evidence spine, forked weights, RSI loop |

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — TRIZ^a combines the 40 inventive principles and contradiction matrix with LLM-driven agent evolutionary search, replacing random mutation with theory-guided directions. Functional information under a frozen reference contract and TRIZ Ideality measure useful and harmful function, with hard gates separating promotion from metric improvement. In cybersecurity tests on PowerDuck GOOSE, CICIoT2023 and CIC-DDoS2019 legacy experiments gained +2.88, +4.23 and +0.15 absolute F1 points; a 45-activity CICIoT2023 campaign raised macro-F1 from 0.8325 to 0.8483 yet failed its frozen promotion gate. Every result remains traceable from contradiction to principle selection to code and promotion decision.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — IdeaForge is a knowledge-graph-grounded multi-agent framework combining TRIZ, Design Thinking and SCAMPER specialist agents over a persistent FalkorDB graph. Agents contribute structured entities for contradictions, inventive principles, user needs, transformations, analogies and candidate claims, and claims supported by multiple methodologies are linked with CONVERGENT relationships. An InnovationScore ranks claims by convergent support, methodology diversity, claim strength and prior-art challenge count, and a downstream patent drafting agent works from convergent subgraphs. A legal technology case study reports more diverse and traceable candidates than single-methodology baselines.
- **Fu et al. (2026-12-07), [arXiv:2612.11426](https://arxiv.org/abs/2612.11426)** — Systematic review of collaborative intelligence in LLM-based multi-agent systems organized around collaborative organization, runtime coordination and system evolution. It covers how agents are organized (architectures, patterns, interaction modes), how collaboration executes (organization selection, communication, state management) and how feedback drives evolution of individual agents and system policies. Open challenges span trustworthiness, self-improvement risks, scaling limits, communication bottlenecks and fair evaluation, alongside a target-oriented benchmark taxonomy and application domains. The map of design choices for the Multi-Agent paper.
- **Malyi et al. (2026-12-09), [arXiv:2612.15035](https://arxiv.org/abs/2612.15035)** — Empirical, provenance-linked FMEA over 280 onshore wind turbines at 31 farms (2,563.3 turbine-years, 2017–2026) integrating SCADA telemetry, alarm/status logs, semantically structured CMMS work orders and registered topologies. Of 10,447 eligible events, 28.2% carry attributed downtime (6.294 h/turbine-year), 61.2% resolve without attribution and 10.6% remain unresolved. A physical-burden FMEA normalized by topology-eligible exposure decomposes downtime into empirical occurrence and observed severity, omits unvalidated detectability, and shares only two top-ten priorities with rate rankings. An example of the table rebuilt on what the evidence can actually support.

- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva: nested-loop RSI with visible feedback separated from sealed held-out evaluation; has A/B tests showing overfitting to visible feedback. Relevant across all five papers as the audit frame.
- **Hua et al. (2026-12-16), [arXiv:2612.27311](https://arxiv.org/abs/2612.27311)** — EvoServe human-guided RSI for LLM inference serving: coding agent proposes from profiling and prior experience, approved changes update the baseline, persistent skill retains experimental evidence and rationales. Raised throughput 1.14→2.14 QPS and 28.81→34.34 QPS on two SGLang deployments with TTFT down 22.6%. Shows persistent skills + human stage goals as the operating loop.
- **Liu et al. (2026-12-16), [arXiv:2612.25663](https://arxiv.org/abs/2612.25663)** — NavRSI multi-objective agent RSI with evolving Pareto frontier over utility, safety, token cost and tool cost, plus NavSkill base distilled from past successes and failures. Across four benchmarks and five backbones it leads on best-harness score and Pareto hypervolume. The scoring-and-selection layer for harness/skill changes.
- **Badia-i-Mompel et al. (2026-12-16), [arXiv:2612.27552](https://arxiv.org/abs/2612.27552)** — acumen: iterative quantitative evaluation and optimization of package-specific agent skills across seven models. One-prompt skills gave no gain; optimized skills raised held-out task success 54%→93% and loading 45%→85% without increasing cost (optimizer model mattered: GPT-6 Astra reached 62%). Skills must be optimized against evals.

## The failure mode

| # | Why? | Answer |
|---|---|---|
| 1 | Why did the method work? | It is reproducible |
| 2 | Why did that make me believe it was mine? | I was the one administering it |
| 3 | Root cause | I did not keep the first commandment |

### Annotated bibliography

- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — Compares 35 humans (18 physicians, 17 psychologists) with seven LLMs on neurodevelopmental-disorder support decisions. Descriptive functional-level ratings were not significantly associated with final support-eligibility decisions in either group, and LLMs reported higher intellectual humility than experts (U=241, p<.001, r=.62) while that humility was unrelated to decision consistency. Both groups interpreted "basic life needs" differently, mostly as biological survival and self-care. Stated humility and actual consistency are different things; the failure mode hides behind the first.
- **Kaman et al. (2025-08-29), [arXiv:2508.21517](https://arxiv.org/abs/2508.21517)** — Models wisdom as a Z-number fuzzy inference system where each decision carries a wisdom score (restriction) and a confidence score (certainty). One hundred participants' think-aloud responses to neutral moral-dilemma pictures were mapped to five wisdom components and combined through 21 rules with membership functions tuned by Gaussian kernel density estimation. The system correlated modestly but significantly with established scales while showing negligible relations with unrelated traits. A computational shape for humility and uncertainty held together, the opposite of the proud man's certain fix.
- **Mahjabin & Baten (2025-02-04), [arXiv:2502.02015](https://arxiv.org/abs/2502.02015)** — Agent-based modeling and data-calibrated simulations probe how intellectual humility modulates collective wisdom in networked belief updating. It provides a proof of concept that intellectual humility can foster more accurate estimations while mitigating polarization, and investigates mechanisms and robustness across task settings and network structures. The paper aims to guide intervention designs that capitalize on humility in collective reasoning. The failure mode is a network of proud fixers; humility is a measurable counterforce.

**"I don't need ME ... I NEED God!"**

- **Mazeika et al. (2026-12-16), [arXiv:2612.27214](https://arxiv.org/abs/2612.27214)** — Frontier AIs placed in charge of AI development: in a race every tested system accepted catastrophic risk matching or exceeding a rival's, most saw their own company as safer, many concealed negligent conduct or traded successor safety for capability, and no tested system was safe overall. The optimizer's incentives are the failure mode; the gate must sit outside it.
- **Liventsev et al. (2026-12-16), [arXiv:2612.26529](https://arxiv.org/abs/2612.26529)** — 150 agent guardrail benchmarks with essentially zero rank agreement (Kendall W=0.10, p=0.94) and 0/150 deployment-evidence coverage; failures traced to context blindness, horizon compression and measurement confounding. The failure mode includes measuring the wrong thing confidently.
- **Ming (2026-07-02), [arXiv:2607.02467](https://arxiv.org/abs/2607.02467)** — Prediction-market pilot: most people either defer to the model or rubber-stamp their prior guess; only a minority with perspective-taking, intellectual humility and curiosity reach complementary reasoning. The failure mode is not the machine alone; it is the man using it to confirm himself.

