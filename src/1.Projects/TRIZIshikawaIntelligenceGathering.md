# Full Ishikawa — Intelligence Gathering

*Paper 3 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — structured Socratic dialogue raises general intellectual humility with effects persisting two weeks.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — abstention rewarded alongside correctness; "I don't know" becomes a trained action.
- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — stated humility did not track decision consistency in LLMs or experts; measure behavior, not declarations.

## Goal

A full Ishikawa of the problem for your own situation. Every cause has a parent,
a witness, a check. No witness, no cause.

### Annotated bibliography

- **Zhang et al. (2026-12-17), [arXiv:2612.28117](https://arxiv.org/abs/2612.28117)** — RootReasoner: an RCA-specific rationale chain-of-thought schema decomposing long-horizon heterogeneous telemetry into progressive stages; +17% location accuracy.
- **Guo et al. (2026-12-07), [arXiv:2612.10489](https://arxiv.org/abs/2612.10489)** — EM-Agent treats proofreading as evidence gathering: each decision is an evidence chain where every claim cites the views that support it; AUROC 88.1 vs 82.7 for trained detectors.
- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — independent Verifier re-tests a Prover's hypothesis on raw telemetry with ANOVA, control charts, correlation and chi-square; auditable trail per conclusion.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Define the problem | One-line problem + 5W2H | Pareto from the failure log to pick the problem; CTQ from QFD; problem statement signed and dated | Scope is one problem, measurable |
| 2. Pick the branch set | Classic 6M: Method, Machine, Man, Material, Measurement, Environment | 8P service branches or 4P; personal 6M + time/schedule branch; fault-tree style top-down (FTA, CQE III.E.4) | Branches fixed before facts arrive |
| 3. Gather evidence | Retrospective pull from journal + failure log | Prospective logging, structured observation, critical-incident interviews, device telemetry, process walk (genchi genbutsu), document review; check sheets | Each cause has a source and a grade |
| 4. Build the tree | Sticky-note affinity pass | KJ method, tree diagram, interrelationship diagram, 5 Whys per branch, current-reality tree | Parent, witness, check for every cause |
| 5. Verify the measure | Trust the log | MSA: repeat counting, check definition of the measure, sampling plan; run chart/control chart baseline (CQE IV) | Measurement itself is repeatable |
| 6. Close the gate | Mark unknowns | Rank causes by evidence; mark guess as research task; cut unattested causes; hand the tree to the multi-agent paper | Every leaf passes or is marked |

### Annotated bibliography

- **Shafqat et al. (2026-08-13), [arXiv:2608.12741](https://arxiv.org/abs/2608.12741)** — KSR decomposes evidence synthesis into screening, extraction, analysis and synthesis, benchmarks each task, and routes to the best system with continuous expert validation.
- **Yan et al. (2026-12-10), [arXiv:2612.16120](https://arxiv.org/abs/2612.16120)** — EpiParamAgent runs a Boolean query to systematic-review parameter estimates across 22 reviews (12,758 records) in hours; experts keep interpretation and validation.
- **Gumus (2026-11-27), [arXiv:2611.37125](https://arxiv.org/abs/2611.37125)** — EvidenceAgentBench: rubric grades direction, estimate, GRADE certainty wording, harms, unretrieved citations and overclaiming; certainty-matched wording was the most frequent loss (19–33%).
- **Bischof et al. (2026-12-01), [arXiv:2612.01852](https://arxiv.org/abs/2612.01852)** — MQTO connector ontology links quality management, process data and production context through a bridging metric concept.

## Where the material comes from

| Source | What to take |
|---|---|
| ASQ CQE BoK | Corrective action, RCA, 5 Whys, check sheets, Pareto, sampling, MSA, control charts |
| Journal / failure log | Dates, mood, attempts, what happened |
| Receipts / bank / inventory | Material and money branch |
| Calendar / time blocks | Environment and method branch |
| Health / training logs | Man branch: sleep, diet, injury |
| Messages / email / GitHub issues | Promises, handoffs, what others did |
| Sensors / telemetry / device data | Machine branch raw evidence |
| ASRS / NASA / medical incident reports | Reference branch vocabulary, what to look for |

### Annotated bibliography

- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0: 40 CVEs, 410 runs; conventional telemetry records request syntax and resource impact but omits security decisions; 12 unmodified RCA methods showed zero lift; motivates resource-sink spans.
- **Zheng et al. (2026-08-15), [arXiv:2608.15193](https://arxiv.org/abs/2608.15193)** — Valhalla's File-Resource-Entity-Relationship-Graph keeps source identity and provenance while letting different knowledge states be reorganized.
- **Hou & Tan (2025-06-25), [arXiv:2506.20156](https://arxiv.org/abs/2506.20156)** — Irec builds a knowledge graph of personal learning history and recalls past insights just-in-time; source-mining architecture for your own record.
- **Sheng et al. (2026-12-02), [arXiv:2612.03330](https://arxiv.org/abs/2612.03330)** — CareHarness exposes source-preserving patient-record "evidence pieces" and attributes reward to the evidence-gathering actions.
- **Miyake et al. (2026-11-25), [medRxiv 10.64898/2026.11.24.26368854](https://www.medrxiv.org/content/10.64898/2026.11.24.26368854v1)** — 150 public medical incident reports reviewed by six clinicians; pooled inter-reviewer detailed-category kappa 0.503; AI-generated FTA candidates did not establish added value; contextual information is what the narratives lack.

## Branches

| Branch | Gather | Witness needed | Check |
|---|---|---|---|
| Method | How the fix was done, step by step | Log, code, notes | Someone repeats it cold |
| Machine | Tools, systems, devices, software | Config, trace, output | Read it back without me |
| Man | Me, other people, habits, sleep | Journal, messages, record | A second person confirms |
| Material | Money, food, inputs, parts | Receipts, inventory | Counted by another hand |
| Measurement | What I count, how I score | Raw data, formula | Recompute independently |
| Environment | Place, house, weather, schedule | Dates, temps, timestamps | Outside source confirms |

### Annotated bibliography

- **Seegers et al. (2026-11-01), [arXiv:2611.23294](https://arxiv.org/abs/2611.23294)** — parallel specialist analysts apply fault tree analysis, Kepner-Tregoe analysis and call-chain tracing; hypotheses reached independently by several analysts rank higher.
- **Wang et al. (2025-11-17), [arXiv:2511.12916](https://arxiv.org/abs/2511.12916)** — Fault2Flow extracts regulatory logic into PASTA-format fault trees, adds expert verification via human-in-the-loop, and synthesizes a verified executable workflow.
- **Wang et al. (2026-03-24), [arXiv:2603.22978](https://arxiv.org/abs/2603.22978)** — JFTA-Bench: a textual fault-tree representation plus 3,130-entry multi-turn benchmark for LLM malfunction tracking and error recovery.
- **Vautravers et al. (2026-08-24), [arXiv:2608.23906](https://arxiv.org/abs/2608.23906)** — STPA on a sociotechnical system links component behaviour to system-level loss scenarios; hazards emerge from interactions, not components alone.

## Completion test

Every cause has a parent, a witness, a check. Any cause that is a guess is cut or marked
as a research task.

### Annotated bibliography

- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — Verifier outputs are recorded with each conclusion as an auditable trail; Accept / Reject / Challenge loop.
- **Zhang et al. (2026-12-16), [arXiv:2612.26092](https://arxiv.org/abs/2612.26092)** — proof-carrying RCA evaluation binds claims to versioned contracts and emits checkable certificates or fail-safe abstentions with no reruns.
- **Gargouri et al. (2026-12-15), [arXiv:2612.23535](https://arxiv.org/abs/2612.23535)** — critical survey of validation oracles: a passing data-quality test cannot distinguish datasets that yield the same observation; eight witnesses show a pass hiding a violation.
- **Gumus (2026-11-27), [arXiv:2611.37125](https://arxiv.org/abs/2611.37125)** — answers that read the source review failed in 2.3% of rollouts vs 29.8% of those that never retrieved it.

Next: [Multi-Agent System](./TRIZMultiAgentSystem.md) → [FMEA](./TRIZFMEA.md)

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — learning from failure by outcome-supervised credit beats verbalized self-diagnosis.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — postmortem quality associates with future incident incidence; analysis quality is measurable.
- **Pope & Sillito (2026-10-19), [arXiv:2610.27380](https://arxiv.org/abs/2610.27380)** — 10-year Wikimedia study: post-incident changes are more time-consuming and concentrated in server configuration; learning must change where the work actually lives.
