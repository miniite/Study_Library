---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/stream_monitoring"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitoring Structured Streaming queries on Azure Databricks

**Learn page, split into 12 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to monitor Structured Streaming applications on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/stream-monitoring); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides built-in monitoring for Structured Streaming applications through the Spark UI under the **Streaming** tab.

## Sections (read in order)

1. [Distinguish Structured Streaming queries in the Spark UI + Push Structured Streaming metrics to external services](<01_Distinguish_Structured_Streaming_q.md>)
2. [Defining observable metrics in Structured Streaming](<02_Defining_observable_metrics_in_Str.md>)
3. [StreamingQueryListener object metrics](<03_StreamingQueryListener_object_metr.md>)
4. [stateOperators object](<04_stateOperators_object.md>)
5. [StateOperatorProgress.customMetrics object](<05_StateOperatorProgress_customMetric.md>)
6. [sources object](<06_sources_object.md>)
7. [sink object](<07_sink_object.md>)
8. [Examples - Example Kafka-to-Kafka StreamingQueryListener event](<08_Examples_Example_Kafka_to_Kafka_St.md>)
9. [Examples - Example Delta Lake-to-Delta Lake StreamingQueryListener event](<09_Examples_Example_Delta_Lake_to_Del.md>)
10. [Examples - Example Kinesis-to-Delta Lake StreamingQueryListener event](<10_Examples_Example_Kinesis_to_Delta.md>)
11. [Examples - Example Kafka+Delta Lake-to-Delta Lake StreamingQueryListener event](<11_Examples_Example_Kafka_Delta_Lake.md>)
12. [Examples - Example rate source to Delta Lake StreamingQueryListener event](<12_Examples_Example_rate_source_to_De.md>)
