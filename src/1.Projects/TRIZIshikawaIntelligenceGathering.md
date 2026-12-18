# Full Ishikawa — Intelligence Gathering

*Paper 3 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

## Goal

A full Ishikawa of the problem for your own situation. Every cause has a parent,
a witness, a check. No witness, no cause.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Define the problem | One-line problem + 5W2H | Pareto from the failure log to pick the problem; CTQ from QFD; problem statement signed and dated | Scope is one problem, measurable |
| 2. Pick the branch set | Classic 6M: Method, Machine, Man, Material, Measurement, Environment | 8P service branches or 4P; personal 6M + time/schedule branch; fault-tree style top-down (FTA, CQE III.E.4) | Branches fixed before facts arrive |
| 3. Gather evidence | Retrospective pull from journal + failure log | Prospective logging, structured observation, critical-incident interviews, device telemetry, process walk (genchi genbutsu), document review; check sheets | Each cause has a source and a grade |
| 4. Build the tree | Sticky-note affinity pass | KJ method, tree diagram, interrelationship diagram, 5 Whys per branch, current-reality tree | Parent, witness, check for every cause |
| 5. Verify the measure | Trust the log | MSA: repeat counting, check definition of the measure, sampling plan; run chart/control chart baseline (CQE IV) | Measurement itself is repeatable |
| 6. Close the gate | Mark unknowns | Rank causes by evidence; mark guess as research task; cut unattested causes; hand the tree to the multi-agent paper | Every leaf passes or is marked |

## Where the material comes from

| Source | What to take |
|---|---|
| ASQ CQE BoK | Corrective action, RCA, 5 Whys, check sheets, Pareto, sampling, MSA, control charts |
| Journal / failure log | Dates, mood, attempts, what happened |
| Receipts / bank / inventory | Material and money branch |
| Calendar / time blocks | Environment and method branch |
| Health / training logs | Man branch: sleep, diet, injury |
| Messages / email / GitHub issues | Promises, handoffs, what others did |
| Sensors / telemetry / device data | Machine branch raw evidence |
| ASRS / NASA / medical incident reports | Reference branch vocabulary, what to look for |

## Branches

| Branch | Gather | Witness needed | Check |
|---|---|---|---|
| Method | How the fix was done, step by step | Log, code, notes | Someone repeats it cold |
| Machine | Tools, systems, devices, software | Config, trace, output | Read it back without me |
| Man | Me, other people, habits, sleep | Journal, messages, record | A second person confirms |
| Material | Money, food, inputs, parts | Receipts, inventory | Counted by another hand |
| Measurement | What I count, how I score | Raw data, formula | Recompute independently |
| Environment | Place, house, weather, schedule | Dates, temps, timestamps | Outside source confirms |

## Completion test

Every cause has a parent, a witness, a check. Any cause that is a guess is cut or marked
as a research task.

Next: [Multi-Agent System](./TRIZMultiAgentSystem.md) → [FMEA](./TRIZFMEA.md)

## Loop

**"I don't need ME ... I NEED God!"**
