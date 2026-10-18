---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/best_practices/09_Optimize_pipeline_performance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Best practices for Lakeflow pipelines - Optimize pipeline performance

[← Streaming best practices](<08_Streaming_best_practices.md>) · [Monitor your pipelines →](<10_Monitor_your_pipelines.md>) · section 9/12 of [Best practices for Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/12)** - Recommended Lakeflow pipelines patterns: dataset types, declarative CDC, expectations, parameters, streaming, performance, CI/CD, and medallion architecture.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/](https://learn.microsoft.com/en-us/azure/databricks/ldp/best-practices/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Apply these techniques to reduce compute costs and speed up pipeline updates.

For more information, see [Materialized views](<../materialized_views.md>) and [Optimize stateful processing with watermarks](<../stateful_processing/_index.md>).

### Avoid small files

Triggering a pipeline too frequently on a low-volume source writes a large number of small files to cloud storage. Small files degrade read performance because each file requires a separate metadata lookup and I/O round trip, and cloud storage APIs throttle listing operations at scale. To avoid this, choose a trigger interval that matches your data volume: run triggered pipelines on a schedule that allows a meaningful amount of data to accumulate between updates, rather than continuously.

### Handle data skew

Data skew occurs when values in a join or groupBy key are unevenly distributed across partitions, causing a small number of tasks to process the majority of the data. This creates hotspots that increase end-to-end update time. Use liquid clustering to address skew in stored tables. For skew that occurs during in-flight computation, salt highly-skewed keys by appending a random bucket suffix before grouping and aggregating in two stages.

For more information, see [Use liquid clustering for data layout](#liquid-clustering).

### Use incremental refresh for materialized views

When you use a materialized view for a large aggregation, the pipeline attempts to incrementally refresh it, processing only the upstream changes since the last update rather than recomputing the full result set. Incremental refresh is significantly cheaper than rerunning the query from scratch on each pipeline trigger. To maximize the chance that a materialized view can be refreshed incrementally, write simple, deterministic aggregation queries and avoid constructs that prevent incremental processing, such as non-deterministic functions.

See [Incremental refresh for materialized views](<../incremental_refresh/_index.md>).

### Optimize joins

For joins where one side is a small dimension table, add a broadcast hint to instruct Spark to broadcast the smaller table to all executors instead of performing a shuffle join:

#### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW enriched_orders AS
SELECT /*+ BROADCAST(p) */ o.*, p.product_name, p.category
FROM orders o
JOIN products p ON o.product_id = p.product_id;
```

#### Python

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import broadcast

@dp.materialized_view
def enriched_orders():
    orders = spark.read.table("orders")
    products = spark.read.table("products")
    return orders.join(broadcast(products), "product_id")
```

For time-series proximity joins (for example, finding the nearest event within a time range), use a range join condition and ensure both sides have a watermark if joining streams, or consider pre-binning events into time buckets before joining.
