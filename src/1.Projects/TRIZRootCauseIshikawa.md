# TRIZ Multi-Agent Root Cause — Full Ishikawa + FMEA

*Paper 3 of 3 — sparse on purpose. Index: [TRIZ Implementation Strategy](./TRIZ%20Strategy.md)*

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

Human Step 0 → Collectors fan out → Ishikawa builder merges and rejects unattested
causes → Falsifier kills → FMEA pass → human Step 2/3 → cold verifier → Step 5 loop note.

## Output

A full Ishikawa where every cause has a parent, a witness, a check; an FMEA ranking how
things break down for you; one human root cause with a kill condition.

## Loop

**"I don't need ME ... I NEED God!"**
