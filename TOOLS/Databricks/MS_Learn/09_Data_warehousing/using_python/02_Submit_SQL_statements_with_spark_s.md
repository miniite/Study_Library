---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/using_python/02_Submit_SQL_statements_with_spark_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Python with standalone pipelines - Submit SQL statements with `spark.sql()`

[← Requirements + Define tables with the pipelines decorators](<01_Requirements_Define_tables_with_th.md>) · [Limitations →](<03_Limitations.md>) · section 2/3 of [Use Python with standalone pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Create and refresh standalone materialized views and streaming tables from a Python notebook, either with the pipelines decorators or with SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In a Python notebook, pass the same statements you would run from a Databricks SQL warehouse to `spark.sql()`. The standalone materialized view and streaming table syntax is identical; only the way you submit the statement differs. As with a warehouse, each `CREATE` or `REFRESH` statement runs a serverless pipeline to process the operation.

The `spark` session is available by default in Azure Databricks notebooks, so no import is required.

### Create a materialized view

The following example creates the materialized view `mv1` from the base table `base_table1`:

```python
spark.sql("""
  CREATE OR REPLACE MATERIALIZED VIEW mv1
  AS SELECT
    date,
    sum(sales) AS sum_of_sales
  FROM base_table1
  GROUP BY date
""")
```

For full `CREATE MATERIALIZED VIEW` details, such as scheduled and triggered refreshes, see [Create a materialized view](<../materialized/_index.md>).

### Create a streaming table

The following example creates the streaming table `sales` from the `raw_data` table:

```python
spark.sql("""
  CREATE OR REFRESH STREAMING TABLE sales
  AS SELECT product, price FROM STREAM raw_data
""")
```

For full `CREATE STREAMING TABLE` details, including loading files with Auto Loader and scheduling, see [Use standalone streaming tables](<../streaming/_index.md>).

### Refresh a materialized view or streaming table

Use a `REFRESH` statement to update a standalone table with the latest data from its source:

```python
spark.sql("REFRESH MATERIALIZED VIEW mv1")
spark.sql("REFRESH STREAMING TABLE sales")
```

On serverless general compute, refreshes are synchronous. Asynchronous refreshes (the `ASYNC` keyword) are not supported. See [Serverless general compute](<../compute.md#serverless-general-compute>).

### Parameterize statements

To pass values from your Python code into a statement instead of hardcoding them, use named parameter markers in the SQL and supply their values through the `args` argument of `spark.sql()`. Use a marker such as `:min_sales` directly for literal values. Wrap the marker in `IDENTIFIER()` only when the parameter is an object name, such as a table, view, or schema, because identifiers can't be substituted as plain string values.

The following example parameterizes both the materialized view name and a filter value:

```python
mv_name = "main.sales.regional_sales"
min_sales = 1000

spark.sql("""
  CREATE OR REPLACE MATERIALIZED VIEW IDENTIFIER(:mv)
  AS SELECT
    region,
    sum(sales) AS sum_of_sales
  FROM base_table1
  WHERE sales > :min_sales
  GROUP BY region
""", args={
  "mv": mv_name,
  "min_sales": min_sales,
})
```

For more information, see [Parameter markers](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-parameter-marker) and [IDENTIFIER clause](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-names-identifier-clause).

### Run other statements

You can run any standalone materialized view or streaming table statement from a Python notebook by passing it to `spark.sql()`, including statements to schedule refreshes, alter a table, or drop a table. To understand how to use materialized views and streaming tables, including SQL syntax, see [Use standalone materialized views](<../materialized/_index.md>) and [Use standalone streaming tables](<../streaming/_index.md>).
