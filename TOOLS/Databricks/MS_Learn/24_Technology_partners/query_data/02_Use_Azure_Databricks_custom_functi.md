---
id: "TOOLS/Databricks/MS_Learn/24_Technology_partners/query_data/02_Use_Azure_Databricks_custom_functi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/24_Technology_partners"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Import and query data using the Azure Databricks Excel Add-in - Use Azure Databricks custom functions in Excel

[← Prerequisites + Import data from Azure Databricks](<01_Prerequisites_Import_data_from_Azu.md>) · [Manage queries →](<03_Manage_queries.md>) · section 2/4 of [Import and query data using the Azure Databricks Excel Add-in](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Use the Databricks Excel Add-in to import and analyze data in Microsoft Excel with tables, SQL queries, pivot tables, and custom functions.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data](https://learn.microsoft.com/en-us/azure/databricks/integrations/excel/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Excel Add-in provides custom functions that you can use in Excel formulas to import data from Azure Databricks.

### Select a table

The `DATABRICKS.Table` function imports data from a Unity Catalog table.

**Syntax:**

```text
=DATABRICKS.Table(catalog_name.schema_name.table_name, [column1, ...], [limit])
```

**Parameters:**

- `catalog_name.schema_name.table_name` (required): The fully qualified table name.
- `columns` (optional): An array of column names to import. Omit this parameter to import all columns.
- `limit` (optional): The maximum number of rows to import. Omit this parameter to import all rows, up to the 10 MB limit.

**Example:**

```text
=DATABRICKS.Table("main.default.customers", {"customer_id", "customer_name"}, 100)
```

This formula imports the `customer_id` and `customer_name` columns from the `main.default.customers` table, limited to 100 rows.

### Write SQL

The `DATABRICKS.SQL` function runs a SQL query that uses query parameters and returns the results.

**Syntax:**

Specify parameters using values.

```text
=DATABRICKS.SQL("query_text", {parameter1_name, parameter1_value; ...})
```

Specify parameters using a cell range. Define the name and value parameters in cells that are in the same row.

```text
=DATABRICKS.SQL("query_text", {param_name_cell: param_value_cell; ...})
```

**Parameters:**

- `query_text` (required): The SQL query to run.
- `parameters` (required): A mapping of parameter values to substitute into the query.

**Example:**

```text
=DATABRICKS.SQL("SELECT * FROM samples.bakehouse.sales_suppliers WHERE longitude > :long_param AND latitude > :lat_param LIMIT 10", {"long_param",20; "lat_param",10})

=DATABRICKS.SQL("SELECT * FROM samples.bakehouse.sales_suppliers WHERE city = :city", M4:N4)
```

This formula runs a query that filters sales data by `longitude` and `latitude`, using the provided parameter values.
