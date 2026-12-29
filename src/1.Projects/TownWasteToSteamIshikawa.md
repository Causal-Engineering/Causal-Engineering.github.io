# Ishikawa — The 2,500-Person Power Plant

*Paper 1 of the case: the full fishbone. Every cause has an ID, a branch, a witness and a status.*

Case index: [The 2,500-Person Power Plant](./TownWasteToSteam.md) · [Contradictions](./TownWasteToSteamContradictions.md) · [FMEA](./TownWasteToSteamFMEA.md) · [40 Principles Applied](./TownWasteToSteam40Principles.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The town is not a stage for a clever man; the fishbone is for the town's children, not his reputation. |

## The head of the fishbone

**Problem statement (v0.1, dated 2026-12-29):** the plant does not deliver net benefit to the 2,500 residents and their descendants for 1,000 years.

Two heads, because one is not enough:

- **Head A — benefit not delivered:** less net electricity, more downtime, higher cost per tonne, less waste handled, less money kept in town than promised.
- **Head B — harm delivered:** mercury, fluoride, dioxins, heavy metals, leachate, CO or explosion reach the people, the water, the air or the soil.

A cause that does not make one of these heads worse is not in the fishbone. No witness, no cause: every row carries a status and a test. **M** measured, **O** observed, **A** assumed, **S** suspected. In v0.1 most rows are A or S on purpose — the assumption list is the Year-1 research programme.

## The eleven branches

The classic 6M plus five bones this system forces us to add. If a cause fits no bone, add a bone; never force it.

| Code | Branch | What it asks | Why it is there |
|---|---|---|---|
| ME | Method | How the process is run: temperature, residence, quench, dosing, ash recipe, startup | The design is mostly method |
| MA | Machine | Equipment that fails or drifts: gasifier, boiler, turbine, ESP, feeder, CEMS | The usual 6M machine bone |
| MN | Man | People, procedures, training, incentives, trust | The operator is part of the plant |
| MT | Material | Feedstock and inputs: Hg, F, Cl, moisture, ash, LHV, sorbent, lime | The waste is the fuel and the hazard |
| MS | Measurement | Sampling, CEMS, calibration, mass balance, records | What is not measured cannot be controlled |
| EN | Environment | Flood, freeze, outage, water, wind, politics, rules, price | Mother nature and the town |
| GA | Gate / feed control | What is allowed in the gate and what is kept out | **Added bone**: the cheapest control is refusal |
| AR | Ash and residue path | Ash, char, sorbent, sludge, leachate, closure, and the 1,000-year ledger | **Added bone**: the plant's long tail |
| MG | Money, law, governance | Capital, revenue, O&M budget, liability, bond, contract, permit | **Added bone**: physics does not fund O&M |
| TM | Time and maintenance | Corrosion, wear, drift, turnover, waste-composition change, obsolete spares | **Added bone**: the 20-year failure lives here |
| AI | AI and agentic workflow | Model choice, prompts, RAG, tools, provenance, validation, drift, overreliance | **Added bone** (2026 pass): the design now runs on LLM agents and simulations |

## ME — Method

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| ME-1 | Tar condensation / cold zone in the gasifier and gas line | A | Thermocouple profile; tar-trap catch in a cold-start run | Yes |
| ME-2 | Incomplete burn: temperature too low, residence too short | A | CO/O₂ log plus stack dioxin sample at low load | Yes |
| ME-3 | Slow quench through the 250–450°C dioxin window | A | Quench temperature profile; dioxin sample at quench outlet | Yes |
| ME-4 | Sorbent under-dose, or the wrong sorbent for the Hg species | A | Dose-response bench test; Hg CEMS and sorbent traps | Yes |
| ME-5 | Lime under-dose / poor scrubber pH control | A | Scrubber pH log; HCl/HF measurement | Yes |
| ME-6 | Feed blending and moisture control absent | A | Moisture meter at gate; run at 55% moisture | Yes |
| ME-7 | No ash stabilization recipe; one recipe assumed for all ash | A | Leach test (TCLP/SPLP and pH 4/7/10) on each stream | Yes |
| ME-8 | Bypass open during startup, shutdown or upset | A | Damper position log; startup stack test | Yes |

## MA — Machine

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| MA-1 | ESP undersized, voltage drift, electrode broken | A | Voltage/current log; PM test; opacity | Yes |
| MA-2 | Baghouse bag leak or cage failure | A | Bag-leak detector; differential pressure; inspection | Yes |
| MA-3 | Fan/duct leakage, air in-leakage | A | O₂/CO profile; duct leak survey | Yes |
| MA-4 | Turbine blade erosion or overspeed | A | Vibration trend; inspection after 500 h | Yes |
| MA-5 | Boiler tube corrosion or leak | A | Water chemistry; tube coupons; ultrasonic thickness | Yes |
| MA-6 | Feeder, valve or actuator failure (sorbent, lime, quench) | A | Position feedback; flow meters; proof test | Yes |
| MA-7 | Shredder jam or oversize feed | O | Ampere draw; jam log | Yes |
| MA-8 | CEMS or sensor failure | O | Calibration gas; spike test; redundant sensor | Yes |
| MA-9 | Interlock or PLC failure | A | Proof test; HAZOP review | Yes |

## MN — Man

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| MN-1 | Gate sorter misses battery, lamp or e-waste | O | Load audit; random sample of incoming loads | Yes |
| MN-2 | Night shift skips checklist or rounds | A | Checklist audit; camera spot check | Yes |
| MN-3 | Maintenance deferred for budget | A | CMMS overdue queue; budget line | Partly |
| MN-4 | Training gap; no written procedure | A | Drill; competency check | Yes |
| MN-5 | Key-person dependency: one operator knows | A | Vacation test; cross-training matrix | Yes |
| MN-6 | Community distrust or misinformation | O | Meeting notes; survey; open-data page | Partly |
| MN-7 | Ownership and accountability unclear | A | Contract; named owner per subsystem | Yes |

## MT — Material

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| MT-1 | Mercury in batteries, lamps, thermometers, e-waste | A | Feed assay; source audit by load | Yes (gate) |
| MT-2 | Fluorine in PTFE, PVC, fluoropolymers, refrigerants | A | Feed F assay; product list in the town | Yes (gate) |
| MT-3 | Chlorine in PVC, salt, deicers | A | Feed Cl assay; chlorine balance | Yes (gate) |
| MT-4 | Moisture in yard and wood waste | M | Moisture meter, 4-season sample | Yes |
| MT-5 | High ash/inert fraction | M | Ash assay; LHV | Partly |
| MT-6 | Sulfur and chloride attack on alloys and refractory | A | Feed S/Cl assay; coupon test | Partly |
| MT-7 | Metals in ash: Pb, Cd, Zn, Cu, Al, Fe | A | Total metals and leach test per stream | Partly |
| MT-8 | Sorbent or lime off-spec | A | Certificate of analysis; bench activity test | Yes |
| MT-9 | Feed LHV swings: paper, plastic, wood mix | A | Lab assay; load-cell and temperature response | Yes |

## MS — Measurement

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| MS-1 | Feed Hg/F sampling error (tiny mass in a heterogeneous pile) | A | Replicate samples; spike recovery; sampling plan | Yes |
| MS-2 | Hg CEMS drift or detection limit too high | A | Daily calibration; sorbent-trap comparison | Yes |
| MS-3 | Fluoride measurement method not validated | A | Round-robin lab test; method detection limit | Yes |
| MS-4 | Flow/temperature calibration drift | A | Calibration record; check standard | Yes |
| MS-5 | Mass balance does not close: kg out ≠ kg in | A | Monthly weighbridge and assay balance | Yes |
| MS-6 | Proxy metric (kWh, opacity) mistaken for the real outcome | A | Independent stack test; Hg/F balance | Yes |
| MS-7 | Records incomplete or not permanent | A | Data audit; backup; paper archive in town vault | Yes |
| MS-8 | Sampling location not representative | A | Method-1 traverse check; velocity profile | Yes |

## EN — Environment

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| EN-1 | Flood / high water table reaches the ash cell | A | Site hydrology; flood map; groundwater monitoring | Partly |
| EN-2 | Freeze-thaw and storm damage to pipes and stack | O | Winter event log; design review | Partly |
| EN-3 | Utility outage stops quench, fans or power export | O | Generator test; outage drill | Yes |
| EN-4 | Water supply shortage for steam, quench, scrubber | A | Water budget; well test; storage | Partly |
| EN-5 | Wind and plume deposit pollutants on the town | A | Dispersion model; ambient monitoring | Partly |
| EN-6 | Imported contaminated feed | A | Incoming assay; contract clause; gate audit | Yes |
| EN-7 | Temperature and humidity change storage and combustion | M | Weather log; pile temperature | Partly |
| EN-8 | Air, ash or waste rules change | A | Rule watch; permit margin; counsel memo | Partly |
| EN-9 | Power price or PPA changes | A | Contract terms; sensitivity analysis | Partly |
| EN-10 | Town politics and opposition | O | Meeting record; survey; open data | Partly |

## GA — Gate / feed control (added bone)

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| GA-1 | No pre-sort station; no battery/e-waste drop-off | A | Site design; load audit | Yes |
| GA-2 | No PVC/fluoropolymer separation in town collection | A | Ordinance; hauler contract; load audit | Yes |
| GA-3 | No weighbridge or source tracing by load | A | Scale records; hauler manifest | Yes |
| GA-4 | No quality specification in the waste contract | A | Contract clause; rejection log | Yes |
| GA-5 | No backup feedstock (wood, ag residue) contracted | A | Letters of intent; supply curve | Yes |
| GA-6 | Hauler mixes streams; no separate collection | O | Load audit; route sheet | Yes |

## AR — Ash and residue path (added bone)

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| AR-1 | All ash, char, spent sorbent and sludge mixed into one stream | A | Stream inventory; sampling each bin | Yes |
| AR-2 | Char sold or spread without a product specification | A | Batch leach test; total Hg/F/metals | Yes |
| AR-3 | Separated metals contaminated with Hg/Pb — a new hazard stream | A | Assay of separated product; dust sampling | Yes |
| AR-4 | Liner and leachate collection unmonitored for 1,000 years | A | Design-life review; monitoring plan; bond | Yes |
| AR-5 | Ash and sorbent dust exposure to workers | A | Personal air sampling; PPE audit | Yes |
| AR-6 | Char stockpile spontaneous combustion | A | Pile temperature log; pile-size limit | Yes |
| AR-7 | Scrubber sludge not stabilized or dried; F redissolves | A | Dewatering test; leach test at pH 4/7/10 | Yes |
| AR-8 | No closure bond or aftercare fund | A | Escrow or bond document; annual statement | Yes |
| AR-9 | Wastewater/condensate route not closed | A | Water balance; discharge or evaporation permit | Yes |
| AR-10 | Annual ash output exceeds the cell's capacity | A | Fill-rate projection vs cell volume | Yes |

## MG — Money, law, governance (added bone)

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| MG-1 | Capital cost overrun | A | FEED estimate; independent cost review | Partly |
| MG-2 | Revenue below forecast: tipping fee and power price | A | Signed contracts; sensitivity analysis | Partly |
| MG-3 | O&M budget underfunded | A | Five-year budget; reserve account | Yes |
| MG-4 | Liability owner unclear after closure | A | Legal agreement; named entity; bond | Yes |
| MG-5 | Grant dependence | A | Funding plan with and without grant | Partly |
| MG-6 | Insurance or force majeure absent | A | Policy review | Yes |
| MG-7 | Permit conditions change or the unit is reclassified | A | Counsel memo; margin analysis | Partly |
| MG-8 | Town contract shorter than the plant's life | A | Contract term sheet | Yes |

## TM — Time and maintenance (added bone)

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| TM-1 | Corrosion and fouling accumulate | A | Coupons; inspection interval; thickness survey | Yes |
| TM-2 | Refractory wear | A | Thickness survey every shutdown | Yes |
| TM-3 | Sensor drift over months | A | Calibration trend chart | Yes |
| TM-4 | Spares obsolete or unavailable | A | Critical spares list; vendor lead times | Yes |
| TM-5 | Staff turnover | A | Training records; retention | Partly |
| TM-6 | Waste composition shifts over decades | A | Annual waste survey; trend review | Partly |
| TM-7 | Vendor disappears; drawings unavailable | A | Open drawings; source escrow | Yes |
| TM-8 | Maintenance backlog grows | A | CMMS overdue trend | Yes |
| TM-9 | Ledger, data or test records lost | A | Backup; paper archive; annual external audit | Yes |

## AI — AI and agentic workflow (added bone, 2026)

| ID | Cause | Status | Witness or test | Controllable |
|---|---|---|---|---|
| AI-1 | Agent hallucinates a solver keyword or config that passes syntax but is physically wrong | A | Executability vs fidelity check; blind review | Yes |
| AI-2 | Wrong boundary conditions, turbulence model or kinetics lifted from an unrelated paper | A | Reproduce the source paper's own result; compare | Yes |
| AI-3 | Benchmark overfit: public scores do not transfer to this plant | A | Plant-specific holdout set; blind test | Yes |
| AI-4 | Physical fidelity gap: run converges, result is not physically meaningful | A | Compare to measured flame or pilot; fidelity score | Yes |
| AI-5 | Silent model drift: same prompt gives a different answer after a vendor change | A | Pin version; monthly regression suite | Yes |
| AI-6 | Provenance loss: no record of prompt, version, config or tool trace | A | Stranger reconstruction audit | Yes |
| AI-7 | Instruction conflict: user or peer agent overrides a permit or safety rule | A | Conflict injection test; compliance check | Yes |
| AI-8 | Simplification bias: agent drops multiphysics or picks the easy case | A | Force a hard multiphysics case with no hint | Yes |
| AI-9 | Tool/MCP mis-selection or silent tool error | A | Tool assertion tests; redundant calculation | Yes |
| AI-10 | Operator overreliance and deskilling: the number is accepted because an agent produced it | A | Blind wrong-answer test; independent check | Yes |
| AI-11 | Literature extraction error: the paper is misread into the model | A | Human check of the cited paper; reproduce its figure | Yes |
| AI-12 | Token or loop blow-up: unbounded planning burns the budget | A | Cost cap; step cap; stop rule | Yes |

## Step 2 — the fishbone as a digraph

Arrows are causal claims; each carries a sign, a delay and a mechanism. Seven arrows carry most of the story:

| Edge | From | To | Sign | Delay | Mechanism | Status |
|---|---|---|---|---|---|---|
| E1 | GA-1 gate miss | MT-1 Hg in feed | + | hours | Battery/lamp crushed into the pile | A |
| E2 | MT-1 | stack Hg | + | minutes | Hg volatilizes, passes ESP as vapor unless sorbent captures it | A |
| E3 | MT-4 moisture | net electric output | − | minutes | Latent heat leaves with the flue gas | M |
| E4 | MT-3 chlorine | ME-5 acid load | + | minutes | PVC → HCl | A |
| E5 | ME-5 | TM-1 corrosion | + | months | HCl/HF attack tubes at dew point | A |
| E6 | ME-4 sorbent dose | Hg capture | + | seconds | Carbon adsorbs Hg | A |
| E7 | ME-4 sorbent dose | AR-1 spent sorbent mass | + | hours | The cure becomes a waste stream | A |
| E8 | ME-3 slow quench | dioxin | + | tens of seconds | De novo formation in 250–450°C | A |
| E9 | MG-3 O&M shortfall | MN-3 deferred maintenance | + | months | Budget pressure | A |
| E10 | ME-7 ash recipe absent | AR-4 leachate risk | + | years | Unstabilized soluble salts and metals | A |
| E11 | MN-6 distrust | EN-10 opposition | + | months | Fear fills the information vacuum | O |
| E12 | TM-6 waste shift | MT-1/MT-2 load | + | years | Plastics and electronics rise in the stream | A |
| E13 | AI-2, AI-4 simulation error | design decision | + | weeks–months | A wrong but converged model is accepted as evidence | A |
| E14 | AI-6 provenance loss | audit failure | + | — | The run cannot be reconstructed by a stranger | A |

**Loops.** The two that govern the design:

| Loop | Sign | Gain | Delay | Where to break it |
|---|---|---|---|---|
| Mercury-capture loop: sorbent dose → Hg captured → spent sorbent → ash mass → disposal hazard → more sorbent needed | Reinforcing at the plant, balancing at the town | High | hours to years | Break at the gate (take Hg out before it is burned), and at the ash cell (stabilize the small concentrated stream) |
| Budget loop: revenue → maintenance → reliability → revenue | Reinforcing (vicious or virtuous) | Moderate | months | Bond and ring-fenced O&M reserve; published ledger |
| Trust loop: emissions → trust → permit/funding → maintenance → emissions | Reinforcing | High | months | Open data, advisory group, independent stack test |
| Corrosion loop: chlorides → corrosion → leaks → downtime → more start/stop → thermal cycling → more corrosion | Reinforcing | Moderate | months to years | Gate removal of PVC/salt, corrosion allowance, coupons |
| Automation-confidence loop: more automation → fewer human checks → deskilling → fewer errors caught → more trust in automation → more automation | Reinforcing (vicious) | High | months | Blind holdout validation; rotate human checks; keep manual fallback |

**Confounder, mediator, collider — the three roles on this plant.**

| Role | Example here | What goes wrong if mishandled | Correct handling |
|---|---|---|---|
| Confounder | Season drives both feed mix (wet yard waste) and plant temperature/output | You credit the sorbent for an emission change that was seasonal feed | Record season and feed assay; block by season; compare like with like |
| Mediator | Sorbent dose lies between gate Hg load and stack Hg | Adjusting for sorbent dose erases the effect of gate control you want to measure | Do not condition on dose when judging the gate; measure the chain |
| Collider | "Passed the stack test" is caused by both low feed Hg and high sorbent dose | Looking only at compliant plants makes feed Hg and sorbent dose look negatively related | Do not select on compliance; include failures and near-misses |

## Step 3 — candidate root causes

The algorithm's Step 2 question: which cause, removed, takes the problem with it? Named root cause plus falsifier.

| ID | Candidate root cause | Causes it removes | Falsifier (what would show it is not root) | Removed, does the problem go? |
|---|---|---|---|---|
| RC-1 | Source contamination is not controlled at the gate | GA-1..6, MT-1..3, MS-1, MN-1 | Gate-controlled feed still exceeds the design Hg/F load | Largely — the acute Hg/F/Cl load collapses |
| RC-2 | Residue fate is undesigned: mixed ash, no stable form, no bond | AR-1..10, MG-4, MG-8 | Stabilized single stream leaches below limits with passive monitoring | Largely — the 1,000-year liability is the residue |
| RC-3 | The Hg/F mass balance is not measured and closed | MS-1..8, ME-4, ME-5 | Closed balance still shows no controllable lever | Partly — you cannot hold a line you cannot see |
| RC-4 | Feedstock volume, dryness and LHV are not secured | GA-3..6, MT-4, MT-5, MT-9, MG-2 | 8 t/day dry feed for 30 days from town + contracts | Yes, for the benefit head |
| RC-5 | A particle separator is relied on for molecular pollutants | ME-4, ME-5, MA-1, MS-6 | Wet ESP inlet already below limit with no sorbent/lime | Yes, for non-compliance |
| RC-6 | Firebox and quench operate outside the destruction window | ME-1..3, ME-8, MA-5 | Stack dioxin below limit with slow quench and cold zones | Yes, for dioxin/CO |
| RC-7 | Governance lets O&M and closure be deferred | MG-1..8, MN-3, AR-8 | Ring-fenced bond and 5-year O&M budget survive a bad year | Yes, for slow decay |
| RC-8 | Single points of failure with no redundancy or cold check | MA-6..9, MN-5, TM-5 | One feeder/operator/sensor failure still passes all limits | Partly |
| RC-9 | Design decisions rest on unvalidated simulation or agent output | AI-1..11, MS-6 | Independent bench or pilot data confirm the simulation predictions | Yes, for wrong-design risk |

## Completion test

- Every row has a status. V0.2: **M** 3, **O** 8, **A** 85, **S** 0 of 96 causes (the 2026 AI pass added 12). The A rows are the Year-1 research tasks, not findings.
- Every leaf is either evidenced, tested or ruled out with a reason. No guesses presented as causes.
- Every degree of the eleven branches is considered; new bones are allowed, missing bones are not papered over.

## The unknown leaves — Year 1 must move these to M or O

| Rank | Unknown | Test that settles it |
|---|---|---|
| 1 | Feed Hg and F by source, dry basis, 4 seasons | Assay protocol with spikes and replicates (MS-1) |
| 2 | Hg species and capture vs sorbent dose | Bench sorbent-trap test (ME-4) |
| 3 | HF capture vs lime dose and pH | Bench scrubber test (ME-5) |
| 4 | Dioxin formation vs quench rate | Bench quench profile + dioxin sample (ME-3) |
| 5 | Ash and sludge leachability at pH 4/7/10 | Leach test per stream (ME-7, AR-7) |
| 6 | Net electric output vs moisture and LHV | 30-day run or validated model (MT-4, MT-9) |
| 7 | Metal content and value of bottom ash | Total metals assay + scrap quote (MT-7, AR-3) |
| 8 | Feedstock mass available within 15 miles | Scale data and letters of intent (GA-5) |
| 9 | Corrosion rate in HCl/HF flue gas | Coupon test at temperature (MT-6, TM-1) |
| 10 | Mass balance closure of Hg and F | Weighbridge + assay campaign (MS-5) |
| 11 | Physical fidelity of agent-built CFD/FEA on plant cases | Blind holdout cases against published and pilot data (AI-3, AI-4) |

**A fishbone without a status is a drawing. A fishbone with a test on every leaf is a research programme.**
