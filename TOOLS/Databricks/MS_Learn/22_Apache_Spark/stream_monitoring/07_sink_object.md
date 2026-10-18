---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring/07_sink_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks - sink object

[← sources object](<06_sources_object.md>) · [Examples - Example Kafka-to-Kafka StreamingQueryListener event →](<08_Examples_Example_Kafka_to_Kafka_St.md>) · section 7/12 of [Monitoring Structured Streaming queries on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/12)** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Object type**: `SinkProgress`

| Fields | Description |
| --- | --- |
| `sink.description` | The description of the sink, detailing the specific sink implementation being used. |
| `sink.numOutputRows` | The number of output rows. Different sink types may have different behaviors or restrictions for the values. See the specific supported types |
| `sink.metrics` | `ju.Map[String, String]` of sink metrics. |

Currently, Azure Databricks provides two specific `sink` object implementations:

| Sink type | Details |
| --- | --- |
| Delta Lake table | See [Delta sink object](#sink-delta). |
| Apache Kafka topic | See [Kafka sink object](#sink-kafka). |

The `sink.metrics` field behaves the same for both variants of the `sink` object.

### Delta Lake sink object

| Fields | Description |
| --- | --- |
| `sink.description` | The description of the Delta sink, detailing the specific Delta sink implementation being used. For example: `”DeltaSink[table]”`. |
| `sink.numOutputRows` | The number of rows is always `-1` because Spark can't infer output rows for DSv1 sinks, which is the classification for the Delta Lake sink. |

### Apache Kafka sink object

| Fields | Description |
| --- | --- |
| `sink.description` | The description of the Kafka sink to which the streaming query is writing, detailing the specific Kafka sink implementation being used. For example: `”org.apache.spark.sql.kafka010.KafkaSourceProvider$KafkaTable@e04b100”`. |
| `sink.numOutputRows` | The number of rows that were written to the output table or sink as part of the micro-batch. For some situations, this value can be “-1” and generally can be interpreted as “unknown”. |
