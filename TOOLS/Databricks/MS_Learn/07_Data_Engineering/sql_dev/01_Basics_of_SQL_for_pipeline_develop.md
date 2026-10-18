---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_dev/01_Basics_of_SQL_for_pipeline_develop"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Lakeflow pipelines code with SQL - Basics of SQL for pipeline development

[← overview](<_index.md>) · [Create a streaming table with SQL →](<02_Create_a_streaming_table_with_SQL.md>) · section 1/4 of [Develop Lakeflow pipelines code with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Develop Lakeflow pipelines code in SQL: use `CREATE OR REFRESH` and the `STREAM` keyword to define materialized views and streaming tables from query results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL code that creates pipeline datasets uses the `CREATE OR REFRESH` syntax to define materialized views and streaming tables against query results.

The `STREAM` keyword indicates if the data source referenced in a `SELECT` clause should be read with streaming semantics.

Reads and writes default to the catalog and schema specified during pipeline configuration. See [Set the target catalog and schema](<../target_schema.md>).

Pipeline source code critically differs from SQL scripts: a pipeline evaluates all dataset definitions across all its source files and builds a dataflow graph before any queries are run. The order of queries appearing in the source files defines the order of code evaluation, but not the order of query execution.

## Create a materialized view with SQL

The following code example demonstrates the basic syntax for creating a materialized view with SQL:

```sql
CREATE OR REFRESH MATERIALIZED VIEW basic_mv
AS SELECT * FROM samples.nyctaxi.trips;
```
