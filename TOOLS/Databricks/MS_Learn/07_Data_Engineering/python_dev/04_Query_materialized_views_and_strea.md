---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/python_dev/04_Query_materialized_views_and_strea"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Develop pipeline code with Python - Query materialized views and streaming tables defined in your pipeline

[← Load data from object storage](<03_Load_data_from_object_storage.md>) · [Create tables in a `for` loop →](<05_Create_tables_in_a_for_loop.md>) · section 4/5 of [Develop pipeline code with Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Write Lakeflow pipelines code in Python with `pyspark.pipelines`: define materialized views and streaming tables as decorated functions that return DataFrames.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/python-dev); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following example defines four datasets:

- A streaming table named `orders` that loads JSON data.
- A materialized view named `customers` that loads CSV data.
- A materialized view named `customer_orders` that joins records from the `orders` and `customers` datasets, casts the order timestamp to a date, and selects the `customer_id`, `order_number`, `state`, and `order_date` fields.
- A materialized view named `daily_orders_by_state` that aggregates the daily count of orders for each state.

Note

When querying views or tables in your pipeline, you can specify the catalog and schema directly, or you can use the defaults configured in your pipeline. In this example, the `orders`, `customers`, and `customer_orders` tables are written and read from the default catalog and schema configured for your pipeline.

Legacy publishing mode uses the `LIVE` schema to query other materialized views and streaming tables defined in your pipeline. In new pipelines, the `LIVE` schema syntax is silently ignored. See [LIVE schema (legacy)](<../live_schema.md>).

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

@dp.table()
@dp.expect_or_drop("valid_date", "order_datetime IS NOT NULL AND length(order_datetime) > 0")
def orders():
  return (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "json")
    .load("/databricks-datasets/retail-org/sales_orders")
  )

@dp.materialized_view()
def customers():
    return spark.read.format("csv").option("header", True).load("/databricks-datasets/retail-org/customers")

@dp.materialized_view()
def customer_orders():
  return (spark.read.table("orders")
    .join(spark.read.table("customers"), "customer_id")
      .select("customer_id",
        "order_number",
        "state",
        col("order_datetime").cast("int").cast("timestamp").cast("date").alias("order_date"),
      )
  )

@dp.materialized_view()
def daily_orders_by_state():
    return (spark.read.table("customer_orders")
      .groupBy("state", "order_date")
      .count().withColumnRenamed("count", "order_count")
    )
```
