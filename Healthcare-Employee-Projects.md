# Healthcare and workforce analytics

Portfolio projects using aggregated data from the supplied practice files. Original workbooks and patient records are retained privately. The redesigned dashboards are assisted revisions rather than claims of independent work.

## Healthcare operations

[Excel workbook](Healthcare-Operations-Dashboard.xlsx) · [Interactive HTML dashboard](Healthcare-Interactive.html) · [Power BI rebuild guide](Healthcare-PowerBI-Guide.md) · [Aggregate data](Healthcare-Aggregated-Data.csv)

![Healthcare dashboard](Healthcare-Operations-Dashboard-Preview.png)

1,986 classified visit records, 35.74 minutes average waiting time, 2.86 days average stay and 13.25% recorded readmission flag share. The denominator for each average is the count of valid observations, not the visit count. The 2026 Q4 period is partial.

## Employee workforce

[Excel workbook](Employee-Workforce-Dashboard.xlsx) · [Interactive HTML dashboard](Employee-Interactive.html) · [Aggregate data](Employee-Aggregated-Data.csv)

![Employee dashboard](Employee-Workforce-Dashboard-Preview.png)

1,003 employee records, 916 without a recorded exit date, 87 with an exit date and an 8.67% historical exit share. It is not an annual attrition rate. Average active annual salary is 114,017.72 in source units.

## How to explore

Download an HTML file and open it in a browser; both dropdowns filter all its charts and KPI cards. Open the Excel workbook in desktop Excel, using its two dropdowns to recalculate KPI cards. Comparison charts retain all categories across the other selected filter. No individual patient or employee data is exposed. Power BI Desktop assembly and testing remain necessary for the native healthcare report.
