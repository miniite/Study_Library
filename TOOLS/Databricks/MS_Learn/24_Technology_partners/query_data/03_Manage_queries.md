---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data/03_Manage_queries"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import and query data using the Azure Databricks Excel Add-in - Manage queries

[← Use Azure Databricks custom functions in Excel](<02_Use_Azure_Databricks_custom_functi.md>) · [Sharing implications →](<04_Sharing_implications.md>) · section 3/4 of [Import and query data using the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Use the Databricks Excel Add-in to import and analyze data in Microsoft Excel with tables, SQL queries, pivot tables, and custom functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Manage your existing imports from the Imports page.

### Edit an existing import

To edit an existing import:

1. In the Azure Databricks Add-in pane in Excel, click the **Imports** tab.
2. Find the import you want to edit.
3. Click the three-dot menu next to the import.
4. Click **Edit** to edit your import.

### Refresh data

The Excel Add-in does not refresh data automatically. How you refresh data depends on how you imported it. Data imported using an import method (select a table, write a SQL query, or create a pivot table) refreshes from the **Imports** tab. Data imported using a custom function must be recalculated.

Update imports with the latest values from Azure Databricks. The Add-in runs the original query or table selection again and updates your worksheet with fresh data:

- To refresh a single import:
  1. In the Azure Databricks Add-in pane in Excel, click the **Imports** tab.
  2. Click ![Refresh icon.](<../../_media/refreshicon_5cd452_286656.svg>) refresh next to the import you want to refresh.
- To refresh all imports:
  1. Click **Refresh All** in the Azure Databricks Add-in pane.

Important

When refreshing data, the Excel Add-in clears all existing data in the specified table and reloads the newest data from Azure Databricks. Any custom columns you added to the table are deleted during the refresh process.

Data imported from custom functions, such as `DATABRICKS.Table` and `DATABRICKS.SQL`, does not refresh when you reopen a workbook. To refresh data imported from custom functions, sign in to the Azure Databricks Add-in, then either recalculate the workbook or change a value the custom function references.
