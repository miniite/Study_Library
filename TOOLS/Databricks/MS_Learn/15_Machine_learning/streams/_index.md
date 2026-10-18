---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream

**Learn page, split into 8 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Stream represents an external streaming data source, such as Apache Kafka. Streams store connection details, authentication, schemas, and ingestion configuration. After a stream is created, you can reference it using [Feature View](<../feature_views/_index.md>) definitions to create real-time streaming features.

Streams have three-part names (`catalog.schema.stream_name`). Access to a Stream is governed by its associated ingestion table. See  [Ingestion and backfill](#ingestion-and-backfill) for details.

## Sections (read in order)

1. [Requirements + Create a stream](<01_Requirements_Create_a_stream.md>)
2. [Apache Kafka](<02_Apache_Kafka.md>)
3. [Schema configuration](<03_Schema_configuration.md>)
4. [Schema registry](<04_Schema_registry.md>)
5. [Filter records by type](<05_Filter_records_by_type.md>)
6. [Ingestion and backfill](<06_Ingestion_and_backfill.md>)
7. [Exclude columns from a Stream](<07_Exclude_columns_from_a_Stream.md>)
8. [Manage streams](<08_Manage_streams.md>)
