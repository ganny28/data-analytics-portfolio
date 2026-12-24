# Native-format BI source packages
Each Power BI ZIP contains a PBIP project, PBIR page/visual definitions, TMSL model.bim, source CSV and opening instructions. Extract the entire ZIP before opening the .pbip in current Power BI Desktop; refresh to load the embedded CSV. The original D-Mart PBIX remains separate and unchanged.
 
The Tableau TWBX is a packaged draft with a TWB workbook, four worksheet definitions and a relative CSV connection. The dataset is synthetic practice data. The on-time flag is 1 when ActualDays <= PromisedDays; delay days is max(ActualDays - PromisedDays, 0). The average flag is the rate (0–1). 

**Validation status:** File structures, JSON/XML parsing, data and archive integrity checked. Power BI Desktop and Tableau Desktop are not available in the creation environment: opening, rendering, interaction and app-specific compatibility have not been verified. These are native-format source drafts, not verified native deliverables. The D-Mart PNG is an independent data visualization, not a screenshot of the supplied PBIX. Healthcare uses only aggregated counts and sums, not patient-level records. 
