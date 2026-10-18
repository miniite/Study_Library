---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/using_python"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Python with standalone pipelines

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python)

<!-- explainer:start -->
> **From Microsoft Learn** - Create and refresh standalone materialized views and streaming tables from a Python notebook, either with the pipelines decorators or with SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Creating and refreshing standalone materialized views and streaming tables from a notebook on serverless general compute is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types) and available in select regions. See [Notebooks](<../compute.md#notebooks>).

You can create and refresh standalone materialized views and streaming tables from a notebook using Python. This lets you manage standalone pipelines alongside your other Python-based notebook workflows.

There are two ways to do this:

- Define the table with the `pyspark.pipelines` decorators, `@dp.materialized_view` and `@dp.table`. Use this when the logic is easier to express as DataFrame code. See [Define tables with the pipelines decorators](#decorators).
- Submit the same SQL statements a Databricks SQL warehouse runs by passing them to `spark.sql()`. This gives you the full standalone materialized view and streaming table SQL surface, including `REFRESH` statements and refresh schedules. See [Submit SQL statements with `spark.sql()`](#spark-sql).

Python source for standalone pipelines requires a notebook attached to **serverless general compute**. You can't use Python to create or refresh standalone pipelines from a Databricks SQL warehouse, because a warehouse runs SQL statements, not Python notebooks. To use a SQL warehouse instead, see [Use standalone materialized views](<../materialized/_index.md>) and [Use standalone streaming tables](<../streaming/_index.md>).

## Sections (read in order)

1. [Requirements + Define tables with the pipelines decorators](<01_Requirements_Define_tables_with_th.md>)
2. [Submit SQL statements with `spark.sql()`](<02_Submit_SQL_statements_with_spark_s.md>)
3. [Limitations](<03_Limitations.md>)
