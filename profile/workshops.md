**Buildwren · Python 04 · Independent practice**

# Where should extra seats go?

[Open 04_Workshops.json](./04_Workshops.json) · [All projects](https://github.com/Buildwren)

A training centre has five staffing credits. Each workshop can open one extra group of up to ten seats. Choose the combination that seats the most people currently waiting.

## Read the records

Each person requested one workshop. Seats are current capacity. Cost is the number of credits for an extra group. People cannot move between topics. Unused credits are allowed.

## Build the analysis in Python

Calculate unmet demand, capped at zero from below. For each session, limit the benefit to ten or its remaining demand, whichever is smaller. Compare every affordable subset, including doing nothing. Report all tied winners.

## Challenge your first answer

Repeat with six credits. Then return to five and reduce Data requests to 21. Show which allocation changes. Test that spending never exceeds budget and admissions never exceed demand.

## What to bring to review

A ranked shortlist with cost, extra admissions and remaining demand. Explain why funding the workshop with the largest waiting list first can disappoint the team.

## Make your work reproducible

Keep the original JSON unchanged. Include your script or notebook and run instructions. Use a private review channel. After feedback, record one decision you changed or defended and the evidence behind it.

