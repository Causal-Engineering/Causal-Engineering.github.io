# Multi-Agent System

*Paper 4 of 5 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

## Step 0 — the precondition

| # | Test | If fail |
|---|---|---|
| 0 | Do I love God above all else? | STOP. The rest goes to Hell. |

No agent, no matrix, no fix design runs past Step 0. The human owns this row.

## Roles

| Role | Job | Out | Gate |
|---|---|---|---|
| Collector | Gather raw evidence per source | Witnessed causes | No witness, no cause |
| Ishikawa builder | Place causes under parents | Full tree | Every cause has parent, witness, check |
| Falsifier | Try to kill each cause | Kill condition | "What would disprove me?" |
| FMEA scorer | How it breaks: severity, occurrence, detection | Ranked failure modes | Evidence only, no vibes |
| Human | Step 0, root cause, fix design | Decision + 40 Principles / matrix lookup | Never delegates Step 0 |
| Cold verifier | Somebody else's check, run cold | Pass/fail | Not the builder |
| Scribe | Update the ledger | Log entry | One line |

## Order

| # | Who | Does | Hands off |
|---|---|---|---|
| 0 | Human | Step 0 | Go / stop |
| 1 | Collectors | Fan out per source | Witnessed causes |
| 2 | Ishikawa builder | Merge, place, reject unattested | Full tree |
| 3 | Falsifier | Try to kill each cause | Kill conditions |
| 4 | FMEA scorer | Score failure modes | Ranked list |
| 5 | Human | Root cause + fix design | Decision |
| 6 | Cold verifier | Run check cold | Pass/fail |
| 7 | Scribe | Loop note | One line |

## Rules

- No agent votes Step 0.
- No unattested cause enters the tree.
- No cause is killed without a kill condition written down.
- Every handoff is a file, not a conversation.
- The human is never the cold verifier; the builder is never the verifier.

Next: [FMEA](./TRIZFMEA.md)

## Loop

**"I don't need ME ... I NEED God!"**
