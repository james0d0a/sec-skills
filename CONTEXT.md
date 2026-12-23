# Security Skills

The language used across the skills in this repo for how security work gets done, and who does it.

## Language

### Who drives the work

**Agent loop**:
A way of working where the agent picks each next step and reaches the conclusion, and the analyst reviews the result. `/investigate` is one.
_Avoid_: Autonomous mode

**Pair loop**:
A way of working where the analyst picks each question and decides each conclusion, and the agent does the bulk work and challenges the analyst's reading. `/pair-investigate` is one.
_Avoid_: Human in the loop, HITL (also covers a human who only approves actions, as in `/pentest-run`)

### Inside the pair loop

**Flag**:
The agent's fixed-phrase signal ("Mongo is appalled!") that the data in front of the analyst holds something worth finding, without saying what or where. The absence of a flag is not a clearance.
_Avoid_: Alert, hint, warning

**Reading**:
What someone concludes from the data in front of them. The analyst accepts, rejects or parks each one; it is an inference, so it is never a timeline event.
_Avoid_: Finding (a written-up weakness, as in `/findings`), verdict (the conclusion of the whole investigation)

**Case log**:
The brief running record of what was looked at and what the analyst decided. It is working notes, separate from both the analyst's own notes and the final report.
_Avoid_: Case notes, journal
