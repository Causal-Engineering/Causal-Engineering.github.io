# TRIZ Contradiction Matrix

*Paper 2 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

## The shape

Rows = what you want to improve. Columns = what gets worse when you push it.
Cell = principle numbers that resolved it in your own record.

## Roadmap — alternatives

| Stage | Route A — thin / fast | Route B — thorough | Gate |
|---|---|---|---|
| 1. Learn the classical matrix | 39×39 engineering parameters, read a few cells | Mann's 48×48 matrix; study how parameters were derived; TRIZ contradiction theory | Can explain why a cell is a seeded analogy, not a law |
| 2. Choose your parameters | 8 personal parameters from memory | Bottom-up: code 50 trade-off incidents, then cluster into parameters; map to CQE risk/CTQ vocabulary | 8–12 parameters, defined |
| 3. Fill cells | Use own incident log only | Combine: incident records → 40 Principles lookup; DOE/taguchi (CQE VI) on controllable trade-offs; QFD to translate needs into characteristics; FMEA-derived trade-offs | Every filled cell cites an incident |
| 4. Handle blanks | Mark as research task | Run a small experiment (paired test, block design) or collect prospective data; log method | No cell filled from theory alone |
| 5. Validate | Re-read against one past failure | Held-out incident predicts the principle actually used; cold reviewer checks the cell; inter-rater agreement on a sample | Prediction matches or cell is corrected |
| 6. Maintain | Quarterly skim | Re-score after fixes; prune cells that failed twice | Matrix stays small and cited |

## Where the material comes from

| Source | What to take |
|---|---|
| Classical TRIZ matrix + Mann 48×48 | Parameter vocabulary, seed cell entries |
| ASQ CQE BoK V (risk assessment) | Risk matrices, acceptability criteria, RPN logic |
| ASQ CQE BoK VI (DOE, hypothesis testing) | How to test a cell cheaply and cleanly |
| QFD / CTQ work (CQE III) | Parameter list from real needs |
| AIAG-VDA FMEA handbook | Trade-off pairs already named by failure modes |
| Own incident + failure logs | The only cell evidence that counts |
| 40 Principles paper | Where cell numbers point |

## The matrix

| Improve ↓ / Worsens → | Time | Money | Sleep |
|---|---|---|---|
| Time | — | | |
| Money | | — | |
| Sleep | | | — |

## Loop

**"I don't need ME ... I NEED God!"**
