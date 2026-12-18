# FMEA — Full Treatment

*Paper 5 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — durable intellectual humility gains via scaffolded Socratic dialogue.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — abstention rewarded alongside correctness in LLMs.
- **Wodziński et al. (2026-08-17), [arXiv:2608.17105](https://arxiv.org/abs/2608.17105)** — declared humility does not guarantee consistent decisions; the scoring must be tested.

## What it is

FMEA = how things break down for you. Every failure mode ties to a cause in the
[full Ishikawa](./TRIZIshikawaIntelligenceGathering.md), scored on evidence, not vibes.

### Annotated bibliography

- **Malyi et al. (2026-12-09), [arXiv:2612.15035](https://arxiv.org/abs/2612.15035)** — quantitative physical-burden FMEA over 280 turbines / 2,563 turbine-years; decomposes downtime into empirical occurrence and observed severity, drops unvalidated detectability, and shares only two top-ten priorities with rate rankings.
- **Younus et al. (2025-11-21), [arXiv:2511.17743](https://arxiv.org/abs/2511.17743)** — state-of-the-art review: conventional FMEA is manual, document-centric, expert-dependent; AI/ML/NLP and ontologies push toward data-driven, traceable, model-integrated FMEA.
- **Boston et al. (2026-06-01), [arXiv:2606.02494](https://arxiv.org/abs/2606.02494)** — FMEA-adapted severity triage for agentic systems where structural defects mask task-level errors.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Pick the variant | Personal dFMEA + pFMEA in one table | dFMEA, pFMEA, uFMEA split; FMECA with criticality; or system FMEA | Variant written at the top of the file |
| 2. Define functions | List what must work | Function analysis / boundary diagram; CTQ list; requirements traceability | Every function has a failure definition |
| 3. Enumerate failure modes | Pull from Ishikawa tree + memory | Deductive: FTA (IEC 61025); HAZOP guidewords (IEC 61882) for life processes; STPA for interactions; historical incident log; 5 Whys | Mode → effect → cause on one line |
| 4. Score | Own anchors, one pass | Calibrated anchors; sample of 10 scored by a second person (MSA-style agreement); test-retest next week | Score is repeatable by another hand |
| 5. Rank | RPN = S × O × D | Also AIAG-VDA Action Priority (S/O/D lookup); FMECA criticality; risk matrix + acceptability criteria (CQE V) | High-S items flagged regardless of RPN |
| 6. Act & verify | Fix the top 3 | Fix design through the four gates; poka-yoke; control plan; re-score; cold verifier; periodic re-review | RPN drops; problem stays gone; ledger updated |

### Annotated bibliography

- **Touzet et al. (2025-12-09), [arXiv:2512.08723](https://arxiv.org/abs/2512.08723)** — AI risk management needs scenario building (causal map hazard→harm) + risk estimation; reviews FTA, FMEA/FMECA, STPA, Bayesian networks; sectors pair deterministic guarantees with probabilistic assessment.
- **Armato et al. (2026-03-06), [arXiv:2603.06299](https://arxiv.org/abs/2603.06299)** — FTMEA integrates safety failure and security threat modes with Cross-Domain Correlation Factors and a modified RPN; uncovers cross-domain risks baseline FMEA/TARA misses.
- **Shefa & Topcu (2025-11-04), [arXiv:2511.02874](https://arxiv.org/abs/2511.02874)** — compares FMEA, FHA and FFIP: FFIP surfaces emergent behavior, second-order effects and fault propagation; MBSE integration is mostly FMEA-only and immature for the others.
- **Lin et al. (2026-06-01), [medRxiv 10.64898/2026.05.29.26354437](https://www.medrxiv.org/content/10.64898/2026.05.29.26354437v1)** — extends 3-dimensional FMEA to 8 patient-safety dimensions with three LLM families; 7/8 dimensions reached fair-or-better ICC(A,1) 0.53–0.83; agreement measures reproducibility, not correctness.

## Where the material comes from

| Source | What to take |
|---|---|
| AIAG & VDA FMEA Handbook (2019) | Structure, 7-step approach, Action Priority |
| MIL-STD-1629A / IEC 60812 | FMECA, criticality, FMEA procedure |
| ASQ CQE BoK III.E.4 | FMEA/FMECA/FTA/hazard analysis definitions |
| ASQ CQE BoK V | Risk assessment, risk matrices, corrective/preventive action |
| FTA / HAZOP / STPA | Failure modes the fishbone misses |
| Ishikawa tree | Cause column |
| Own incident + failure logs | Occurrence and detection evidence |
| Cold verifier | Detection ground truth |

### Annotated bibliography

- **Okazaki et al. (2025-10-17), [arXiv:2510.15428](https://arxiv.org/abs/2510.15428)** — LLM-assisted ontology extraction turns FMEA worksheets into a unified knowledge graph; RGCN with process-aware scoring predicts fault causes (nDCG@20 0.719 vs 0.450 RAG baseline).
- **Kabakci-Zorlu et al. (2025-09-22), [arXiv:2509.17834](https://arxiv.org/abs/2509.17834)** — foundation models aggregate unstructured technical documents into a structured FMEA stored in a relational database.
- **Wang et al. (2025-11-04), [arXiv:2511.02223](https://arxiv.org/abs/2511.02223)** — LLM classifies 254 radiotherapy safety incidents into pathway/contributory taxonomies; ANOVA, ordinal logistic regression and association rules surface severity drivers.
- **Shyalika et al. (2026-04-25), [arXiv:2604.23446](https://arxiv.org/abs/2604.23446)** — FMEA knowledge graph combined with telemetry for embodied Q&A; severe expert-rated overclaims fall from 28% to 2%.
- **Wei et al. (2026-04-03), [arXiv:2604.22777](https://arxiv.org/abs/2604.22777)** — FMEA-driven fault injection into a multi-fidelity digital twin; 19 engine fault types, 20-class diagnosis Macro-F1 96.2%.
- **Miyake et al. (2026-11-25), [medRxiv 10.64898/2026.11.24.26368854](https://www.medrxiv.org/content/10.64898/2026.11.24.26368854v1)** — clinician-annotated HFACS evaluation of medical incident reports; inter-reviewer kappa 0.503 and AI-generated FTA candidates did not establish added value.

## The table

| # | Failure mode | Effect | Cause | S | O | D | RPN | Evidence | Action | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | *how it breaks* | *what happens* | *Ishikawa cause* | 1–10 | 1–10 | 1–10 | S×O×D | *witness* | *fix* | *cold check* |
| … | same shape | | | | | | | | | |

### Annotated bibliography

- **Armato et al. (2026-03-06), [arXiv:2603.06299](https://arxiv.org/abs/2603.06299)** — worked example of a modified RPN with explicit mapping tables and quantitative correlation values against a baseline FMEA.
- **Malyi et al. (2026-12-09), [arXiv:2612.15035](https://arxiv.org/abs/2612.15035)** — column-by-column alternative: occurrence and severity from empirical exposure-normalized data; detectability omitted when unvalidated.
- **Shyalika et al. (2026-04-25), [arXiv:2604.23446](https://arxiv.org/abs/2604.23446)** — FMEA-KG entry structure (failure mode → effect → cause) grounded in telemetry for an auditable answer.

## Scoring scales

| Score | Severity (S) | Occurrence (O) | Detection (D) |
|---|---|---|---|
| 10 | Catastrophic — stops life/work | Happens every time | Nobody can see it |
| 7 | Serious — days lost | Happens often | Only I notice, late |
| 4 | Moderate — a block lost | Happens sometimes | Caught in review |
| 1 | Minor — a minute lost | Rare | Caught immediately, cold |

D = 10 means blind; D = 1 means somebody else's cold check catches it.

### Annotated bibliography

- **Lin et al. (2026-06-01), [medRxiv 10.64898/2026.05.29.26354437](https://www.medrxiv.org/content/10.64898/2026.05.29.26354437v1)** — dimension-level reliability varies: D1 actual harm ICC 0.834 and D8 economic impact 0.782 excellent, D5 systemic impact 0.275 poor; score only dimensions that are reliably extractable today.
- **Kishore (2026-11-27), [arXiv:2611.37347](https://arxiv.org/abs/2611.37347)** — variance from prompts, models and iterations; 7,200 LLM ratings; spreading across 4 prompts and 3 models reached human agreement (r .88, quadratic weighted κ .72) while single-configuration reliability looked falsely high.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — LLM-agent disagreement tracks code-definition complexity and human coding difficulty; flag ambiguous scale anchors for human revision.
- **Vahedi et al. (2026-10-11), [arXiv:2610.15958](https://arxiv.org/abs/2610.15958)** — SIGHT 20-item appraisal: sample/item provenance, independence and blinding, ground-truth fairness, paired/repeated measures, calibration and uncertainty.

## Rules

1. Every failure mode cites a cause already in the Ishikawa tree.
2. Evidence only in the Evidence column. No evidence, no score.
3. Rank by RPN, but anything with S ≥ 7 is fixed regardless of RPN.
4. Re-score after the fix. A fix that does not lower RPN is a bandaid.
5. The fix must pass the four gates: reproducible, repeatable, inexpensive, durable.
6. The verifier is not the builder. The human does not verify alone.

### Annotated bibliography

- **Pan et al. (2026-09-28), [arXiv:2609.35316](https://arxiv.org/abs/2609.35316)** — adapts reliability engineering to AI: failure definitions, operating envelopes, FMEA, accelerated testing, field monitoring, reliability growth, FRACAS and TEVV; four-level failure framework.
- **Touzet et al. (2025-12-09), [arXiv:2512.08723](https://arxiv.org/abs/2512.08723)** — combines deterministic guarantees for unacceptable events with probabilistic assessment of the broader risk landscape.
- **Younus et al. (2025-11-21), [arXiv:2511.17743](https://arxiv.org/abs/2511.17743)** — names the open challenges: data quality, explainability, standardisation, interdisciplinary adoption.
- **Boston et al. (2026-06-01), [arXiv:2606.02494](https://arxiv.org/abs/2606.02494)** — maturity staging: monitoring moves from structural characterization to error detection to reliability tracking as integration defects resolve.

## Action gate

| Gate | Question | Passes only if |
|---|---|---|
| Reproducible | Can a stranger get my result? | Inputs, steps, code written down |
| Repeatable | Does it hold next month? | Holds on second person, other hands |
| Inexpensive | What does it cost to keep? | Less than the problem did |
| Durable | Does it survive my absence? | Nobody has to be me |

### Annotated bibliography

- **Owoyemi (2026-12-17), [arXiv:2612.27836](https://arxiv.org/abs/2612.27836)** — reconstruction test 41 days later recovered data, splits, config, weights, selection and figures, but code revision was missing and nine records partly recoverable; byte-identical checkpoint still produced different predictions.
- **Gargouri et al. (2026-12-15), [arXiv:2612.23535](https://arxiv.org/abs/2612.23535)** — separates consumer requirement, observation, acceptance rule and release policy; a pass cannot establish fitness on its own.
- **Zhang et al. (2026-12-16), [arXiv:2612.26092](https://arxiv.org/abs/2612.26092)** — proof-carrying evaluation: bind claims to versioned contracts; checkable certificates and fail-safe abstentions.
- **Wang et al. (2026-12-17), [arXiv:2612.29063](https://arxiv.org/abs/2612.29063)** — Trajectory-to-Evidence checks whether analytical conclusions are supported by reliable evidence; best agent configuration reached only 37.1% verifiable completion.
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — deterministic gate applies learnings reversibly and verifies by replay of recorded inputs; invariant core never self-edited.

## Loop

Did the success make me think I am God? **"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — repair credit comes from outcomes, not from the agent's flattering self-diagnosis.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — better postmortems correlate with a 34% lower next-quarter incident rate; quality of the loop is measurable.
- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — intellectual humility can rise durably through structured dialogue; check it at the loop.
