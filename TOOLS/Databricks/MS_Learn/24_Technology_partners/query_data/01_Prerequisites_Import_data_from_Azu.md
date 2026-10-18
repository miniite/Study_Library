---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data/01_Prerequisites_Import_data_from_Azu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import and query data using the Azure Databricks Excel Add-in - Prerequisites + Import data from Azure Databricks

[← overview](<_index.md>) · [Use Azure Databricks custom functions in Excel →](<02_Use_Azure_Databricks_custom_functi.md>) · section 1/4 of [Import and query data using the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Use the Databricks Excel Add-in to import and analyze data in Microsoft Excel with tables, SQL queries, pivot tables, and custom functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Before you use the Excel Add-in, verify that you have it [set up](<../connect/_index.md>).
- You have [Azure Databricks SQL access](<../../26_Security_compliance/entitlements.md>) and at least CAN USE permission on a [SQL warehouse](<../../18_Compute/sql_warehouse.md>).

## Select a SQL warehouse

Choose which SQL warehouse to use:

1. In the upper-right of the Azure Databricks Add-in pane in Excel, click the drop-down menu.
2. Select which SQL warehouse you want to use.

Import data from Azure Databricks in Excel by selecting a table, writing a SQL query, or importing a pivot table.

Note

You can import Unity Catalog metric views using pivot tables, SQL queries, and custom functions.

### Create pivot tables

To create a pivot table from Unity Catalog tables and views in Excel:

1. In the Azure Databricks Excel Add-in pane, under the **New import** tab, select **Select data** as the **Import method**.
2. Under **Catalog**, select the table you want to create a pivot table from and click **Select**.
3. Select the **Pivot Data** checkbox.
4. (Optional) Select **Live query** to run the query and automatically update a new worksheet as you build the pivot table. For more information, see [Live query](#live-query).
5. Configure **Row**, **Column**, and **Value** by dragging each field to the correct area.
6. (Optional) Add a **Filter**. For more information about filters, see [Filter imported data](#filters).
7. (Optional) Set a row limit for your import.
8. Import your results. Choose one of the following:

   - Click **Save and import** to save the query for reuse in the Excel workbook and import the results.
   - Click the down arrow, then click **Import results** to import the results without saving the query. Use this option when you want to continue editing an import.

   Note

   Pivot tables can only be imported to a new sheet.

When working with Unity Catalog metrics in pivot tables, you might see `Sum(measure)` displayed in the results. This is expected behavior and no additional aggregation occurs. Excel requires that values have an aggregation function, but because the data contains unique values, no aggregation occurs.

#### Live query

Live query runs your pivot query and updates the worksheet automatically as you edit the pivot, so you see results as you update fields instead of after clicking **Import**. Live query re-runs the query after you change at least one row or column and one value. To return to the standard flow, turn off the feature.

When Live query is enabled, the pivot table is always created and updated in a new sheet. Additionally, the pivot builder shows a **Save import** button in place of **Import**.

If Excel closes while you are editing a live pivot, the **Imports** tab shows a recovery option so you can restore the last saved configuration for that import.

### Select tables

Data is imported as an Excel table object. You can move the table or rename the sheet, and the Excel Add-in refreshes data in the new location.

To import data from a Azure Databricks table, do the following:

1. In the Azure Databricks Excel Add-in pane, under the **New import** tab, select **Select data** as the **Import method**.
2. Choose a table to import from the Catalog explorer. You can filter the catalog by owner, certification status, and other properties using ![Sliders icon.](<../../_media/slidersicon_6a6c6b_48efa1.svg>) filter.
3. Click **Select**.
4. Under **Columns**, click the down arrow and deselect the columns you don't want to import, or leave all columns selected to import the entire table.
5. (Optional) Add a **Filter**. For more information about filters, see [Filter imported data](#filters).
6. (Optional) To see a sample of the import, click **Preview**.
7. (Optional) Set a row limit to restrict the number of rows imported.
8. (Optional) To identify your imported data, enter an **Import name**.
9. Under **Output Destination**, choose to import the data to a new sheet or the current sheet. If you import to the current sheet, data starts at the cell reference you enter (by default A1).
10. Import your results. Choose one of the following:
    - Click **Save and import** to save the query for reuse in the Excel workbook and import the results.
    - Click the down arrow, then click **Import results** to import the results without saving the query. Use this option when you want to continue editing an import.

### Write SQL queries

The **Write SQL** import method supports SQL functions and stored procedures.

To run custom SQL queries against your Azure Databricks workspace, do the following:

1. In the Azure Databricks Excel Add-in pane, under the **New import** tab, select **Write SQL** as the **Import method**.
2. Enter a name for your query to identify it later.
3. Write a new query or use an existing query from your Azure Databricks workspace.

   - Write your SQL query in the editor. You can query any table in Unity Catalog that you have permissions to access.

     - Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) Catalog explorer to view your schemas and tables.
   - To use a query from your Azure Databricks workspace or an existing query in Excel, click ![Folder icon.](<../../_media/foldericon_667de9_c56b41.svg>) the folder. If you use an existing query from your Azure Databricks workspace, edits made in Excel are not reflected on Azure Databricks.

     Note

     Queries must be explicitly saved in Azure Databricks using the **Save** button in the top-right corner of the query editor before they appear in Excel.
4. (Optional) To add query parameters, click **+Add** next to **Parameters**. Click the parameter and enter the **Parameter Name** and **Parameter Value**.

   - For the parameter value, you can either enter a specific value or click the box and arrow button to specify a cell reference. Select a cell or range of cells and click the arrow to automatically fill the parameter value.
5. Under **Output Destination**, choose to import the data to a new sheet or the current sheet. If you import to the current sheet, data starts at the cell reference you enter (by default A1).
6. To preview your query results, click **Run**.
7. Import your results. Choose one of the following:

   - Click **Save and import** to save the query for reuse in the Excel workbook and import the results.
   - Click the down arrow, then click **Import results** to import the results without saving the query. Use this option when you want to continue editing an import.

You can also use custom functions to add query parameters. See [Write SQL](#func-write-sql).

### Filter imported data

When you import data by selecting a table or creating a pivot table, you can apply filters to narrow the results.

String filters are case-insensitive and cascading. When you apply more than one filter, the available values for each filter depend on the selections in the filters before it. For example, if you filter by country and then add a filter on city, the city filter offers only cities within the selected country.

To set filters, click **+** next to **Filters**, select the column that you want to apply a filter to, and then enter your filter condition. For filters that require a value, you can do one of the following:

- Enter the value.
- To generate a list of up to 5,000 distinct filter values you can use:
  1. Click **Values**, then **Get filter values**.
  2. Click the down arrow and select one or more values from the list.
- To use a cell reference:
  1. Click **Cells**.
  2. Select a cell or range of cells.
  3. Click the cursor ![Cursor click icon.](<../../_media/cursorclickicon_001995_3a3636.svg>).

The following table describes each available filter and its expected input.

| Filter | Expected input | Description |
| --- | --- | --- |
| `IS NULL` | None | Finds rows where the column value is null. |
| `IS NOT NULL` | None | Finds rows where the column value is not null. |
| `EQUALS` | One number or text string | Finds rows where the column value exactly matches the specified value. |
| `NOT EQUALS` | One number or text string | Finds rows where the column value does not match the specified value. |
| `STARTS WITH` | One text string | Finds rows where the column value begins with the specified text. |
| `ENDS WITH` | One text string | Finds rows where the column value ends with the specified text. |
| `CONTAINS` | One text string | Finds rows where the column value contains the specified text anywhere in the string. |

## Calculated fields

A calculated field is a column derived from existing data, such as `profit` computed from `revenue` and `cost`. The Excel Add-in doesn't support creating calculated fields using the **Select data** import method. To add a calculated field, use one of the following methods:

- **Write SQL**: Use the **Write SQL** import method to compute calculated columns with any SQL expression. See [Write SQL queries](#write-query).
- **Genie One**: Ask Genie One to return your data with the calculated columns you need, then import the results. See [Use Genie One in Microsoft Excel](<../genie.md>).

Databricks recommends using Genie One for calculated fields.
