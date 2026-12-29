# 40 Principles of Causal Engineering

*Elemental moves for compare/contrast, experimental design, teasing/twisting/torturing, accelerated breaking, systems engineering, digraphs, Ishikawa fishbones, and seeing waste.*

Related: [TRIZ 40 Principles](../1.Projects/TRIZ40Principles.md) · [Full Ishikawa — Intelligence Gathering](../1.Projects/TRIZIshikawaIntelligenceGathering.md) · [Causal Engineering Data Framework](../1.Projects/CausalEngineeringTheoryBackgrounder.md) · [Worked example: The 2,500-Person Power Plant](../1.Projects/TownWasteToSteam.md) · [40 Principles Applied](../1.Projects/TownWasteToSteam40Principles.md)

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. A clever method in the hands of a proud man just makes a better coincidence. |

## How to read this

Each principle is a name, one law, three examples, and a test. The test is done-when: if you cannot point to the evidence, you have not done the principle. Five principles per family, eight families, forty total — the irreducible moves, not a curriculum.

| Family | Principles |
|---|---|
| Compare / Contrast | 1–5 |
| Experimental Design / Efficient Trial-and-Error | 6–10 |
| Teasing / Twisting / Torturing | 11–15 |
| Accelerated Breaking — TAAF & HALT/HASS | 16–20 |
| Systems Engineering | 21–25 |
| Digraphs | 26–30 |
| Ishikawa Fishbones | 31–35 |
| LEAN / 5S / Seeing Waste | 36–40 |

## Compare / Contrast

### 1. The counterfactual is the reference

Nothing has a size until it is compared with the world where nothing changed.

- The cover-crop strip sits beside an identical bare strip in the same field, same date; alone, the strip measures soil, not the crop.
- A prompt change is measured on a held-out eval set whose score was recorded before the change.
- The drill with the weighted vest against the same drill without it, same rest, same week.

**Test.** You can write the untreated sentence — "without X, Y would have been …" — with a unit, a date and a name.

### 2. Change one thing at a time — or design the bundle

Change three things at once and you tested a bundle, not a cause; if you must bundle, design the bundle on purpose.

- System prompt and temperature both change, and the win cannot be attributed to either.
- Three amendments in one bed, a bumper crop, no knowledge of which one paid.
- Swap a plug and a coil, get a smooth idle, learn nothing.

