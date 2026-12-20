# SWYNEX - Create MIS Dashboard (Task 03)
Advanced Excel MIS Internship | Operations reporting (simulated project) | all data is SYNTHETIC practice data.

## Files
| File | Purpose |
|---|---|
| `Task03_MIS_Dashboard.xlsx` | MIS dashboard workbook (real PivotTables, KPI cards, charts, validation) |
| `practice-data.csv` | Original supplied input, unchanged (160 records, 6 fields) |
| `validation-results.csv` | Tests T01-T05: expected, observed, pass/fail, evidence |
| `Task03_Dashboard_Preview.png` | Picture of the Dashboard sheet |

## Workflow (original to output)
1. `practice-data.csv` -> `Data` sheet (values unchanged) + month helper column.
2. `Pivot_Team` (team x sum of target, actual, cost) and `Pivot_Month` (month x sum of target, actual) are PivotTables on `Data!A1:G161`.
3. Attainment % = Actual / Target is calculated beside each pivot.
4. `Dashboard` reads those cells: KPI cards with a team selector (C4), team and monthly attainment tables, two charts, colour-coded status.
5. `Validation` checks the dashboard against SUMIFS and against independent totals.

## Results (fictional units)
Total target 20,056, actual 23,344, attainment 116.4%, variance +3,288, cost 4,359.
Operations 106.8%, Sales 119.2%, Support 124.5%. All five months are above 100% (lowest: 2026-03 at 102.2%).

## How to refresh / reproduce
Open in desktop Excel. If data changes: Data tab -> Refresh All. Pivot links on the Dashboard assume 3 teams and 5 months.

## Assumptions
Attainment % = Actual / Target; Variance = Actual - Target; status thresholds (90% / 100%) are editable on the Dashboard. No cleaning was needed (no blanks, duplicates, bad dates or negatives; checked).

## Limitations
- Slicers could not be added by script; a dropdown (C4) is the team selector.
- The workbook was built outside Excel, so open it once in desktop Excel and press Refresh All before you demo or screenshot it.
- Pivot links point at fixed cells (rows 9-20 of the pivot sheets).
- T02/T03 use small SYNTHETIC test blocks inside the workbook.
