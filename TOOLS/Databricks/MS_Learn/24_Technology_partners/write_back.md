---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/write_back"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/write-back"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Write data back to Azure Databricks using the Azure Databricks Excel Add-in

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/write-back)

<!-- explainer:start -->
> **From Microsoft Learn** - Write data from Microsoft Excel back to a Unity Catalog table with the Databricks Excel Add-in. Create a new table or overwrite an existing one.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/write-back](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/write-back); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

The Azure Databricks Excel Add-in is not available in Azure Government or Azure China regions.

The Azure Databricks Excel Add-in lets you write data from Microsoft Excel back to a Unity Catalog table. You can create a new table or overwrite an existing table in Azure Databricks without leaving Excel.

## Prerequisites

Before you write data back to Azure Databricks from Excel:

- The Azure Databricks Excel Add-in is [installed and configured](<connect/_index.md>).
- You have **Workspace access**. See [Manage entitlements](<../26_Security_compliance/entitlements.md>).
- You have access to a running [SQL warehouse](<../18_Compute/sql_warehouse.md>).
- Your workspace admin has enabled **Allow spreadsheet writeback**. To access this setting, click your username in the upper-right corner, select **Settings**, then click **Security** in the sidebar.
- You have the necessary privileges on the target catalog and schema in Unity Catalog.

  - To create a new table, you must have the following privileges:
    - `USE CATALOG` on the catalog
    - `USE SCHEMA` on the schema
    - `CREATE TABLE` on the schema
  - To overwrite an existing table, you must have the following privileges:
    - `USE CATALOG` on the catalog
    - `USE SCHEMA` on the schema
    - `SELECT` on the table
    - `MODIFY` on the table

  For more information, see [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

## Select a SQL warehouse

Select which SQL warehouse to use:

1. In the upper-right of the Azure Databricks Add-in pane in Excel, click the drop-down menu.
2. Select which SQL warehouse you want to use.

## Write data back to Azure Databricks

You can write an Excel range back to Azure Databricks in one of two ways:

- **Create a new table**: Create a new Unity Catalog table from the selected Excel range.
- **Overwrite an existing table**: Replace the contents of an existing Unity Catalog table with the selected Excel range.

To create a new Unity Catalog table or overwrite an existing Unity Catalog table from Excel:

1. In the Azure Databricks Excel Add-in pane, click the **Write back** tab.
2. Select **Create table** or **Overwrite table**.
3. Search for and select the destination **Catalog** and **Schema**.
4. Specify the target table:
   - To create a new table, enter a name.
   - To overwrite an existing table, select the table you want to overwrite.
5. By default, the first row of the selected range is used as the column headers. You can change this under **Advanced options**.
6. Enter the Excel cell range that contains the data you want to write, then click **Use selection**.
7. (Optional) Edit column names. To directly edit a column name, click the column name field in the table preview.
8. (Optional) Edit column types. In the table preview, click ![Letters icon.](<../_media/lettersicon_65ea44_3f2ff0.svg>) letter icon and select the data type you want.
9. Click **Write to table**.

Note

To stop a write-back that is in progress, click **Cancel** in the Excel Add-in pane.

## Limitations

- Write-back supports table-level writes only. Row-level updates, appends, and merges are not supported.
- Write-back does not support creating views or materialized views.
- The Excel Add-in only supports SQL warehouses. All-purpose compute is not supported.

## Additional resources

- [Connect to Azure Databricks from Microsoft Excel](<excel.md>)
- [Set up the Azure Databricks Excel Add-in](<connect/_index.md>)
- [Import and query data using the Azure Databricks Excel Add-in](<query_data/_index.md>)
