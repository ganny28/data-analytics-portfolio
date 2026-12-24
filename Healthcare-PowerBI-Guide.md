# Healthcare operations: Power BI rebuild guide

This is an aggregate-data starter for Power BI Desktop, not a PBIX report. The original healthcare PBIX was not supplied. Use the companion Excel workbook or HTML dashboard to explore the validated data.

## Import and measures

1. Open Power BI Desktop and import `Healthcare-Aggregated-Data.csv` as Text/CSV.
2. Rename the table to `Healthcare`. Set Department and Quarter to Text; all count and sum columns to numeric types.
3. Add the following DAX measures to the model.

```dax
Visit Records = SUM(Healthcare[Records])

Billing Value = SUM(Healthcare[Billing_sum])

Average Waiting Minutes =
DIVIDE(SUM(Healthcare[Wait_sum]), SUM(Healthcare[Wait_count]))

Average Stay Days =
DIVIDE(SUM(Healthcare[Stay_sum]), SUM(Healthcare[Stay_count]))

Readmission Flag Share =
DIVIDE(SUM(Healthcare[Readmitted]), SUM(Healthcare[Readmission_known]))

Average Satisfaction =
DIVIDE(SUM(Healthcare[Satisfaction_sum]), SUM(Healthcare[Satisfaction_count]))
```

Format Readmission Flag Share as a percentage. Use a one-decimal display for waiting, length of stay and satisfaction. Billing is in the source units (currency was not confirmed). Do not sum averages or compute a distinct patient count from the aggregate file.

## Layout

- Top area: six KPI card visuals, with Department and Quarter slicers.
- Middle: clustered bar chart of visit records by department, clustered bar chart of average waiting minutes by department.
- Bottom: line chart of visit records by quarter, column chart of billing value by quarter.
- Apply a muted teal and navy palette, hide redundant chart legends and ensure bar axes start at zero.
- Confirm 2026 Q4 is marked as a partial period.

## Validation totals

| Measure | Expected (all data) |
|---|---:|
| Visit records | 1,986 |
| Billing value | 28,224,037.85 |
| Average waiting minutes | 35.74 |
| Average stay days | 2.86 |
| Readmission flag share | 13.25% |
| Average satisfaction | 3.94 |

The original CSV contained 2,000 rows. After removing 11 exact duplicate rows, 3 records missing a valid department/date were excluded. All remaining quarter/department groups contain at least 14 records. Invalid or missing numeric observations are excluded from the corresponding measure's denominator. Readmission is a recorded yes/no flag, not a validated clinical 30-day rate. Raw patient records, diagnoses, and identities are not published.
