# FMEA — Full Treatment

*Paper 5 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

## What it is

FMEA = how things break down for you. Every failure mode ties to a cause in the
[full Ishikawa](./TRIZIshikawaIntelligenceGathering.md), scored on evidence, not vibes.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Pick the variant | Personal dFMEA + pFMEA in one table | dFMEA, pFMEA, uFMEA split; FMECA with criticality; or system FMEA | Variant written at the top of the file |
| 2. Define functions | List what must work | Function analysis / boundary diagram; CTQ list; requirements traceability | Every function has a failure definition |
| 3. Enumerate failure modes | Pull from Ishikawa tree + memory | Deductive: FTA (IEC 61025); HAZOP guidewords (IEC 61882) for life processes; STPA for interactions; historical incident log; 5 Whys | Mode → effect → cause on one line |
| 4. Score | Own anchors, one pass | Calibrated anchors; sample of 10 scored by a second person (MSA-style agreement); test-retest next week | Score is repeatable by another hand |
| 5. Rank | RPN = S × O × D | Also AIAG-VDA Action Priority (S/O/D lookup); FMECA criticality; risk matrix + acceptability criteria (CQE V) | High-S items flagged regardless of RPN |
| 6. Act & verify | Fix the top 3 | Fix design through the four gates; poka-yoke; control plan; re-score; cold verifier; periodic re-review | RPN drops; problem stays gone; ledger updated |

## Where the material comes from

| Source | What to take |
|---|---|
| AIAG & VDA FMEA Handbook (2019) | Structure, 7-step approach, Action Priority |
| MIL-STD-1629A / IEC 60812 | FMECA, criticality, FMEA procedure |
| ASQ CQE BoK III.E.4 | FMEA/FMECA/FTA/hazard analysis definitions |
| ASQ CQE BoK V | Risk assessment, risk matrices, corrective/preventive action |
| FTA / HAZOP / STPA | Failure modes the fishbone misses |
| Ishikawa tree | Cause column |
| Own incident + failure logs | Occurrence and detection evidence |
| Cold verifier | Detection ground truth |

## The table

| # | Failure mode | Effect | Cause | S | O | D | RPN | Evidence | Action | Test |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | *how it breaks* | *what happens* | *Ishikawa cause* | 1–10 | 1–10 | 1–10 | S×O×D | *witness* | *fix* | *cold check* |
| … | same shape | | | | | | | | | |

## Scoring scales

| Score | Severity (S) | Occurrence (O) | Detection (D) |
|---|---|---|---|
| 10 | Catastrophic — stops life/work | Happens every time | Nobody can see it |
| 7 | Serious — days lost | Happens often | Only I notice, late |
| 4 | Moderate — a block lost | Happens sometimes | Caught in review |
| 1 | Minor — a minute lost | Rare | Caught immediately, cold |

D = 10 means blind; D = 1 means somebody else's cold check catches it.

## Rules

1. Every failure mode cites a cause already in the Ishikawa tree.
2. Evidence only in the Evidence column. No evidence, no score.
3. Rank by RPN, but anything with S ≥ 7 is fixed regardless of RPN.
4. Re-score after the fix. A fix that does not lower RPN is a bandaid.
5. The fix must pass the four gates: reproducible, repeatable, inexpensive, durable.
6. The verifier is not the builder. The human does not verify alone.

## Action gate

| Gate | Question | Passes only if |
|---|---|---|
| Reproducible | Can a stranger get my result? | Inputs, steps, code written down |
| Repeatable | Does it hold next month? | Holds on second person, other hands |
| Inexpensive | What does it cost to keep? | Less than the problem did |
| Durable | Does it survive my absence? | Nobody has to be me |

## Loop

Did the success make me think I am God? **"I don't need ME ... I NEED God!"**