**Test.** The diff between runs is one line, or the bundle is a designed factorial (#8) whose every corner gets a run.

### 3. Compare like with like — and count the missing

A comparison is only as good as the matching of its units, and the sample that reached you is not the population.

- Same clone, same planting date, same row for two strips; otherwise you compare weather, not treatment.
- Treatment run at 9 a.m. peak against a control at 2 a.m. is a clock comparison, not a feature comparison.
- The 40 seedlings still standing are not the 100 you sowed; the 60 dead are the finding.

**Test.** You can name the matched variable, the nuisance held fixed, and everybody who left the sample.

### 4. Effect size in units, against the noise floor

Say how much, in what units, against what wobble — and re-measure the extreme before you act on it.

- "+12 ms" when run-to-run noise is ±20 ms is nothing; 0.4 pH units against 0.1 pH lab repeatability is real.
- The worst day of the week usually comes back halfway next week: regression to the mean, not a new policy.
- "Significant at p = .03, a 1.1% lift, and it helps one farm only" — the average hides the subgroup, and the size is the decision.

**Test.** The claim carries a number, its units, a measured noise floor, and who the effect is actually for.

### 5. The reading is a system

Every measurement is itself a causal process: an instrument with error, a proxy with a gap, and somebody watching it.

- A $30 soil probe reads differently wet and dry; its bias is part of the result.
- Asking a man how long his break is changes the break.
- The dashboard counts "resolved tickets" and people close tickets instead of resolving problems.

**Test.** You have calibrated or cross-checked the instrument, named the proxy, and know who changes because they are measured.

## Experimental Design / Efficient Trial-and-Error

### 6. Write the decision and the falsifier first

No test without a decision it can change and a result that would kill it.

- "Is the slow load the DB or the CDN?" points to different owners; if both answers point to the same owner, do not run the test.
- Written before data: "fixed if p50 reply is under 400 ms on the held-out set."
- Kill criterion on the card: "under a 10% effect we drop the feature, whatever the p-value says."

**Test.** The decision, the threshold and the killing result are written and dated before the first observation.

### 7. Push the extremes first

The middle of a range is where every effect looks like nothing; probe the corners to find the signal.

- Dose at 0x and 10x, temperature at 40°F and 90°F — not a month at 68°F.
- Turn the limiter fully off and fully on before you tune a threshold.
- A catalyst that does nothing at 5% and 20% will not appear at 12%.

**Test.** Your first probes sit at the ends of the range, and you can show the output at both ends.

### 8. Plan for interactions — use a factorial

Main effects lie when factors interact; vary them together on purpose.

- Two factors, two levels each is four runs; one-at-a-time may never see that the fix works only hot.
- Fertilizer pays only with water; each alone looks like zero.
- Speed and accuracy both improve only after a new mechanism, not a better balance of the same run.

**Test.** With two or more factors you either ran the corners together (a 2^k design) or wrote down why you assume no interaction.

### 9. The design buys the error bar

Randomize to remove your thumb, replicate at the level of the effect, block what you know varies.

- Flip a coin to choose which half of the beds gets the compost — the sunny row does not get the prize for free.
- Three whole runs, not one run with three samples from the same batch.
- Block by machine, by weekday, by hydrometer when you cannot randomize everything.

**Test.** The assignment rule is written, n > 1 exists at the level you claim the effect, and known nuisances are blocked.

### 10. The record is the experiment

A trial not logged did not happen; the failures are the evidence, and an unexplained win is a hypothesis.

- Forty dead prompts in a ledger are how you know the one that worked was not luck.
- "It suddenly got fast" goes in reverse: find the mechanism before you celebrate.
- Date, hypothesis, change, result, cost — the cost line is what makes you ruthless.

**Test.** A stranger could re-run your last ten trials from the record, failures included.

## Teasing / Twisting / Torturing

*Three pressures in order of force: teasing asks which knob matters, twisting runs the knob past its design and inverts the assumption, torturing loads the system until it confesses.*

### 11. Tease: small perturbation, big information

Poke it a little and see what moves; the size of the response names the knob.

- One config dial one notch, output doubles — that dial is the mechanism.
- Tap the joint; the rattle tells you where the play is.
- Nudge watering by 10%; if yield swings, water is the control.

**Test.** One small, reversible poke told you which knob matters most and which knobs are dead.

### 12. Twist: run it off nominal and reverse the assumption

Push the operating point past its range, invert the question, swap the roles, and see what the system was hiding.

- The limiter at -20°F and 120°F, not at 68°F.
- Not "how do we get more yield?" but "what guarantees failure?"; not "what does the server do?" but "what if the client waited?"
- Reverse the arrow: the reviews may cause the sales, or the sales may cause the reviews.

**Test.** You ran the factor at zero, max and inverted, and wrote down what happened at each.

### 13. Torture: load to the first break

Load it until something gives first; the weakest link is the finding, and the load at which it gives is data.

- Pull the printed bracket until it cracks; the crack at the bolt hole names the weak point.
- Feed the agent 100x the documents; the first thing that blows is the context budget, not the model.
- Add 10 lb until form breaks; the last good rep is your true max.

**Test.** You know which part broke first, at what load, and you did not stop at the spec.

### 14. Inject the fault on purpose

Break one part or starve one input deliberately and watch what the system tells its users and its maintainers.

- Pull the network for 30 seconds mid-job and look at what the user sees.
- Cut one irrigation zone; what wilts first is your monitoring gap.
- Delete a config line at random and see whether anything pages.

**Test.** You broke one component on purpose and recorded the symptom before you fixed it.

### 15. Chase the surprise

Where the system disobeys your model, that anomaly is the highest-value datum you own.

- The test ran faster because the cache answered stale requests.
- One corner of the field yields 2x; dig there before you replicate anything.
- "It only fails on Tuesdays" is a clue with a name — the cron, the delivery, the backup.

**Test.** Every surprise since the last review has a named mechanism or an open ticket with a date.

## Accelerated Breaking — TAAF & HALT/HASS

### 16. Test to find, not to confirm

A test you cannot fail is a demonstration; the purpose of test is to discover the failure mode before the field does.

- HALT takes the unit past its envelope, not to its spec, to see where it breaks.
- A smoke test that can only pass is a demo; put a fault in the pipeline before you trust it.
- "It runs on my laptop at 9:25" proves 9:25 and the laptop.

**Test.** Every test you run has a written failure condition; none of them is a demonstration.

### 17. Accelerate the clock

Raise the stress that actually degrades the thing and learn the stress-to-life law, not one pass/fail.

- 30°C/min thermal cycling packs years of daily swings into a week.
- Run the job 1,000 times back to back instead of once a day for three years.
- Load double the rated cycles and fit the decay; a single point is not a law.

**Test.** The stress levels and the life expected at each are written as a curve, not as "passed".

### 18. TAAF: the loop closes only when the fix survives a harder test

Find the first failure, analyze to the mechanism, fix the cause, re-test harder — a patch that is not re-tested at the condition that exposed it is a guess.

- Loose connector found under thermal cycling → strain relief → passes a harder profile with no rattle.
- A rolled-back patch is not a root cause; the loop is closed when the harsher run is clean.
- "Fixed" at nominal and never re-run at the failure condition is an open loop with good PR.

**Test.** A harsher test than the one that failed now passes and the mechanism of the fix is written.

### 19. Test to failure, then set the margin

The limit is measured data; the margin is a decision written below it with a number and a reason.

- Breaking load 400 lb, spec 160 lb (2.5x), written down.
- The bed crashes at 200 lb N/acre; the annual cycle stays under it on purpose.
- A margin you cannot justify is superstition; one you can is a design.

**Test.** The pair exists — measured limit, chosen margin in the same units, and the reason for the gap.

### 20. Classify the failure by life stage

Infant mortality, random failure and wear-out have different causes and different countermeasures; match the stress screen to the stage.

- Two percent of new drives die in hour one → burn-in / HASS every unit.
- Random failures in useful life → redundancy and monitoring, not screening.
- Bearing, belt, gasket, battery → replace before wear-out, on a clock, not after the failure.

**Test.** The failure you just found is classified by life stage and the countermeasure matches that class.

## Systems Engineering

### 21. The boundary is the first decision

The system is its boundary plus its environment; name what crosses the line and what you are deliberately ignoring.

- "The irrigation controller" ends at the pump, the sensor and the power — weather, rodents and the neighbour's well are inputs outside the fence.
- The agent harness stops at the model API; network latency is an input, not a bug in your code.
- A house's thermal boundary is the envelope; heat, moisture, air and pests cross it.

**Test.** One diagram shows the line, everything crossing it, and what is outside on purpose.

### 22. Behavior lives in the interfaces

Components pass on the bench and the system still fails at the seam; behavior is in the interactions and the emergence, not the parts.

- Both services pass their unit tests; the 500s live in the contract between them.
- Every valve part works; the leak is in the thread.
- The best machinist on the best mill still underperforms if the handoff between them is clumsy.

**Test.** Every seam has a test of its own with an owner, not only the parts.

### 23. A requirement is a testable need, traced both ways

A requirement is a statement of need with an acceptance test, written before the solution; trace it down to a test and back to a need.

- "Fast" becomes "a 1 MB note opens under 400 ms on the reference laptop in the lab."
- "A better field" becomes "pH 6.4 ± 0.2, twelve sample points, by May 15."
- Every requirement in the spec carries a test ID; every test points to the requirement it buys.

**Test.** Each requirement traces to a test and each test traces back to a need; no orphans either way.

### 24. Close the loop

Measure the output, compare it to the target, and let a named corrector act on the error; an open loop drifts however good the plan.

- The gauge reads 30% dry and the valve opens; without the gauge it is a timer, not irrigation.
- A deploy without a canary and a rollback condition is open-loop.
- A weekly plan with no Friday check is a prediction, not a control system.

**Test.** The output is measured, the error is compared, and a named corrector acts — or you have said out loud that it is open-loop.

### 25. Simplify first — eliminate, prevent, control, mitigate, warn

The failure mode you designed out is the cheapest one; prefer the higher control, in order.

- Eliminate the need for the credential; prevent wrong polarity with a keyed plug; alarm on the leak; keep spares; label it last.
- Delete the subsystem before you add a monitor for it: fewer parts, fewer failures.
- The simplest design that meets the requirement is the most reliable one that can.

**Test.** You can name which level of the hierarchy you chose and why the level above was rejected.

## Digraphs

### 26. Draw the graph

Nodes are events or variables, arrows are "causes", and direction is a claim; a correlation with no arrow is a fact waiting for a mechanism.

- Nodes "rain", "soil moisture", "fungus"; draw the arrows before the data, then collect what the arrows need.
- A correlation matrix has no arrows; a causal diagram has an arrow for every "because".
- Two people draw the same failure differently: the disagreement is the experiment list.

**Test.** The graph fits on a page and every arrow is a claim someone will defend.

### 27. Label every arrow

Every arrow gets a sign, a delay and a mechanism; cause precedes effect, and an unlabeled arrow is half a claim.

- "+" direct, "−" inverse, "d +3 weeks"; if "pyrite → acid" is known to take two years, a one-month test concludes "no effect" for the wrong reason.
- If the effect starts before the supposed cause, the arrow points the other way.
- The mechanism line is the sentence that says *how* A moves B; with no such sentence, the arrow is a hope.

**Test.** Every arrow carries a sign and any lag is in units; every arrow has a mechanism sentence or a "mechanism unknown" tag.

### 28. Know the three roles

For every variable you adjust for, know whether it is a confounder, a mediator or a collider — adjustment can create the effect as easily as remove it.

- Confounder: hot weather makes both ice cream and drowning; condition on it or design around it.
- Mediator: the training changes the stance and the stance changes the punch — conditioning on stance erases the effect you want to measure.
- Collider: two causes of the same effect; conditioning on the effect (hospital patients, the 99th percentile) invents a relationship between the causes.

**Test.** Each adjusted variable is named as one of the three, with the reason it is safe to condition on.

### 29. Loops: find the gain and the delay

Cycles are feedback loops; find the dominant loop, its gain and its delay.

- A viral loop with gain > 1 grows until something saturates; gain < 1 dies.
- The shower turns hot three seconds after the handle; correcting before the delay is how you scald yourself.
- The problem keeps coming back because the loop has no exit; name what closes it.

**Test.** You named the dominant loop, its gain (even as a sign), its delay in units, and the exit you can change.

### 30. No causes in, no causes out

The graph is your assumptions, drawn; test the arrows you can, name the ones you can't, and never call an assumed arrow observed.

- Each arrow is marked measured, assumed or argued, with an owner and a date.
- A regression finds association; the graph is the causal claim, and the design must honor it.
- "Assumed: the batch effect is negligible" is on the list, with what would change your mind.

**Test.** Every arrow is labeled measured / assumed / argued, and every assumption carries a falsifier and a date.

## Ishikawa Fishbones

### 31. Go wide before deep — 6M, and add a bone

The bones force the search across man, machine, method, material, measurement, mother nature; if a cause fits no bone, add a bone.

- Fill all six before you fall in love with one.
- The actual cause is the neighbour's shed light schedule; add the bone, don't force it under Machine.
- The 5 Whys dive only after the fishbone has covered the ground; deep first is a rabbit hole.

**Test.** All six bones carry at least one sourced entry, and every added bone has a date.

### 32. Go and look — genchi genbutsu

A bone without evidence from the point of occurrence is a guess; go to the actual thing and see it.

- The probe says pH 6; dig, look at the compaction, look at the roots, with your own saucer and caliper.
- The ticket says "slow mornings"; sit at the operator's screen at 08:00 and watch the spinner.
- "Shipping is slow" is settled on the loading dock at the shift change, not at the conference table.

**Test.** For every cause you keep, you can name what you saw, where, and when.

### 33. Why until a cause you can change

Keep asking why until you reach something you can change; a cause you cannot act on is a description.

- "Server slow" → cache misses → key includes a timestamp → nobody owns the cache. Fix: the key.
- "Garden flooded" → gutter clogged → no rule after storms → nobody checks. Fix: the rule and a date.
- Stop when the next why would be a law of nature or an act of God.

**Test.** The chain ends at a change you can make, and you can name the next why that would be out of reach.

### 34. Every candidate gets a status and a falsifier

Candidate, contributing, root, ruled out — each bone carries a status, an evidence date and a test; a ruled-out cause stays on the wall with the reason.

- Clean water vs dirty water, same tray: the test turns the candidate on and off.
- The failure started the same week as the new hire; coincidence is not a cause — test both.
- A root cause is the one that, removed, takes the problem with it; if removing it doesn't, it wasn't root.

**Test.** Every candidate on the fishbone has an evidence date and a test, or the reason it was ruled out.

### 35. The fishbone is a hypothesis tree

A fishbone shows categories; a digraph shows the arrows between them; the moment the diagram leaves the wall it becomes a hypothesis tree with a test on every leaf.

- Redraw the bones as parent/child arrows; the shared cause two departments missed shows up as one node with two arrows.
- Each leaf becomes a test with a date or a falsifier; a leaf with neither is deleted.
- A loop between the bones (bad soil → bad crop → fodder → manure → bad soil) appears only in the graph.

**Test.** The wall diagram has been converted to arrows/loops and every leaf carries a test or is deleted.

## LEAN / 5S / Seeing Waste

### 36. Value is defined by the receiver

Every step that does not change the thing toward what the receiver wants is waste, however busy it looks.

- The customer values a working pump; the report is waste unless it changes the pump.
- The student values knowing it, the parent values safety, the operator values 30 seconds saved — different receivers, different values.
- A log line nobody reads is overproduction of a trend.

**Test.** Every step names the receiver and what changes for them at that step.

### 37. See the seven wastes — and the eighth

Overproduction, waiting, transport, overprocessing, inventory, motion, defects; the eighth is talent nobody asked.

- Overproduction: 40 unreadable comments nobody asked for; shipping half the bins empty.
- Waiting: the whole team waits on the one shared dataset.
- Motion and transport: walking to the other shed for the tool, again; unused talent: the operator who saw the fix was never asked.

**Test.** Every waste you name has a location, an owner and a counterexample.

### 38. 5S the place of work

Sort, set in order, shine, standardize, sustain: the setup is the first control, and a place for everything makes the abnormal visible.

- Sort: the bench holds the four tools the job needs; the rest is labeled in the drawer.
- Set in order: an outline on the pegboard for each tool; one gap is visible in a glance.
- Shine and sustain: the end-of-shift clean is on the card, and Monday's audit is the same card.

**Test.** A stranger can find the tool and tell in five seconds what is out of place.

### 39. The constraint sets the rate

The bottleneck sets the throughput; cap WIP, pull to the constraint, and never optimize a non-bottleneck.

- The mill grinds 40 bu/hr; a faster conveyor (80 bu/hr) changes nothing about the output.
- Twelve open projects is inventory; WIP hides which one is moving.
- The queue in front of the bottleneck is the only queue that matters; pull, don't push.

**Test.** You named the bottleneck with a number and showed your change moved that number.

### 40. The fix ends in a standard or it isn't done

Make normal visible against the standard, stop at the defect, fix it at the source, and mistake-proof it so it cannot repeat.

- A photo of the correct assembly at the station makes a wrong cable visible at arm's length.
- Stop at the defect, fix at the source, then make the wrong assembly physically impossible: a keyed connector that only fits one way.
- Write the new standard after the fix; with no baseline, "improvement" is a feeling.

**Test.** The standard exists, the abnormal is visible in ten seconds, and the fix cannot be assembled wrong.

## Revision ledger — five passes

| Pass | What changed |
|---|---|
| 1 | Forty Principles: inital commit, five principles per family, no shared test, no two principles telling the same story. |
