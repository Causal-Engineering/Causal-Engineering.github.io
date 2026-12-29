# The 2,500-Person Power Plant

*A worked example of causal engineering for a skeptical reader: one town, one waste stream, one thousand years, and a team of people and agents on separate terminals.*

**The plant is the test case. The method is the deliverable. This document asks a skeptic to approve a 30-day, one-artifact pilot — not a $4–12M plant.**

**Short version for a skeptic:** read §2 (what it caught), §4 (how a multi-person, multi-agent, multi-terminal team runs it), §7 (how to test the method), §8 (the 30-day ask). The rest is the record.

Foundations: [I don't need ME!](../Manifesto.md) · [TRIZ Implementation Strategy](./TRIZ%20Strategy.md) · [Causal Engineering Data Framework](./CausalEngineeringTheoryBackgrounder.md) · [40 Principles of Causal Engineering](../2.Areas/00_40Principles.md)

Evidence papers: [Full Ishikawa](./TownWasteToSteamIshikawa.md) · [Contradictions and matrix cells](./TownWasteToSteamContradictions.md) · [FMEA](./TownWasteToSteamFMEA.md) · [40 Principles Applied](./TownWasteToSteam40Principles.md) · [AI and Agentic Engineering (41-paper annotated bibliography)](./TownWasteToSteamAIAgents.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. A method in the hands of a proud man becomes a machine for justifying what he already wanted. The town is not a stage. |

## Preface — for the skeptic

Most method documents are advertisements for a vocabulary. This one is a worked example that can be checked line by line.

The problem is ordinary and nasty: a town of 2,500 wants to turn up to 10 tonnes a day of carbonaceous waste into electricity with a steam turbine and an electrostatic gas-cleaning train, while leaving less mercury, fluoride and long-lived hazard to its descendants than the landfill and grid it uses now. Real money, real permits, real groundwater, real people who will read about it at the town meeting.

We ran the full causal-engineering loop on it: boundary and objective first, a full Ishikawa with a status and a test on every cause, contradictions looked up in the classical TRIZ matrix, an FMEA whose every row imports an Ishikawa cause, all forty causal-engineering principles applied, the agentic workflow that the 2020–2026 literature now makes possible, and a 1,000-year residue ledger with a mass, a chemical form and a fate for every stream.

The rest of this document states what the method caught, how a multi-person, multi-agent, multi-terminal team actually runs it, how the ash decision falls out of the objective, how to try the method in 30 days, and what would prove it wrong.

**What this is not:** it is not a promise of 1,000-year certainty; not a claim that AI is trustworthy; not a substitute for pilot tests, counsel, the regulator, the insurer or the town. Every number marked **A** is an assumption with a named test. Every number marked **M** is measured; anything else is not evidence.

## 1. The problem in one page

| Item | v0.1 target | Grade |
|---|---|---|
| Town | 2,500 residents, ~1,000 households | M (census) |
| Design throughput | 10 t/day as received, **hard cap 10.0** | A — 4-season survey |
| Feedstock | ~2.5–3.5 t/day own MSW + contracted wood, yard, paper, ag residue within ~15 miles | A — scale records, LOIs |
| Thermal input | ~1.1–1.4 MWth at 8–12 MJ/kg as received | A — assay |
| Gross / net electric | 200–300 kWe gross; 150–250 kWe net at 18–25% steam efficiency | A — cycle model, turbine quote |
| Steam | ~1.5–2 t/h, 20–40 bar, 350–400°C | A — vendor, Y2 |
| Gas train | 850°C / 2 s firebox → rapid quench < 200°C → dry lime + sorbent → baghouse → wet ESP (alkaline) → CEMS → stack | Design |
| Residues | 1.5–2.8 t/day solids (15–28% of feed), three streams | A — assays |
| CapEx | Order $4–12M placeholder | A — replaced by quotes Y2–Y3 |
| Staff | 1 manager, 3–4 operators, 1 maintenance | Plan |
| Regulatory class | Very small municipal waste combustion unit (<35 t/day); the 2025 OSWI rule splits at 10 t/day; confirm with counsel | A — counsel, Y1 |

**The flowsheet.**

```
waste shed → gate/pre-sort → shred/dry → pyrolysis/gasifier → boiler → steam turbine → 12.47 kV grid
                                   ↘ char → gasifier or clean char/AC      ↘ flue gas → quench → lime + sorbent
                                                                                    → baghouse → wet ESP → CEMS → stack
ash + fly ash + spent sorbent + scrubber sludge → leach test → product / stabilized monofill → groundwater → 1,000 years
```

**Four facts that decide the design before any calculation:**

1. **An ESP moves particles, not molecules.** Vapor-phase Hg and HF pass a dry ESP unless they are first made into particles or dissolved. The gas train is chemistry → sorbent → electrostatics, not "ESP at the end".
2. **The town's own waste is ~2.5–3.5 t/day, not 10.** The other ~7 t/day must be contracted before steel is bought. Feedstock is the project; the reactor is downstream of it.
3. **10 t/day sits on a regulatory line** (40 CFR 60 subpart EEEE, 2025 amendments; a very small municipal waste combustion unit is <35 t/day, and the tables split at ≤10 t/day — counsel to confirm the exact table and dates). The cap is a design decision, not an accident.
4. **The small steam turbine is the efficiency risk.** At 200–300 kWe gross, parasitic load and moisture can eat the net output; the first energy model has to show ≥ 150 kWe net or the project fails early.

## 1b. The objective — who receives the value

Value is defined by the receiver (principle 36). There are three receivers, and they do not want the same thing:

| Receiver | Gets | Must not get |
|---|---|---|
| The 2,500 residents now | Net electricity (order 1,500–2,200 MWh/yr), waste service, heat, local income, resilience, fewer truck miles | Hg, F, dioxins, PM, odour, noise, higher bills, a plant that is a political grenade |
| Their descendants at 1,000 years | A closed, documented, stable residue, a funded bond, a ledger they can read | A leaking cell, a pump that needs an operator who no longer exists, an unlabelled pile of Hg-laden sludge |
| The town as a body | A lawful, insurable, auditable asset the next council can run or close | An unfunded liability, an obsolete proprietary design, a vendor lock, a hidden subsidy |

**Objective (lexicographic, not a weighted average — some things are not traded for money):**

1. **Hard floor.** Meet every permit limit at the stack and every leachate/water limit at the ash cell, with ≥ 2× margin; no off-site pathway above the applicable limit.
2. **Maximise B_now.** Net kWh/yr + tonnes of waste handled + dollars kept in town + jobs + optionality, measured per resident and per tonne of feed.
3. **Minimise H_1000.** Kg of Hg, mobile F, Cd, Pb and dioxins left in a mobile or leachable form, with **no discount rate** across the 1,000 years.
4. **Minimise** cost per tonne and per MWh, complexity, single points of failure.
5. **Prefer** what is reversible, observable, repairable and can be handed to a stranger.

**Two rules that settle most decisions:** the **1,000-year test** — if the town had no budget after the bond ran out, what is still in the ground? Answer: the smallest mass of the most stable chemical form, in the smallest volume, in the driest place, with the least active maintenance. The **descendants test** — every residue stream has a named chemical form and a number. **The counterfactual** is county landfill + grid + current recycling, measured; if the plant cannot beat that on the same ledger, do not build it.

## 2. What the method caught

This is the part a skeptic should test. None of these came out of a slogan; each came out of a row in one of the evidence papers.

| # | Without this method | What the record forced | Where to check |
|---|---|---|---|
| 1 | "Put an ESP at the end; it cleans the smoke." | ESPs capture particles, not vapor-phase Hg or HF. Chemistry (lime) and sorbent must precede the wet ESP. Test is a stack test plus a closed Hg/F balance. | C1–C3; F-16, F-17, F-23 |
| 2 | "Burn garbage, separate and sell the metals from the ash." | At 10 t/day a metals-recovery line is likely net-negative (A: assay + scrap quote needed): rough order 75 kg Fe/day ($8–22) and 30 kg mixed non-ferrous/day ($15–60) before separation losses, versus $0.5–2M capex plus labour, dust control and a Hg/Pb-contaminated product stream. The cheap separation is the **gate**, not the ash plant. | C8, C10; F-28; AR-3; RC-1 |
| 3 | Size the plant at 12–15 t/day "to be safe". | 10 t/day is a legal class boundary and a cost cliff. Cap at 10.0, prove the feed, verify the classification with counsel before sizing equipment. | C17; F-43 |
| 4 | Recover heat across the whole gas cool-down. | Dioxins re-form in the 250–450°C window. 850°C for 2 s, then rapid quench below 200°C; no heat recovery in that window; test dioxin at the quench outlet. | C15; F-10, F-11 |
| 5 | Assume the town's waste fills the plant. | Town MSW is only ~2.5–3.5 t/day. Contract ≥ 8 t/day of wood/yard/ag within 15 miles or the plant fails on feedstock, not on technology. | RC-4; F-44; GA-5 |
| 6 | Feed whatever comes; yard waste is wet. | Above ~45% moisture, net electricity goes negative. Spec the moisture, use waste-heat drying, and reject loads over spec. | F-03; MT-4; ME-6 |
| 7 | "Ash is ash; landfill it." | At 1 mg Hg/kg feed, 10 t/day = 10 g Hg/day = 3.65 kg/yr — a year fits in a cup, twenty years (73 kg) in about 5.4 litres. Fluoride at 200 mg/kg feed is ~2 kg F/day ≈ 4 kg CaF₂/day. The whole 1,000-year question is a bucket: separate clean char from fly ash/spent sorbent/sludge, stabilize the small toxic fraction, keep it dry, bond it, test the leachate at pH 4/7/10, publish the ledger. No mixed landfill. | 5.2; C11, C16; F-26, F-31, F-32, F-36 |
| 8 | Trust a CEMS number and a lab report. | Feed Hg/F sampling error and an unclosed mass balance can hide anything. Monthly Hg/F mass balance closed to ±10%, CEMS plus sorbent traps, annual independent stack test, a stranger reconstructs the run. | F-23, F-24, F-34, F-45; MS-1..8 |
| 9 | Let the agent run the CFD/FEA and trust the plot. | Across 41 papers (2020–2026), agent frameworks reach 82–100% execution on selected cases at $0.15–0.22/case, but ChatCFD reports **82.1% execution against 68.12% physical fidelity**; removing its structured solver library drops accuracy to 48%. Two scores, blind holdout, pinned versions, file-mediated provenance, no self-certification. | C21–C28; F-46 to F-57 |
| 10 | Assume the project will happen. | The method has kill criteria: < 8 t/day firm feed, Hg/F unmeasurable or unholdable, net < 150 kWe, unlawful permit path, or leach failure at pH 4 after the best recipe → stop or redesign. A method that cannot say no is a sales tool. | Step 7; gates |

**Plain claim:** a conventional review of this project would produce a flowsheet, a cost estimate and a permit application. This method produced the same things with a testable reason for each, and it produced three decisions that no vendor would volunteer: no metals plant, a 10.0 t/day cap, and do not build an ESP-only gas train. If the metals-plant decision alone holds, it keeps a $0.5–2M line out of the budget on the v0.1 numbers; a 30-day pilot costs a few hours of staff and cents per agent case. If one such decision holds, the method pays for the pilot many times over.

## 3. The method in one page

The loop is fixed and small. What changes between projects is only what the evidence files contain.

| Step | Question | Deliverable | Recorded in |
|---|---|---|---|
| 0 | Do I love God above all else? STOP otherwise...correct your priorities! | Follow Jesus! [John 14:6](https://suno.com/s/GMoju8J4KhGeNErJ) | [full playlist](https://suno.com/playlist/76329754-e0cf-4b3e-bd2d-e88ca6a55e7f) |
| 1 | What is the system, who receives the value, and what does better mean for 1,000 years? | Boundary, receivers, lexicographic objective, counterfactual | this file |
| 2 | What can go wrong and why? | **Full Ishikawa: 11 branches, 96 causes**; every cause has an ID, a status (M/O/A), a witness and a test | [Ishikawa](./TownWasteToSteamIshikawa.md) |
| 2b | Which cause, removed, takes the problem with it? | 9 candidate root causes with falsifiers | [Ishikawa](./TownWasteToSteamIshikawa.md) |
| 3 | Which improvements make what worse? | **28 contradictions** mapped to the 39 TRIZ parameters; classical matrix cells; TRIZ principles; a concrete resolution and test per row | [Contradictions](./TownWasteToSteamContradictions.md) |
| 4 | Which causes matter most? | **57 FMEA modes**, every one citing an Ishikawa cause; S/O/D/RPN with basis; severity bands; action and test | [FMEA](./TownWasteToSteamFMEA.md) |
| 5 | What is the fix, and what is the residue fate? | Flowsheet, ash/residue decision, 40 principles applied | this file; [40 Applied](./TownWasteToSteam40Principles.md) |
| 6 | Does it stay fixed? | Verification plan, two-score gate, mass balance, cold check, publication | this file |
| 6b | Where do the people and agents fit? | Roles, terminals, handoffs, validation contract | this file; [AI paper](./TownWasteToSteamAIAgents.md) |
| 7 | Did success make me think I am God? | Maintenance rule, 1,000-year return | this file |

Three rules hold the loop together:

- **One home per fact.** The boundary lives in `01-boundary-objective.md`, the causes in `02-ishikawa.csv`, contradictions in `03-contradictions.csv`, modes in `04-fmea.csv`, the residue in `05-ledger/`. Anything else quotes it with a link and a hash.
- **Every claim has a status and a test.** A = assumed, O = observed, M = measured. An A that stays an A through a design review is a decision to gamble; it must carry a test date and an owner.
- **The 40 principles and the matrix are lenses, not proof.** They widen the search and expose contradictions. The matrix cell is a seeded analogy; the test column is the evidence. A cell that fails its test twice is deleted. The matrix's returns concentrate: 35 Transformation of properties appears in 17 of 28 cells; 1 Segmentation, 27 Cheap short-living objects, 10 Preliminary action and 28 Mechanics substitution in 7 each; 13 The other way round, 24 Intermediary and 2 Taking out in 6 each. A principle that does not change a decision is a check, not evidence.

**Severity rule (FMEA).** Rank by RPN, but **S ≥ 9 is fixed regardless of RPN, and S = 7–8 gets a dated control action**. RPN ranks within a band; it does not outrank severity. Of 57 modes, 20 are S ≥ 9, 31 are S = 7–8 and 6 are lower; the honest read is that a plant handling Hg and F is mostly serious before any measurement exists.

## 4. The team, the terminals, and the handoffs

This is the part that makes the method practical rather than literary. **The unit of work is a versioned file produced by one role, verified by another, merged by a human.** A chat window is never a source of truth.

### 4.1 Minimum viable team

| Human role | Who | Time | Owns | Terminal |
|---|---|---|---|---|
| Owner / chief engineer | senior engineer, accountable to the town | 0.5–1 FTE | boundary, objective, decisions, merges, ledger | T0 |
| Independent verifier | a second person who is not the builder | 2–4 h/week | cold checks, blind samples, sign-off | T6 |
| Plant / operations lead | operator or maintenance lead | full time at pilot | gate, shift, feed, ash, field logs | T7 |
| Permit counsel | part-time lawyer | as needed | classification, permit wording, filings | T8 |
| Town / community lead | council member or citizen | 2 h/week | the receiver's voice, public data, meetings | T9 |
| Finance / insurance | treasurer or insurer | as needed | bond, budget, contracts, cost per tonne | T10 |

A town of 2,500 will not staff a large organisation. Three people can hold these roles if the signature lines stay separate: **the builder never signs as verifier, and the verifier never runs the same model session as the builder.**

### 4.2 Agent roles — one workspace each

| Agent | Reads | Writes | Tools | Definition of done | Cannot |
|---|---|---|---|---|---|
| Orchestrator / chief of staff | brief, handoffs | work order, task cards, weekly status | file search, scheduler | every task has owner, input, output, test | merge or sign |
| Scout — literature and regulatory | papers, rules, permit files | cited claim cards, regulatory map | web, PDF search, RAG | every claim has source, date, link | decide or give legal advice |
| Ishikawa clerk | field logs, interviews, papers | `02-ishikawa.csv` rows | spreadsheet, search | ID, branch, status, witness, test on every row | set M without a witness |
| Matrix clerk | contradictions, Ishikawa | `03-contradictions.csv` | matrix lookup | cell cited or marked inferred | invent a cell |
| FMEA clerk | Ishikawa, tests | `04-fmea.csv` | spreadsheet | cause ID, basis, S/O/D, action, test | set the severity floor or sign |
| Simulation engineer | validation corpus, physics spec | `sim/` cases, configs, results, hashes | OpenFOAM/DeepFlame, CalculiX/MOOSE, scripts, MCP tools | executability and physical-fidelity report, logged | certify its own result |
| Verifier | artifacts, harness | `verify/` reports, reject list | **different model family**, independent re-run | reproduce from files; accept or reject | be the builder or same session |
| Red team / skeptic | everything | objections list + disconfirming tests | search, own model | at least one live objection each cycle | veto without a test |
| Scribe / ledger | all outputs | ledger, archive, index | version control, checksums | one home per fact, reproducible | edit measured data |

### 4.3 Workspace layout — the town's case repo

```
ce-town/
  case/
    00-brief.md                 # the assignment, the boundary, the objective
    01-boundary-objective.md
    02-ishikawa.csv             # 96 causes, status, witness, test, owner
    03-contradictions.csv       # 28 rows + matrix cells + tests
    04-fmea.csv                 # 57 modes, S/O/D, basis, action, test
    05-ledger/                  # residue ledger, mass balance, assays, bond
    06-assumptions.md           # confidence ledger: A/O/M, owner, test date
    07-decisions.md             # decision, falsifier, date, signer
  sim/                          # CFD/FEA/process cases, configs, results, hashes
  verify/                       # cold checks, blind samples, round-robin
  handoffs/                     # handoff-<date>-<from>-<to>.md
  sessions/                     # date, role, model+version, prompt hash, cost
  published/                    # annual report, stack tests, open package
  Makefile                      # make check: schema, links, mass balance, tests
```

**Who talks to whom (all arrows are files in the repo, not chat):**

```
T0 owner (main, sole merge + signature)
  ├─▶ T1 scout ────────▶ case/regulatory-map.md, claim cards
  ├─▶ T2 ishikawa ─────▶ case/02-ishikawa.csv
  ├─▶ T3 matrix ───────▶ case/03-contradictions.csv
  ├─▶ T4 fmea ─────────▶ case/04-fmea.csv
  ├─▶ T5 sim ──────────▶ sim/... (config, result, hash, cost)
  ├─▶ T6 verifier ─────▶ verify/ (different model family; re-runs from files)
  ├─▶ T7 operator ─────▶ field logs (gate, ash, flame, night shift)
  └─▶ T8–T10 counsel / town / finance ─▶ signatures ─▶ T0 merges
```

Every agent reads the whole case and writes only its own path. The owner reads handoffs, not raw chat logs; the verifier reads files, not the maker's narrative.

### 4.4 The handoff contract — files, not chat

```
# handoff-2026-12-29-scout-owner.md
from: scout              to: owner             status: proposed
artifact: case/regulatory-map.md  sha256: ...
claim: "New <35 t/day MWC units fall under 40 CFR 60 subpart EEEE; the <=10 t/day
        table differs from >10 t/day; exact limit to be confirmed by counsel."
sources: [eCFR 40 CFR 60 subpart EEEE, table, fetched 2026-12-29, url]
test: counsel review due 2027-01-15; exact citation logged in 01-boundary-objective.md
model: ... version ... prompt_sha: ...   cost: $..., h
open questions: state rule; applicable state permit
```

A handoff is **proposed** until the owner merges or rejects it. The verifier's report is **tested** or **rejected**. Only a human signature makes it **verified**. Every field in the template is mandatory: a claim with no source, no test, no model/version and no cost is not a handoff; it is a rumour.

### 4.5 Ten multi-terminal rules

1. **One role, one workspace.** One git worktree per agent, one terminal each; the owner works on main. No two agents edit the same file.
2. **Files are the handoff.** A result is not done until it sits in the repo with a hash; no decision rests on a chat message.
3. **One artifact per agent.** The scout writes the map; the matrix clerk writes cells; the sim engineer writes cases. Cross-editing is a merge conflict with a person's name on it.
4. **Read-only inputs, write to the outbox.** Agents may read the whole case and may write only their own artifact path.
5. **The verifier is independent.** Different person, different model family, different session; it runs from the files. It cannot be the builder.
6. **Pin everything that changes the answer.** Model, version, prompt hash, seed, tool, config, cost — in every result file and in `sessions/`.
7. **Drift watch.** Rerun a 10-case reference suite monthly and after every model or prompt change; re-validate before the result is used in a decision.
8. **Rules outrank the user.** Permit limits and safety interlocks are hard-coded constraints; test them with a conflicting instruction, not with a good intention.
9. **Budgets and stop rules.** A token cap per role per week, a step cap per task, a logged cost per accepted artifact; no runaway planning loops.
10. **No agent commits a design change, files a permit, or verifies its own claim.** Humans sign; the town owns the ledger.

### 4.6 A week in the multi-terminal workflow

| Day | Who | Question | Output | Gate |
|---|---|---|---|---|
| Mon a.m. | owner + orchestrator | What is the one question this week? | work order, boundary refresh | owner signs |
| Mon p.m. | sim engineer + verifier | Run the three quench cases; does the 250–450°C window matter? | `sim/` cases, two-score report | verifier re-runs case 1 from the files |
| Tue | Ishikawa clerk + operator | Update ME-3 from the test; what is still assumed? | `02-ishikawa.csv` rows | no M status without a witness |
| Wed | matrix clerk + FMEA clerk | Tie contradictions and modes to the new evidence | `03-` and `04-` updates | every row cites cause, cell, test |
| Thu | red team + verifier | Try to break this week's conclusion | objection list + a new dated test | at least one live objection or an explicit "none found" |
| Fri | owner | Merge, publish, count cost | `07-decisions.md`, weekly note | fail = no merge; the question carries over |

**The three loops.** Maker loop (agent: draft, simulate, propose — fast, wide, cheap). Checker loop (verifier + red team: cold, independent, different instrument — can reject). Owner loop (human: values, money, signature, liability). Physical loop (operator + engineer: go and look at the gate, the ash, the flame, the night shift). A claim moves proposed → tested → verified only by passing the next loop; no skipping.

### 4.7 What the agents are, and are not

Across the 41 papers in [the AI paper](./TownWasteToSteamAIAgents.md) (2020–2026, mostly 2023–2025): LLM agents now configure, run and post-process CFD/FEA workflows (82–100% execution on selected benchmark cases, $0.15–0.22 per case); a fine-tuned 7B model beats larger general models on its narrow task (88.7% solution accuracy on 21 cases); multi-agent teams use file-mediated provenance (Engineering.ai); MCP tools and active tool discovery work (MCP-Zero: 2,797 tools, 98% token cut on APIBank). Against that: ChatCFD reports **82.1% execution vs 68.12% physical fidelity**; removing its template library drops it to 48%; OpenFOAMGPT's authors say human oversight remains crucial and performance fluctuates; zero-shot fails intricate cases; LLMs simplify hard cases. **The agent is a fast instrument with error, bias, drift and a version — not an author, a witness or a signer.**

## 5. The ash decision and the 1,000-year ledger

This is where the method earns its keep, and where a skeptic can check the arithmetic.

**Residue ledger at 10 t/day (v0.1 assumptions; the point is every stream has a number, a chemical form and a fate):**

| Stream | kg/day | What it carries | Leach risk | Proposed fate |
|---|---|---|---|---|
| Bottom ash / pyrolysis char | 1,200–2,000 | Carbon, minerals, some metals; low Hg if gate controlled | Low–moderate | Test; clean char → biochar or own activated carbon; reject → monofill |
| Boiler/cyclone fly ash | 100–300 | Volatilized metals (Pb, Cd, Zn), some Hg, salts | High | Stabilize with cement/pozzolan, dedicated cell |
| Spent sorbent (AC/biochar) | 50–150 | Most of the Hg and dioxins; the concentrated hazardous stream | High | Stabilize/encapsulate; vitrify only this tiny stream if leach demands |
| Scrubber sludge (CaF₂, CaSO₄, lime, metal hydroxides) | 100–400 | Fluoride as CaF₂, sulfate, metals | Moderate; pH sensitive | Neutralize, dewater, stabilize; dedicated cell or CaF₂ recovery |
| Wastewater/condensate precipitates | small | Metals, salts | Moderate | Closed loop; evaporate/return; no discharge without permit |

**Scale check.** 1 mg Hg/kg feed × 10 t/day = 10 g/day = 3.65 kg/yr. Twenty years = 73 kg ≈ 5.4 litres of mercury. 200 mg F/kg feed = 2 kg F/day ≈ 4.1 kg CaF₂/day. A year's mercury fits in a cup; a thousand years fits in a bucket. The mass is tiny; the hazard is permanent if it is mobile. The answer is the smallest mass in the most stable chemical form (Hg on carbon/HgS, CaF₂, cement matrix), in the driest dedicated cell, with a bond, a leach test at pH 4/7/10 and a published ledger. No mixed landfill, no unmonitored leachate, no dilution.

**The options, scored against the objective** (lexicographic: hard permit/leach floor → benefit now → mobile hazard at 1,000 years → cost → reversibility). **All cost ranges are v0.1 placeholders (A), to be replaced by quotes in Years 2–3.**

| Option | Cost order | Mobile hazard left | Recovered value | Verdict |
|---|---|---|---|---|
| A. Mixed monofill, one cell for everything | Low, $30–60/t feed | Largest; unmeasured Hg/F load; active leachate management for centuries | None | Reject as sole plan |
| B. Stabilize all ash in cement/pozzolan, double-lined dry cell, cap, bond | $60–120/t feed | Low; larger volume than necessary | None | Acceptable baseline |
| **C. Gate control + three streams + B for the toxic stream** | **$50–100/t feed, partly offset by char** | **Smallest: toxic mass concentrated and stabilized; clean char carries a spec and a leach certificate** | Biochar/AC, some clean aggregate | **Recommended** |
| D. Full metals recovery (magnet + eddy current + density) on bottom ash | +$30–120/t feed plus $0.5–2M capex | Metal product contaminated with Hg/Pb; new dust stream | Order 75 kg Fe/day ($8–22) and 30 kg non-ferrous/day ($15–60) before losses; net likely negative after labour, energy, dust control, rejected product | **Reject at 10 t/day**; simple magnet only if a scrap buyer is near |
| E. Clean bottom ash to aggregate/brick | Low–moderate | Low if clean; otherwise leaching | Small | Only for tested clean bottom ash |
| F. Vitrify all ash | High, $150–400/t feed | Very low | None | Too expensive for all ash; vitrify only the small toxic stream if needed |
| G. Export all ash to hazardous landfill | High haul + fee | Liability moved, not changed | None | Reject |

**The rule that decides the ash question:** *optimize the whole waste stream, not the ash.* Separation of dangerous metallics is worth doing when it reduces the permanent mobile hazard more than it costs. At 10 t/day that is true for the **gate** (batteries, lamps, e-waste, PVC/PTFE out for almost nothing) and false for an ash-metals plant. The plant is a waste-fate and hazard-chemistry system that happens to make electricity — not a power plant that happens to burn waste.

## 6. Verification, and what would change our mind

| What | Method | Pass (v0.1) | Who |
|---|---|---|---|
| Stack Hg | CEMS + sorbent traps + certified annual stack test | Below the limit with 2× margin; trap vs CEMS agree | Third-party lab |
| Stack F/HCl | Validated method, 3-run, dose response | Below the limit with 2× margin | Third-party lab |
| Dioxins/furans | 3-run stack test at low, nominal, high load | Below the limit at all three loads | Accredited lab |
| Hg/F mass balance | Weighbridge + assays of feed, ash, sorbent, sludge, stack | Closes within ±10% monthly | Town auditor |
| Ash stability | Leach at pH 4/7/10; total Hg/F/metals; mineralogy; accelerated ageing | Passes at all three pH values; batch certificate | Independent lab |
| Net electricity | Revenue meter, 72 h test, 12-month ledger | ≥ 150 kWe net; 1,500–2,200 MWh/yr at 85% availability | Utility meter |
| Agent models | Two-score gate (executability + physical fidelity), blind holdout, monthly regression suite | Fidelity within stated tolerance; a stranger reproduces the run | Verifier, not builder |
| Closure | Bond, double liner, wells, annual published report | Bond funded; monitoring plan accepted; report public | Town + counsel |

**The four gates for any fix:** reproducible (inputs, steps, records written down), repeatable (holds on another hand), inexpensive (costs less than the problem did), durable (survives the builder's absence). A fix passes all four or it is not a fix.

**Kill criteria, written before the money is spent:** firm feed < 8 t/day after survey; Hg or F cannot be measured or held within the limit with a workable sorbent dose; net < 150 kWe; no lawful permit path; leach failure at pH 4 after the best stabilization recipe; the no-plant counterfactual beats the plant on the same ledger. Any one stops or redesigns the project.

**Confidence ledger — what we do not know, and how we will find out:**

| Number we are using | v0.1 value | Grade | Test / owner / date |
|---|---|---|---|
| Feed Hg, F, Cl, ash, moisture, LHV | 1 mg Hg/kg; 200 mg F/kg; 8–12 MJ/kg | A | 4-season assay, lab, Y1 |
| Firm feedstock | ≥ 8 t/day within 15 miles | A | scale records + LOIs, Y1 |
| Net electric | 150–250 kWe | A | cycle model + turbine quote, Y1–Y2 |
| CapEx | $4–12M | A | FEED + vendor quotes, Y2–Y3 |
| Regulatory class and limits | <35 t/day; 10 t/day split | A | counsel memo, Y1 |
| Hg/F capture, sorbent dose | ≥ 90% bench target | A | bench/pilot, Y1–Y2 |
| Ash leach and stabilization recipe | pass at pH 4/7/10 | A | independent lab, Y1–Y3 |
| Agent physical fidelity on our cases | 68.12% literature (theirs) | M (literature) | blind holdout on our cases, Y1 |
| Agent cost per case | $0.15–0.22 (literature) | M (literature) | logged cost per accepted artifact, monthly |

## 7. The skeptic's scoreboard — test the method, not just the plant

Pre-register these before a 30-day pilot; fill them in as you go. If the method is theater, these numbers will show it.

| Claim for the method | Metric | How to measure | Status v0.3 |
|---|---|---|---|
| It catches what a normal review misses | Count of non-obvious findings a blind reviewer agrees are real | Blind review by an engineer not on the team; compare to a conventional memo | To be measured |
| It gets to a real test sooner | Hours from question to first physical test | Timestamp ledger vs your current process | To be measured |
| It is reproducible | % of 10 random outputs a stranger reconstructs from the record | Independent auditor, files only | To be measured |
| The verifier is real | Reject rate of verifier; catch rate on seeded wrong answers | Inject known-bad result and known-bad instruction | To be measured |
| Predictions beat postdiction | FMEA/prediction log vs pilot outcomes | Pre-registered predictions, scored after each run | To be measured |
| Agents do not run the show | Unapproved design changes; self-certified claims; drift misses | Audit; monthly regression suite | To be measured |
| Cost is bounded | $ and hours per accepted artifact; token cost; overhead vs baseline | Ledger | To be measured |
| It can say no | Kill criteria acted on; a stop or redesign actually taken | Decision log | To be measured |

**Skeptical objections, answered**

| Objection | Answer |
|---|---|
| "We already do FMEA and fishbone." | Then you are 70% here. The difference is a cause ID on every mode, a basis grade on every score, a matrix cell and test on every contradiction, a chemical form and mass on every residue, and a stranger who can reproduce the record. If your current FMEA already does that, keep it and add the ledger. |
| "AI hallucinates." | Yes. That is why the numbers in the literature are two scores, not one — 82.1% execution vs 68.12% physical fidelity — and why the workflow uses deterministic tools, blind holdout, pinned versions, a different-family verifier, conflict injection and human sign-off. |
| "1,000 years is unprovable." | Correct. No guarantee is claimed. The claim is smaller: the smallest stable mobile mass, in the driest dedicated cell, with a bond, leach tests and a public ledger. The alternative — mixed landfill — leaves more and measures less. |
| "Too slow / too expensive." | The 30-day pilot is one subsystem, 2–3 people, a few hours a week, cents-per-case tokens; the expensive thing is designing the wrong plant. Measure cost per accepted artifact, not tokens. |
| "Regulatory and legal risk." | Counsel signs; no agent files or certifies; classification is a Year-1 task with a margin; no build until a lawful path exists. |
| "It is just a checklist." | The checklist is the floor. The tests, the mass balance, the kill criteria and the cold verifier are the work. The forty principles are a lens, not proof. |
| "Why the 40 principles and the matrix?" | To force a wide search and surface contradictions a team would otherwise negotiate away. A cell is a seeded analogy; the test decides. The matrix's top returns here are 35 (17 of 28 cells), then 1, 27, 10, 28, 13, 24, 2. |
| "Who is liable?" | The owner, the town, the named signer. An agent has no signature. That is the point of the contract. |
| "Why not just build a pilot and see?" | We will. The method tells you what the pilot must measure and what result kills it before the money is spent. |

## 8. Start in 30 days — the ask

What a skeptic is asked to approve is **one subsystem, one artifact, one month** — not the plant.

| Days | Deliverable | Who | Gate |
|---|---|---|---|
| 1–3 | Scope one subsystem; measure the baseline (hours, current process); write boundary, receivers, objective, counterfactual; name owner and verifier | Owner | One-page brief signed; baseline recorded |
| 4–8 | Ishikawa: 11 branches, ≥ 25 causes with status, witness and test (A is allowed, unlabeled is not) | Owner + clerk | No cause without a status and a test or A-label |
| 9–13 | 5 contradictions mapped to the 39 parameters and matrix cells; 10 FMEA rows with basis; 3 kill criteria | Owner + clerk | Every row cites cause, cell and test |
| 14–20 | One agent case in its own terminal/worktree with file handoff; verifier cold check; one physical sample or test | Sim engineer + verifier + operator | Verifier reproduces from the files |
| 21–26 | Red team; blind review; compare against baseline; fill the scoreboard | Red team + owner | Scoreboard filled; at least one live objection tested |
| 27–30 | Go/no-go: adopt, revise or stop the method; publish a 10-page pack | Owner | Written decision |

**Minimum cost:** 2–3 people a few hours a week; one agent tool; token and step caps; one physical test. **Deliverable:** a 10-page evidence pack and one closed test. **If the scoreboard is empty at day 30, stop.**

**If you teach this:** assign §8 as the 30-day project, use the five evidence papers as the reading, and grade on the scoreboard plus one stranger's ability to reproduce one result from the files.

## 8b. The five-year path behind the pilot

| Year | Method steps | Main work | Gate |
|---|---|---|---|
| 1 | 0–4 | Four-season feed survey; boundary and objective; full Ishikawa, contradictions, FMEA; bench Hg/F; site and regulatory map; community briefing 1 | ≥ 8 t/day feed secured; Hg/F assayed; model ≥ 150 kWe net; lawful permit path; bench capture shown |
| 2 | 5–6 | Component pilot 50 kg/h (pyrolysis/gasifier, boiler, quench, lime + sorbent, baghouse, wet ESP); materials and corrosion coupons; 100 h run; TAAF loop | 100 h continuous; ≥ 90% Hg and HF capture; no unplanned shutdown |
| 3 | 5–6 | Integrated pilot 0.5–1 t/day, ~50 kWe; 500–1000 h; CEMS and traps; dioxin test; full Hg/F mass balance; ash leach tests; draft permit; business case; briefing 2 | 500 h; limits met; mass balance closes; ash leach passes |
| 4 | 5–6 | Full-scale 10 t/day FEED, HAZOP, procurement, construction, commissioning, turbine/grid tie, operator training, 72 h performance test | 72 h at ≥ target net and all stack limits; ash route verified |
| 5 | 6–7 | 12 months operation, monthly ledger, independent annual verification, TAAF reliability growth, open design package, handover and replication decision | 12 months in compliance; cost per MWh and availability on record; town handover signed |

Agentic work is folded into the same gates: Y1 benchmark and validation corpus; Y2 agent-assisted CFD/FEA and pilot analysis; Y3 digital twin; Y4 control documentation and training; Y5 ledger automation and drift watch (see [AI paper](./TownWasteToSteamAIAgents.md)).

## 9. How this method dies — the failure modes we watch for

1. **Theater** — slides and meetings, no files, no tests.
2. **A fishbone with no witnesses** — A rows that never become M or O.
3. **Matrix worship** — citing principle numbers with no mechanism and no test; empty cells filled by invention.
4. **Forty-principle completeness** — name-dropping to look thorough; a principle that does not change a decision is a check, not evidence.
5. **Score inflation** — S/O/D with no basis; RPN burying an S = 10 event. The severity floor must be explicit and the basis column never blank.
6. **Self-certification** — the builder or the same model session signing its own result.
7. **Agent theater** — a fluent summary, a benchmark score, no blind holdout, no provenance, no version.
8. **The converged plot** — execution mistaken for physical fidelity.
9. **Stale cache and drift** — cached results reused; model changes unrecorded.
10. **1,000-year hand-waving** — no mass, no chemical form, no bond, no test.
11. **The method as a blessing machine** — used to justify a decision the owner had already taken. Step 0 and Step 7 exist for this one.

## 10. Maintenance rule, and the close

Keep the Hg and F mass balances open and recompute them at every test. If feed and stack do not balance against ash, sludge, sorbent and char within the stated tolerance, the run did not happen. Every fix gets a harsher re-test. Every status in the fishbone moves from A to M or O or stays flagged with a date. Every FMEA score is re-scored after the fix. Every agent-built model carries its version, prompt, tool trace and validation case; re-validate on every change. Publish the annual ledger whether it flatters the plant or not. The town, not the engineer, owns the record. Then return to Step 0.

**The plant is the proof; the method is the deliverable. An ESP collects particles, not molecules; a converged plot is not a measurement; a claim without a test is a preference.**
