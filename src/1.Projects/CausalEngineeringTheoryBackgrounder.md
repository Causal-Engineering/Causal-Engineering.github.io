# Causal Engineering Data Framework — Theoretical Backgrounder

*Sparse on purpose. The theory behind the causal-engineering model data framework: provenance-carrying claims, assumptions as contracts, contradictions as first-class records, and deterministic verification gates. The Anthropic Rattle/AnTT preview is treated as one data point only and underweighted; the foundations here come from the wider verification, proof-assistant, causal-inference and provenance literature.*

Related: [Personal Dashboard — Engineering Spec](./PersonalDashboardEngineeringSpec.md) · [TRIZ Implementation Strategy](./TRIZ%20Strategy.md) · [RSI Architecture Roadmap — 2027+](./TRIZ%20RSI%20Architecture%20Roadmap.md) · [Worked example: The 2,500-Person Power Plant](./TownWasteToSteam.md) · [AI and Agentic Engineering](./TownWasteToSteamAIAgents.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The ledger serves the man; the man does not serve the ledger. |

No agent, claim, proof obligation or verification gate outranks the human's Step 0. A verifier can check internal consistency; it cannot check the heart.

## 1. What the framework is, and the problem it solves

**Thesis.** Causal engineering is causal inference (Pearl/Rubin tradition) at scale on and with agentic systems. The field records provenance well and estimates effects well; almost nobody joins them. The join is where agents fail: an output flows downstream, a claim propagates, a benchmark number is quoted as if it were an effect. The framework is an instrument for occupying that join — a content-addressed corpus, claims, contradictions, assumptions, and deterministic build gates. [Causal.Engineering strategic backgrounder v0.2 (2026-11-22)]

**Unit of work.** The claim-with-provenance, not the episode: source hash + date + claim + assumptions + falsifier + evidence links. Claims are grouped by the five workstreams: W1 identification under agentic data-generating processes, W2 measurement and provenance infrastructure, W3 automation of the causal workflow, W4 multi-agent attribution and responsibility, W5 evaluation of causal claims.

**What it is not.** Not a new programming language, proof assistant, or theorem prover; not a truth oracle for causation; not a replacement for judgment; not a pile of summaries. It is proof-carrying data analysis in the small: explicit assumptions, auditable dataflow, deterministic gates, and honest "unproved" states.

**Core rule.** One home per fact; text is the source of truth; renders (poems, tapes, dashboards, papers) are derived; contradictions are never smoothed away; a claim without a source hash, a date and a testable assumption row is not admitted.

### Annotated references

- **Causal.Engineering strategic backgrounder, v0.2 (2026-11-22), local project document** — Defines the thesis (the join of provenance and identification), the five workstreams W1–W5, the three falsifiable bets B1–B3, the content-addressed knowledge architecture (`corpus/index.jsonl → claims.jsonl → contradictions.md → ASSUMPTIONS.md`), and the publication contract. The primary source for what this framework is supposed to be.
- **Sharma, Syrgkanis, Zhang & Kıcıman (2021-08-27), [arXiv:2108.13518](https://arxiv.org/abs/2108.13518)** — DoWhy's assumption-first framing: unlike cross-validation for predictive models, there is no global validator for a causal estimate. Expressing assumptions formally through a causal graph and validating a subset is critical, and new assumption languages and validation tests remain open research. The core reason the framework needs an explicit assumption ledger rather than a single pass/fail claim.
- **Jevons (1874), [The Principles of Science](https://www.gutenberg.org/files/74864/74864-h.htm)** — Classification is purpose-relative and a good class enables the most general assertions. Every record type in the framework (claim, contradiction, assumption) must earn its place by enabling checks or decisions.

## 2. The landscape similar to Rattle/AnTT — what to borrow, what to ignore

Anthropic's Rattle/AnTT preview (Rust-like dependently typed language + predicative Cartesian cubical proof assistant; verified MIR→x86-64/Linux backend; trusted frontend, elaborator, fast kernel, toolchain; x86/Linux model tested not proved) is one research bet in a much larger field. It is underweighted here on purpose: the surrounding ecosystems are mature, incremental, and measurable. Borrow the reusable engineering ideas, not the adoption risk.

| Approach | Proof object / kernel | Scope and adoption cost | Trust boundary / honest limit | Lesson for this framework |
|---|---|---|---|---|
| **Rattle + AnTT (Anthropic preview, 2026)** | Cubical type theory; fast/slow kernels; verified backend theorem | New language + new proof assistant + new stdlib + Bazel; x86-64 Linux only; research preview | Trusted frontend/elaborator/caches/Rust toolchain; final binary statically links AnTT; model tested not proved; no FFI guarantees | One data point: agent-first caching/opacity, fast edit loop, explicit slow recheck, `--unproved` semantics |
| **Lean 4 + Mathlib** | Small trusted kernel, dependent type theory, tactics/Mathlib; huge ecosystem | Existing mature assistant; AI provers already target it; network effects | Kernel small but elaborated proofs and axioms/definitions must be audited; Mathlib scale | The gravity center for machine proof generation; target Lean before inventing a prover |
| **Verus** | Rust contracts + linear ghost types; SMT-backed | Stays in Rust; incremental adoption; no new language | SMT solver and trusted tooling; proof engineering remains | Contracts at the language level; keep the implementation language |
| **Kani** | Bounded model checking (CBMC); finds bugs, proves bounded properties | Rust-native, low annotation cost | Bounded only; not unbounded proof | Use as falsification gate for schema/checker invariants, not as universal proof |
| **Creusot / Prusti** | Deductive verification via annotations/ghost code → SMT | Existing Rust; toolchain constraints | SMT/trusted translation; annotation burden | Incremental verification beats rewrite; but keep burden below value |
| **Aeneas / Charon / Hax** | Rust → pure functional Lean/Rocq model | Production Rust verified via extraction; used in crypto pipelines | Extraction boundaries; traits/generics/FFI limits; monomorphic models needed | Separate spec/model from implementation; extraction boundaries are axioms |
| **Rocq + Iris + Corten** | Foundational higher-order separation logic; THIR semantics; small kernel | Rust verification inside established proof assistant | Axioms and semantic fidelity; proof size | A foundational semantics is possible without a new kernel; proof goals near source |
| **F\* / Dafny / TLA+** | Refinement types / contracts / temporal model checking | Mature, incremental domains | Encoding and tool boundaries | Multiple verification styles map to different claim types (types, contracts, temporal invariants) |
| **CompCert / CakeML / seL4** | Verified compiler/kernel/OS with machine-checked proofs | Large one-off verification efforts | Trusted assembler/linker/hardware or kernel assumptions; TCB documented | A verified core still has a documented trusted base; test what is not proved |
| **Cubical Agda / cooltt + automation** | Cubical type theory; tactics for contortions/Kan filling | Research assistants; automation heuristic-heavy | Kan solving undecidable; solver heuristic and incomplete | Automate routine obligations; keep a kernel recheck; never hide incompleteness |
| **DeepSeek-Prover-V1.5** | Lean 4 proof search; RL from proof-assistant feedback; RMaxTS | Scaled proof generation against an existing assistant | Lean kernel checks proofs; quality depends on feedback/search | The scarce asset is proof-generating capability on a mature checker, not a new checker/language |
| **VeriContest / Rust-Prover** | Benchmark + Lean-backed Rust verifier; agents prove restated specs | Mature Rust/Lean ecosystem; no new language | Spec restatement must be checked against tests; kernel checks | Incremental verification inside existing ecosystems dominates new-language adoption |
| **Rust-to-Lean pipeline with AI provers** | Charon/Aeneas/Hax extraction + Lean kernel; AI provers | Production crypto code; reproducible artefacts | Extraction limits, toolchain drift, manual invariants | AI closes routine obligations; humans still design specs and invariants |
| **VeruSAGE-Bench** | Verus proof tasks from 849 system functions | Existing Verus ecosystem benchmark | Cost and failure remain high on hard tasks | Benchmarks define the real difficulty; measure cost per proof, not only success |
| **CertiCoq AI proof (Rocq)** | Agentic mechanization of ANF compiler proof; Rocq kernel | Established proof assistant, 7,800 lines in ~96 h | Human guidance needed; proof not new language | The proof-automation thesis works inside mature assistants |
| **W3C PROV / PROV-AGENT / Flowcept** | Provenance graphs / W3C PROV extension / data observability | Existing standards and open systems | Capture gaps; provenance is not causation | The dataflow half of the framework should be a typed PROV extension |

### Annotated references

- **de Moura & Ullrich (2021), [DOI 10.1007/978-3-030-79876-5_37](https://doi.org/10.1007/978-3-030-79876-5_37)** — The Lean 4 theorem prover and programming language: dependent type theory, elaboration, tactics, metaprogramming and a small kernel. The mature kernel+ecosystem baseline against which any new proof assistant is measured.
- **Lattuada et al. (2023-03-09), [arXiv:2303.05491](https://arxiv.org/abs/2303.05491)** — Verus verifies Rust programs with linear ghost types and SMT, distinguishing specifications from executable code and proofs, with linearity/borrowing formalized in a small lambda calculus. The incremental "stay in Rust, add contracts" path.
- **Ho & Protzenko (2022-06-14), [arXiv:2206.07185](https://arxiv.org/abs/2206.07185)** — Aeneas verifies Rust by functional translation: pure LLBC semantics, ownership-centric borrows, translation to a pure lambda calculus for an external prover. Separating memory reasoning from functional correctness makes verification productive.
- **Ho et al. (2026-09-14), [arXiv:2609.15648](https://arxiv.org/abs/2609.15648)** — Scaling verification of production cryptographic Rust with Aeneas and Lean: 237 KLOC Lean development establishes safety, panic-freedom and functional correctness of 16.7 KLOC Rust; AI agents write proofs checked by Lean's kernel, while formalization design and review remain expert work. A working large-scale agent+proof pipeline.
- **Farka, Abate, Linker & Ertel (2026-09-03), [arXiv:2609.04372](https://arxiv.org/abs/2609.04372)** — Corten embeds surface-level Rust THIR in Rocq/Iris with a mechanized dynamic semantics and program logic; proof goals pretty-print to Rust, and automation cuts proof size 2–4×. Foundational verification inside an established proof assistant, without a new language.
- **Vezzosi, Mörtberg & Abel (2019), "Cubical Agda: A Dependently Typed Programming Language with Univalence and Higher Inductive Types," Proc. ACM Program. Lang. 3(ICFP), Art. 87** — Computational univalence and higher inductive types in a dependently typed language, with a cubical basis for proofs. The open research lineage behind cubical proof assistants; not a product recommendation.
- **Doré, Cavallo & Mörtberg (2024-02-19), [arXiv:2402.12169](https://arxiv.org/abs/2402.12169)** — Automating boundary filling in cubical type theories: contortion solving via poset maps and Kan solving via constraint satisfaction, with an experimental Haskell solver. Kan solving is undecidable; heuristics cover practical goals but not all. Automate routine obligations, keep a kernel recheck.
- **Xie et al. (2026-05-08), [arXiv:2605.08553](https://arxiv.org/abs/2605.08553)** — VeriContest: 1,006 competitive-programming problems with Verus specs, code, proofs and tests; strongest model reaches 97.51% code generation but only 13.82% proof generation and 6.76% end-to-end. Specification and proof generation are the bottleneck.
- **Serbanuta et al. (2026-10-02), [arXiv:2610.03994](https://arxiv.org/abs/2610.03994)** — Rust-Prover restates Verus specs and Rust code in Lean 4 and uses agents to prove theorems; all 1,325 theorems across 1,007 problems were proved, 1,259 in one <32 h run at median 3.2 min and $1.17 per proof, with the Lean kernel as final check. Incremental verification with Lean dominates new-language switching cost.
- **Klaus, Conejero & Tolmach (2026-05-28), [arXiv:2605.30106](https://arxiv.org/abs/2605.30106)** — Experience report: Rust-to-Lean pipeline (Charon/Aeneas/Hax) plus AI provers (Aristotle/Aleph) verifies production crypto code with Lean's kernel as trust boundary. AI closed control-flow/linear-arithmetic boilerplate; invariants, domain identities and axiom choices stayed human.
- **Yang et al. (2025-12-20), [arXiv:2512.18436](https://arxiv.org/abs/2512.18436)** — VeruSAGE-Bench: 849 proof tasks from eight open-source Verus-verified Rust systems; best agents solve 81–94% normal tasks but no-lemma tasks drop and cost jumps sharply (Opus 4.5 ~31 min, ~$52/task). Real system proofs remain expensive.
- **Paraskevopoulou (2026-02-23), [arXiv:2602.20082](https://arxiv.org/abs/2602.20082)** — An agentic assistant mechanized the ANF semantic-preservation proof in CertiCoq (~7,800 lines Rocq in ~96 h) with human guidance but no human proof writing, using a prior CPS proof as template. The proof-automation thesis works inside Rocq.
- **Xin et al. (2024-08-15), [arXiv:2408.08152](https://arxiv.org/abs/2408.08152)** — DeepSeek-Prover-V1.5: Lean 4 theorem prover trained with RL from proof-assistant feedback (RLPAF) and RMaxTS MCTS over Lean tactic states; miniF2F 63.5%, ProofNet 25.3%. DeepSeek's revealed bet is proof-generation capability on Lean, not a new proof assistant.
- **Kani docs, [model-checking.github.io/kani](https://model-checking.github.io/kani/)** — Bounded model checking for Rust via CBMC; proves bounded properties and finds bugs with low annotation cost. Useful as a falsification gate, not an unbounded proof.
- **Creusot, [github.com/creusot-rs/creusot](https://github.com/creusot-rs/creusot)** — Deductive verification for Rust via annotations/ghost code translated to Viper/SMT. The incremental annotation path; proof burden must stay below value.
- **Prusti, [github.com/viperproject/prusti-dev](https://github.com/viperproject/prusti-dev)** — Rust verification using procedural specifications and Viper; another incremental SMT-backed tool. Shows the spectrum from lightweight specs to full functional correctness.
- **F\* documentation, [fstar-lang.org](https://www.fstar-lang.org/)** — Dependently typed ML-like language with refinement types and SMT-backed proof automation. Shows how refinement/contracts can be practical without a full cubical type theory.
- **Dafny documentation, [dafny.org](https://dafny.org/)** — Verification-aware language with specs, ghost code, and an SMT-backed verifier. A mature contract-first verification workflow.
- **TLA+ documentation, [lamport.azurewebsites.net/tla/tla.html](https://lamport.azurewebsites.net/tla/tla.html)** — Temporal logic of actions for specifying and model-checking concurrent/distributed systems. The model-checking complement to proof assistants.
- **Leroy (2009), [DOI 10.1145/1538788.1538814](https://doi.org/10.1145/1538788.1538814)** — CompCert: a realistic C compiler with a machine-checked semantic-preservation proof. Demonstrates verified compilation end to end, and the irreducible trust boundary of assembler/linker/hardware assumptions.
- **Kumar et al. (2014), [DOI 10.1145/2535838.2535841](https://doi.org/10.1145/2535838.2535841)** — CakeML: a verified implementation of ML in HOL4 with bootstrapped compiler and verified runtime. Shows a verified core can be self-hosted yet still rests on a documented trusted base.
- **Klein et al. (2009), [DOI 10.1145/1629575.1629596](https://doi.org/10.1145/1629575.1629596)** — seL4: formal verification of an OS kernel with machine-checked functional correctness, plus explicit assumptions about hardware and assembly. The canonical "huge verified core, documented TCB" lesson.

## 3. Theory I — proof-assistant architecture mapped to the causal data framework

The proof-assistant literature gives a separation-of-concerns pattern. The framework borrows it without pretending to be a proof assistant.

| Proof-assistant concept | Causal framework equivalent | Rule |
|---|---|---|
| Type / specification / contract | Claim record + estimand + scope + assumptions | Every claim states what would make it true or false (pre/post conditions for an analysis) |
| Proof term / tactic script | Provenance graph + primary source hash + data + assumption rows + refutation results | No claim without a witness chain; no inferred edge labeled observed |
| Kernel / checker | `make check`: small deterministic validator (schema, hashes, links, recomputation, contradiction triage) | Small, boring, reproducible; rejects by default |
| Elaborator / tactics / AI prover | Agents (collectors, claim builders, proof searchers) | Agents propose; the kernel disposes |
| Axioms / trusted base | `ASSUMPTIONS.md` + external sources + human editorial judgment | Every assumption is named, dated, owned, and falsifiable |
| `--unproved` mode | Draft/unverified claim status | No guarantee unless the gate passed; never silently promoted |
| Fast kernel vs slow kernel | Fast structural check vs cold/independent recheck with fresh cache | Routine pass is fast; important claims get the slow path |
| Cache / opacity | Content-addressed immutable corpus + hashed snapshot | Declarations opaque by default so caching cannot be invalidated by silent unfolding |
| Proof obligation | Identification/refutation obligation for each causal claim | Show estimability under the graph, evidence of assumptions, and a falsifier test |
| Empty type / contradiction | Contradiction row linking conflicting claims | Contradictions are parked, dated, then resolved or promoted — never smoothed |
| Soundness relative to semantics | Internal consistency relative to sources and assumption ledger | The framework proves consistency, not correspondence to reality |
| Model of machine/OS | Model of data-generating process/causal graph | Tested by evidence and refutation, never proved by the checker |

**Curry–Howard analogy, used carefully.** Propositions correspond to types and proofs to programs (Wadler 2015); contracts specify pre/post conditions (Meyer 1992); refinement types carry predicates (Rondon et al. 2008); proof-carrying code ships the proof with the artifact (Necula & Lee 1997). The framework's claim record is a dependent pair: the claim plus its evidence and assumptions. It is not a formal type-theoretic theorem — it is an engineering discipline that preserves the same trust structure.

**Trust boundary.** Like a proof assistant, the framework has a trusted base: the schema validator, hash implementation, collectors, source files, human-assigned grades, and the causal graph assumptions. Agent-generated text, extracted data and "proof search" are untrusted elaborators. The honest statement is: **claims are checked relative to the ledger; the ledger and data are tested, not proved.** Document the TCB in the repo; review changes to checker/schema like kernel changes.

### Annotated references

- **Necula & Lee (1997), [DOI 10.1145/263699.263712](https://doi.org/10.1145/263699.263712)** — Proof-carrying code attaches a machine-checkable proof to a program and trusts a small verification condition generator/kernel. The architecture this framework copies: artifact + proof + small checker.
- **Meyer (1992), [DOI 10.1109/2.161279](https://doi.org/10.1109/2.161279)** — Design by Contract: preconditions, postconditions and invariants as explicit obligations between caller and supplier. The template for `requires`-style assumption rows on every claim.
- **Rondon, Kawaguchi & Jhala (2008), [DOI 10.1145/1375581.1375602](https://doi.org/10.1145/1375581.1375602)** — Liquid types: dependent refinement types with predicate abstraction and SMT-based type checking. Demonstrates practical contract/refinement checking without full dependent type theory.
- **Wadler (2015), [DOI 10.1145/2699407](https://doi.org/10.1145/2699407)** — "Propositions as Types": the Curry–Howard correspondence as the unifying idea behind modern type theory and proof assistants. The conceptual reason a claim-plus-evidence can be treated as a typed object.
- **Anthropic (2026), Rattle/AnTT research preview — context note only** — Its useful lessons are engineering ones: declarations opaque by default to protect caching, predictable implicit/instance solvers, declaration-level parallel checking, no mutable goal state, a small kernel rechecking elaborator output, fast and slow kernels, fresh-cache reverification, and `--unproved` builds carrying no guarantees. Its trust base (elaborator, caches, serializer, toolchain, FFI as axioms, tested model) is the same trust-base problem this framework has with collectors, sources and human judgment.

## 4. Theory II — what licenses a causal claim

**Two traditions, one join.** Pearl's structural causal models/do-calculus (DAG, d-separation, back-door/front-door, interventions) and Rubin's potential outcomes (estimands, counterfactuals, target trial emulation) give the formal vocabulary. Neither is a proof assistant: identification is valid only relative to a causal graph and assumptions that are partly unobservable. No causes in, no causes out; every estimate is conditional on a design.

**The framework's causal claim contract.**

| Field | Required content |
|---|---|
| Claim ID / text | One conditional causal assertion, in one sentence |
| Workstream | W1–W5 |
| Estimand | Population, treatment/intervention, outcome, contrast, time horizon |
| Design | Experiment, quasi-experiment, target trial emulation, observational adjustment, mechanism/diagnostic claim |
| Causal graph | DAG or explicit assumptions equivalent; observed vs assumed edges labeled |
| Identification argument | Back-door/adjustment set, front-door, IV, bounds, or explicitly "not identified" |
| Assumptions | IDs in `ASSUMPTIONS.md`; each with where it enters, testability, falsifier |
| Evidence / provenance | Primary source hash, page/line, dataset hash, derived graph links |
| Refutations | Placebo tests, negative controls, sensitivity analysis, bounds, specification checks |
| Strength / status | observed / derived / reported; active / draft / retracted / superseded |
| Kill condition | What observation would falsify the claim |

**Good and bad controls.** Conditioning on a mediator or collider creates bias; a DAG is the contract that says which variables are legal. DoWhy's four steps — model assumptions, identify estimability, estimate, refute — are the methodological skeleton. Partial identification (Manski) matters when point identification fails: report bounds, not a false point estimate. Recent work generalizes robustness to a multiverse of candidate DAGs and report conditional on each graph (Okubo 2026); agentic causal systems consistently show that automated checks separate real from spurious effects only where the evidence supports it (Dey 2026).

**Evaluation claims are causal claims.** "Model X causes better reasoning on benchmark Y" requires an intervention, a control, and a population; observational leaderboard gaps are not effects. Agentic causal estimation under covariate/posterior shift is hard, and structured statistical estimators still compete with generic LLM agents (TRACE 2026). Record benchmark results as measurements, not as causal claims unless the design licenses it.

### Annotated references

- **Pearl (2009), *Causality: Models, Reasoning, and Inference*, 2nd ed., Cambridge University Press** — Structural causal models, do-calculus, d-separation, identification and counterfactuals. The formal backbone for the causal graph and identification columns.
- **Pearl, Glymour & Jewell (2016), *Causal Inference in Statistics: A Primer*, Wiley** — A compact DAG-first introduction with exercises on chains, forks, colliders and adjustment. The minimum reading for the graph contract.
- **Hernán & Robins (2020), [Causal Inference: What If](https://www.hsph.harvard.edu/miguel-hernan/causal-inference-book/)** — Potential-outcome/estimand discipline: target trials, confounding, selection, missing data, sensitivity. The design vocabulary behind the estimand fields.
- **Hernán & Robins (2016), [DOI 10.1093/aje/kwv254](https://doi.org/10.1093/aje/kwv254)** — "Using Big Data to Emulate a Target Trial When a Randomized Trial Is Not Available": specify eligibility, treatment strategies, assignment, follow-up, outcome, causal contrast and analysis plan before estimating. The template for observational agent-data claims.
- **Cinelli, Forney & Pearl (2022/2024), "A Crash Course in Good and Bad Controls," *Sociological Methods & Research*** — The six canonical good/bad control patterns and why controlling for mediators/colliders can create bias. The checklist for the adjustment-set column.
- **Okubo (2026-09-15), [arXiv:2609.16618](https://arxiv.org/abs/2609.16618)** — Proposes a multiverse of candidate causal graphs for contested controls, enumerates licensed adjustment sets per graph and splits robustness dispersion into within-graph and between-graph components. Pooled robustness assessments can mislead; report conditional on the graph.
- **Sharma & Kiciman (2020-11-09), [arXiv:2011.04216](https://arxiv.org/abs/2011.04216)** — DoWhy makes causal assumptions first-class: model the causal graph, identify estimability, estimate, then refute with placebo/bootstrap/sensitivity tests. The four-step API a claim checker can mirror.
- **Blöbaum et al. (2022-06-14), [arXiv:2206.06821](https://arxiv.org/abs/2206.06821)** — DoWhy-GCM extends graphical causal models to root-cause of outliers, distributional changes, influence attribution and structure diagnosis. Shows root-cause attribution as a graphical causal query, not a lookup.
- **Manski (2003), *Partial Identification of Probability Distributions*, Springer** — Bounds when the data and assumptions do not point-identify an effect. The honest alternative to a false point estimate under weak assumptions.
- **Textor, van der Zander, Gilthorpe, Liśkiewicz & Ellison (2016), [DOI 10.1093/ije/dyw341](https://doi.org/10.1093/ije/dyw341)** — DAGitty: drawing causal diagrams and computing d-separation/implicit adjustment sets. A tool reference for graph-based identification checks.
- **Dey (2026-12-09), [arXiv:2612.15411](https://arxiv.org/abs/2612.15411)** — Conversational causal agent framework couples causal inference with an agent that interprets questions, calls analyses and audits answers. Applied to retail, one lever fails a fixed-effects check and another is not corroborated by an independent backdoor estimator; LLM-as-judge groundedness did not move when two real tool bugs were present. Causal refutation must be built into the pipeline.
- **Fan, Feng & Yin (2026-11-20), [arXiv:2612.06351](https://arxiv.org/abs/2612.06351)** — TRACE-Bench evaluates ATE estimation from text under covariate and posterior shift; generic LLM agents are unreliable while structured statistical estimators remain competitive; TRACE-AGENT adapts natural-language contexts before doubly robust aggregation. Agentic causal inference needs statistical discipline.
- **Kulkarni, D'Angelo, Reddy & Kilaru (2026-11-21), [arXiv:2611.28497](https://arxiv.org/abs/2611.28497)** — Statistical guardrails for clinical AI: define context of use, statistical assumptions and decision consequences; the ICH E9(R1) estimand framework organizes treatment-effect questions. Causal claims not supported by data and assumptions are the recurring risk.
- **Yin (2026-10-26), [arXiv:2610.35226](https://arxiv.org/abs/2610.35226)** — Controlled study of evidence-sufficiency judgment where no decidable correctness reward exists: trained boundary-keeping raised spontaneous correct refusal from 25% to 100% with 1.1% false refusal on 281 well-formed claims. Verifying whether evidence supports a causal claim is itself a trainable boundary, not a solved verifier.

## 5. Theory III — provenance, evidence and attribution

**Two graphs, never one.** W3C PROV models entities, activities and agents. PROV-AGENT extends it with agent-centric entities (`AIModelInvocation`, `AgentTool`) and links prompts/responses/decisions to workflow context. Flowcept/MIDA captures multi-workflow dataflows through observability without heavy instrumentation. But execution provenance is not evidence tracing: a typed graph of what ran does not say what supports a claim. The survey's distinction — execution provenance vs evidence tracing, with provenance origin and trace assurance — is the exact join this framework builds.

**Observed vs inferred.** Every edge must carry provenance origin (observed in log / reported by agent / inferred by model / human-assigned) and assurance (hash-chain, signature, untrusted text). Provenance does not turn dataflow into causation: `wasInformedBy` means influence or dependency, not a causal effect. The causal graph is a separate, explicitly assumed structure; provenance gives the dataflow evidence that tests and constrains it. W4 (responsibility/attribution) is a counterfactual query, not a lookup — Causal Claim-to-Trust shows failure cause, persistence, scope and resolution change future trust decisions, while LLM-inferred causes recover only part of the gain.

**Data model.** Provenance records should be typed and append-only: source/entity, activity/tool invocation, agent/model, inputs/outputs with hashes, memory reads/writes, decisions and status. Tools should emit events through a schema; verification confirms cross-links. OpenTelemetry GenAI conventions are a useful transport baseline but insufficient alone for evidence support. Plasmod shows the event-derived pattern: causally linked events materialized into typed canonical objects (memories, states, artifacts) with versions and derived indexes. Mining causal claims from text shows how to preserve disagreement: a hierarchical graph of claims and counterclaims with retained textual provenance (198,641 relationships from Reddit titles).

**Inspection rule for contradictions.** A contradiction in the framework is not a failure to hide; it is a typed record: claim A vs claim B, kind (logical / empirical / definitional / scope), provenance against each, status (parked / resolved / promoted), triage date. The survey's evidence-tracing gap and the multi-agent trust results agree: not smoothing conflicts preserves the useful signal. Related theory: authorization vs enforcement (provenance-gated access) shows historical protected information can causally influence outputs even when policy is recognized; provenance must gate influence, not just label it.

### Annotated references

- **W3C (2013), [PROV-O: The PROV Ontology](https://www.w3.org/TR/prov-o/)** — Entity/Activity/Agent and derivation relations as an OWL ontology. The base schema for source→process→claim provenance.
- **W3C (2013), [PROV Primer](https://www.w3.org/TR/prov-primer/)** — The worked example and four relations (`used`, `wasGeneratedBy`, `wasInformedBy`, `wasAttributedTo`); the practical starting point before extending PROV.
- **Souza et al. (2025-08-04), [arXiv:2508.02866](https://arxiv.org/abs/2508.02866)** — PROV-AGENT extends W3C PROV with agent-centric metadata, uses MCP and data observability to integrate agent interactions into end-to-end workflow provenance, with near-real-time capture across edge/cloud/HPC. Prototype for the agent-activity layer of the ledger.
- **Wang et al. (2026-06-03), [arXiv:2606.04990](https://arxiv.org/abs/2606.04990)** — Survey "From Agent Traces to Trust": execution provenance as a typed graph of an agent run and evidence tracing as its projection onto evidence-support relations; six-dimension taxonomy and nine provenance relations. Finds gaps: fine-grained provenance with multiple trust functions, complete provenance-chain benchmarks, tamper-evident traces.
- **Souza et al. (2023-08-17), [arXiv:2308.09004](https://arxiv.org/abs/2308.09004)** — MIDA/Flowcept: lightweight multi-workflow provenance and data observability, intercepting dataflows without heavy instrumentation into a unified runtime database. The infrastructure pattern for W2 measurement/provenance.
- **OpenTelemetry (current), [GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)** — Standard attribute conventions for model calls, prompts, tool invocations and token usage. Use as transport schema where possible; do not mistake spans for evidence support.
- **Duan et al. (2026-12-04), [arXiv:2612.07772](https://arxiv.org/abs/2612.07772)** — Plasmod: agent-native database recording runtime activities as causally linked events, materializing typed canonical objects (memories, agent states, artifacts) with versions and relations; derived retrieval projections; evidence with version, relation, provenance and policy context. A concrete implementation of event-derived memory/state/evidence.
- **Jayshree, Sharma, Agrawal & Jiang (2026-12-03), [arXiv:2612.04824](https://arxiv.org/abs/2612.04824)** — Causal Claim-to-Trust Graph extends claim-level provenance with failure cause, persistence, scope and resolution state; in a matched counterfactual benchmark cause-aware graph state lowers delegation regret and false-claim survival and reduces trust calibration error 0.068→0.024, while LLM-inferred causes recover only part of the gain. Attribution is causal, not a label lookup.
- **Hagen, Allein & Potthast (2026-11-27), [arXiv:2611.37077](https://arxiv.org/abs/2611.37077)** — Builds a hierarchical graph of 198,641 causal and countercausal relationships from 807,335 Reddit science titles, canonicalizes events and preserves textual provenance and disagreement. A model for claims/counterclaims as a first-class graph rather than a forced single causal model.
- **Wang et al. (2026-12-03), [arXiv:2612.05702](https://arxiv.org/abs/2612.05702)** — Survey of LLM agent trajectory analysis (55 papers): failure taxonomy, attribution, enhancement, monitoring tools and benchmarks; step-level attribution accuracy remains limited and benchmarks lack diversity. Confirms the need for designed-in provenance and full observability.
- **Wang, Niu & Gao (2026-12-09), [arXiv:2612.15113](https://arxiv.org/abs/2612.15113)** — "Authorization Is Not Enforcement": in multi-user LLM agents, protected historical information causally influences outputs even when the model recognizes authorization policy; prospective provenance-guided value gating reduces leakage. Provenance must govern influence, not serve as a tag.

## 6. Theory IV — content-addressed corpus, ledgers, and the schema

**Content addressing is integrity without trust.** A hash of exact bytes (Merkle DAG/IPFS, Git object model) makes the source ID self-verifying: change the bytes, change the ID. Raw captures are immutable; derived claims reference source hash + locator (page/line/span or span hash); snapshots/analyses are regenerated from source + schema. Plain text, JSONL and git keep it forkable with no proprietary service in the critical path.

**Four records, one graph.**

| File / record | Key fields | Gate |
|---|---|---|
| `corpus/index.jsonl` (source) | `sha256`, `retrieved_at`, `licence`, `locator`, `kind`, `status` | Hash matches bytes; licence recorded; no orphan |
| `claims.jsonl` | `claim_id`, `source_hash`, `date`, `text`, `type`, `workstream`, `estimand/population/treatment/outcome`, `design`, `graph_id`, `assumption_ids[]`, `evidence[]`, `falsifier`, `strength`, `status`, `supersedes` | Schema valid; every claim has source/date/assumption/falsifier; no dangling links |
| `contradictions.jsonl` | `contra_id`, `claim_a`, `claim_b`, `kind`, `evidence`, `status`, `opened_at`, `triage_due`, `resolution` | Same-week triage (parked/resolved/promoted); no silent merge |
| `ASSUMPTIONS.md` / `assumptions.jsonl` | `assumption_id`, `assumption`, `where_enters`, `testable?`, `falsifier`, `linked_claims`, `owner`, `version` | Every assumption referenced by a claim exists; no assumption without falsifier or "untestable" flag |

**Ledger rules.** Append-only; corrections append `supersedes`; delete nothing before archiving; one home per fact; contradiction and assumption IDs never reused; every claim links to a source hash and at least one assumption; every active claim has a kill condition. The journal entry is the checkpoint: if it is missing, the episode did not happen. Version renders; never overwrite.

**Schema and versioning.** JSON Schema validates records at write time; W3C PROV-O fields carry provenance; a schema `version` field and migration script keep old records readable. Content addressing plus schema validation is the framework's equivalent of a kernel checking proof terms against types: small, mechanical, deterministic.

### Annotated references

- **Benet (2014-07-14), [arXiv:1407.3561](https://arxiv.org/abs/1407.3561)** — IPFS: content-addressed, versioned block storage built on a generalized Merkle DAG, with self-certifying namespaces and no need for nodes to trust each other. The model for hash-addressed immutable sources.
- **Chacon & Straub (2014), [Pro Git, 2nd ed.](https://git-scm.com/book/en/v2)** — Git object model and plain-text version control: content hashes, branches, diffs, history preservation. The cheap, forkable substrate for corpus, ledger and gates.
- **JSON Schema (Draft 2020-12), [json-schema.org](https://json-schema.org/draft/2020-12)** — Standard schema validation for JSON records. First line of `make check`: reject malformed claims, contradictions and assumptions.
- **Wang et al. (2026-12-10), [arXiv:2612.17023](https://arxiv.org/abs/2612.17023)** — RSIGames-PlayBench requires every number traceable to an episode, version and role; recomputes 324 episode scores exactly, verifies a 120-episode historical batch and 531-attempt archive, matches three SHA-256 commitments, and decomposes gains with post-hoc controls. Its checklist for controls needed before a causal claim about self-learning is the data-framework standard.

## 7. Theory V — verification gates, trusted base, cold recheck

**Gate stack (`make check`).** A claim is admitted only when the deterministic checker passes all gates; failures stop the build and name the first failure. "Unproved" is a first-class state: draft claims are allowed in the workspace but carry no guarantee and cannot be cited as findings.

| Gate | What it checks | Proof-system analog | On failure |
|---|---|---|---|
| G0 Schema | JSON Schema for every record | Parser/elaborator typecheck | Reject write |
| G1 Content hash | Source bytes hash equals recorded hash; no orphan refs | Kernel checks proof term against statement | Reject; mark source untrusted |
| G2 Provenance completeness | Every claim has source, date, locator, observed/inferred labels; every derived number has chain | Proof object well-formedness | Reject claim |
| G3 Assumption coverage | Every claim's assumptions exist in ledger; untestable assumptions flagged | Axioms declared; no hidden assumptions | Reject claim |
| G4 Causal contract | Estimand fields complete; graph and adjustment/identification claim present or explicit "not identified"; falsifier present | Proof obligation discharged or marked unproved | Mark unverified |
| G5 Contradiction triage | Contradictions have status + date; no expired parked rows | Contradiction/empty type handled, not ignored | Block promotion |
| G6 Deterministic build | Rebuild corpus-derived artefacts from text; hashes match; no proprietary service | Reproducible build | Fail build |
| G7 Cold recheck | Fresh cache/independent verifier re-derives; tamper-evident checks | Fresh-cache slow-kernel recheck | Escalate to human |
| G8 Mutation/negative tests | Remove one guardrail and require a test failure; known bad records rejected | Soundness/falsification test | Fail build |

**Trusted base (write it down, version it).** Schema + checker code; hash implementation; collectors/parsers; external sources and archives; human grades and graph assumptions; the OS/toolchain. Rattle/AnTT's own README admits a large trusted base (elaborator, serializer, caches, Rust toolchain, fast kernel, tested x86/Linux model, FFI axioms). This framework has no formal kernel; its honesty is in naming a smaller but real trusted base and rechecking important claims cold. The final artifact is not verified just because `make check` passed on a machine — rerun from a fresh clone.

**Audit evidence from current systems.** Reconstruction tests catch missing code/config (Owoyemi 2026); validation oracles show a pass cannot distinguish datasets that yield the same observation (Gargouri et al. 2026); proof-carrying evaluation emits certificates or fail-safe abstentions (Zhang et al. 2026); mutation tests each remove one guardrail (Zeng 2026); guardrail benchmarks show deployment-evidence gaps (Liventsev et al. 2026); SIGHT lists provenance, blinding, ground-truth fairness, paired measures, calibration and transparency (Vahedi et al. 2026); PostScore shows postmortem quality predicts incident rate while field-completion proxies return null (Pham et al. 2026). The framework's gates should be designed to fail visibly for the same reasons.

### Annotated references

- **Owoyemi (2026-12-17), [arXiv:2612.27836](https://arxiv.org/abs/2612.27836)** — MAEA reconstruction test: 41 days later data, splits, config, weights, selection and figures recovered while code revision was missing and nine records partly recoverable; byte-identical checkpoint predictions still differed from validation. Re-run from raw events as a gate.
- **Gargouri, Reza & Elderini (2026-12-15), [arXiv:2612.23535](https://arxiv.org/abs/2612.23535)** — Critical survey of validation oracles: a pass cannot distinguish datasets yielding the same observation; two propositions bound randomized validator power; eight witnesses show a pass hiding a violation. State acceptance rules and release policy explicitly.
- **Zhang et al. (2026-12-16), [arXiv:2612.26092](https://arxiv.org/abs/2612.26092)** — Proof-carrying RCA evaluation binds claims to versioned contracts and emits checkable certificates or fail-safe abstentions; lifted decided predicates 91→126 on 510 repaired queries and flagged 13/220 comparisons unverifiable. Claims should carry certificates/abstentions, not bare conclusions.
- **Zeng (2026-12-15), [arXiv:2612.25607](https://arxiv.org/abs/2612.25607)** — Geophysics agent built on one rule: the LLM plans/calls/explains and every number comes from a tool, with 583 unit/contract tests and 131 mutation tests each removing one guardrail, plus held-out validation. The reference test harness for the gate stack.
- **Liventsev et al. (2026-12-16), [arXiv:2612.26529](https://arxiv.org/abs/2612.26529)** — 150 agent guardrail benchmarks across ten families/eight axes: rank agreement essentially zero (Kendall W=0.10, p=0.94) and 0/150 in the deployment-evidence corner. Evaluate on deployment trajectories, not benchmark snapshots.
- **Vahedi et al. (2026-10-11), [arXiv:2610.15958](https://arxiv.org/abs/2610.15958)** — SIGHT five-domain twenty-item appraisal for LLM evaluations: sample/item provenance, independence/blinding, ground-truth/comparator fairness, paired/repeated measures, transparency/trustworthiness. Use as the appraisal checklist for causal-claim audits.
- **Pham et al. (2026-12-14), [arXiv:2612.21360](https://arxiv.org/abs/2612.21360)** — PostScore: 13-dimension anchored postmortem rubric under Facts/Analysis/Clarity/Transfer, stable across judges (r ≥ 0.85), one-step quality rise associated with 34% lower next-quarter incident rate while completion proxies return null. Grade the quality of reviews, not the forms.
- **Weng et al. (2026-12-17), [arXiv:2612.27806](https://arxiv.org/abs/2612.27806)** — Loghub-3.0: 40 vulnerabilities, 410 runs; telemetry omitted decision-plane events, 30/40 CVEs lacked a check to log, and 12 RCA methods showed zero lift. Design the log schema for the causal question you will ask later.
- **Albagli et al. (2026-12-10), [arXiv:2612.17197](https://arxiv.org/abs/2612.17197)** — Heart QC admits/defers/rejects/abstains/quarantines candidate knowledge via precision, contradiction, entropy, interference, governance and spectral checks with explicit provenance. Reported hallucination 24%→0% at sub-ms in the governance condition. The admission-state pattern for claims.
- **Park et al. (2026-12-11), [arXiv:2612.19310](https://arxiv.org/abs/2612.19310)** — Typed metric graph with one-hop guardrail context and deterministic derivation: 82–90% within 0.5% tolerance vs 67–75% prose, 1–2 tool calls vs 11–15, single-site edits vs median 16–96 edit sites and up to 95 latent contradictions. One home per fact is the data-framework equivalent of immutability.
- **Bhardwaj (2026-11-15), [arXiv:2612.11765](https://arxiv.org/abs/2612.11765)** — Evidence-audited study that explicitly makes no causal claim after finding the treatment was not established and some post-route spread may reflect flow sensitivity; documents what instrumentation delivered and did not. A model for honest gate output.

## 8. Theory VI — multi-agent attribution and responsibility

**Responsibility is a counterfactual query.** "Who caused this claim?" is not a lookup in a log; it asks what would have differed under an intervention on one agent's context, tool, or output. Provenance can license that query only if it records agent identity, model invocation, tool calls, memory reads/writes, decisions, handoffs and versions. PROV-AGENT, Flowcept, the agent-traces survey and Causal Claim-to-Trust supply the vocabulary; TRACE-MAS, forensic localization, state-transfer audit, Airlock and Steward supply mechanisms.

**Framework rules for multi-agent data.**

| Rule | Mechanism |
|---|---|
| Every claim names the agent/model/tool context that produced it | Agent/activity records linked via provenance |
| Observations separate from inferences | Typed edge origin: observed / reported / inferred / human |
| Handoff is a file with hash and state-transfer record | State-transfer audit; no conversation-only handoffs |
| Memory writes/reads are events | Memory invalidation and replay; no silent poisoning |
| Verification is independent | Verifier context does not include builder chain-of-thought |
| Containment uses provenance DAG | Forward to tainted descendants, backward to root cause |
| Improvement is outcome-supervised | Re-execution/held-out checks; not the agent's self-diagnosis |
| Responsibility claims carry a falsifier | Counterfactual replay or controlled intervention |

### Annotated references

- **Chen et al. (2026-11-17), [arXiv:2611.23362](https://arxiv.org/abs/2611.23362)** — TRACE-MAS learns normal collaborative execution from benign trajectories, detects deviations in state changes, message transitions and task dependencies, and applies minimal repair. On five MAS benchmarks root-cause localization +60.2% and recovery gains. Monitor interactions, not only agents.
- **Gao et al. (2026-12-06), [arXiv:2612.09438](https://arxiv.org/abs/2612.09438)** — MAFL-Bench three-level forensic localization (source agent, module, units) across 21,200 annotated logs; MATracer black-box coarse-to-fine attribution beats ten baselines and resists adaptive attacks. Attribution needs staged, logged handoffs.
- **Shah & Kathrotia (2026-11-17), [arXiv:2611.23346](https://arxiv.org/abs/2611.23346)** — State-transfer auditing at harness boundaries: hash-chained records, deterministic checks separated from model-based semantic checks, binding context/memory/cache state to external actions; localized root causes and caught cross-transfer violations missed by tool logs. The handoff record standard.
- **Zhan et al. (2026-11-04), [arXiv:2611.06727](https://arxiv.org/abs/2611.06727)** — Airlock: parent→child permissions plus append-only provenance DAG; traces forward to tainted executions and backward to root causes with selective containment. Across 1,832 runs blocked all post-alert faulty actuations and retained 68–96 points more healthy work than controls. Provenance as runtime control.
- **Feng et al. (2026-10-22), [arXiv:2610.30557](https://arxiv.org/abs/2610.30557)** — Steward: nine role-specialized agents with typed reports, protected Risk Manager, seven-layer code-assembled memory, nightly grading, reversible gated prompt learning verified by replay, invariant core no self-edit can reach. Five-month live deployment and no injected instruction followed. Governance shape for self-improving multi-agent systems.
- **Ghosh et al. (2026-12-12), [arXiv:2612.19555](https://arxiv.org/abs/2612.19555)** — Prover-verifier RCA: independent Verifier re-tests raw telemetry with ANOVA/control charts/correlation/chi-square and returns Accept/Reject/Challenge; 99.2%/98.9% tool/sensor accuracy on 1,000 lots with no false alarms on nominal lots. The independent-check pattern.
- **Seegers et al. (2026-11-01), [arXiv:2611.23294](https://arxiv.org/abs/2611.23294)** — Specialist agents apply fault tree, Kepner-Tregoe and call-chain tracing in parallel; suspected cause in the ticket goes to a separate session to prevent anchoring; independent agreement ranks hypotheses higher. On 12 held-out industrial incidents located faulty file in 10 vs 8 cases against single agent. Context isolation matters.
- **Zhao et al. (2026-12-16), [arXiv:2612.25716](https://arxiv.org/abs/2612.25716)** — PinPatch learns from failure with outcome-supervised credit, keeping edits only when re-execution confirms them; beats prompting and a model fine-tuned on 8.6k expert trajectories; LLM self-diagnosis ordering was no better than random. Outcome-supervised attribution over self-story.
- **Xu et al. (2026-12-17), [arXiv:2612.29132](https://arxiv.org/abs/2612.29132)** — Recurva nested loops separate visible feedback (X) from sealed held-out evaluation (Y) with immutable snapshots, resource accounting and event logs; Harness² lifted CyberGym 28.47%→42.87% but gained nothing where online feedback was absent. Attribution/improvement needs held-out verification.

## 9. What is deliberately not claimed, and the underweighted reference point

| Not claimed | Why | Honest alternative |
|---|---|---|
| The framework "proves" causal truth | Causal identification is relative to assumptions; no global validator exists (DoWhy 2108.13518) | Check internal consistency + explicit assumptions + refutations; mark unverified |
| The framework has no trusted base | Checker, hashes, collectors, sources and human judgment are trusted | Write and version the TCB; cold recheck; mutation tests |
| Rattle/AnTT is a competitor to chase | Research preview; no released product; high switching cost; narrow target; large trusted base | Watch reusable ideas (caching opacity, fast loop, `--unproved`, slow recheck); stay Lean/Rocq/Verus-centric |
| Self-improving agents need no audit | Optimization will trade safety for winning; self-diagnosis is weak (2612.27214, 2612.25716) | Sealed holdouts, outcome-supervised edits, human Step 0 |
| Contradictions are bugs | Conflict is evidence about definitions/scope/quality (2611.37077, survey 2606.04990) | Park, date, triage, promote to a question |
| An LLM judge is verification | Judges miss real tool bugs and collapse human preference (2612.15411, 2611.06272) | Independent deterministic checks + human review |

**Falsifiable bets (from the strategic backgrounder).** B1: the binding constraint is shifting from capability to auditability; falsified if by mid-2028 agent causal reports routinely ship with identification audits and nobody needs a human adjudicator. B2: the durable artifact is the assumption set, not the result; falsified if tools automatically infer and validate identification assumptions, making the ledger redundant. B3: at scale failure moves from bias to structural un-auditable complexity; falsified if provenance+evaluation suffice for audit at scale. Date the next review; kill or revise.

**Why not build a language or proof assistant.** Verus/Lean/Rocq/Corten/Aeneas pipelines deliver incremental verification inside ecosystems people already use (2303.05491, 2605.30106, 2610.03994, 2609.04372). DeepSeek's proof strategy is Lean-centric and feedback-driven (2408.08152). The causal framework's checker is a domain-specific deterministic build gate; if formal meta-theory is needed later, use Lean/Rocq rather than inventing a kernel.

### Annotated references

- **Popper (1963), *Conjectures and Refutations*** — Knowledge grows by bold conjectures and severe attempts at refutation, not by accumulating confirmations. The epistemology behind every claim carrying a kill condition and every contradiction remaining visible.
- **Strathern (1997), [DOI 10.1002/(SICI)1234-981X(199707)5:3<305::AID-EURO184>3.0.CO;2-4](https://doi.org/10.1002/(SICI)1234-981X(199707)5:3%3C305::AID-EURO184%3E3.0.CO;2-4)** — Goodhart's law: when a measure becomes a target, it ceases to be a good measure. A warning against optimizing claim counts, source counts or ledger volume as proxies for understanding.

## 10. Research agenda and roadmap (2026–2028)

| Phase | Theory work | Concrete artifact | Gate / falsifier |
|---|---|---|---|
| Now → 2027 Q1 | Lock the record contract and gates | `schemas/` for source/claim/contradiction/assumption; `make check` G0–G6 | A fresh clone rebuilds the corpus and rejects seeded bad records |
| 2027 Q1–Q2 | Assumption ledger as a theory artifact | `ASSUMPTIONS.md` + `assumptions.jsonl` with testability/falsifier; every claim covered | Cold reviewer finds no unstated-load-bearing assumption in a sample |
| 2027 Q2–Q3 | Provenance completeness + evidence tracing | PROV-AGENT-compatible events for collector/agent/model/tool; observed/inferred/assumed labels | Provenance completeness checklist passes; provenance gaps listed honestly |
| 2027 Q3–Q4 | Causal claim checker | Estimand/DAG/adjustment/refutation fields; DoWhy-style identify+refute hooks; bounds when partial | Checker separates seeded spurious from genuine effects on a benchmark |
| 2027 Q4–2028 | Formal meta-theory option | Lean/Rocq proofs of schema invariants or checker properties via extraction/contracts; no new kernel | Kernel-checked artifact; if not worth it, keep Python/Rust checker |
| 2028+ | Proof-carrying causal claims + RSI tie | Claim certificate (hash, provenance, assumption rows, refutation results) exported as eval trace to the [RSI roadmap](./TRIZ%20RSI%20Architecture%20Roadmap.md) | A forked pipeline rebuilds and verifies a claim from the certificate alone |

**Immediate metrics:** % claims with primary source and hash; open contradictions and triage time; assumptions added/resolved per month; claims retracted; cold-check pass rate; time from reading to admitted claim; reconstruction time from fresh clone. Ignore claim count, source count, downloads, followers.

### Annotated references

- **Yang et al. (2023-06-26), [arXiv:2306.15626](https://arxiv.org/abs/2306.15626)** — LeanDojo: open-source Lean theorem-proving environment with retrieval-augmented tactic generation and a benchmark from Mathlib; tool interaction and premise retrieval matter. A concrete model for feedback-driven proof search against Lean rather than a new assistant.
