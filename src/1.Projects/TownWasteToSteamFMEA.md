# FMEA — The 2,500-Person Power Plant

*Paper 3 of the case: every failure mode imports a cause from the Ishikawa tree; every score carries its basis; every action has a test.*

Case index: [The 2,500-Person Power Plant](./TownWasteToSteam.md) · [Ishikawa](./TownWasteToSteamIshikawa.md) · [Contradictions](./TownWasteToSteamContradictions.md) · [40 Principles Applied](./TownWasteToSteam40Principles.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. A high RPN is not a badge of cleverness; it is a warning that people live downstream. |

## Rules of this FMEA

1. Every failure mode cites a cause ID that already exists in the [full Ishikawa](./TownWasteToSteamIshikawa.md). No orphan failure modes.
2. Scores only with a **basis** in the Basis column: **M** measured, **O** observed, **A** assumed (a named test follows). No basis, no score.
3. Rank by RPN, but **S ≥ 9 is fixed regardless of RPN, and S = 7–8 gets a dated control action**. RPN ranks within a severity band; it does not outrank severity. Do not let arithmetic bury a fatal event.
4. Re-score after the fix. A fix that does not lower RPN, or move S/O/D, is a bandaid.
5. The fix must pass the four gates: **reproducible, repeatable, inexpensive, durable** — and the **1,000-year test** for anything that becomes residue.
6. The verifier is not the builder. The town pays for a cold check.

Action column cites the causal-engineering principles (`CE #`, from [40 Principles of Causal Engineering](../2.Areas/00_40Principles.md)) that the action exemplifies; contradiction IDs (`C#`) in the design-change table below refer to [Contradictions](./TownWasteToSteamContradictions.md).

## Scoring scales

| Score | Severity (S) | Occurrence (O) | Detection (D) |
|---|---|---|---|
| 10 | Catastrophic: off-site health harm, death, groundwater contamination, or a 1,000-year debt | Happens often; known in the industry / likely on this design | Nobody can see it; no measurement exists |
| 7 | Serious: permit exceedance, major outage, long remediation | Happens sometimes; known failure in similar units | Only caught after release or months later |
| 4 | Moderate: repairable exceedance, a week of output lost | Happens rarely; possible on this design | Caught in an annual test or during review |
| 1 | Minor: short repair, small cost | Rare; believed excluded by design | Caught immediately by an independent, cold check |

D = 10 is blind; D = 1 is caught by somebody else's cold check. Scores v0.1 are engineering judgments, not measurements, until the named test replaces the assumed basis.

## A. Feed and gate

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-01 | Battery, lamp or e-waste passes the gate | Hg spike; stack Hg exceedance; ash Hg load | GA-1, MT-1 | 10 | 6 | 4 | 240 | A: mixed MSW audit | Gate drop-off, town ban, feed assay, sorbent feedforward (3, 25, 31, 40) | Spike test: one battery in a test batch; Hg trap shows it |
| F-02 | PVC, PTFE, refrigerant or fluoropolymer enters the feed | HCl/HF/dioxin spike; corrosion | GA-2, MT-2, MT-3 | 9 | 6 | 4 | 216 | A: waste survey | Separate collection; ordinance; lime and quench margins (7, 25, 31) | Spike each polymer; measure HCl, HF, dioxin |
| F-03 | Wet yard waste above 45% moisture | Flame-out; CO; net output negative | MT-4, ME-6 | 7 | 7 | 5 | 245 | M: moisture sample | Waste-heat dryer; blend specification; reject wet load (1, 5, 12, 39) | Run at 55% moisture; record net kWh/t |
| F-04 | Shredder jam or oversize metal | Downtime; injury | MA-7 | 6 | 6 | 3 | 108 | O: jam log | Shear shredder; e-stop; pre-inspection (14, 34, 38) | Inject oversize piece; time to clear |
| F-05 | Feed LHV swings paper → plastic → wood | Flame-out; low output | MT-9, MT-5 | 6 | 6 | 4 | 144 | A: lab assay | Blend recipe; feedforward on O₂ and load; step test (2, 8, 23, 24) | Step-change feed; log response |

## B. Pyrolysis, gasification, combustion

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-06 | Tar condensation / cold zone | Blocked line; boiler dirty; outage | ME-1 | 7 | 6 | 4 | 168 | A: design review | Heat trace; tar trap; thermal oxidizer; window written (11, 12, 13, 32) | Cold start; find first tar deposit |
| F-07 | Air breakthrough / syngas explosion | Fatal injury | MA-9, ME-1 | 10 | 3 | 3 | 90 | A: HAZOP | LFL purge; interlocks; explosion venting; O₂ trim (14, 23, 38) | Fault-injection drill on purge sequence |
| F-08 | Bed agglomeration or slagging | Refractory damage; outage | MT-5, ME-2 | 7 | 5 | 4 | 140 | A: ash fusion | Flux blend; temperature control; bed inspection (7, 12, 17) | High-ash feed run; measure bed |
| F-09 | Incomplete burn / high CO | CO poisoning; CO exceedance | ME-2 | 10 | 4 | 5 | 200 | A: O₂/CO log | Secondary air; O₂ trim; burner management; CO interlock (11, 15, 24) | Upset drill: cut air; watch CO and trip |
| F-10 | Slow quench through 250–450°C | Dioxin exceedance | ME-3 | 9 | 5 | 6 | 270 | A: quench profile | Rapid quench < 200°C; no heat recovery in window; ACI (9, 14, 16, 17) | Quench-failure simulation; dioxin sample |
| F-11 | Bypass open at startup/shutdown | CO/dioxin pulse to stack | ME-8 | 8 | 5 | 4 | 160 | A: damper log | Start-up burner; minimise bypass; interlock and record (13, 20, 24) | Cold-start stack test |

## C. Steam, turbine, grid

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-12 | Boiler tube corrosion or leak | Steam loss; outage; repair | MT-6, ME-5, TM-1 | 8 | 6 | 5 | 240 | A: coupon test pending | Alloy/clad; keep gas out of dew-point window; corrosion allowance; coupons (13, 17, 19, 32) | 500 h coupon test in raw vs clean gas |
| F-13 | Wet steam / turbine blade erosion | Blade damage; efficiency loss | MA-4 | 7 | 5 | 5 | 175 | A: design review | Superheater; moisture separator; drains; inspection (11, 13, 18) | Inspect after 500 h |
| F-14 | Overspeed / grid trip | Mechanical damage; injury | MA-4, EN-3 | 10 | 3 | 2 | 60 | A: governor test | Overspeed trip; anti-islanding relay; black-start plan (14, 19, 24) | Trip test at full load |
| F-15 | Condenser or feedwater leak | Boiler corrosion; outage | MA-5 | 6 | 4 | 4 | 96 | A: conductivity | Leak detection; water treatment; trace dye (7, 24) | Dye test |

## D. Gas cleaning

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-16 | Sorbent feeder bridges or empties | Hg slip; stack exceedance | MA-6, ME-4 | 10 | 5 | 3 | 150 | A: feeder log | Redundant feeder; level/flow alarm; Hg CEMS feedback (14, 24, 28) | Run one feeder dry; watch Hg and alarm |
| F-17 | Lime feed fails | HF/HCl slip; corrosion | MA-6, ME-5 | 9 | 5 | 3 | 135 | A: dosing log | Redundant dosing; pH feedback; HCl/HF monitor (13, 24, 28) | Cut lime; trace HF response |
| F-18 | Baghouse bag leak | PM/dioxin/Hg-bearing dust bypass | MA-2 | 9 | 5 | 4 | 180 | A: leak detector | Bag-leak detector; alarm; isolation; spare bags (14, 24, 28) | Break one bag; detector must respond |
| F-19 | ESP field failure / electrode break | PM and acid mist slip | MA-1 | 7 | 4 | 3 | 84 | A: V/I log | Segmented fields; alarms; redundancy; spares (1, 14, 24) | Switch off a field; measure PM |
| F-20 | ESP corrosion by Cl/F | ESP failure; outage | MT-6, AR-7 | 7 | 5 | 5 | 175 | A: coupon pending | Corrosion alloy/FRP; condensate pH control; coatings (13, 17, 32) | 500 h coupon; wash test |
| F-21 | Wet ESP chemistry out of range | Corrosion; Hg re-emission; blowdown | ME-5, AR-9 | 8 | 4 | 4 | 128 | A: pH log | Automatic pH control; blowdown; neutralisation (24, 33) | Push pH low; measure corrosion and outlet |
| F-22 | Quench pump or power failure | Hot gas; dioxin; damage | MA-6, EN-3 | 9 | 4 | 3 | 108 | A: outage drill | Redundant pump + backup power; temperature interlock; emergency quench (11, 14, 19) | Kill pump; measure response time |
| F-23 | CEMS drift or failure | False compliance; hidden exceedance | MS-2, MA-8 | 10 | 4 | 6 | 240 | A: calibration record | Redundant CEMS; daily cal; sorbent traps; annual third-party (5, 9, 24) | Blind gas sample to operator |
| F-24 | Dioxin/PM/F sampling gap or wrong method | Hidden harm; no evidence | MS-3, MS-6 | 9 | 4 | 7 | 252 | A: test schedule | Accredited annual stack test; validated F method; data published (4, 10, 30) | Round-robin lab; verify method |
| F-25 | Duct or stack leakage | Untreated release | MA-3 | 9 | 3 | 5 | 135 | A: O₂ survey | Sealed duct; negative pressure; opacity monitor (22, 24) | Smoke/leak survey |

## E. Ash, char, sludge, wastewater

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-26 | Ash, sorbent and sludge mixed in one landfill | Hg/F/Pb leached over 1,000 years | AR-1, AR-4 | 10 | 5 | 6 | 300 | A: leach test pending | Three streams; stabilize; dedicated double-lined monofill; monitoring; bond (20, 22, 25, 40) | Leach at pH 4/7/10; accelerated ageing; closed-cell test |
| F-27 | Char/biochar spread without a product spec | Hg/F/metals into soil and food | AR-2, MT-7 | 10 | 4 | 5 | 200 | A: batch assay | Product specification + leach + certificate; reject batch goes to gasifier (6, 23, 34, 40) | Batch test; chain of custody |
| F-28 | Metal separation creates contaminated dust | Worker or product contamination | AR-3 | 8 | 4 | 5 | 160 | A: process audit | Do not build a metals line at 10 t/day unless costed; wet/enclosed/ventilated if done (7, 25, 36, 37) | Cost/benefit + exposure sampling |
| F-29 | Sorbent/ash dust exposure | Hg inhalation; chronic harm | AR-5 | 9 | 4 | 4 | 144 | A: air sampling | Closed handling; HEPA vacuum; PPE; monitoring (28, 38) | Personal air sample |
| F-30 | Char stockpile spontaneous combustion | Fire; PM; injury | AR-6 | 7 | 4 | 4 | 112 | A: pile temp log | Keep moist/compact; pile-size limit; temperature probe (11, 19, 32) | Monitor a pile for 72 h |
| F-31 | Scrubber sludge not stabilized | F redissolves; leach | AR-7 | 9 | 4 | 5 | 180 | A: leach test | Lime neutralise; dewater; CaF2 stability; dedicated cell (15, 35) | Leach at pH 4/7/10 |
| F-32 | Leachate system fails or is unmonitored | Groundwater contamination | AR-4, MG-4 | 10 | 3 | 7 | 210 | A: design review | Double liner; leak detection; wells; bond; annual report (5, 24, 30, 40) | Water balance; tracer test |
| F-33 | Wastewater route not closed | Water contamination | AR-9 | 9 | 3 | 4 | 108 | A: water balance | Closed loop; evaporation; treatment; permit monitor (21, 24) | Water balance audit |
| F-34 | Ash mass balance unknown | Hidden accumulation or illegal dump | MS-5 | 8 | 4 | 6 | 192 | A: weighbridge | Weigh every stream; monthly balance; publish (3, 4, 10) | Cold audit: kg in = kg out |
| F-35 | Ash cell fills before plant life | Overflow; new site needed | AR-10 | 7 | 4 | 5 | 140 | A: fill-rate calculation | Reduce ash; compact; capacity margin; plan second cell (16, 17, 26) | Annual fill-rate projection |
| F-36 | No closure bond | Cost left to descendants | AR-8, MG-4 | 9 | 4 | 5 | 180 | A: legal review | Escrow/bond; published; named owner (6, 30, 40) | Legal instrument review |

## F. People, money, environment

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-37 | Night shift skips gate or checklist | Contamination or sorbent slip | MN-1, MN-2 | 8 | 5 | 4 | 160 | A: audit | Interlock; camera; checklist; positive reporting (14, 32, 40) | Unannounced night audit |
| F-38 | Key operator leaves | Shutdown or wrong operation | MN-5, MN-4 | 7 | 5 | 4 | 140 | A: training matrix | Cross-train three; written procedures; drills (10, 18, 32) | Vacation test |
| F-39 | Maintenance deferred | Corrosion; failure; outage | MN-3, TM-8 | 8 | 5 | 4 | 160 | A: CMMS queue | Ring-fenced O&M reserve; schedule; critical spares (18, 24, 32) | Budget review; overdue queue |
| F-40 | Capex overrun or revenue shortfall | Corners cut; plant abandoned | MG-1, MG-2, MG-5 | 8 | 5 | 5 | 200 | A: estimate | Stage gates; fixed-price; contracts; contingency; stop rule (6, 9, 21) | Independent cost review |
| F-41 | Flood, freeze or utility outage | Quench failure; ash release | EN-1, EN-2, EN-3 | 8 | 4 | 3 | 96 | A: site data | Elevate; backup power; freeze protection; emergency plan (19, 21, 29) | Drill at −20°F and flood scenario |
| F-42 | Community opposition | Permit denial; project killed | MN-6, EN-10 | 7 | 4 | 4 | 112 | O: meeting notes | Open book; advisory group; publish data; site visit (36, 30, 40) | Public survey; Q&A record |
| F-43 | Regulatory change or reclassification | Retrofit cost | EN-8 | 7 | 4 | 6 | 168 | A: rule watch | Design below 10 t/day with margin; monitor dockets (19, 30) | Scenario review |
| F-44 | Feedstock contract shortfall | Undercapacity; economics fail | GA-5, GA-4 | 7 | 5 | 4 | 140 | A: letters of intent | Contract ≥ 8 t/day; backup biomass; flexible feed (1, 5, 38) | Quarterly supply audit |
| F-45 | Sensor drift (T, flow, load) | Wrong control; silent emissions | MS-4, TM-3 | 7 | 5 | 6 | 210 | A: calibration log | Automatic zero/span; redundant T; monthly cal; control arrows labelled with sign, delay, mechanism (5, 9, 24, 27) | Inject known offset; see if caught |

## G. AI and agentic workflow (2026 pass)

| # | Failure mode | Effect | Cause | S | O | D | RPN | Basis | Action (CE #) | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| F-46 | Agent-generated CFD/FEA setup is executable but physically wrong | Wrong design decision; bad permit basis | AI-1, AI-2, AI-4 | 8 | 5 | 5 | 200 | A: benchmark literature | Two-score gate (executability and physical fidelity); engineer reviews physics; deterministic solver does the computation (5, 16, 23, 30) | Blind reproduction of a known flame/boiler case against measured data |
| F-47 | Benchmark overfit: public agent scores do not transfer to this plant | Overconfidence; wrong choice | AI-3, AI-8 | 7 | 4 | 5 | 140 | A: vendor benchmarks | Plant-specific validation set; blind holdout; report confidence per case (1, 3, 16, 34) | Hidden plant test case; the score drop must be shown |
| F-48 | Literature-to-simulation extraction error | Wrong kinetics or boundary conditions | AI-11, AI-2 | 7 | 4 | 4 | 112 | A: extraction check | Human reads the cited paper; structured extraction with citations; compare to the paper's own figure (10, 23, 32, 34) | Reproduce the paper's reported figure within tolerance |
| F-49 | Silent model drift: same prompt gives a different answer after a vendor update | Wrong control; lost reproducibility | AI-5 | 6 | 5 | 7 | 210 | A: model-version change | Pin model version; record hashes; monthly regression suite; revalidate on change (5, 10, 17, 24) | Rerun reference suite monthly and after any version change |
| F-50 | Provenance loss: no record of prompt, version, config or tool trace | Cannot reproduce, audit or defend a permit | AI-6 | 8 | 4 | 6 | 192 | A: workflow audit | File-mediated communication; versioned configs and prompts; immutable log (10, 30, 40) | A stranger reconstructs a simulation from the files alone |
| F-51 | Instruction conflict in a multi-agent chain overrides a permit or safety rule | Unsafe or non-compliant design step | AI-7 | 8 | 4 | 5 | 160 | A: instruction-conflict literature | Permit and safety rules hard-coded and higher priority; role separation; conflict injection tests; human sign-off (23, 30, 32, 40) | Inject a conflicting instruction; the constraint must hold |
| F-52 | Agent simplifies the case: drops multiphysics or picks an easy geometry | Underestimates risk | AI-8, AI-4 | 7 | 4 | 5 | 140 | A: ChatCFD bias finding | Required physics checklist; mesh and parameter convergence; force a hard multiphysics case (7, 8, 27, 30) | Hard case with no hint; does the agent include all physics? |
| F-53 | Tool/MCP mis-selection or silent tool error | Wrong or stale result | AI-9 | 6 | 4 | 4 | 96 | A: tool test | Validate tool outputs; checksums; redundant calculation; unit tests (5, 14, 22, 34) | Corrupt a tool input; see whether detection occurs |
| F-54 | Operator overreliance or deskilling | Wrong answer accepted because an agent produced it | AI-10 | 7 | 5 | 5 | 175 | A: oversight literature | Independent test for every acceptance; rotate checks; train on failure cases; require a prediction before the result (5, 6, 10, 32) | Give the operator a subtly wrong agent result; is it caught? |
| F-55 | Token or runaway-loop blow-up | Budget overrun; delay | AI-12 | 5 | 5 | 4 | 100 | A: cost per case | Budget cap; step cap; stop rule; cached results marked or recomputed (6, 19, 39) | Run-cap test; cost per accepted result |
| F-56 | Automated mesh/setup passes no grid-independence check | Converged but grid-dependent answer | AI-4, AI-1 | 7 | 4 | 5 | 140 | A: mesh automation literature | Mesh quality metrics; grid-independence study; check against a known solution (5, 9, 14, 19, 27) | Refine mesh 2×; does the answer move? |
| F-57 | Optimisation overfits the simulator instead of the plant | Design is bad in reality | AI-3, AI-8 | 8 | 4 | 5 | 160 | A: optimisation literature | Constrain search to the validated domain; keep a holdout; bench/pilot validation before design freeze (1, 3, 16, 30) | Predicted vs bench result; if the gap is real, stop |

## The top of the table

**by RPN:** F-26 (300), F-10 (270), F-24 (252), F-03 (245), F-01, F-12, F-23 (240 each), F-02 (216), F-32, F-45 and F-49 (210 each), F-09, F-27, F-40 and F-46 (200 each), F-34 and F-50 (192 each), F-18, F-31 and F-36 (180 each), F-13, F-20 and F-54 (175 each), F-06 and F-43 (168 each).

**Severity bands.** S ≥ 9 — 20 rows fixed regardless of RPN: F-01, F-02, F-07, F-09, F-10, F-14, F-16, F-17, F-18, F-22, F-23, F-24, F-25, F-26, F-27, F-29, F-31, F-32, F-33, F-36. S = 7–8 — 31 rows require a dated control action: F-03, F-06, F-08, F-11, F-12, F-13, F-19, F-20, F-21, F-28, F-30, F-34, F-35, F-37, F-38, F-39, F-40, F-41, F-42, F-43, F-44, F-45, F-46, F-47, F-48, F-50, F-51, F-52, F-54, F-56, F-57. S ≤ 6 — 6 rows sit in the ordinary RPN queue. In total 51 of 57 rows are S ≥ 7, which is the honest state of a plant handling mercury and fluoride before any measurement exists. As the basis grades move from A to M, the S/O/D numbers must be re-scored.

## What the FMEA forced into the design

| FMEA rows | Design change | Contradiction it resolves | Test that closes it |
|---|---|---|---|
| F-01, F-02, F-17, F-23 | Gate control by source, not by bigger scrubber; community drop-off for batteries, lamps, e-waste; PVC/PTFE out | C2, C10, C17 | Feed assay before/after; spike tests |
| F-10, F-11, F-22 | 850°C / 2 s firebox, rapid quench < 200°C, no heat recovery in the 250–450°C window | C15 | Dioxin sample at quench outlet; cold-start test |
| F-16, F-17, F-18, F-19 | Redundant sorbent/lime feeders, bag-leak detector, segmented ESP, spare electrodes | C5, C6 | Fault injection on each feeder; bag break test |
| F-23, F-24, F-34, F-45 | Redundant CEMS + sorbent traps + accredited annual stack test + monthly closed mass balance | C4 | Blind sample to operator; independent stack test |
| F-26, F-27, F-31, F-32, F-36 | Three residue streams, dedicated stabilized monofill cell, product spec for char, bond | C8, C11, C12, C16 | Leach test at three pH; bond document; well monitoring |
| F-28 | No metals line at 10 t/day unless costed; magnet only if a buyer is near | C8, C16 | Cost/benefit and test of recovered product |
| F-37, F-38, F-39, F-40 | Ring-fenced O&M budget, cross-trained crew, stage gates and stop rule | C18, C19 | Budget review; vacation test; cost review |
| F-42 | Open book, advisory group, published stack and mass-balance data | — | Public Q&A record |
| F-46, F-47, F-49, F-50, F-54, F-57 | Agentic workflow contract: two-score gate (executability and physical fidelity), blind holdout, pinned model versions, file-mediated provenance, independent verification, no agent promotes its own fix | C21, C23, C24, C26, C27 | Reproduce a known case; hidden plant case; stranger audit; conflict injection |
| F-51, F-52, F-53, F-55, F-56 | Permit and safety rules hard-coded above user/peer agents; required physics checklist; tool assertion tests; budget and step caps; mesh grid-independence check | C22, C25, C28 | Inject a conflicting instruction; corrupt a tool input; refine mesh 2× and see if the answer moves |

## The rule this table teaches

**Every row has a cause, a basis and a test.** If a row cannot cite the Ishikawa tree, the cause has not been found. If the basis is A, the test is the work. If S ≥ 9, arithmetic does not get a vote; if S = 7–8, the control has a date.

**A failure mode without a cause is a worry. A failure mode with a cause, a score and a test is an engineering decision.**
