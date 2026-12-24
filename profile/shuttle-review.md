**BUILDWREN  /  PYTHON PILOT 01**  ·  Student brief  ·  Applications closed

# Which shuttle route needs a timetable review?

A campus transport team has time to review **one route** before Monday. The dispatcher is worried about the number of missed pickups. The student council cares about the chance that a scheduled pickup never arrives. Can you give both groups a recommendation they can check?

## Your data

[Open the CSV dataset](./Buildwren_Shuttle.csv) and select **Download raw file** to save it.

These fictional records cover the same week. Each row represents a different set of scheduled pickups. Missed pickups are included in the scheduled total.

| Route | Shift | Scheduled | Missed |
|:---|:---|---:|---:|
| A | Morning | 800 | 12 |
| A | Afternoon | 200 | 8 |
| B | Morning | 40 | 5 |
| B | Afternoon | 60 | 3 |

## What to do in Python

1. **Check the records.** Flag duplicate route and shift pairs, negative counts, and missed counts above the scheduled total. Show how you handle a route with zero scheduled pickups.
2. **Compare the routes.** Sum the counts for each route, then divide missed by scheduled. Explain why averaging the two shift percentages could mislead the team.
3. **Choose one route.** Write a short note to the dispatcher. Include both counts and rates, name the goal behind your choice and explain what the other group might prefer.
4. **Test your decision.** Dispatch reports that three of Route B’s morning pickups ran on time but were logged as missed. Keep the original data, change only the missed count in a copy and rerun the comparison. What changes?

## What to bring to review

- A Python script or notebook with the data and instructions to run it from the beginning.
- One results table showing both scenarios and a recommendation of up to 120 words.
- After feedback, a short revision note explaining what you changed or kept and why.

**Review criteria** · A reviewer can reproduce the figures, trace each rate to its denominator and see how your decision responds to the correction. Either route can earn full credit with a sound explanation.

**Privacy** · Use only the fictional records above. Keep submissions and personal details out of public GitHub issues.
