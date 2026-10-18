---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/streams/01_Requirements_Create_a_stream"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Set up a Stream - Requirements + Create a stream

[← overview](<_index.md>) · [Apache Kafka →](<02_Apache_Kafka.md>) · section 1/8 of [Set up a Stream](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - Learn how to set up a Stream, a governed Unity Catalog entity that connects Databricks to an external streaming data source.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/streams); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- For running notebook commands: serverless or a classic compute cluster running Databricks Runtime 17.0 ML or above.
- The [`feature-engineering-client`](https://pypi.org/project/databricks-feature-engineering/) Python package version 0.18.0 or above must be installed.

## Connecting to stream sources

Before defining streaming features, connect and test a streaming Lakeflow pipeline connection to your Kafka broker. Feature Store relies on serverless SDP which means you will need a mechanism to connect your classic compute (broker or endpoint) to Databricks serverless compute. This is done through products like privatelink or by allowing your classic compute to be accessible from the public internet.

Use `create_stream()` to create a new Stream. A Stream requires four configuration components:

- **Source config**: Specifies the streaming platform and source-specific details, such as the topic subscription for a Kafka source.
- **Connection config**: Specifies how to connect and authenticate to the streaming platform, including bootstrap servers and credentials.
- **Schema config**: Defines the structure of message keys and values.
- **Ingestion config**: Specifies where and how stream data is ingested. See  [Ingestion and backfill](#ingestion-and-backfill) for details.

For the source-specific `source_config` and connection setup, along with a complete `create_stream()` example, see  [Apache Kafka](#apache-kafka). The [schema](#schema-configuration) and [ingestion](#ingestion-and-backfill) options are shared across sources.
