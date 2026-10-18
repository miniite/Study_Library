---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/fan_in_fan_out/03_Implement_fan_out"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fan-in and fan-out architecture in Lakeflow pipelines - Implement fan-out

[← Implement fan-in with append flows](<02_Implement_fan_in_with_append_flows.md>) · [overview ↑](<_index.md>) · section 3/3 of [Fan-in and fan-out architecture in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Implement fan-in and fan-out patterns in Lakeflow pipelines with append flows, for loops, independent flows, and foreach\_batch\_sink for custom routing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out](https://learn.microsoft.com/en-us/azure/databricks/data-engineering/fan-in-fan-out); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Fan-out pipelines distribute data from one source to multiple outputs. Lakeflow pipelines support three approaches depending on your use case.

### Use for loops for generalized logic

If your ETL logic is identical across multiple targets, use Python for loops to dynamically generate multiple tables through parameterized loops. This avoids repetitive coding and simplifies pipeline scaling through configuration.

Important

Each generated flow or table processes the entire source dataset independently. For sources with shared throughput or read capacity limits, such as Kafka, this can significantly impact performance. Evaluate the approach carefully for such sources before using it.

```python
regions = ["US", "EU", "APAC"]

for region in regions:
    @dp.materialized_view(name=f"orders_{region.lower()}_filtered")
    def filtered_orders(region_filter=region):
        return spark.read.table("combined_orders").filter(f"region = '{region_filter}'")
```

### Use independent flows for target-specific logic

When ETL transformations vary significantly per target, implement independent data flows. This approach has precise control and optimized performance tailored to each use case.

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

# Grouped output
@dp.materialized_view(name="orders_sink")
def region_orders():
    df = spark.read.table("combined_orders").groupBy("region").count()
    # Add additional logic here
    return df

# BI materialized view
@dp.materialized_view(name="orders_bi_materialized")
def orders_bi():
    return spark.read.table("combined_orders").select("order_id", "amount", "region")

# ML feature table
@dp.materialized_view(name="orders_ml_features")
def orders_ml():
    return (
        spark.read.table("combined_orders")
        .withColumn("high_value_order", col("amount") > 1000)
        .select("order_id", "high_value_order", "region")
    )
```

### Use ForEachBatch for custom routing

Important

`foreach_batch_sink` is available in Public Preview via the Lakeflow pipelines PREVIEW channel. See `channel` in [Pipeline configurations](<../properties/_index.md>).

The `foreach_batch_sink` applies custom logic to each micro-batch, enabling complex transformation, merging, or routing to multiple destinations, including those without built-in streaming support, such as JDBC sinks.

Important

Each batch runs multiple write operations independently. Failures in one operation do not automatically roll back previously successful writes. This can lead to partial or inconsistent data across targets, particularly when processing shared sources like Kafka. Design your pipelines with careful error handling and thorough testing. See [Use ForEachBatch to write to arbitrary data sinks in pipelines](<../for_each_batch/_index.md>).

```python
from pyspark import pipelines as dp

@dp.foreach_batch_sink(name="user_events_feb")
def user_events_handler(batch_df, batch_id):
    # Write to Delta table
    batch_df.write.format("delta").mode("append").saveAsTable("my_catalog.my_schema.my_delta_table")

    # Write to JSON files
    batch_df.write.format("json").mode("append").save("/Volumes/path/to/json_target")

@dp.append_flow(target="user_events_feb", name="user_events_flow")
def read_user_events():
    return (
        spark.readStream.format("cloudFiles")
        .option("cloudFiles.format", "json")
        .load("/data/incoming/events")
    )
```

### Common ForEachBatch patterns

The `foreach_batch_sink` supports multiple patterns. Some common patterns include:

- **Single flow to multi-destination sink**: A single `append_flow` reads from a streaming source and routes data to a `foreach_batch_sink`. The sink handles writing to multiple destinations (for example, Delta, JSON, and external systems). This is ideal for straightforward multi-output use cases with shared transformation logic.
- **Multiple flows into a unified sink**: Multiple `append_flow` sources (for example, different directories, formats, Kafka topics, or external APIs) merge into a single `foreach_batch_sink`. This centralizes common transformation logic, output management, and error handling. Because only one checkpoint needs to be maintained, this approach reduces coordination complexity significantly. It is particularly useful when handling message queues such as Kafka or external APIs.
- **One flow to one sink (many independent pairs)**: Each `append_flow` has a dedicated `foreach_batch_sink`, establishing clear, isolated relationships between single sources and their targets. This is ideal for pipelines with many independent streams requiring unique processing logic, simplified troubleshooting, and isolated error handling.

In practice, these approaches often complement each other. For example, use loops to generate multiple append flows dynamically for large-scale fan-in scenarios, then distribute results using loops or `foreach_batch_sink` for fan-out.

## Best practices

- Append flows require that source schemas align with the target streaming table to prevent processing errors. Use Lakeflow pipelines schema expectations to detect and handle exceptions proactively, ensuring schema consistency throughout the pipeline.
- Keep for loop logic well-defined and straightforward.
- Name each flow and table clearly to maintain readability.
- Monitor resource utilization to scale efficiently and avoid performance bottlenecks.
- When writing to message queues, use one `foreach_batch_sink` with a single `append_flow` that consolidates all input streams. This simplifies downstream state and checkpoint management.

## Limitations

- The Lakeflow pipelines lineage UI might not show metrics and flow-level metadata for new append flow sources.
- Expand rather than reduce the list of values used in a for loop. If a previously defined dataset is omitted in subsequent pipeline runs, it is automatically dropped from the target schema, which causes unintended data loss.
