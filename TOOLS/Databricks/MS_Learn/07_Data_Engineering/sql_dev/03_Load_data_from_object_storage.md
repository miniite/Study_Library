---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_dev/03_Load_data_from_object_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Lakeflow pipelines code with SQL - Load data from object storage

[← Create a streaming table with SQL](<02_Create_a_streaming_table_with_SQL.md>) · [Query materialized views and streaming tables defined in your pipeline →](<04_Query_materialized_views_and_strea.md>) · section 3/4 of [Develop Lakeflow pipelines code with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Develop Lakeflow pipelines code in SQL: use `CREATE OR REFRESH` and the `STREAM` keyword to define materialized views and streaming tables from query results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines support loading data from all formats supported by Azure Databricks. See [Data format options](<../../06_Data_guides/formats.md>).

Note

These examples use data available under the `/databricks-datasets` automatically mounted to your workspace. Databricks recommends using volume paths or cloud URIs to reference data stored in cloud object storage. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

Databricks recommends using Auto Loader and streaming tables when configuring incremental ingestion workloads against data stored in cloud object storage. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

SQL uses the `read_files` function to invoke Auto Loader functionality. You must also use the `STREAM` keyword to configure a streaming read with `read_files`.

The following describes the syntax for `read_files` in SQL:

```
CREATE OR REFRESH STREAMING TABLE table_name
AS SELECT *
  FROM STREAM read_files(
    "<file-path>",
    [<option-key> => <option_value>, ...]
  )
```

Options for Auto Loader are key-value pairs. For details on supported formats and options, see [Options](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files#options).

The following example creates a streaming table from JSON files using Auto Loader:

```sql
CREATE OR REFRESH STREAMING TABLE ingestion_st
AS SELECT *
FROM STREAM read_files(
  "/databricks-datasets/retail-org/sales_orders",
  format => "json");
```

The `read_files` function also supports batch semantics to create materialized views. The following example uses batch semantics to read a JSON directory and create a materialized view:

```sql
CREATE OR REFRESH MATERIALIZED VIEW batch_mv
AS SELECT *
FROM read_files(
  "/databricks-datasets/retail-org/sales_orders",
  format => "json");
```

## Validate data with expectations

You can use expectations to set and enforce data quality constraints. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

The following code defines an expectation named `valid_data` that drops records that are null during data ingestion:

```sql
CREATE OR REFRESH STREAMING TABLE orders_valid(
  CONSTRAINT valid_date
  EXPECT (order_datetime IS NOT NULL AND length(order_datetime) > 0)
  ON VIOLATION DROP ROW
)
AS SELECT * FROM STREAM read_files("/databricks-datasets/retail-org/sales_orders");
```
