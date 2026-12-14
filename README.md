# Cleaning contract org chart

An interactive organisation chart for cleaning contract tender bids. It's a single page, `index.html`, with no install or build step.

## How to use it

1. Fill in the Roles tab of the org chart template spreadsheet: one row per role or team.
2. Copy the whole table, header row included.
3. Open `index.html` in a browser, press **Import from spreadsheet**, paste, and press **Build chart**.

The chart builds the reporting lines from the **Reports to** column. That column must match a **Role** exactly. If something doesn't link up, the page lists what to fix.

## Spreadsheet columns

| Column | Notes |
| --- | --- |
| Role | Must be unique, e.g. "Site Supervisor, Depot" |
| Name or team | Person's name, or a team name for operatives |
| Reports to | The manager's Role, typed exactly |
| Headcount | Number of people in the role or team |
| Type | Management, Supervision, Operatives or Support |
| Site | Optional |
| Hours | Optional |
| Key duties | One per line |
| Qualifications and training | Optional |

Roles with the Support type appear in a separate row with a dotted-line link to the contract.

## On the page

- Click any role to edit it, add a role under it, move it or delete it.
- The selected role shows its escalation path up to the top.
- The figures at the top show total headcount, operatives, supervisors and the supervisor-to-operative ratio.
- **Copy as text** gives an outline you can paste into a tender document.
- Edits are saved in the browser you make them in. The spreadsheet stays the main copy.
