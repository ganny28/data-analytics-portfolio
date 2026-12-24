# Data analytics portfolio

Three practical learning case studies for inventory planning, retail profitability and delivery reliability. All datasets are synthetic and clearly labeled; the case studies are not employment or client work.

## 1. Excel — Inventory reorder review

[Download workbook](Excel-Inventory-Reorder.xlsx) · [Source data](inventory-data.csv)

A formula-driven workbook with 120 SKUs, reorder point, shortfall, stock value, conditional formatting and a dashboard. Total inventory value is INR 9,832,959; 60 SKUs need replenishment under the sample rule. Filter the Inventory tab to identify the affected SKUs and edit input data to update the dashboard.

![Excel dashboard](excel-preview.png)

## 2. Power BI — Retail sales and profitability

[Download starter project](PowerBI-Retail-Sales.zip)

720 synthetic orders in 2025. Includes CSV, Power Query M, DAX measures, a theme, report assembly steps and validation totals. Net sales are INR 2.91 million with a 35.9% gross margin.

![Retail reference dashboard](powerbi-preview.png)

## 3. Tableau — Delivery reliability

[Download starter project](Tableau-Delivery-Reliability.zip)

640 synthetic shipments in 2025. Includes CSV, Tableau calculations, dashboard assembly steps and check totals. The on-time rate is 82.2%, below the illustrative 90% target.

![Delivery reference dashboard](tableau-preview.png)

## Status

Excel workbook is generated with formulas and editable charts. The Power BI and Tableau starter packages include independently calculated reference images, not native application screenshots. Assemble and verify the reports in Power BI Desktop and Tableau before calling them finished native reports.



## Interactive dashboard previews

Download either standalone HTML file and open it in a modern browser. Filters recalculate KPI cards and charts, and Export selected CSV downloads the filtered rows. No server is required.

- [Retail profitability interactive dashboard](PowerBI-Retail-Interactive.html) — region, category and quarter filters.
- [Delivery reliability interactive dashboard](Tableau-Delivery-Interactive.html) — hub, transport mode and quarter filters.

These interactive previews use the same synthetic datasets as the starter packages; they are not native Power BI or Tableau reports.
