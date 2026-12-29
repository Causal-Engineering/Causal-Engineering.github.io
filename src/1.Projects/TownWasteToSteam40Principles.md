# 40 Principles Applied — The 2,500-Person Power Plant

*Paper 4 of the case: all forty causal-engineering principles, one at a time, on one plant.*

Case index: [The 2,500-Person Power Plant](./TownWasteToSteam.md) · [Ishikawa](./TownWasteToSteamIshikawa.md) · [Contradictions](./TownWasteToSteamContradictions.md) · [FMEA](./TownWasteToSteamFMEA.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. None of the forty is a trick to win an argument; they are checks on a man who wants to be right. |

The forty names below are the causal-engineering forty from [40 Principles of Causal Engineering](../2.Areas/00_40Principles.md). The TRIZ inventive principles are a different list (see [Contradictions](./TownWasteToSteamContradictions.md)). The FMEA action column cites these numbers.

## The table

| # | Principle | How it shows in this plant | Concrete action or test | FMEA / contradiction |
|---|---|---|---|---|
| 1 | The counterfactual is the reference | Compare the plant with the world without it: waste to the county landfill 40 miles away, grid power, current recycling | Write the "without the plant" sentence with units; measure baseline leachate, haul miles and electricity; if the plant loses on the 1,000-year ledger, do not build it | C2, F-40, F-42 |
| 2 | Change one thing at a time — or design the bundle | Bench runs vary one set-point at a time; pilot logs list every change; bundles only in a designed factorial | Diff between runs is one line, or a factorial (#8) with every corner run | C7 |
| 3 | Compare like with like — and count the missing | Assays on a dry basis; pair by source and season; count the loads rejected at the gate and the waste that never arrives | Name the matched variable, the fixed nuisance, and the residents whose waste never reached the plant | F-01, F-34, MS-1 |
| 4 | Effect size in units, against the noise floor | Hg in µg/dscm against CEMS noise; net kWh/t against ±20% run noise; re-measure the extreme test result; look for the subgroup (Hg⁰ vs Hg²⁺, season) | Claim carries number, units, noise floor, and who the effect is for | F-23, F-45 |
| 5 | The reading is a system | CEMS, sorbent trap, flow meter and moisture meter are each causal processes with error, bias and someone watching | Calibrate or cross-check each instrument; name the proxy; say who changes because it is measured | F-23, F-24, F-45 |
| 6 | Write the decision and the falsifier first | Stop rules: net < 150 kWe at 10 t/day → stop; bench Hg capture < 90% → do not scale; leach fails at pH 4 → monofill route only | Decision, threshold and killing result written and dated before the test | F-40, C1 |
| 7 | Push the extremes first | Feed moisture 30% and 60%; throughput 50% and 110%; sorbent zero and 3×; firebox 800°C and 900°C | First probes sit at the ends of the range and both ends are reported | F-03, F-05, C17 |
| 8 | Plan for interactions — use a factorial | 2×2×2: moisture × sorbent dose × quench rate; ash pH × cement dose; steam pressure × temperature | Corners run together or a written reason no interaction is assumed | F-05, F-10 |
| 9 | The design buys the error bar | Replicate the 3-run stack test; randomize the order of sorbent settings; block by season; 500 h run, not three samples from one batch | Assignment rule written; n > 1 at the level of the claim; known nuisances blocked | F-10, F-24 |
| 10 | The record is the experiment | Pilot ledger with failed runs and cost line; stack-test archive; the 1,000-year mass-balance ledger kept in the town vault | A stranger re-runs your last ten trials from the record, failures included | F-34, MS-7, TM-9 |
| 11 | Tease: small perturbation, big information | Add one battery to a test batch; nudge quench water 10%; tap the baghouse; turn one feeder off for five minutes | Small reversible poke names the knob that matters and the dead knobs | F-01, F-16, F-19 |
| 12 | Twist: run it off nominal and reverse the assumption | Ask what guarantees Hg escapes; run with zero sorbent; run ESP-first; reverse "ash is waste" into "ash is a product with a specification"; wood-only vs plastic-heavy feed | Factor run at zero, max and inverted; written result at each | F-02, F-27, C15 |
| 13 | Torture: load to the first break | Ramp feed to 110%; overload the ESP; 60% moisture; coupons to failure; worst-case turbine load; find the weakest link | Record which part broke first and at what load; do not stop at spec | F-08, F-12, F-20 |
| 14 | Inject the fault on purpose | Trip the sorbent feeder, lime pump, quench pump, CEMS, one ESP field; break a bag; unannounced night audit | Record the symptom and the alarm before the fix | F-07, F-16, F-22, F-37 |
| 15 | Chase the surprise | Hg fell with no sorbent: check chloride oxidation or ash carry-over; 2× output at one feed corner; "only fails on delivery day" | Every surprise gets a named mechanism or an open ticket with a date | F-01, F-05 |
| 16 | Test to find, not to confirm | Every bench and pilot test has a written failure condition; use spiked feed, cold start, upset, not a demonstration | No test is a demo; the test can fail | F-07, F-09, F-10 |
| 17 | Accelerate the clock | Corrosion coupons; accelerated leach at pH 4/7/10 for 12 weeks; 500 h thermal cycling in weeks; sensor drift trend | Stress levels and expected life written as a curve, not "passed" | F-12, F-26, F-31 |
| 18 | TAAF: the loop closes only when the fix survives a harder test | Fix feeder bridging → run a harder feed; fix quench → faster quench test; fix corrosion → 500 h coupon | A harsher test than the one that failed passes, and the mechanism is written | F-16, F-22, F-39 |
| 19 | Test to failure, then set the margin | Measure Hg vs dose; set dose above the knee with margin; cap feed at 10.0 t/day below the 10 t/day line; ESP field margin | Measured limit, chosen margin in the same units, reason for the gap | F-19, F-23, F-43 |
| 20 | Classify the failure by life stage | Commissioning failures (HAZOP, FAT/SAT); random failures (redundancy, spares); wear-out (refractory, bags, sensors → scheduled replacement) | Failure classified by life stage and the countermeasure matches the class | F-39, TM-1, TM-2 |
| 21 | The boundary is the first decision | Boundary: waste shed → gate → plant → ash cell → groundwater → town grid → descendants. Flows in and out: waste, air, water, power, money, data, hazard | One diagram shows the line, what crosses it, and what is outside on purpose | F-32, F-41, C8 |
| 22 | Behavior lives in the interfaces | Test each seam: gate-to-reactor, reactor-to-boiler, boiler-to-quench, scrubber-to-ESP, ash-to-cell, plant-to-grid | Every seam has a test and an owner, not only the parts | F-25, F-32, C5 |
| 23 | A requirement is a testable need, traced both ways | Hg below limit at the stack → stack test ID; net ≥ 150 kWe → 72 h test; leach pass → pH 4/7/10 test; 10 t/day cap → weighbridge | Trace matrix both ways, no orphans | F-24, F-34, C17 |
| 24 | Close the loop | Hg CEMS drives sorbent feed; pH drives lime; O₂ drives air; leach monitoring drives corrective action; annual ledger to the town board | Output measured, error compared, a named corrector acts | F-16, F-17, F-23, F-45 |
| 25 | Simplify first — eliminate, prevent, control, mitigate, warn | Eliminate Hg/F at the gate before adding scrubbing; one sorbent reactor instead of five stages; delete the unnecessary stage | Name the hierarchy level chosen and why the level above was rejected | F-01, F-02, C10, C17 |
| 26 | Draw the graph | The Ishikawa turned into a digraph: 12 edges and 4 loops; arrows are causal claims, not decoration | Graph on one page; every arrow is a claim someone will defend | E1–E12, all C |
| 27 | Label every arrow | Edges carry sign, delay and mechanism: moisture → net kWh (−, minutes); gate miss → Hg (+ , hours); Cl → corrosion (+, months) | Every arrow has a sign, a lag in units, and a mechanism sentence | E1–E12 |
| 28 | Know the three roles | Confounder: season drives feed mix and weather; mediator: sorbent dose sits between gate and stack; collider: "passed the stack test" is caused by low feed Hg and high dose | Each adjusted variable named as one of the three; do not condition on the mediator; never select on the collider | E1–E12, F-01 |
| 29 | Loops: find the gain and the delay | Mercury-capture loop (sorbent → ash → disposal risk); budget loop; trust loop; delay causes dose-control overshoot | Name the dominant loop, gain sign, delay in units, and where you break it | E6, E7, C3, C11 |
| 30 | No causes in, no causes out | Mark every arrow measured / assumed / argued; the 1,000-year claims (cement life, F leach, Hg stability) are assumptions with owners and dates | Every assumption has a falsifier and a date; none is called observed | C8, C11, C12 |
| 31 | Go wide before deep — 6M, and add a bone | Eleven branches: 6M plus Gate, Ash path, Money/law, Time, AI/agentic workflow; all six filled before the 5 Whys dive | All six bones carry a sourced entry; every added bone dated | full Ishikawa |
| 32 | Go and look — genchi genbutsu | Go to the landfill, the gate at 6 a.m., the ash pile, the night shift; watch the sorter miss a battery; dig the leach field | For every cause kept: what you saw, where, when | F-01, F-26, F-32 |
| 33 | Why until a cause you can change | Hg exceedance → feeder bridged → no level sensor → the design never required an alarm → fix: sensor + interlock + specification | Chain ends at a change you can make; name the next why out of reach | F-16, F-23 |
| 34 | Every candidate gets a status and a falsifier | Fishbone rows carry M/O/A, evidence date and test; ruled-out causes stay on the wall with the reason | Every candidate on the fishbone has an evidence date and a test | all Ishikawa |
| 35 | The fishbone is a hypothesis tree | Convert the fishbone to a digraph; leaves carry tests; loops cross branches (gate → sorbent → ash → leach) | Every leaf carries a test or is deleted | E1–E12, F-26 |
| 36 | Value is defined by the receiver | Receiver is 2,500 residents now and their descendants: net kWh, waste service, clean water/air/soil, money kept, option value — not throughput or the vendor's kW | Every step names the receiver and what changes for them | Step 1, F-42 |
| 37 | See the seven wastes — and the eighth | Overproduction (excess sorbent, excess ash, unused heat); waiting (permit, ash truck); transport (40-mile haul); overprocessing (metal separation that does not pay); inventory (char/sorbent piles); motion; defects (off-spec char); unused talent (operator ideas) | Every waste named has a location, an owner and a counterexample | F-27, F-28, C8, C10 |
| 38 | 5S the place of work | Gate/sort station, sample station, spares, ash drums: labels, outlines, clean, standard, sustain; visual gauges; one place per tool and sample | A stranger finds the tool and sees what is out of place in five seconds | F-37, TM-4 |
| 39 | The constraint sets the rate | Bottleneck is the boiler/feed and the gas train, not the shredder; cap at 10 t/day; ash/char storage is WIP; only the bottleneck queue matters | Name the bottleneck with a number and show the change moved it | F-03, F-05, C1 |
| 40 | The fix ends in a standard or it isn't done | Written operating standards for gate, quench, sorbent, ash; training; checklists; keyed connections; change control; re-score FMEA | Standard exists, abnormal visible in ten seconds, wrong assembly impossible | all FMEA actions |

## The forty on agents (2026 pass)

What each principle demands when an LLM agent or a simulation pipeline carries the keyboard. The evidence for these guardrails is in [AI and Agentic Engineering](./TownWasteToSteamAIAgents.md); the scored failure modes are F-46 to F-57.

| CE # | Principle | What changes when an agent does the work | Guardrail and test |
|---|---|---|---|
| 1 | The counterfactual is the reference | An agent's improvement claim needs the no-agent or previous-workflow baseline | Run the same case with the old tool or previous model version; compare |
| 3 | Compare like with like — and count the missing | Benchmark sets differ; crashed, abandoned and refused cases vanish from success rates | Report denominators, failures and dropped cases, not only successes |
| 4 | Effect size in units, against the noise floor | "88% success" hides n, case difficulty and token noise; model drift moves the number | Give n, spread and re-run; re-measure after a model change |
| 5 | The reading is a system | An LLM output has error, bias, drift and a version; a converged plot is still a reading | Record model, version, prompt, temperature, seed, tool trace and cost |
| 6 | Write the decision and the falsifier first | An agent will optimise whatever it was asked; the stop rule must exist before the prompt | Blind holdout and kill criterion written before the run |
| 9 | The design buys the error bar | One agent run is n = 1; replicate and use a different model family as checker | Replicate the case; independent verifier agent or human |
| 10 | The record is the experiment | Chat memory is not a record; file-mediated provenance is | Versioned configs, prompts, outputs, hashes; a stranger reconstructs the run |
| 14 | Inject the fault on purpose | Conflict injection, corrupt tool input, bad config; does the chain catch or propagate it? | Deliberate bad instruction and bad tool input; measure detection |
| 16 | Test to find, not to confirm | Run hidden and adversarial cases, not the vendor's demo | Score drop is reported, not hidden |
| 17 | Accelerate the clock | Monthly regression suite and drift test compress a year of model change into a check | Rerun the reference suite monthly and after any vendor release |
| 18 | TAAF: the loop closes only when the fix survives a harder test | Fix the prompt or config, then rerun a harder suite; a benchmark win is not closure | Harsher case passes; mechanism of the gain written down |
| 19 | Test to failure, then set the margin | Validation margin and budget cap chosen, not discovered | Threshold and cap set with a reason; cost per accepted result |
| 23 | A requirement is a testable need, traced both ways | Every simulation requirement traces to a validation test; every agent action to a purpose | Requirement → case → metric trace matrix, no orphans |
| 24 | Close the loop | Retry and reflection loops (error locator, CoT) need stop rules and a human gate | Retries capped and logged; loop cannot promote its own result |
| 25 | Simplify first | Use the smallest model and fewest agents that pass; do not add an agent to patch a missing knowledge base | Ablation: remove a tool or agent and see what the score does |
| 27 | Label every arrow | Label the provenance and assumptions between stages | Stage map: input → tool → output → check |
| 30 | No causes in, no causes out | The agent's physics assumptions and training-data biases are explicit; a benchmark is not a physical cause | Assumption ledger with owner and date; no assumed arrow called observed |
| 32 | Go and look — genchi genbutsu | The agent cannot substitute for the gate, the pilot or the ash pile | Physically verify a sample; compare model to measured flame/pilot |
| 34 | Every candidate gets a status and a falsifier | LLM-proposed hypotheses and contradictions enter as candidates, never as findings | Status A/O/M and test date on every one |
| 35 | The fishbone is a hypothesis tree | The agent can widen the fishbone; every new leaf still needs a test | Count new testable candidates; delete leaves with no test |
| 36 | Value is defined by the receiver | The agent optimises benchmark score or token efficiency, not town benefit | Objective and receiver remain human-owned and signed |
| 39 | The constraint sets the rate | Agent speed moves the bottleneck to human verification and physical experiments | Manage the verification queue; do not mistake generation speed for progress |
| 40 | The fix ends in a standard or it isn't done | The prompt, model version and validation suite are part of the standard; change control applies | Revalidate on every model or prompt change; audit the record |

## The forty in the method

- **Steps 1–2 (boundary, Ishikawa):** 1, 3, 21, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36.
- **Step 3 (contradictions):** 7, 8, 12, 15, 19, 26, 27, 30.
- **Step 4 (FMEA):** 4, 5, 6, 9, 10, 13, 14, 16, 17, 18, 19, 20, 29, 34, 37.
- **Step 5 (fix and ash decision):** 2, 7, 11, 25, 28, 36, 37, 38, 39, 40.
- **Step 6 (verify):** 1, 3, 4, 5, 6, 9, 10, 17, 18, 19, 23, 24, 30, 40.

**Carrying the most weight in this case:** 25 (eliminate at the gate), 35 (the fishbone is a hypothesis tree, not a wall ornament), 36 (the receiver is the 2,500, not the plant), 39 (the constraint is the rate), 21 (the boundary includes the ash cell and the descendants), 30 (assumptions are not observations), 40 (a fix without a standard is a rumour).

**Every principle used is a check on the engineer. None of them is a substitute for going and looking.**
