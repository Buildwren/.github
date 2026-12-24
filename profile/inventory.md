**Buildwren · Python 02 · Independent practice**

# Can the lab lend more kits?

[Open 02_Inventory.json](./02_Inventory.json) · [All projects](https://github.com/Buildwren)

A lab lends kits containing one cable, one adapter and one stand. Staff want to promise four more kits. What can the recorded stock support?

## Read the records

Start each item at zero. A positive delta adds units and a negative delta removes them. Each transaction ID should count once. A missing delta means the quantity is unknown.

## Build the analysis in Python

Keep one copy of each exact duplicate. Quarantine missing quantities and flag any ID with conflicting records. Report how many rows you retained, removed or set aside. Calculate the balance per item and identify every item limiting complete kits.

## Challenge your first answer

Staff confirm T5 was a return of two cables. Rerun using a copy. Is four now a defensible promise? Name the smallest additional purchase needed after the correction.

## What to bring to review

A cleaning log, before-and-after balances, and a short message stating how many kits staff can offer. Explain why an unresolved quantity matters.

## Make your work reproducible

Keep the original JSON unchanged. Include your script or notebook and run instructions. Use a private review channel. After feedback, record one decision you changed or defended and the evidence behind it.

