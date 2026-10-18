---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_dev/03_Load_data_from_object_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipeline code with Python - Load data from object storage

[← Create a materialized view or streaming table with Python](<02_Create_a_materialized_view_or_stre.md>) · [Query materialized views and streaming tables defined in your pipeline →](<04_Query_materialized_views_and_strea.md>) · section 3/5 of [Develop pipeline code with Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Write Lakeflow pipelines code in Python with `pyspark.pipelines`: define materialized views and streaming tables as decorated functions that return DataFrames.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines support loading data from all formats supported by Azure Databricks. See [Data format options](<../../06_Data_guides/formats.md>).

Note

These examples use data available under the `/databricks-datasets` automatically mounted to your workspace. Databricks recommends using volume paths or cloud URIs to reference data stored in cloud object storage. See [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>).

Databricks recommends using Auto Loader and streaming tables when configuring incremental ingestion workloads against data stored in cloud object storage. See [What is Auto Loader?](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/).

The following example creates a streaming table from JSON files using Auto Loader:

```python
from pyspark import pipelines as dp

@dp.table()
def ingestion_st():
  return (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load("/databricks-datasets/retail-org/sales_orders")
  )
```

The following example uses batch semantics to read a JSON directory and create a materialized view:

```python
from pyspark import pipelines as dp

@dp.materialized_view()
def batch_mv():
  return spark.read.format("json").load("/databricks-datasets/retail-org/sales_orders")
```

## Validate data with expectations

You can use expectations to set and enforce data quality constraints. See [Manage data quality with pipeline expectations](<../expectations/_index.md>).

The following code uses `@dp.expect_or_drop` to define an expectation named `valid_date` that drops records that are null during data ingestion:

```python
from pyspark import pipelines as dp

@dp.table()
@dp.expect_or_drop("valid_date", "order_datetime IS NOT NULL AND length(order_datetime) > 0")
def orders_valid():
  return (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load("/databricks-datasets/retail-org/sales_orders")
  )
```
