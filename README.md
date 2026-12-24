![Build something you can explain.](./Cover.png)

# Buildwren · Python practice projects

Use fictional data to make a decision, test it against a new scenario and explain what changed. All four projects are free to practise independently. **Applications for the mentored pilot are closed.**

[Download the student pack (ZIP)](https://github.com/Buildwren/.github/raw/refs/heads/main/profile/Buildwren_Students.zip) · [Open the workbook for projects 02–04](./profile/Buildwren_Labs.pdf) · [Buildwren profile](https://github.com/Buildwren)

## Choose a project

Start with the campus shuttle if you are learning Python. If you already know how to group records, try the helpdesk or workshop challenge.

| Brief | Input | What to produce |
| --- | --- | --- |
| [01 · Campus shuttle](./profile/shuttle-review.md) | [4 rows · CSV](./profile/Buildwren_Shuttle.csv) | A route comparison and a recommendation in 120 words or fewer |
| [02 · Lab inventory](./profile/inventory.md) | [10 records · JSON](./profile/02_Inventory.json) | A cleaning log and a count of complete kits before and after a correction |
| [03 · Helpdesk](./profile/helpdesk.md) | [18 tickets · JSON](./profile/03_Helpdesk.json) | A queue comparison, a chart and a staffing recommendation |
| [04 · Workshops](./profile/workshops.md) | [5 sessions · JSON](./profile/04_Workshops.json) | A ranked shortlist of affordable choices, including ties |

## Start your analysis

1. Extract the ZIP into a new folder. Open the first PDF for the shuttle project or **Buildwren_Labs.pdf** for projects 02–04.
2. Create a Python 3 script or notebook beside the data file. Use a relative path so another person can run it. The built-in **csv** and **json** modules can read the supplied files.
3. Check the number of records against the table above before cleaning. Keep the source file unchanged and apply corrections to a copy.
4. Run both scenarios from the beginning. Save a table of results and describe one assumption that could change your recommendation.

## Check your reasoning

- **Shuttle** — Can you trace each percentage back to the number of scheduled pickups? What happens when there are no scheduled pickups?
- **Inventory** — Can you account for every input row, including the records you set aside?
- **Helpdesk** — Did you treat a ten-minute reply as on time? Explain which tickets enter the denominator.
- **Workshops** — Can you show that every selected group fits the budget and that extra seats never exceed waiting demand?

## Review your work

Ask a peer to run your analysis from a clean folder. Give them your instructions and ask which part of your recommendation they would challenge. Use the last page of the workbook to record their feedback and your response. If you worked alone, label the exercise as a self-review.

**Keep your work private during review.** Do not post applications, contact details or assessment records in GitHub issues. Downloading the pack does not enrol you in the pilot. [Follow Buildwren on LinkedIn](https://www.linkedin.com/company/buildwren/) for updates.
