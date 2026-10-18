---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data_821588/01_Prerequisites_Choose_an_import_met"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query Azure Databricks data in Google Sheets - Prerequisites + Choose an import method

[← overview](<_index.md>) · [Manage imported data →](<02_Manage_imported_data.md>) · section 1/2 of [Query Azure Databricks data in Google Sheets](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Query Azure Databricks data in Google Sheets by selecting tables, writing SQL queries, adding parameters, creating pivot tables, and reusing templates.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/google-sheets/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- You have [set up the Databricks Connector for Google Sheets](<../connect_308028.md>).

You can import data from Azure Databricks into Google Sheets by selecting a table, writing a SQL query, or using a template. After the data is imported, the query is tied to the sheet. The connector supports importing up to the Google Sheets limit of *10 million cells*.

Changing the sheet name breaks the mapping. For information on how to handle name changes, see [Limitations](#limitations).

Important

If you are using "Select data" to import Unity Catalog metric views, they can only be imported as pivot tables because Unity Catalog metrics represent pivoted data.

Warning

Don't remove or modify the table formatting applied. The Google Sheets table identifier is used to refresh the import. Removing the formatting causes refresh errors.

Choose an import method to get started:

### Select data

To import data from a table in Azure Databricks, do the following:

1. In the Google Sheets Databricks Connector sidebar, under **New import**, for **Import method**, select **Select data**.
2. Under **Catalog**, use the catalog, schema, and table drop-down menus to search for the table you want to import.
3. Optionally, update the **Asset Name** to change the name of this import.
4. Optionally, under **Fields**, choose which columns to include or exclude.
5. You can optionally import as a [pivot table](#pivot-table).
6. To add a filter, click **+ Filter** under **Filters**. Select the **Column** to apply the filter to and the **Filter type**.
7. Optionally, turn on **Limit rows** to set a limit for the number of rows to import. The limit is enabled by default and set to 1,000 rows.
8. Under **Output destination**, select whether you want to save the query results in a new sheet or in the current sheet.
   - If you select a new sheet, enter a name for the sheet.
   - If you select the current sheet, specify which cell to start adding the data in.
9. Click **Save & Import** to populate the sheet.

### Write a SQL query

To write a new SQL query, do the following:

1. In the Google Sheets Databricks Connector sidebar, under **New import**, select **Write SQL**.
2. Databricks recommends entering a name for your query so it is identifiable.
3. You can browse through catalogs, schemas, and tables.
4. In **Query text**, enter your SQL query.
5. You can optionally add [query parameters](#query-params).
6. Under **Output destination**, select whether you want to save the query results in a new sheet or in the current sheet.
   - If you select a new sheet, enter a name for the sheet.
   - If you select the current sheet, specify which cell to start adding the data in.
7. Click **Save & Import** to run the query and populate the sheet.

### Use template

A workspace admin or a user with the `CREATE CATALOG` privilege must [set up templates](<../templates.md#set-up-templates>) before you can import one. To import from a template, do the following:

1. In the Google Sheets Databricks Connector sidebar, under **New import**, for **Import method**, select **Use template**.
2. Select a template group, then select a template. A preview lists the template's imports.
3. Select the imports to bring in. All imports are selected by default.
4. Click **Import Templates**. Each selected import is added to a new sheet and then behaves like any other saved import.

Note

Query execution times out after 15 minutes. If your query exceeds this limit, it is automatically canceled. For large result sets, the first 1,000 rows are written immediately, with remaining data fetched progressively. If data fetching is interrupted, partial results remain in your sheet and can be cleared by re-running the query.

![Sheets populated with query results](<../../_media/query_results_2facab_ceabcd.png>)

### Add query parameters (optional)

To add query parameters to your SQL query:

1. Ensure your query has at least one query parameter, in the format of `:parameter_name`. For more on query parameters, see [Use named parameter markers](<../../09_Data_warehousing/query_parameters.md>).
2. Click **+ Add Parameter**.
3. Enter the parameter in the first box. Make sure the parameter name matches what you entered in the query editor.
4. Enter the sheet name and cell location of your parameter value in the second box, including the exclamation point after the sheet name.
5. To add more query parameters, click **+ Add Parameter** again.

   For example, the following query includes the query parameter `:trip_distance`, which is defined in sheet `sheet_1`, cell H1.

   ![Query with query parameters](<../../_media/query_parameter_db4251_210a62.png>)

### Import as a pivot table (optional)

To import your data as a pivot table, do the following:

1. To import data using the **Select data** method, select the **Pivot table** checkbox.
2. Under **Pivot Configuration**, select the **Rows** and **Columns** for the dimensions of your pivot table.
3. Specify values to aggregate by. Click **+ Add Value** and select the column and aggregation method.
4. Optionally, add filters by clicking **+ Add Filter** and select the **Column** and **Filter type**.
5. Click **Save & Import** to import the results as a pivot table. Import pivot tables are automatically imported to a new sheet.

![Configure a pivot table in the Databricks Connector](<../../_media/pivot_table_7e2e93_c7ada4.png>)

## Calculated fields

A calculated field is a column derived from existing data, such as `profit` computed from `revenue` and `cost`. The *Databricks Connector for Google Sheets* doesn't support creating calculated fields using the **Select data** import method. To add a calculated field, use one of the following methods:

- **Write SQL**: Use the **Write SQL** import method to compute calculated columns with any SQL expression. See [Choose an import method](#import-method).
- **Genie One**: Ask Genie One to return your data with the calculated columns you need, then import the results. See [Use Genie One in Google Sheets](<../genie_f629f1.md>).

Databricks recommends using Genie One for calculated fields.
