---
id: "TOOLS/Databricks/MS_Learn/09_Data_warehousing/using_python/01_Requirements_Define_tables_with_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/09_Data_warehousing"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use Python with standalone pipelines - Requirements + Define tables with the pipelines decorators

[← overview](<_index.md>) · [Submit SQL statements with `spark.sql()` →](<02_Submit_SQL_statements_with_spark_s.md>) · section 1/3 of [Use Python with standalone pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Create and refresh standalone materialized views and streaming tables from a Python notebook, either with the pipelines decorators or with SQL statements.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python](https://learn.microsoft.com/en-us/azure/databricks/sql/mv-st/using-python); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

To create and refresh standalone pipelines with Python, you need a notebook attached to serverless general compute on Databricks Runtime 18.1 or above. For the complete list of requirements, including regional availability and permissions, see [Notebooks](<../compute.md#notebooks>).

You can define a standalone materialized view or streaming table with the same decorators you use in a Lakeflow pipeline. Each decorated function defines one table. When you run the cell, Azure Databricks creates the table and runs a serverless pipeline to populate it. The cell returns when the update finishes.

Warning

The pipelines decorators require [serverless environment version](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/) 5 or above.

### Define a materialized view

Use `@dp.materialized_view` on a function that returns a batch DataFrame. The following example creates the materialized view `daily_booking_revenue` from the `bookings` table in the [Wanderbricks sample dataset](<../../06_Data_guides/wanderbricks_dataset.md>):

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F

@dp.materialized_view(name="main.default.daily_booking_revenue")
def daily_booking_revenue():
  return (
    spark.read.table("samples.wanderbricks.bookings")
    .groupBy("check_in")
    .agg(F.sum("total_amount").alias("total_revenue"))
  )
```

To define a table from a streaming read, use `@dp.table` instead.

### Define a streaming table

Use `@dp.table` on a function that returns a streaming DataFrame. The following example creates the streaming table `bookings_raw` from a streaming read of the same `bookings` table:

```python
from pyspark import pipelines as dp

@dp.table(name="main.default.bookings_raw")
def bookings_raw():
  return spark.readStream.table("samples.wanderbricks.bookings").select("booking_id", "property_id", "total_amount")
```

If the function returns a batch DataFrame, `@dp.table` creates a materialized view instead. The one exception is `replace_where`, which always results in a streaming table. The following example keeps daily revenue for check-ins on or after July 1, 2025 up to date, without recomputing earlier dates:

```python
from pyspark import pipelines as dp
from pyspark.sql import functions as F

@dp.table(
  name="main.default.booking_revenue_rw",
  replace_where=F.col("check_in") >= F.to_date(F.lit("2025-07-01")),
)
def booking_revenue_rw():
  return (
    spark.read.table("samples.wanderbricks.bookings")
    .groupBy("check_in")
    .agg(F.sum("total_amount").alias("total_revenue"))
  )
```

Each run deletes the rows matching the predicate and recomputes only that range. See [Batch processing with REPLACE WHERE flows](<../../07_Data_Engineering/flows_replace_where/_index.md>).

### Refresh a table

To refresh a table you defined with a decorator, run the code that defines it again, for example by re-running the notebook cell, running the whole notebook, or running the notebook as a job. Each run creates the table if it doesn't exist and refreshes it if it does.

To reprocess all data available in the source, pass `full_refresh=True` on either decorator:

```python
@dp.table(name="main.default.bookings_raw", full_refresh=True)
def bookings_raw():
  return spark.readStream.table("samples.wanderbricks.bookings").select("booking_id", "property_id", "total_amount")
```

You can't use a `REFRESH` statement on a table defined with a decorator, or schedule refreshes with `SCHEDULE` or `TRIGGER ON UPDATE`. To refresh on a schedule, define the table in SQL, or schedule the notebook as a job. See [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>).

### Configure the table

The decorators accept the same common dataset parameters that they accept inside a pipeline, including `comment`, `table_properties`, `partition_cols`, `cluster_by`, `schema`, and `spark_conf`:

```python
@dp.materialized_view(
  name="main.default.daily_booking_revenue",
  comment="Daily booking revenue.",
  table_properties={"quality": "gold"},
  cluster_by=["check_in"],
)
def daily_booking_revenue():
  return (
    spark.read.table("samples.wanderbricks.bookings")
    .groupBy("check_in")
    .agg(F.sum("total_amount").alias("total_revenue"))
  )
```

For the parameter list, see [materialized\_view](<../../07_Data_Engineering/ldp_python_ref_materialized_view.md>) and [table](<../../07_Data_Engineering/ldp_python_ref_table.md>).

`private=True` is not supported, because a private table can only be read by other datasets in the same pipeline.

### Unsupported APIs

A standalone table is a single dataset with a single flow, so the APIs that describe relationships between datasets aren't available. The following raise an error outside a pipeline:

- `@dp.temporary_view` and `dp.create_streaming_table`
- `@dp.append_flow` and other additional flows
- `dp.create_auto_cdc_flow` and `dp.create_auto_cdc_from_snapshot_flow`
- `@dp.replace_flow` and the `replace_using` parameter, which define REPLACE USING flows. See [Partial snapshot replacement with REPLACE USING flows](<../../07_Data_Engineering/flows_replace_using/_index.md>).
- `dp.create_sink`
- Expectations, such as `@dp.expect` and `@dp.expect_or_fail`

To use these, author a Lakeflow pipeline instead. See [Develop pipeline code with Python](<../../07_Data_Engineering/python_dev/_index.md>).
