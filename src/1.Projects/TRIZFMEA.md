# FMEA — Full Treatment

*Paper 5 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

## What it is

FMEA = how things break down for you. Every failure mode ties to a cause in the
[full Ishikawa](./TRIZIshikawaIntelligenceGathering.md), scored on evidence, not vibes.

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
