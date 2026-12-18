# Multi-Agent System

*Paper 4 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

No agent, no matrix, no fix design runs past Step 0. The human owns this row.

### Annotated bibliography

- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — training LLMs to abstain ("I don't know") with verifiable rewards; an honest agent must be able to stop.
- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — scaffolded dialogue raises intellectual humility durably (N=400); the human side of the gate.
- **Tetteh et al. (2026-07-09), [arXiv:2607.08054](https://arxiv.org/abs/2607.08054)** — Constitutional Meta-STPA turns STPA on the LLM safety-analysis tool itself: 21 tool principles + 8 meta-safety principles, each bound to a code enforcement point.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Pick architecture | Single agent with read-only tools | Role pipeline (collectors → builder → falsifier → FMEA → human), or hierarchical orchestrator with workers, or adversarial pairs | Start with the smallest run that produces a tree |
| 2. Fix artifacts | Markdown tables in git | JSONL/Markdown ledgers: cause id, parent, witness, check, kill condition, failure mode, scores, provenance | Every handoff is a file with an id |
| 3. Assign roles | One model, separate prompts | Separate contexts/models for independence; collector, builder, falsifier, FMEA scorer, scribe | Builder ≠ verifier; verifier sees no builder reasoning |
| 4. Orchestrate | Human triggers each step | Parallel fan-out per evidence source with merge + conflict log; retries; timeouts; budget cap | Run is reproducible from the inputs |
| 5. Verify & govern | Human reads the output | Cold verifier runs the check with no context; audit trail; test suite of past failures; cost/token log | Check passes without the builder present |
| 6. Roll out | One project | Reuse prompts/schema across projects; measure hit rate and cost per resolved problem | Cheaper than the problem it solves |

### Annotated bibliography

- **Fu et al. (2026-12-07), [arXiv:2612.11426](https://arxiv.org/abs/2612.11426)** — systematic review of collaborative intelligence: organization, runtime coordination, system evolution, plus open challenges in trustworthiness and self-improvement.
- **Mai et al. (2026-11-25), [arXiv:2611.34112](https://arxiv.org/abs/2611.34112)** — review of expert gating, model cascades and agent orchestration; hard selection dominates; miscalibration and cascading errors are the recurring safeguards failure.
- **Liu et al. (2026-11-27), [arXiv:2611.37168](https://arxiv.org/abs/2611.37168)** — roadmap for reliable recursive self-improvement: taxonomy of what improves and who drives it; feedback design is the bottleneck.
- **Tang et al. (2026-11-23), [arXiv:2611.30181](https://arxiv.org/abs/2611.30181)** — agentic-era RAG review: indexing, pre-retrieval, retrieval, post-retrieval and orchestration as first-class lifecycle stages.

## Roles

| Role | Job | Out | Gate |
|---|---|---|---|
| Collector | Gather raw evidence per source | Witnessed causes | No witness, no cause |
| Ishikawa builder | Place causes under parents | Full tree | Every cause has parent, witness, check |
| Falsifier | Try to kill each cause | Kill condition | "What would disprove me?" |
| FMEA scorer | How it breaks: severity, occurrence, detection | Ranked failure modes | Evidence only, no vibes |
| Human | Step 0, root cause, fix design | Decision + 40 Principles / matrix lookup | Never delegates Step 0 |
| Cold verifier | Somebody else's check, run cold | Pass/fail | Not the builder |
| Scribe | Update the ledger | Log entry | One line |

### Annotated bibliography

- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — Prover and independent Verifier: the Verifier re-tests against raw telemetry with deterministic statistics and accepts/rejects/challenges.
- **Seegers et al. (2026-11-01), [arXiv:2611.23294](https://arxiv.org/abs/2611.23294)** — specialist analysts in parallel apply different established RCA techniques; agreement across independent analyses ranks hypotheses higher.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — specialist agents contributing structured entities (contradictions, principles, needs, analogies) to one persistent knowledge graph.

## Order

| # | Who | Does | Hands off |
|---|---|---|---|
| 0 | Human | Step 0 | Go / stop |
| 1 | Collectors | Fan out per source | Witnessed causes |
| 2 | Ishikawa builder | Merge, place, reject unattested | Full tree |
| 3 | Falsifier | Try to kill each cause | Kill conditions |
| 4 | FMEA scorer | Score failure modes | Ranked list |
| 5 | Human | Root cause + fix design | Decision |
| 6 | Cold verifier | Run check cold | Pass/fail |
| 7 | Scribe | Loop note | One line |

### Annotated bibliography

- **Solanki et al. (2026-10-20), [arXiv:2610.28611](https://arxiv.org/abs/2610.28611)** — stateful multi-agent system on directed cyclic graphs over a property graph; causal graph algorithms and temporal back-traversal isolate blast radius.
- **Noll et al. (2026-11-06), [arXiv:2611.09298](https://arxiv.org/abs/2611.09298)** — asynchronous causal diagnostics hands structured reports to a DAG of ReAct workers; RAG memory, conformal prediction bounds, software-enforced human-in-the-loop guardrails.
- **Pal et al. (2026-12-09), [arXiv:2612.14245](https://arxiv.org/abs/2612.14245)** — ATLAS: log templates as retrieval unit; agentic template-centric search cut investigation cycles from weeks to days.
- **Husom et al. (2026-12-15), [arXiv:2612.24182](https://arxiv.org/abs/2612.24182)** — how analytical work is allocated between model and harness (raw code sandbox vs structured analysis tools) changes agent RCA performance as much as model choice.

## Rules

- No agent votes Step 0.
- No unattested cause enters the tree.
- No cause is killed without a kill condition written down.
- Every handoff is a file, not a conversation.
- The human is never the cold verifier; the builder is never the verifier.

### Annotated bibliography

- **Chen et al. (2026-11-17), [arXiv:2611.23362](https://arxiv.org/abs/2611.23362)** — TRACE-MAS diagnoses collaboration failures from interaction traces with source-aware attribution and minimal repair interventions.
- **Shah & Kathrotia (2026-11-17), [arXiv:2611.23346](https://arxiv.org/abs/2611.23346)** — hash-chained state-transfer audit records at harness boundaries localize root causes and catch cross-transfer violations missed by tool-only logs.
- **Zhan et al. (2026-11-04), [arXiv:2611.06727](https://arxiv.org/abs/2611.06727)** — Airlock uses an append-only provenance DAG to trace forward to tainted executions and backward to root causes, then selectively contains.
- **Xu et al. (2026-12-17), [arXiv:2612.29384](https://arxiv.org/abs/2612.29384)** — self-induced livelock in agent harnesses from context compaction loops; a monitor based on new tool calls/writes stopped 48/48 scripted loops; reproduced across six released harnesses including pi and Hermes.
- **Gao et al. (2026-12-06), [arXiv:2612.09438](https://arxiv.org/abs/2612.09438)** — three-level forensic localization in LLM multi-agent systems (source agent, compromised module, contaminating units) with 21,200 annotated interaction logs.

## Grounded in

| Source | What to take |
|---|---|
| ASQ CQE BoK V.E/F | Corrective action, recurrence control, verification of effectiveness |
| ASQ CQE BoK II (audit) | Independence, evidence, traceability |
| FMEA / FMECA handbooks | Scoring scales and FMEA role split |
| Agent harness practice | Context isolation, provenance, budget caps, evals |

### Annotated bibliography

- **Boston et al. (2026-06-01), [arXiv:2606.02494](https://arxiv.org/abs/2606.02494)** — monitoring agentic systems at within-run, cross-run and structural scopes; findings triaged through severity classification adapted from FMEA, routing 97% to automated tracking and 2% to humans.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore: 13-dimension anchored rubric under FACT pillars, three-valued sufficiency gate, stable across three LLM judge families (r ≥ .85).
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — nine role-specialized agents, typed reports, protected risk manager, invariant core no self-edit can reach, reversible gated prompt learning verified by replay.
- **Owoyemi (2026-12-17), [arXiv:2612.27836](https://arxiv.org/abs/2612.27836)** — MAEA evidence continuity + reconstruction test: 41 days later data, splits, config, weights and figures recovered while nine records were only partly recoverable and code revision was missing.

Next: [FMEA](./TRIZFMEA.md)

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — outcome-supervised credit for failure repair beats LLM self-diagnosis ordering (random).
- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — humility is trainable; the loop's dispositional check.
- **Pope & Sillito (2026-10-19), [arXiv:2610.27380](https://arxiv.org/abs/2610.27380)** — post-incident evolution is distinct and slow; the loop must budget for it.
