---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/spark_declarative_pipelines"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/spark-declarative-pipelines"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Apache Spark Declarative Pipelines

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/spark-declarative-pipelines)

<!-- explainer:start -->
> **From Microsoft Learn** - Lakeflow pipelines are built on Apache Spark™ Declarative Pipelines. Compare the capabilities both share and the production features Databricks adds on top.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/spark-declarative-pipelines](https://learn.microsoft.com/en-us/azure/databricks/ldp/concepts/spark-declarative-pipelines); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakeflow pipelines are built on Apache Spark™ Declarative Pipelines (SDP). Lakeflow pipelines run on the performance-optimized Databricks Runtime, and are interoperable with SDP. Because pipelines build on SDP rather than proprietary APIs, the transformation code you write stays portable to other SDP runtimes.

## What is Spark Declarative Pipelines?

Apache Spark Declarative Pipelines is a declarative framework for developing and running batch and streaming data pipelines in SQL and Python. SDP automates the orchestration and organizes the dependencies between the flows in your pipeline. SDP simplifies ingestion and transformation development, so that you do not have to focus on the mechanics of the orchestration of your data workflows.

Common use cases for SDP include:

- Batch data ingestion from sources such as cloud storage (Amazon S3, Azure ADLS Gen2, and Google Cloud Storage).
- Incremental data ingestion from message buses (such as Apache Kafka, Amazon Kinesis, Google Pub/Sub, Azure EventHub, and Apache Pulsar).
- Incremental batch and streaming transformations with stateless and stateful operators.

For more details on declarative data processing, see [Procedural vs. declarative data processing in Databricks](<procedural_vs_declarative.md>).

## How do Lakeflow pipelines extend SDP?

Lakeflow pipelines share the same declarative authoring model as SDP and add production features such as AUTO CDC, data quality expectations, and a queryable event log. This table compares the capabilities that Lakeflow pipelines share with SDP and the production features that Databricks adds on top. For a property-by-property mapping between the SDP project specification and pipeline configuration, see [Pipeline properties reference](<properties/_index.md>).

| Capability | SDP | Lakeflow pipelines |
| --- | --- | --- |
| Declarative pipelines in SQL and Python | ✓ | ✓ |
| Streaming tables | ✓ | ✓ |
| Materialized views | ✓ | ✓ |
| Temporary views | ✓ | ✓ |
| Append flows | ✓ | ✓ |
| Sinks (Delta, Apache Kafka, and Azure Event Hubs) | ✓ | ✓ |
| Automatic orchestration and dependency resolution | ✓ | ✓ |
| Pipeline code that is portable across SDP runtimes | ✓ | ✓ |
| [AUTO CDC](<cdc/_index.md>) (SCD Type 1 and SCD Type 2) and AUTO CDC from snapshot | — | ✓ |
| [Data quality expectations](<expectations/_index.md>) | — | ✓ |
| Queryable [event log](<monitor_event_logs/_index.md>) | — | ✓ |
| Update flows and `foreachBatch` sinks | — | ✓ |
| [Continuous mode](<real_time/_index.md>) | — | ✓ |

## Additional resources

- [Pipeline concepts](<concepts_e7919d/_index.md>)
- [Lakeflow pipelines Python language reference](<python_ref.md>)
- [Pipeline properties reference](<properties/_index.md>)
- [Procedural vs. declarative data processing in Databricks](<procedural_vs_declarative.md>)
