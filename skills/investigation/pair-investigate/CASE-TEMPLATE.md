# Case file template

Copy the block below. Keep it brief: one line per entry, with a second line only for an objection or a correction. Delete the example rows.

```markdown
# Case: <name>

## Current question

Q3 — Execution, host A: what did they run?

## Timeline

Observed events the analyst has accepted. No motives, no actor names.

| ID | Time (UTC) | Source time, if different | Event | Anchor |
| --- | --- | --- | --- | --- |
| T1 | 2026-01-10 03:12:44 | 04:12:44 +01:00 | Account X logged in to host A from 203.0.113[.]4 | [Observed] (auth log, host A / line 4182 / exported) |

## Case log

What was looked at, the reading, and the analyst's decision: ACCEPTED, REJECTED, or PARKED.

- Q1 | auth log, host A, overnight | the 03:12 login was the attacker [Inferred from T1] | ACCEPTED
  - objection: owner's travel not ruled out
- Q2 | cron, host A | the hourly root job is persistence [Assumed] | REJECTED
  - correction 2026-01-11: analyst changed this from ACCEPTED; the job belongs to the backup agent

## Parking lot

- Host B: clock is about 90 seconds ahead of host A
```
