---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_dev/02_Create_a_streaming_table_with_SQL"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Lakeflow pipelines code with SQL - Create a streaming table with SQL

[← Basics of SQL for pipeline development](<01_Basics_of_SQL_for_pipeline_develop.md>) · [Load data from object storage →](<03_Load_data_from_object_storage.md>) · section 2/4 of [Develop Lakeflow pipelines code with SQL](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Develop Lakeflow pipelines code in SQL: use `CREATE OR REFRESH` and the `STREAM` keyword to define materialized views and streaming tables from query results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following code example demonstrates the basic syntax for creating a streaming table with SQL. When reading a source for a streaming table, the `STREAM` keyword indicates to use streaming semantics for the source. Do not use the `STREAM` keyword when creating a materialized view:

```sql
CREATE OR REFRESH STREAMING TABLE basic_st
AS SELECT * FROM STREAM samples.nyctaxi.trips;
```

Note

Use the STREAM keyword to use streaming semantics to read from the source. If the read encounters a change or deletion to an existing record, an error is thrown. It is safest to read from static or append-only sources. To ingest data that has change commits, you can use the `skipChangeCommits` option to handle errors.

Example:

```sql
CREATE OR REFRESH STREAMING TABLE basic_st
AS SELECT * FROM STREAM samples.nyctaxi.trips WITH (SKIPCHANGECOMMITS);
```
