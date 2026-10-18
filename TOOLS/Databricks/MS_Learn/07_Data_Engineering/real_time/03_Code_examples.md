---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/real_time/03_Code_examples"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use real-time mode in Lakeflow pipelines - Code examples

[← Configure real-time mode](<02_Configure_real_time_mode.md>) · [Operator support →](<04_Operator_support.md>) · section 3/4 of [Use real-time mode in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Configure real-time mode in Lakeflow pipelines to achieve sub-second latency for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Kafka to Kafka

Read from a Kafka topic and write to a Kafka output target:

```python
from pyspark import pipelines as dp

dp.create_sink("kafka_output_sink", "kafka", {
    "kafka.bootstrap.servers": broker_address,
    "topic": output_topic,
})

@dp.update_flow(
    name="kafka_rtm_flow",
    target="kafka_output_sink",
    spark_conf={
        "pipelines.trigger": "RealTime",
        "pipelines.trigger.interval": "5 minutes",
    }
)
def kafka_rtm_flow():
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", broker_address)
            .option("subscribe", input_topic)
            .option("startingOffsets", "latest")
            .load()
            .selectExpr("CAST(key AS STRING)", "CAST(value AS STRING)", "timestamp")
    )
```

### Enrich with a broadcast join

Join a Kafka stream against a static lookup table. Only broadcast (stream-to-static) joins are supported. Stream-to-stream joins are not supported in real-time mode.

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import broadcast, expr

dp.create_sink("enriched_output_sink", "kafka", {
    "kafka.bootstrap.servers": broker_address,
    "topic": enriched_output_topic,
})

@dp.update_flow(
    name="enriched_events_flow",
    target="enriched_output_sink",
    spark_conf={
        "pipelines.trigger": "RealTime",
        "pipelines.trigger.interval": "5 minutes",
    }
)
def enriched_events():
    lookup = spark.read.table("catalog.schema.lookup_table")
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", broker_address)
            .option("subscribe", input_topic)
            .load()
            .withColumn("event_key", expr("CAST(value AS STRING)"))
            .join(broadcast(lookup), expr("event_key = lookup_key"))
            .select("event_key", "lookup_value", "timestamp")
    )
```

### Aggregation

Count events by key using a stateful `groupBy`. Set `spark.sql.shuffle.partitions` to match the input partition count for stateful operations:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col

dp.create_sink("event_counts_sink", "kafka", {
    "kafka.bootstrap.servers": broker_address,
    "topic": output_topic,
})

@dp.update_flow(
    name="event_counts_flow",
    target="event_counts_sink",
    spark_conf={
        "pipelines.trigger": "RealTime",
        "pipelines.trigger.interval": "5 minutes",
        "spark.sql.shuffle.partitions": "8",
    }
)
def event_counts():
    return (
        spark.readStream
            .format("kafka")
            .option("kafka.bootstrap.servers", broker_address)
            .option("subscribe", input_topic)
            .load()
            .selectExpr("CAST(key AS STRING) AS event_type", "timestamp")
            .groupBy(col("event_type"))
            .count()
    )
```

## Supported sources and sinks

| Connector | As source | As sink | Notes |
| --- | --- | --- | --- |
| Apache Kafka | ✓ | ✓ | — |
| Azure Event Hubs (Kafka connector) | ✓ | ✓ | Uses the Kafka-compatible interface. |
| Delta | Not supported | Not supported | — |

## Compute sizing

You can run one real-time pipeline per compute resource if the compute has enough task slots. Available task slots must cover all tasks across all query stages.

| Pipeline type | Configuration | Required task slots |
| --- | --- | --- |
| Single-stage stateless (Kafka source + sink) | `maxPartitions` = 8 | 8 |
| Two-stage stateful (Kafka source + shuffle) | `maxPartitions` = 8, shuffle partitions = 20 | 28 (8 + 20) |
| Three-stage (Kafka source + two shuffles) | `maxPartitions` = 8, two shuffle stages of 20 each | 48 (8 + 20 + 20) |

If you don't set `maxPartitions`, use the number of partitions in the Kafka topic.
