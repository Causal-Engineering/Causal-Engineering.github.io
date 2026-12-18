# TRIZ Contradiction Matrix

*Paper 2 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Rządeczka et al. (2026-06-02), [arXiv:2606.03377](https://arxiv.org/abs/2606.03377)** — intellectual humility acts as a selective filter against pseudoscientific AI content, but does not help identify the source; epistemic vigilance works on content quality.
- **Kaman et al. (2025-08-29), [arXiv:2508.21517](https://arxiv.org/abs/2508.21517)** — wisdom modeled as a Z-number fuzzy system (restriction + confidence), grounded in phronesis and humility; uncertainty-conscious judgment rather than binary thinking.
- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — scaffolded Socratic dialogue raises general intellectual humility durably (N=400). Shows the disposition is trainable, not that it is the precondition.

## The shape

Rows = what you want to improve. Columns = what gets worse when you push it.
Cell = principle numbers that resolved it in your own record.

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — treats contradiction-matrix lookup as a theory-guided mutation operator for agent search; traceable from contradiction to selected principle.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — contradiction mining formalized as NER over improving/worsening parameter pairs; precision 85.6, recall 82.9.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — graph-based convergence: claims supported independently by TRIZ, Design Thinking and SCAMPER get linked as high-confidence candidates.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Learn the classical matrix | 39×39 engineering parameters, read a few cells | Mann's 48×48 matrix; study how parameters were derived; TRIZ contradiction theory | Can explain why a cell is a seeded analogy, not a law |
| 2. Choose your parameters | 8 personal parameters from memory | Bottom-up: code 50 trade-off incidents, then cluster into parameters; map to CQE risk/CTQ vocabulary | 8–12 parameters, defined |
| 3. Fill cells | Use own incident log only | Combine: incident records → 40 Principles lookup; DOE/taguchi (CQE VI) on controllable trade-offs; QFD to translate needs into characteristics; FMEA-derived trade-offs | Every filled cell cites an incident |
| 4. Handle blanks | Mark as research task | Run a small experiment (paired test, block design) or collect prospective data; log method | No cell filled from theory alone |
| 5. Validate | Re-read against one past failure | Held-out incident predicts the principle actually used; cold reviewer checks the cell; inter-rater agreement on a sample | Prediction matches or cell is corrected |
| 6. Maintain | Quarterly skim | Re-score after fixes; prune cells that failed twice | Matrix stays small and cited |

### Annotated bibliography

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — end-to-end prompt chain: contradiction detection, sentence extraction, summarization, parameter assignment to the 39 abstract parameters from patent text.
- **Muazu et al. (2026-05-29), [arXiv:2605.31149](https://arxiv.org/abs/2605.31149)** — QFD combined with LLM-supported theme clustering and requirement refinement under human oversight; traceability from need to technical requirement.
- **Kishore (2026-11-27), [arXiv:2611.37347](https://arxiv.org/abs/2611.37347)** — generalizability theory for LLM ratings (7,200 LLM + 360 human): iteration-to-iteration reliability was high (α .91–.94) while single-configuration generalizability was low; spreading across models and prompts beat adding iterations, and hidden length bias persisted.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — agent disagreement reflects code/definition complexity and human coding difficulty; use it to flag cells for human revision.

## Where the material comes from

| Source | What to take |
|---|---|
| Classical TRIZ matrix + Mann 48×48 | Parameter vocabulary, seed cell entries |
| ASQ CQE BoK V (risk assessment) | Risk matrices, acceptability criteria, RPN logic |
| ASQ CQE BoK VI (DOE, hypothesis testing) | How to test a cell cheaply and cleanly |
| QFD / CTQ work (CQE III) | Parameter list from real needs |
| AIAG-VDA FMEA handbook | Trade-off pairs already named by failure modes |
| Own incident + failure logs | The only cell evidence that counts |
| 40 Principles paper | Where cell numbers point |

### Annotated bibliography

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — public patents as the source corpus and the prompt design for extracting TRIZ parameter pairs.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — retrieval grounding in a TRIZ knowledge base reduces semantic noise and extraction inconsistency versus direct LLM prompting.
- **Muazu et al. (2026-05-29), [arXiv:2605.31149](https://arxiv.org/abs/2605.31149)** — QFD + LLM clustering under human oversight as the path from needs to parameters.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — codes with lower human inter-rater reliability are the ones LLM agents disagree on most; disagreement is a signal for which definitions need fixing.

## The matrix

| Improve ↓ / Worsens → | Time | Money | Sleep |
|---|---|---|---|
| Time | — | | |
| Money | | — | |
| Sleep | | | — |

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — matrix cell as the unit that seeds a specific principle, logged alongside the transformation it produced.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — contradiction and principle records linked in a persistent graph so convergent claims can be traversed.
- **Okazaki et al. (2025-10-17), [arXiv:2510.15428](https://arxiv.org/abs/2510.15428)** — ontology-guided extraction of FMEA worksheets into a knowledge graph; a template for linking failure causes across heterogeneous records.

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — durable humility gains after structured dialogue; the loop's dispositional side.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — reward abstention so the model (and the man) stops pretending to certainty.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — better postmortems associate with lower future incident rates; the loop is measurable.
