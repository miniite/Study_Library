---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/03_Continuous_streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - Continuous streaming

[← Choose the right streaming configuration](<02_Choose_the_right_streaming_configu.md>) · [Incremental and triggered streaming →](<04_Incremental_and_triggered_streamin.md>) · section 3/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For continuous streaming on serverless compute, use Lakeflow pipelines in continuous mode. The pipeline stays running, processes records as they arrive, and recovers automatically from failures.

To configure a continuous stream:

- Configure the pipeline as serverless. See [Configure a serverless pipeline](<../../07_Data_Engineering/serverless.md>).
- Set the pipeline mode to continuous. See [Triggered vs. continuous pipeline mode](<../../07_Data_Engineering/pipeline_mode.md>).
- Use [streaming tables](<../../07_Data_Engineering/streaming_tables.md>) for incrementally maintained outputs.

Tip

Stream pipelining is enabled by default in serverless Lakeflow pipelines. Microbatches run concurrently rather than sequentially, which improves throughput for ingestion-heavy streams.

Time-based [Structured Streaming triggers](<../../22_Apache_Spark/triggers.md>), such as `Trigger.ProcessingTime(interval)` and `Trigger.Continuous(interval)`, are not available in serverless notebooks or jobs. Use Lakeflow pipelines in continuous mode for the always-on pattern. See [Streaming limitations](<../limitations/_index.md>). `Trigger.Once()` is supported but deprecated — migrate existing queries to `Trigger.AvailableNow()`.
