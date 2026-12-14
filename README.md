# Organogram

An interactive organogram for cleaning contract tender bids, in the Key Enviro Solutions portal style. It's a single page, `index.html`, with the logo and swirl built in, and no install or build step.

## How to use it

### Start from the top

The chart starts empty.

1. Enter who is at the top, e.g. Account Director and their name. (**Start from scratch** clears the chart to begin again; Undo brings it back.)
2. The page asks how many people report directly to that role. Enter a number and press **Add boxes underneath**.
3. Click each new dashed box, fill it in, and say how many report to it. Repeat down the chart.

### Or build it from the spreadsheet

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
| People | Optional. One name per line; the chart shows a box for each person |

Roles with the Support type appear in a separate row with a dotted-line link to the contract.

## On the page

- **Drag and drop:** drag a box onto another to change who it reports to, or onto its left or right edge to reorder. The layout snaps back into place, so it always stays tidy. On a phone or tablet, press and hold a box before dragging.
- **People:** teams show one small box per person. Click a person to add their name, photo and a short bio.
- **Photos:** every box has an empty circle. Click it to upload a photo, which is cropped to a circle. Empty circles don't show in Presentation view or when printed.
- **Client:** the header says "Prepared for Knotel". Change the client name or upload the client's logo under **More**.
- **Export to Excel** (under More) downloads an .xlsx. The first sheet, Organogram, draws the chart as boxes, with photos, the KES logo and the client logo, set to print on one page. It also has a Roles sheet (same columns as the template, plus Level and Short bio) and a People sheet.
- **Client logo** (under More): upload the client's logo. It is turned white so it sits cleanly on the black header, like the KES logo.
- **Side boxes:** for a deputy, assistant or admin role, click the box and tick **Sit to the side, above the rest of the team**. It hangs off the manager's line on its own, and the rest of the team stays in the row below. This also shows in the print and the Excel export.
- **Separate a site:** drag a box sideways into empty space to move it (and everyone under it) away from the rest of the team. It snaps in steps. Fill in **Site** if you want a dashed frame labelled with the site name; leave Site empty for no frame. Drag it back, or use the − / + buttons in the panel, to change the gap.
- **Save backup / Open backup** (under More): Save backup downloads one file with everything in it: roles, names, bios, photos, logos and layout. Open backup loads it on any computer or browser, or hands the chart to a colleague. Undo goes back if you open one by mistake. Your work also saves itself in the browser as you go, but only in that browser.
- **Zoom:** use the − / + buttons at the top right of the chart, or hold Ctrl and scroll. **Fit** shrinks the whole chart to fit the screen.
- **Bios** can be added to any role or person. They show on the chart, the print and the Excel export as soon as you type them.
- Every manager's box shows how many people they lead.
- The main buttons are Start from scratch, Add role, Undo and Print / PDF. Everything else is under **More**.
- **Presentation view** hides the editing controls, for a clean screenshot.
- **Print / PDF** fits the whole chart on one page (A4 landscape, A3 landscape or A4 portrait). In the Claude page it downloads a print-ready file that opens the print window; choose Save as PDF there for a PDF. Opened straight from this repository, it prints directly.
- Click the title to rename it, for example "Proposed structure for [client]".
- Click any role to edit it, add a role under it or delete it.
- The selected role shows its escalation path up to the top.
- **Show headcount figures** (under More) adds total headcount, operatives, supervisors and the supervisor-to-operative ratio to the header and the printout.
- **Copy as text** gives an outline you can paste into a tender document.
- Edits, photos included, are saved in the browser you make them in. The spreadsheet stays the main copy.
