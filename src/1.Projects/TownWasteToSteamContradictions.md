# Contradictions — The 2,500-Person Power Plant

*Paper 2 of the case: improving one parameter worsens another; the matrix cells point to the inventive principles; resolve, don't compromise.*

Case index: [The 2,500-Person Power Plant](./TownWasteToSteam.md) · [Ishikawa](./TownWasteToSteamIshikawa.md) · [FMEA](./TownWasteToSteamFMEA.md) · [40 Principles Applied](./TownWasteToSteam40Principles.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. A contradiction is not a clever puzzle; it is a place where the town pays for an engineer's shortcut or a false compromise. |

## Two different 40s — read this first

- **Causal-engineering 40** (numbered 1–40 in [40 Principles of Causal Engineering](../2.Areas/00_40Principles.md), and applied in [40 Principles Applied](./TownWasteToSteam40Principles.md)) is the general method: counterfactual, extremes, tease/twist/torture, FMEA, digraphs, waste.
- **TRIZ inventive 40** (numbered 1–40 in the classical contradiction matrix: 1 Segmentation, 2 Taking out, … 35 Transformation of properties, … 40 Composite materials) is what the matrix cells return.

Numbers in this file are **TRIZ** numbers. Numbers in the FMEA's action column are the **causal-engineering** set. Same digits, different books; a reader who mixes them will draw the wrong conclusion twice.

## The 39 parameters that matter here

Only the parameters this case actually uses; the rest of the 39 stay on the shelf.

| TRIZ # | Parameter | What it means on this plant |
|---|---|---|
| 13 | Stability of composition | Does the ash/Hg/F stream stay in one chemical form for 1,000 years? |
| 14 | Strength | Alloy and refractory life in hot HCl/HF gas |
| 17 | Temperature | Firebox ≥850°C, quench <200°C; no 250–450°C soak |
| 19 | Use of energy by moving object | Parasitic power: fans, pumps, ESP, sorbent handling |
| 22 | Loss of energy | Moisture, condenser, pressure drop, unburned carbon |
| 23 | Loss of substance | Ash, char, sorbent, sludge sent to landfill or lost |
| 25 | Loss of time | Downtime, start-up, sampling delays, permit delay |
| 26 | Quantity of substance | Tonnes per day processed; kg of sorbent/lime per tonne |
| 27 | Reliability | Availability, single points of failure |
| 28 | Measurement accuracy | Hg, F, flow, temperature, mass balance |
| 30 | Object-generated harmful factors | Hg, HF, HCl, SO₂, NOₓ, dioxins, PM, lead, cadmium, leachate |
| 32 | Ease of manufacture | Capital cost, complexity of building and running |
| 33 | Ease of operation | Can a three-person crew run it a cold Tuesday night? |
| 34 | Ease of repair | Mean time to repair; replaceable modules |
| 35 | Adaptability / versatility | Feed mix changes with season and town habits |
| 36 | Device complexity | Number of unit operations and instruments |
| 38 | Extent of automation | CEMS feedback, interlocks, unattended operation |
| 39 | Productivity | Tonnes per hour and net kWh per tonne |

## The contradictions

The matrix cell was looked up for each pair (classical Altshuller 39×39, 2-of-3 transcription; cell values checked against the machine copy). "Resolution" is what this plant does with the principles, not a recital of the principle name.

| ID | Improve → | Worsen → | TRIZ params | Matrix cell (TRIZ principles) | Resolution in this plant | Test |
|---|---|---|---|---|---|---|
| C1 | Throughput | Harmful emissions | 39 → 30 | 22, 35, 13, 24 (Blessing in disguise; Transformation of properties; The other way round; Intermediary) | 35: turn Hg/F into particles/salts before collection; 24: sorbent + lime as intermediary; 13: cap at 10 t/day and sell cleanliness over extra tonnes; 22: hazard becomes a product spec (clean char, CaF2) | Stack Hg/HF/dioxin at 80, 100, 110% feed; confirm the cap |
| C2 | Less harmful factors | Less energy lost | 30 → 22 | 21, 22, 35, 2 (Skipping; Blessing in disguise; Transformation of properties; Taking out) | 2: take batteries, lamps, PVC/PTFE out at the gate so less gas cleaning is needed; 22: recover pressure-drop heat to dry feed; 35: dry sorbent before the wet ESP; 21: skip stages that earn nothing | Parasitic load per tonne; removal vs energy |
| C3 | Less harmful factors | Less energy use | 30 → 19 | 1, 24, 6, 27 (Segmentation; Intermediary; Universality; Cheap short-living objects) | 1: capture a small concentrated Hg/F stream, not all the gas; 24: sorbent; 6: one carbon/biochar sorbent for Hg and dioxins; 27: make sorbent from own char, cheap and disposable | kg sorbent per tonne; capture vs dose |
| C4 | Measurement accuracy | Device complexity | 28 → 36 | 27, 35, 10, 34 (Cheap short-living objects; Transformation of properties; Preliminary action; Discarding and recovering) | 27: sorbent traps and indicator tubes for frequent checks instead of a gold-plated CEMS; 34: extractive sampling that returns gas; 10: pre-calibrated, spiked QA samples; 35: validated proxy variables (T, pH, flow) | Trap vs certified CEMS round-robin |
| C5 | Reliability | Device complexity | 27 → 36 | 13, 35, 1 (The other way round; Transformation of properties; Segmentation) | 1: modular gas train with isolation and parallel feeders; 13: design for failure so a single fault fails safe and visible; 35: corrosion-resistant materials | Single-fault test matrix; availability |
| C6 | Ease of repair | Device complexity | 34 → 36 | 35, 1, 13, 11 (Transformation of properties; Segmentation; The other way round; Beforehand cushioning) | 11: spare feeders, electrodes, bags; 1: replaceable cartridges/skids; 13: pull the module, not the plant; 35: material choice | MTTR under 4 h; spares audit |
| C7 | Adaptability to variable waste | Measurement accuracy | 35 → 28 | 35, 5, 1, 10 (Transformation of properties; Merging; Segmentation; Preliminary action) | 5: blend and homogenise to a target; 1: separate sources and assay each; 10: dry and test before the run; 35: tune gas train to measured load | Step-change feed trials; assay vs response |
| C8 | Less loss of substance (ash kept out of landfill) | Device complexity | 23 → 36 | 35, 10, 28, 24 (Transformation of properties; Preliminary action; Mechanics substitution; Intermediary) | 35: stabilise ash into a mineral monolith; 24: char → activated carbon for own Hg capture; 10: sort at the gate before burning; 28: magnet/eddy-current only where costed | Leach test; cost per tonne; recovered value |
| C9 | Less loss of substance | Less loss of energy | 23 → 22 | 35, 27, 2, 31 (Transformation of properties; Cheap short-living objects; Taking out; Porous materials) | 2: take clean char and ferrous out before they become mixed ash; 31: porous biochar/activated carbon; 27: cheap single-use sorbent; 35: stable mineral product | Energy per tonne vs product value |
| C10 | Less harmful factors | Ease of manufacture / cost | 30 → 32 | 24, 35, 2 (Intermediary; Transformation of properties; Taking out) | 2: source control at the gate — the cheapest control; 24: one sorbent injection reactor instead of many stages; 35: convert Hg/F to stable solids | Cost per kg pollutant captured; capex review |
| C11 | Stability of composition (ash, 1,000 yr) | Device complexity | 13 → 36 | 2, 35, 22, 26 (Taking out; Transformation of properties; Blessing in disguise; Copying) | 2: isolate the small toxic fraction (spent sorbent/sludge) from clean char; 35: HgS/cement matrix, CaF2; 22: clean char becomes biochar/activated carbon; 26: copy a proven hazardous-waste monofill | Accelerated leach; mineralogy; third-party review |
| C12 | Stability of composition | Ease of manufacture / cost | 13 → 32 | 35, 19 (Transformation of properties; Periodic action) | 35: convert soluble salts/metals to insoluble phases; 19: annual monolithic inspection and leach test, batch certification | Annual test; pass/fail |
| C13 | Ease of operation | Measurement accuracy | 33 → 28 | 25, 13, 2, 34 (Self-service; The other way round; Taking out; Discarding and recovering) | 25: operator-run sample/check station; 2: take manual sampling out of the night path; 13: measure the effect (stack, leach) not the defect; 34: return or discard the sample cleanly | Operator check vs lab; night audit |
| C14 | Automation | Reliability | 38 → 27 | 11, 27, 32 (Beforehand cushioning; Cheap short-living objects; Color changes) | 11: manual fallback, UPS, redundant sensors; 27: cheap redundant sensors; 32: visible status at the panel | Instrument-failure drill |
| C15 | Temperature for destruction | Less loss of energy | 17 → 22 | 21, 17, 35, 38 (Skipping; Another dimension; Transformation of properties; Accelerated oxidation) | 38: staged combustion/secondary air; 21: skip heat recovery inside the 250–450°C window — quench rapidly; 17: hold 850°C/2 s in the firebox; 35: catalytic/adsorptive polish | Dioxin vs quench rate; stack test |
| C16 | Less loss of substance | Less harmful factors | 23 → 30 | 33, 22, 30, 40 (Parameter changes; Blessing in disguise; Flexible shells/thin films; Composite materials) | 33: control pH/redox so F stays CaF2 and metals stay insoluble; 30: capped, lined cells; 40: cement/pozzolan composite; 22: sell clean char or aggregate where tests pass | Leach at pH 4/7/10, 12 weeks |
| C17 | More substance processed | Less harmful factors | 26 → 30 | 35, 33, 29, 31 (Transformation of properties; Parameter changes; Pneumatics and hydraulics; Porous materials) | 33: feed specification (Hg < X, F < Y, moisture < Z) as a contract parameter; 31: porous sorbent; 29: pneumatic feed/sorbent handling; 35: dry and size the feed | Accept/reject log; contract spec |
| C18 | Productivity | Reliability | 39 → 27 | 1, 35, 10, 38 (Segmentation; Transformation of properties; Preliminary action; Accelerated oxidation) | 1: parallel feeders and isolatable modules; 10: pre-dry, pre-mix, pre-test; 35: wear-resistant materials; 38: burn the tar before it reaches the boiler | Availability after 500 h |
| C19 | Strength | Device complexity | 14 → 36 | 2, 13, 25, 28 (Taking out; The other way round; Self-service; Mechanics substitution) | 2: put the corrosion attack on a replaceable coupon/liner; 28: sacrifice the cheap part instead of a thick exotic wall; 13: let the cheap part fail first; 25: self-checking thickness | Coupon rate; cost per year |
| C20 | More substance processed | Less loss of time | 26 → 25 | 35, 38, 18, 16 (Transformation of properties; Accelerated oxidation; Mechanical vibration; Partial or excessive actions) | 35: quick dry/mix; 38: fast start-up burner and O2; 16: over-dose sorbent during upsets; 18: vibrators on hoppers | Start-up time; upset recovery time |
| C21 | Extent of automation (AI agents) | Measurement accuracy | 38 → 28 | 28, 26, 10, 34 (Mechanics substitution; Copying; Preliminary action; Discarding and recovering) | 28: the agent must call the deterministic solver, not reason the flow; 26: copy validated benchmark cases into the plant's own suite; 10: pre-register the validation case before the run; 34: discard any run that fails the fidelity check | Blind holdout case; report executability and physical fidelity separately (F-46, F-47) |
| C22 | Speed | Reliability | 9 → 27 | 11, 35, 27, 28 (Beforehand cushioning; Transformation of properties; Cheap short-living objects; Mechanics substitution) | 11: checkpoint every stage with fallback to manual; 28: real solver, not LLM arithmetic; 27: cheap disposable sandbox runs; 35: convert outputs to typed files with checks | Inject a bad config mid-chain; time to recover (F-49, F-55) |
| C23 | Speed | Measurement accuracy | 9 → 28 | 28, 32, 1, 24 (Mechanics substitution; Color changes; Segmentation; Intermediary) | 28: deterministic post-processing and metrics; 1: split generation and checking into separate agents and sessions; 24: file-mediated intermediate results; 32: visible status flags on provenance | Same case on two agent stacks; compare metrics and traces (F-46, F-50) |
| C24 | Productivity | Measurement accuracy | 39 → 28 | 1, 10, 34, 28 (Segmentation; Preliminary action; Discarding and recovering; Mechanics substitution) | 1: cap each agent to one stage; 10: pre-register objective and tolerances; 34: unverified runs never enter the results; 28: actual solver does the number-crunching | Cost per accepted result, not per generated result (F-55) |
| C25 | Extent of automation | Difficulty of detecting and measuring | 38 → 37 | 34, 27, 25 (Discarding and recovering; Cheap short-living objects; Self-service) | 34: keep a reference case and compare every run; 27: cheap frequent verification runs; 25: agent self-checks against the reference before a human sees it | The agent must fail a known-bad case and say why (F-51, F-53) |
| C26 | Loss of information | Reliability | 24 → 27 | 10, 28, 23 (Preliminary action; Mechanics substitution; Feedback) | 10: write model, prompt, config and seed before the run; 28: execute in tools and log, not in memory; 23: solver feedback feeds the next step | A stranger reconstructs the result from files, not from chat (F-50) |
| C27 | Adaptability / versatility | Reliability | 35 → 27 | 35, 13, 8, 24 (Transformation of properties; The other way round; Anti-weight; Intermediary) | 35: transform outputs into typed data; 13: reverse the test — ask what would make the model wrong; 8: cheap failure in the sandbox, forbidden at the plant; 24: an independent verifier agent | Model change or new feed: rerun the validation suite (F-49, F-57) |
| C28 | Ease of operation | Reliability | 33 → 27 | 17, 27, 8, 40 (Another dimension; Cheap short-living objects; Anti-weight; Composite materials) | 17: add a second verification dimension — the physical bench, not just code execution; 27: cheap repeated runs; 40: composite human + agent + solver role chain; 8: make the wrong path heavier than the right one | A wrong answer is caught by an independent physical test (F-54, F-57) |

## What the cells say — principle frequency

Across these twenty-eight cells there are 105 principle references. The ranking is the matrix's advice to this design:

| Rank | TRIZ principle | Appearances | Where it lands in the plant |
|---|---|---|---|
| 1 | 35 Transformation of properties | 17 | Convert Hg/F/Cl to solids (sorbent, CaF2, HgS), condition ash, turn waste heat and waste char into inputs |
| 2 | 1 Segmentation; 27 Cheap short-living objects; 10 Preliminary action; 28 Mechanics substitution | 7 each | Modular gas train and agent stages; disposable sorbent and sorbent traps; pre-sort/pre-dry/pre-register; let the deterministic solver compute |
| 3 | 13 The other way round; 24 Intermediary; 2 Taking out | 6 each | Design for failure; sorbent/lime between firebox and ESP; gate removal of batteries, lamps, e-waste, PVC, PTFE |
| 4 | 34 Discarding and recovering | 5 | Discard runs that fail the fidelity check; recover sample and heat |
| 5 | 22 Blessing in disguise | 4 | Hazard becomes a product spec; clean char → biochar/AC; pressure-drop heat → drying |
| 6 | 11 Beforehand cushioning; 25 Self-service; 38 Accelerated oxidation | 3 each | Spares and manual fallback; operator-run checks; staged combustion and tar burn-out |
| 7 | 21 Skipping, 31 Porous materials, 26 Copying, 32 Color changes, 17 Another dimension, 33 Parameter changes, 40 Composite materials, 8 Anti-weight | 2 each | Fast quench; porous sorbent; copy a proven monofill; visible status flags; second verification dimension; feed parameter spec; cement/pozzolite composite; cheap sandbox failures |
| 8 | 6, 5, 19, 30, 29, 18, 16, 23 | 1 each | Universality, merging, periodic action, flexible liners, pneumatics, vibration, over-dose at upset, feedback |

**Reading.** The matrix does not say "build a bigger scrubber." It says the contradictions of this plant are resolved by **changing the chemical/physical state of the pollutants (35)**, **taking the small dangerous fraction out early (2)** and **putting an intermediary in the path (24)**. That is the design thesis, derived from the matrix rather than from a vendor brochure. **35 appears in 17 of 28 cells** — a warning that every problem here is a phase/chemistry problem wearing a mechanical costume.

**The agentic cells (C21–C28) say something different and specific:** their top principle is **28 Mechanics substitution (5 appearances)** — let a real solver, meter, or tool do the calculation instead of letting the language model reason it. Then 10 Preliminary action, 34 Discarding and recovering and 27 Cheap short-living objects (3 each): pre-register the test, throw away failed runs, and keep verification cheap. The matrix is telling us that the fix for an AI workflow is not a bigger model; it is more real tools and more discardable checks.

## Physical contradictions — both A and not-A

A technical contradiction has two parameters; a physical contradiction says the same thing must be both. These need separation in space, time, condition or scale, not a matrix cell.

| ID | The thing must be | And must be | Separation | How the plant does it |
|---|---|---|---|---|
| P1 | Ash is a resource (char, metals, aggregate) | Ash is a hazardous waste | **Space** | Separate clean char (bottom, low metals) from fly ash + spent sorbent + sludge; only the tested clean stream is a product |
| P2 | Waste is fuel | Waste is excluded | **Space / condition** | Gate: batteries, lamps, e-waste, PVC/PTFE out before the furnace; the remaining stream is fuel |
| P3 | Flue gas is hot (destroy dioxins) | Flue gas is cold (stop dioxin formation) | **Time** | 850°C for 2 s, then rapid quench below 200°C; no heat recovery in the 250–450°C window |
| P4 | Hg must be captured (more sorbent) | Ash must be small and stable (less sorbent) | **Space / condition** | Capture in a small dedicated sorbent stream; build the sorbent from own char; stabilize that stream alone |
| P5 | Plant must be cheap | Plant must be clean | **Scale / time / condition** | 10 t/day, phase the build, gate control first (cheapest), pay for gas cleaning where it buys the permit |
| P6 | The agent must be fast and autonomous | Every claim must be cold-verified and attributable | **Time / role / condition** | Produce and verify in separate sessions/agents; a human signs; promote only after a blind holdout; file-mediated provenance |

## Honest cells

- An **empty cell** is a research task, not a licence to invent a number. The rule is to reason directly from the 40 principles, write the move as an inference, and give it a test like any other.
- Three near-miss pairs from a first pass gave weak or irrelevant cells and were dropped; only pairs that earn their place are listed above.
- The matrix is asymmetric: 30→23 gives 33, 22, 19, 40 while 23→30 gives 33, 22, 30, 40. The direction you name the contradiction in changes the advice. Name both, keep the one that matches the real trade-off.
- No cell is evidence. The cell is a **seeded analogy**; the test column is the evidence. A cell that fails its test twice is deleted from our working matrix.

**A contradiction resolved by a clever compromise is a compromise. A contradiction resolved by separating space, time or condition is a design.**
