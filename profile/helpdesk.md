**Buildwren · Python 03 · Independent practice**

# Which queue needs support?

[Open 03_Helpdesk.json](./03_Helpdesk.json) · [All projects](https://github.com/Buildwren)

One support lead can review a single queue. The team aims to reply within ten minutes. A colleague says to choose the highest average response time. Test that rule.

## Read the records

Minutes measure time to first reply. Exactly ten minutes counts as on time. A missing value is an unresolved ticket with unknown elapsed time.

## Build the analysis in Python

For each queue report recorded and missing times, mean, median, late count and late percentage among measured tickets. Keep missing times separate. Compare which queue ranks worst by average and by late percentage.

## Challenge your first answer

Recompute the Setup late percentage if its missing ticket is on time, then if it is late. Separately, remove the longest Access response as a sensitivity check. Keep it in the official results.

## What to bring to review

A table with denominators, one chart with labelled units and a recommendation. Include one reason to investigate a single extreme delay even when most replies are fast.

## Make your work reproducible

Keep the original JSON unchanged. Include your script or notebook and run instructions. Use a private review channel. After feedback, record one decision you changed or defended and the evidence behind it.

