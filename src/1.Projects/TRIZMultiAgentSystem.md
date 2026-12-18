# Multi-Agent System

*Paper 4 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

No agent, no matrix, no fix design runs past Step 0. The human owns this row.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Pick architecture | Single agent with read-only tools | Role pipeline (collectors → builder → falsifier → FMEA → human), or hierarchical orchestrator with workers, or adversarial pairs | Start with the smallest run that produces a tree |
| 2. Fix artifacts | Markdown tables in git | JSONL/Markdown ledgers: cause id, parent, witness, check, kill condition, failure mode, scores, provenance | Every handoff is a file with an id |
| 3. Assign roles | One model, separate prompts | Separate contexts/models for independence; collector, builder, falsifier, FMEA scorer, scribe | Builder ≠ verifier; verifier sees no builder reasoning |
| 4. Orchestrate | Human triggers each step | Parallel fan-out per evidence source with merge + conflict log; retries; timeouts; budget cap | Run is reproducible from the inputs |
| 5. Verify & govern | Human reads the output | Cold verifier runs the check with no context; audit trail; test suite of past failures; cost/token log | Check passes without the builder present |
| 6. Roll out | One project | Reuse prompts/schema across projects; measure hit rate and cost per resolved problem | Cheaper than the problem it solves |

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

## Rules

- No agent votes Step 0.
- No unattested cause enters the tree.
- No cause is killed without a kill condition written down.
- Every handoff is a file, not a conversation.
- The human is never the cold verifier; the builder is never the verifier.

## Grounded in

| Source | What to take |
|---|---|
| ASQ CQE BoK V.E/F | Corrective action, recurrence control, verification of effectiveness |
| ASQ CQE BoK II (audit) | Independence, evidence, traceability |
| FMEA / FMECA handbooks | Scoring scales and FMEA role split |
| Agent harness practice | Context isolation, provenance, budget caps, evals |

Next: [FMEA](./TRIZFMEA.md)

## Loop

**"I don't need ME ... I NEED God!"**
