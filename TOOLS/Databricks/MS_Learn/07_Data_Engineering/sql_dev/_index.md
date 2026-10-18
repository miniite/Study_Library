---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/sql_dev"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop Lakeflow pipelines code with SQL

**Learn page, split into 4 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev)

<!-- explainer:start -->
> **From Microsoft Learn** - Develop Lakeflow pipelines code in SQL: use `CREATE OR REFRESH` and the `STREAM` keyword to define materialized views and streaming tables from query results.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/sql-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines introduce several new SQL keywords and functions for defining materialized views and streaming tables in pipelines. SQL support for developing pipelines builds upon the basics of Spark SQL and adds support for Structured Streaming functionality.

Users familiar with PySpark DataFrames might prefer developing pipeline code with Python. Python supports more extensive testing and operations that are challenging to implement with SQL, such as metaprogramming operations. See [Develop pipeline code with Python](<../python_dev/_index.md>). For help deciding between the two interfaces, see [Choose between SQL and Python](<../sql_vs_python.md>).

For a full reference of pipeline SQL syntax, see [Pipeline SQL language reference](<../sql_ref.md>).

## Sections (read in order)

1. [Basics of SQL for pipeline development](<01_Basics_of_SQL_for_pipeline_develop.md>)
2. [Create a streaming table with SQL](<02_Create_a_streaming_table_with_SQL.md>)
3. [Load data from object storage](<03_Load_data_from_object_storage.md>)
4. [Query materialized views and streaming tables defined in your pipeline](<04_Query_materialized_views_and_strea.md>)
