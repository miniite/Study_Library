---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data/04_Sharing_implications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import and query data using the Azure Databricks Excel Add-in - Sharing implications

[← Manage queries](<03_Manage_queries.md>) · [overview ↑](<_index.md>) · section 4/4 of [Import and query data using the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Use the Databricks Excel Add-in to import and analyze data in Microsoft Excel with tables, SQL queries, pivot tables, and custom functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you share an Excel workbook that contains Azure Databricks data, consider the following data access and security implications:

### Visibility to imported data

When a recipient refreshes an import, the Add-in uses the recipient's Unity Catalog permissions. If they do not have access to the underlying data, the refresh fails.

For workbooks where data privacy is a concern, you can use the following workaround:

1. Create a workbook with all necessary formulas and imports.
2. Delete the imported data from the sheet.
3. Share the workbook with the recipient.
4. Have the recipient refresh the data.

The recipient only sees data they have access to based on their Unity Catalog permissions.

### Access to workspaces and data assets

- Users without access to the Unity Catalog objects referenced in the workbook can't refresh the data. To refresh data, users must have read permissions on the underlying tables and views in Unity Catalog.
- Users must have access to the underlying table in Azure Databricks to edit existing imports.

### Query visibility

Users with edit access to the workbook can view the queries used to generate the data through the Azure Databricks Add-in, even if they don't have access to the underlying data in Unity Catalog.

## Alternative to save as a template

The Azure Databricks Excel Add-in does not support saving a workbook as a template, but you can share a workbook so other users can see the imported queries. See [Sharing implications](#sharing-implications) for data access and security considerations.

As a workaround to sharing a workbook as a template, do one of the following:

- Share the local file with another user. The recipient can rename the file and see the saved queries.
- On SharePoint, share the workbook with another user. When another user downloads the file, the saved imports are preserved.

## Limitations

- **Custom functions**: For custom functions, query results are limited to 25 MiB due to limitations of the SQL execution API.
- **Data loading**: Data loading might fail if any cell in the workbook is in edit mode.
- **Excel Desktop row limit**: Excel Desktop supports a maximum of 1,048,576 rows per sheet.
- **Excel for the web file size limit**: Excel for the web supports a maximum workbook file size of approximately 25 MB for viewing and editing.
- **Live query performance**: With **Live query** on, each pivot edit runs a new query against your SQL warehouse. Results are not cached locally, so frequent edits on large pivots can add latency and warehouse cost.
