# Data analytics portfolio | Ganesh Kumbhar

MCA Data Science student at SIMMC, Pune (2025–2027). Practical projects in Excel, Power BI and Tableau, with a focus on data cleaning, business KPIs and dashboard design.

**Flagship project:** [IPO Insight India](https://github.com/ganny28/ipo-insight-india) — [Live dashboard](https://ipoinsight.hexname.com/). The projects below complement the flagship financial analytics project.

## Healthcare operations analytics

[Excel dashboard](Healthcare-Operations-Dashboard.xlsx) · [Power BI project draft (PBIP ZIP)](Healthcare-Operations-PowerBI-PBIP.zip) · [Interactive HTML](Healthcare-Interactive.html) · [Power BI guide](Healthcare-PowerBI-Guide.md) · [Aggregate data](Healthcare-Aggregated-Data.csv)

Analysis of 1,986 classified visit records after duplicate and missing-record checks. Mean waiting time: 35.74 minutes; mean stay: 2.86 days; recorded readmission flag share: 13.25%. The PBIP contains DAX measures, report visuals and slicers; Desktop validation is pending.

![Healthcare operations dashboard](Healthcare-Operations-Dashboard-Preview.png)

## Hotel booking performance | Excel

[Redesigned interactive workbook](Hotel-Booking-Performance-Dashboard.xlsx) · [Original workbook](Hotel-Booking-Dashboard.xlsx) · [Validation notes](Native-Projects.md)

An analysis of 87,392 cleaned hotel booking records. The redesigned workbook has eight formula-linked KPIs, two dropdown filters and four native charts. The average daily rate is 106.34, the cancellation rate is 27.5%, and noncancelled booking value is 22.98 million. The redesigned workbook uses aggregated source data.

![Hotel booking performance dashboard](Hotel-Dashboard-Preview.png)

## D-Mart retail sales | Power BI

[Original native report (PBIX)](DMart-Sales-Analysis.pbix) · [Redesigned project draft (PBIP ZIP)](DMart-Sales-PowerBI-PBIP.zip) · [CSV](DMart_Sales_Cleaned_60_Records.csv) · [Project details](Native-Projects.md)

60 practice transactions: net sales INR 41,304.85, profit INR 6,730.17, 180 units and 16.3% margin. The image below is an independent data-based reference preview, not a screenshot of the original PBIX.

![D-Mart sales reference preview](DMart-Sales-Dashboard-Preview.png)

## Employee workforce analytics | Excel

[Excel dashboard](Employee-Workforce-Dashboard.xlsx) · [Interactive HTML](Employee-Interactive.html) · [Aggregate data](Employee-Aggregated-Data.csv)

1,003 employee records, 916 without exit dates, 87 exited records and an 8.67% historical exit share. The dashboard compares departments and countries. [Methodology and privacy notes](Healthcare-Employee-Projects.md).

![Employee workforce dashboard](Employee-Workforce-Dashboard-Preview.png)

## Additional practice case studies

The three case studies below use synthetic data.

### Excel — Inventory reorder review

[Download workbook](Excel-Inventory-Reorder.xlsx) · [Source data](inventory-data.csv)

A formula-driven workbook with 120 SKUs, reorder point, shortfall, stock value, conditional formatting and a dashboard. Total inventory value is INR 9,832,959; 60 SKUs need replenishment under the sample rule. Filter Inventory to identify affected SKUs and edit inputs to update the dashboard.

![Excel dashboard](excel-preview.png)

### Power BI — Retail sales and profitability

[Power BI project draft (PBIP ZIP)](Retail-Profitability-PowerBI-PBIP.zip) · [Starter project](PowerBI-Retail-Sales.zip) · [Interactive reference dashboard](PowerBI-Retail-Interactive.html)

720 synthetic orders in 2025. The project includes an embedded dataset, DAX measures, 4 KPI cards, charts and slicers. Net sales are INR 2.91 million with a 35.9% gross margin. Desktop validation is pending.

![Retail reference dashboard](powerbi-preview.png)

### Tableau — Delivery reliability

[Packaged workbook draft (TWBX)](Delivery-Reliability-Tableau.twbx) · [Starter project](Tableau-Delivery-Reliability.zip) · [Interactive reference dashboard](Tableau-Delivery-Interactive.html)

640 synthetic shipments in 2025. Workbook draft includes a bundled CSV, four worksheets and a dashboard definition. On-time rate is 82.2%, below the illustrative 90% target. Tableau Desktop validation is pending.

![Delivery reference dashboard](tableau-preview.png)

## Notes and validation

These are practice projects, not client or employment work. The redesigned dashboards are assisted revisions. Public healthcare and employee data is aggregated, with no individual records or identifiers. The original hotel Excel workbook and D-Mart PBIX are native files. New PBIP and TWBX packages are native-format source drafts: archive structure and JSON/XML syntax have been checked, but they have not been opened in their desktop applications. See [native-format validation and opening instructions](Native-BI-Validation.md). Download standalone HTML dashboards and open in a modern browser; they are not native Power BI or Tableau reports.
