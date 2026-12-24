# Data analytics portfolio | Ganesh Kumbhar

MCA Data Science student at SIMMC, Pune (2025–2027). Practical projects in Excel, Power BI and Tableau, with a focus on data cleaning, business KPIs and dashboard design.

**Flagship project:** [IPO Insight India](https://github.com/ganny28/ipo-insight-india) — [Live dashboard](https://ipoinsight.hexname.com/). The projects below complement the flagship financial analytics project.

## Healthcare operations analytics

[Excel dashboard](Healthcare-Operations-Dashboard.xlsx) · [Interactive HTML](Healthcare-Interactive.html) · [Power BI rebuild guide](Healthcare-PowerBI-Guide.md) · [Aggregate data](Healthcare-Aggregated-Data.csv)

Analysis of 1,986 classified visit records after duplicate and missing-record checks. Mean waiting time: 35.74 minutes; mean stay: 2.86 days; recorded readmission flag share: 13.25%. The Power BI guide includes DAX measures and visual assembly instructions, not a native PBIX.

![Healthcare operations dashboard](Healthcare-Operations-Dashboard-Preview.png)

## Hotel booking performance | Excel

[Redesigned interactive workbook](Hotel-Booking-Performance-Dashboard.xlsx) · [Original workbook](Hotel-Booking-Dashboard.xlsx) · [Validation notes](Native-Projects.md)

An analysis of 87,392 cleaned hotel booking records. The redesigned workbook has eight formula-linked KPIs, two dropdown filters and four native charts. The average daily rate is 106.34, the cancellation rate is 27.5%, and noncancelled booking value is 22.98 million. The redesigned workbook uses aggregated source data.

![Hotel booking performance dashboard](Hotel-Dashboard-Preview.png)

## D-Mart retail sales | Power BI

[Native retail sales report (PBIX)](DMart-Sales-Analysis.pbix) · [CSV](DMart_Sales_Cleaned_60_Records.csv) · [Project details](Native-Projects.md)

## Employee workforce analytics | Excel

[Excel dashboard](Employee-Workforce-Dashboard.xlsx) · [Interactive HTML](Employee-Interactive.html) · [Aggregate data](Employee-Aggregated-Data.csv)

1,003 employee records, 916 without exit dates, 87 exited records and an 8.67% historical exit share. The dashboard compares departments and countries. [Methodology and privacy notes](Healthcare-Employee-Projects.md).

![Employee workforce dashboard](Employee-Workforce-Dashboard-Preview.png)

## Additional practice case studies

The three case studies below use synthetic data.

### Excel — Inventory reorder review

[Download workbook](Excel-Inventory-Reorder.xlsx) · [Source data](inventory-data.csv)

A formula-driven workbook with 120 SKUs, reorder point, shortfall, stock value, conditional formatting and a dashboard. Total inventory value is INR 9,832,959; 60 SKUs need replenishment under the sample rule. Filter the Inventory tab to identify the affected SKUs and edit input data to update the dashboard.

![Excel dashboard](excel-preview.png)

### Power BI — Retail sales and profitability

[Download starter project](PowerBI-Retail-Sales.zip) · [Interactive reference dashboard](PowerBI-Retail-Interactive.html)

720 synthetic orders in 2025. Includes CSV, Power Query M, DAX measures, a theme, report assembly steps and validation totals. Net sales are INR 2.91 million with a 35.9% gross margin.

![Retail reference dashboard](powerbi-preview.png)

### Tableau — Delivery reliability

[Download starter project](Tableau-Delivery-Reliability.zip) · [Interactive reference dashboard](Tableau-Delivery-Interactive.html)

640 synthetic shipments in 2025. Includes CSV, Tableau calculations, dashboard assembly steps and check totals. The on-time rate is 82.2%, below the illustrative 90% target.

![Delivery reference dashboard](tableau-preview.png)

## Notes

These are practice projects, not client or employment work. The redesigned Excel dashboards are assisted revisions. Healthcare and employee public data is aggregated, with no individual records or identifiers. The original hotel Excel workbook and D-Mart PBIX are native files. The healthcare Power BI guide and other Power BI/Tableau starter packages require assembly in the respective desktop application. Download standalone HTML dashboards and open them in a modern browser; they are not native Power BI or Tableau reports.
