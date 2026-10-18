---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_dev/02_Create_a_materialized_view_or_stre"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipeline code with Python - Create a materialized view or streaming table with Python

[← Basics of Python for pipeline development](<01_Basics_of_Python_for_pipeline_deve.md>) · [Load data from object storage →](<03_Load_data_from_object_storage.md>) · section 2/5 of [Develop pipeline code with Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Write Lakeflow pipelines code in Python with `pyspark.pipelines`: define materialized views and streaming tables as decorated functions that return DataFrames.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `@dp.table` to create a streaming table from the results of a streaming read. Use `@dp.materialized_view` to create a materialized view from the results of a batch read.

By default, materialized view and streaming table names are inferred from function names. The following code example shows the basic syntax for creating a materialized view and streaming table:

Note

Both functions reference the same table in the `samples` catalog and use the same decorator function. These examples highlight that the only difference in the basic syntax for materialized views and streaming tables is using `spark.read` versus `spark.readStream`.

Not all data sources support streaming reads. Some data sources should always be processed with streaming semantics.

```python
from pyspark import pipelines as dp

@dp.materialized_view()
def basic_mv():
  return spark.read.table("samples.nyctaxi.trips")

@dp.table()
def basic_st():
  return spark.readStream.table("samples.nyctaxi.trips")
```

Optionally, you can specify the table name using the `name` argument in the `@dp.table` decorator. The following example demonstrates this pattern for a materialized view and streaming table:

```python
from pyspark import pipelines as dp

@dp.materialized_view(name = "trips_mv")
def basic_mv():
  return spark.read.table("samples.nyctaxi.trips")

@dp.table(name = "trips_st")
def basic_st():
  return spark.readStream.table("samples.nyctaxi.trips")
```
