# Native BI projects — Ganesh Kumbhar

MCA Data Science | Excel and Power BI practice projects

## Hotel booking analysis | Excel

[Open the original Excel dashboard](Hotel-Booking-Dashboard.xlsx)

The workbook contains a cleaned booking table, 17 PivotTables, KPI summaries, charts and slicers. Open in desktop Excel to use the original interactive dashboard on the `Dashbord` sheet.

| Measure | Validation from the workbook |
|---|---:|
| Booking records | 87,392 |
| Cancelled bookings | 24,021 |
| Cancellation rate | 27.49% |
| Mean lead time (days) | 79.89 |
| Mean stay (nights) | 3.63 |
| Average daily rate | 106.34 |
| Total booking value (all records) | 34,460,331.81 |
| Booking value for non-cancelled records | 22,976,896.33 |

**Quality check:** The original dashboard's Avg ADR card currently uses a sum (9,293,331.49), not an average. The revenue figure includes cancelled bookings and should be interpreted as booking value, not realized revenue. The source workbook is preserved; these are recommended measure corrections.

## Retail sales analysis | Power BI

[Native PBIX report](DMart-Sales-Analysis.pbix) · [Dataset](DMart_Sales_Cleaned_60_Records.csv) · [Practice questions](PowerBI_12_Charts_Practice_Questions.txt)

A small retail BI practice report using 60 synthetic order records. This is not actual D-Mart company data.

| Measure | Value |
|---|---:|
| Net sales | 41,304.85 |
| Profit | 6,730.17 |
| Units | 180 |
| Profit margin | 16.29% |

Grocery leads category sales (14,207.35), followed by Home & Kitchen (11,833.60). Open the PBIX in Power BI Desktop. If a data-source path needs updating, point it to the included CSV.

Original native files are retained without modifying the reports. Power BI visuals were inspected structurally, not opened in Power BI Desktop.
