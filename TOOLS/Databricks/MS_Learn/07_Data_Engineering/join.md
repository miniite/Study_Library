---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/join"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/transform/join"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with joins on Azure Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/transform/join)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn common patterns for joining datasets on Azure Databricks with batch or stream processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/transform/join](https://learn.microsoft.com/en-us/azure/databricks/transform/join); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks supports ANSI standard join syntax. This page describes differences between joins with batch and stream processing.

Note

Databricks also supports standard syntax for the set operators `UNION`, `INTERSECT`, and `EXCEPT`. See [Set operators](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-setops).

## Differences between streaming and batch joins

Joins on Azure Databricks are either stateful or stateless.

All batch joins are stateless joins. Results process immediately and reflect data at the time the query runs. Each time the query executes, new results are calculated based on the specified source data. See [Batch joins](#batch).

Joins between two streaming data sources are stateful. In stateful joins, Azure Databricks tracks information about the data sources and the results and iteratively updates the results. Stateful joins can provide powerful solutions for online data processing, but can be difficult to implement effectively. They have complex operational semantics depending on the output mode, trigger interval, and watermark. See [Stream-stream joins](#stream-stream).

Stream-static joins are stateless, but provide a good option for joining an incremental data source (such as a facts table) with a static data source (such as a slowly-changing dimensional table). Rather than joining all records from both sides each time a query executes, only newly received records from the streaming source are joined with the current version of the static table. See [Stream-static joins](#stream-static).

## Batch joins

Azure Databricks supports standard SQL join syntax, including inner, outer, semi, anti, and cross joins. See [JOIN](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-join).

Note

Databricks recommends using a materialized view to optimize incremental computation of the results of an inner join. See [Materialized views](<materialized_views.md>).

## Stream-stream joins

Joining two streaming data sources can present significant challenges in managing state information and reasoning about results computation and output. Before implementing a stream-stream join, Databricks recommends developing a strong understanding of the operational semantics for stateful streaming, including how watermarks impact state management. See the following pages:

- [What is stateful streaming?](<../22_Apache_Spark/stateful_streaming.md>)
- [Apply watermarks to control data processing thresholds](<../22_Apache_Spark/watermarks/_index.md>)
- [Stream-Stream joins](<../22_Apache_Spark/examples_61aef0.md#stream-stream-joins>)

Databricks recommends specifying watermarks for both sides of all stream-stream joins. The following join types are supported:

- Inner joins
- Left outer joins
- Right outer joins
- Full outer joins
- Left semi joins

See the Apache Spark Structured Streaming documentation on [stream-stream joins](https://spark.apache.org/docs/latest/streaming/apis-on-dataframes-and-datasets.html#stream-stream-joins).

## Stream-static joins

Note

The described behavior for stream-static joins assumes that the static data is stored using Delta Lake.

A stream-static join joins the latest valid version of a Delta table (the static data) to a data stream using a stateless join.

When Azure Databricks processes a micro-batch of data in a stream-static join, the latest valid version of data from the static Delta table joins with the records present in the current micro-batch. Because the join is stateless, you don't need to configure watermarking and can process results with low latency. The data in the static Delta table used in the join should be slowly-changing.

Note

If you update the static table between runs, re-processing the same streaming data can produce different results. The output of a stream-static join is not deterministic if the static side of the join is changing because each micro-batch joins against the latest version of the static table at the time of processing

The following example joins the streaming `bookings` table to the static `users` table. It uses the `availableNow` trigger, which is compatible with serverless. See [Configure Structured Streaming trigger intervals](<../22_Apache_Spark/triggers.md>).

The example writes the output table and the stream's checkpoint to `main.example_output`, creating the schema and volume if they don't exist. To write somewhere else, change the `catalog` and `schema` values at the top of the example.

```python
catalog = "main"
schema = "example_output"

spark.sql(f"CREATE SCHEMA IF NOT EXISTS {catalog}.{schema}")
spark.sql(f"CREATE VOLUME IF NOT EXISTS {catalog}.{schema}.checkpoints")

checkpoint_path = f"/Volumes/{catalog}/{schema}/checkpoints/bookings_with_user_info"

streamingDF = spark.readStream.table("samples.wanderbricks.bookings")
staticDF = spark.read.table("samples.wanderbricks.users").select("user_id", "name", "country")

query = (streamingDF
  .join(staticDF, "user_id", "inner")
  .writeStream
  .option("checkpointLocation", checkpoint_path)
  .trigger(availableNow=True)
  .table(f"{catalog}.{schema}.bookings_with_user_info")
)
```

## Join hints on Azure Databricks

Apache Spark supports specifying join hints for range joins and skew joins. Hints for skew joins aren't necessary because Azure Databricks automatically optimizes these joins. See [Hints](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-qry-select-hints).

Hints for range joins can be useful if join performance is poor and you are performing inequality joins. Examples include joining on timestamp ranges or a range of clustering IDs. See [Range join optimization](<../21_Tables/range_join/_index.md>) and [Optimize join performance in Azure Databricks](<optimize_joins.md>).
