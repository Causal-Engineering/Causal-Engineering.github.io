# TRIZ Contradiction Matrix

*Paper 2 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

### Annotated bibliography

- **Rządeczka et al. (2026-06-02), [arXiv:2606.03377](https://arxiv.org/abs/2606.03377)** — Experiment (N=99) assigning participants to evaluate AI-generated health dialogues varying from scientifically accurate to moderately or strongly pseudoscientific. Higher intellectual humility predicted rating pseudoscientific content as significantly less credible, but was uncorrelated with credibility ratings of accurate content. Humility did not predict ability to identify the AI as the source of the dialogue, suggesting epistemic vigilance operates on content quality rather than source attribution. An evolutionary framing: humility is an ancestral filter for uncertain information environments, not a test of the messenger.
- **Kaman et al. (2025-08-29), [arXiv:2508.21517](https://arxiv.org/abs/2508.21517)** — Models wisdom as a Z-number fuzzy inference system where each decision carries both a wisdom score (restriction) and a confidence score (certainty). One hundred participants produced think-aloud responses to culturally neutral moral dilemma pictures, mapped to five wisdom components and combined through 21 rules with membership functions tuned by Gaussian kernel density estimation. The prototype correlated modestly but significantly with established wisdom scales and negligibly with unrelated traits. It is a concrete computational shape for holding judgment and uncertainty together, which is what a matrix cell with a caveat is supposed to do.
- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — Randomized controlled experiment (N=400) in which participants engaged in structured LLM-mediated Socratic dialogue progressing from conceptual understanding of intellectual humility through application, analysis, evaluation and generation of self-relevant scenarios. Compared with a time-matched control, it produced a systematic increase in general intellectual humility, reduced rank-order stability and tripled the rate of reliable individual improvement. The effects persisted two weeks later with no detectable decay, generalized across political affiliation and did not depend on baseline personality. Shows the disposition is trainable; it does not make the disposition the precondition.

## The shape

Rows = what you want to improve. Columns = what gets worse when you push it.
Cell = principle numbers that resolved it in your own record.

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — Treats the contradiction matrix as a source of structured, explainable mutation directions for LLM-agent evolutionary search instead of random edits. Claims must connect contradiction identification, selected TRIZ principle, code transformation, evaluation metrics and promotion decision. Functional information under a frozen reference contract is combined with TRIZ Ideality, and hard gates separate promotion from metric improvement. In cybersecurity evaluations the traceable chain produced small F1 gains and, in one 45-activity campaign (0.8325 → 0.8483 macro-F1), a result that still failed its frozen gate.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — Formalizes contradiction mining as named entity recognition over patent sentences, extracting improving and worsening parameter pairs. A dense retriever over a TRIZ knowledge base, cross-encoder reranking and structured prompting cut semantic noise and hallucination compared with direct LLM prompting. On PaTRIZ it achieved precision 85.6%, recall 82.9%, F1 84.2%, +7.3 points over the strongest prompt-enhanced GPT baseline. The parameter pair is the atomic unit the matrix organizes; this paper is a current method for producing those units at scale.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — IdeaForge links contradictions, inventive principles, needs, transformations, analogies and candidate claims in a persistent FalkorDB graph across TRIZ, Design Thinking and SCAMPER agents. Claims independently supported by multiple methodologies are connected with CONVERGENT relationships, which acts as a graph-traversal form of matrix-cell lookup. An InnovationScore ranks claims by convergent support, methodology diversity, claim strength and prior-art challenge count. The schema and convergence pipeline are a template for storing matrix cells with provenance instead of bare numbers.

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

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — A single GPT-4 prompt via LangChain runs contradiction detection, sentence extraction, contradiction summarization, parameter extraction and assignment to the 39 abstract TRIZ parameters. The authors note earlier finetuned BERT sentence classifiers handled simple concepts like problems or solutions but struggled on the complex abstraction of contradiction. Their result is that an off-the-shelf GPT-4 is a serious alternative to existing approaches. It is the cheapest known route for turning a patent corpus into candidate parameter pairs.
- **Muazu et al. (2026-05-29), [arXiv:2605.31149](https://arxiv.org/abs/2605.31149)** — Four-stage UXR point-of-view study combining a psychological/behavioral/design structuring layer with structured validation using the DeLone and McLean IS Success Model and Quality Function Deployment. LLM-supported synthesis assisted theme clustering, requirement refinement and hypothesis formulation under human oversight. It produced nine Cognitive Accessibility UXR Play Cards and stakeholder-specific articulation of findings. The useful transfer is QFD-style translation from vague needs into measurable, traceable technical requirements, which is how personal parameters should be derived rather than invented.
- **Kishore (2026-11-27), [arXiv:2611.37347](https://arxiv.org/abs/2611.37347)** — A generalizability-theory tutorial using 7,200 LLM ratings and 360 human ratings of 120 L2 written requests across prompts, models and iterations. Repeated iterations of one configuration showed high reliability (Krippendorff α .91–.94), but generalizability across prompts and models was low (G=.74), with response × model interaction the largest error source. Spreading ratings across 4 prompts and 3 models reached moderate agreement with trained humans (r=.88, quadratic weighted κ=.72), while longer responses were rewarded at β=0.23 points per SD and reliability measures did not reveal that bias. The direct lesson for matrix cells: vary prompts and models, do not just repeat one scorer.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — Two LLM agents (Qwen 2.5 7B, Llama 3.1 8B) coded the same data; the codes with lower human inter-rater reliability were the ones on which the two agents disagreed most. Codes whose definitions describe more than one indicator attracted more disagreement. Disagreement-guided codebook revision by Qwen 2.5 14B did not reliably improve agreement, and a stronger model pair (GPT-5.5, Claude Haiku 4.5) stayed below baseline after every revision. The recommended workflow is hybrid: agents flag ambiguous codes, humans revise them.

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

- **Trapp & Warschat (2024-03-21), [arXiv:2403.14258](https://arxiv.org/abs/2403.14258)** — Public patents are the source corpus: the prompt extracts contradiction sentences and maps their improving and worsening sides onto the 39 TRIZ engineering parameters. The paper documents the LangChain prompt structure for detection, extraction, summarization and parameter assignment. It confirms the historic patent-analysis origin of the matrix while showing the corpus can be refreshed with current patents. For a personal matrix the same pipeline can run over your own incident narratives with personal parameters swapped in.
- **Xu et al. (2026-02-27), [arXiv:2602.23656](https://arxiv.org/abs/2602.23656)** — TRIZ-RAGNER shows that retrieval grounding in a structured TRIZ knowledge base reduces semantic ambiguity, domain dependence and hallucination relative to direct LLM prompting. It evaluates on the PaTRIZ dataset and reports F1 84.2 for contradiction pair identification, +7.3 over the strongest prompt-enhanced GPT baseline. The architecture has three named pieces: dense retrieval, cross-encoder reranking, structured prompting. This is a reusable blueprint for a personal contradiction-mining tool.
- **Muazu et al. (2026-05-29), [arXiv:2605.31149](https://arxiv.org/abs/2605.31149)** — QFD builds the bridge from stakeholder needs to technical characteristics, with LLM-supported clustering and requirement refinement under human oversight. The study validates requirements through the DeLone and McLean model and QFD, and produces nine Cognitive Accessibility UXR Play Cards. It reports that many usability and engagement problems originate in ambiguous or under-specified requirements rather than interface design. Personal parameters need the same rigor: a bad parameter list produces a useless matrix.
- **Khatri et al. (2026-12-11), [arXiv:2612.19378](https://arxiv.org/abs/2612.19378)** — The paper measures disagreement between two LLM agents as a signal of codebook ambiguity and human coding difficulty. Codes with lower human inter-rater reliability and codes defining more than one indicator generated the most agent disagreement. Automatic disagreement-guided codebook revision failed to reliably improve agreement, including for a frontier model pair. The practical takeaway is to use disagreement as a triage flag for human revision of matrix parameter definitions.

## The matrix

| Improve ↓ / Worsens → | Time | Money | Sleep |
|---|---|---|---|
| Time | — | | |
| Money | | — | |
| Sleep | | | — |

### Annotated bibliography

- **Liu et al. (2026-10-03), [arXiv:2610.04555](https://arxiv.org/abs/2610.04555)** — The matrix cell is the unit that seeds a specific principle, and every promotion decision is logged with the contradiction that triggered it. TRIZ^a combines TRIZ Ideality and functional information with hard gates so a cell-driven edit cannot be promoted on metric improvement alone. In three cybersecurity experiments the paired-rerun protocol produced small F1 gains, and one long campaign failed its frozen gate despite a macro-F1 rise. It is an operational definition of what a cell should produce: a traceable, gated intervention.
- **Bose (2026-05-13), [arXiv:2605.13311](https://arxiv.org/abs/2605.13311)** — Contradiction and principle records live as nodes in a persistent graph, linked to needs, transformations and candidate claims. Convergence is detected by graph traversal: claims supported by multiple methodologies get CONVERGENT edges and higher InnovationScore. The legal technology experiment reports more diverse and traceable candidates than single-methodology baselines. The matrix as a graph of cells with provenance is arguably more useful than a flat 39×39 table.
- **Okazaki et al. (2025-10-17), [arXiv:2510.15428](https://arxiv.org/abs/2510.15428)** — OGPAL transforms FMEA worksheets from multiple manufacturing lines into a unified knowledge graph using LLM-assisted, ontology-guided extraction of actions, states, components and parameters. A relational graph convolutional network with a process-aware scoring function learns embeddings that respect semantic relationships and sequential process flows, and link prediction ranks candidate fault causes. On automotive pressure sensor assembly lines it reached nDCG@20 of 0.719 versus 0.450 for a RAG baseline and 0.559 for plain RGCN. Ablations confirm both LLM-driven conceptualization and process-aware learning contribute. A concrete design for linking cells and causes across heterogeneous records.

## Loop

**"I don't need ME ... I NEED God!"**

### Annotated bibliography

- **Mahjabin & Baten (2026-03-25), [arXiv:2603.23855](https://arxiv.org/abs/2603.23855)** — A randomized trial (N=400) showing general intellectual humility rises after scaffolded Socratic LLM dialogue and persists two weeks later. The effect generalized across political affiliation and did not depend on baseline personality. It tripled the rate of reliable individual improvement relative to a time-matched control. The loop's dispositional side is trainable; the matrix's repeated use is a training ground.
- **Jha et al. (2026-01-27), [arXiv:2601.20126](https://arxiv.org/abs/2601.20126)** — Reinforcement learning with verifiable rewards teaches models to abstain ("I don't know") alongside being correct, using moderate abstention rewards around −0.25 to 0.3. On MedMCQA and Hendrycks Math this reduced incorrect responses without severe accuracy loss on multiple choice. Open-ended QA needed supervised abstention training to offset limited exploration. The loop's honesty check: reward the confession of uncertainty, not only the hit.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore scores a decade of Microsoft incident postmortems on a 13-dimension rubric under the Facts, Analysis, Clarity and Transfer pillars. Within a team, a one-step rise in the quality composite at quarter q is associated with a 34% lower incident rate at quarter q+1, while completion-field proxies return null. On 300 public postmortems from 60 organizations it also detects inconsistencies such as conflicting durations or root causes. The matrix loop is measurable if the postmortem quality is scored, not merely counted.
