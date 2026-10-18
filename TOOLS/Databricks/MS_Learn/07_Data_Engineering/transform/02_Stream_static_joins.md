---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/transform/02_Stream_static_joins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/transform"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data with pipelines - Stream-static joins

[← Exclude tables from the target schema + Combine streaming tables and materialized views in a single pipeline](<01_Exclude_tables_from_the_target_sch.md>) · [Use MLflow models in pipelines →](<03_Use_MLflow_models_in_pipelines.md>) · section 2/4 of [Transform data with pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Declare transformations in Lakeflow pipelines with Apache Spark operations, UDFs, and MLflow models, including stream-static joins and incremental aggregations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/transform](https://learn.microsoft.com/en-us/azure/databricks/ldp/transform); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Stream-static joins are a good choice when denormalizing a continuous stream of append-only data with a primarily static dimension table.

With each pipeline update, new records from the stream are joined with the most current snapshot of the static table. If records are added or updated in the static table after corresponding data from the streaming table has been processed, the resultant records are not recalculated unless a full refresh is performed.

In pipelines configured for triggered execution, the static table returns results as of the time the update started. In pipelines configured for continuous execution, the most recent version of the static table is queried each time the table processes an update.

The following is an example of a stream-static join:

### Python

```python
@dp.table
def customer_sales():
  return spark.readStream.table("sales").join(spark.read.table("customers"), ["customer_id"], "left")
```

### SQL

```sql
CREATE OR REFRESH STREAMING TABLE customer_sales
AS SELECT * FROM STREAM(sales)
  LEFT JOIN customers USING (customer_id)
```

## Calculate aggregates efficiently

You can use streaming tables to incrementally calculate simple distributive aggregates like count, min, max, or sum, and algebraic aggregates like average or standard deviation. Databricks recommends incremental aggregation for queries with a limited number of groups, such as a query with a `GROUP BY country` clause. Only new input data is read with each update.

To learn more about writing pipeline queries that perform incremental aggregations, see [Perform windowed aggregations with watermarks](<../stateful_processing/_index.md>).
