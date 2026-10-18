---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/excel"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to Azure Databricks from Microsoft Excel

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect Databricks to Microsoft Excel with the Databricks Excel Add-in to browse, import, and query governed Lakehouse data directly in your spreadsheets.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Azure Databricks Excel Add-in is not available in Azure Government or Azure China regions.

The Azure Databricks Excel Add-in connects your Azure Databricks workspace to Microsoft Excel, bringing governed Lakehouse data directly into your spreadsheets.

You can browse and import Azure Databricks tables through an interface where no SQL knowledge is required. While the add-in offers the flexibility to execute custom SQL queries, it is optional. The add-in is fully supported across Excel for the web and desktop versions for Windows and macOS.

## Get started with the Excel Add-in

To use the Excel Add-in, you must first install and connect to your Azure Databricks workspace, and then import and query data in Excel.

| Task | Description |
| --- | --- |
| [Set up the Excel Add-in](<connect/_index.md>) | Set up the Excel Add-in and connect to your Azure Databricks workspace. You must complete this setup before you can query Azure Databricks data in Excel. |
| [Import and query data in Excel](<query_data/_index.md>) | Import data from Azure Databricks tables, write SQL queries, create pivot tables, and use custom functions to analyze your data in Excel. |
| [Schedule automatic data refresh](<schedule_refresh.md>) | Keep imported data up to date by refreshing a saved import automatically on an interval or calendar schedule. |
| [Write data back to Azure Databricks](<write_back.md>) | Write data from Excel to a Unity Catalog table. |
| [Use Genie in Excel](<genie.md>) | Ask questions about your Azure Databricks data in natural language with Genie One and import the results into Excel. |
