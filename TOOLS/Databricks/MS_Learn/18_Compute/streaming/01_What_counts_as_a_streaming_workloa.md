---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/01_What_counts_as_a_streaming_workloa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - What counts as a streaming workload

[← overview](<_index.md>) · [Choose the right streaming configuration →](<02_Choose_the_right_streaming_configu.md>) · section 1/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A streaming workload reads unbounded data from a source (such as cloud object storage, a message bus, or a change feed) and writes to a sink incrementally. Azure Databricks supports two patterns of streaming workloads:

- **Continuous**: A pipeline that runs without stopping and processes new data as it arrives. Latency is measured in seconds.
- **Incremental** (also called triggered): A pipeline that runs on a schedule or a trigger, processes all data that has arrived since the last run, and stops. Latency is measured in minutes.

Some workloads appear to be streaming pipelines but are not technically pipelines. Examples include a service that holds a websocket open to listen for events, a chat application that maintains a persistent connection per user, or a webhook receiver that handles incoming HTTP requests. These are applications, not streaming pipelines. For the right serverless option for those workloads, see [Workloads that are not streaming pipelines](#not-streaming).
