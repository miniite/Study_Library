---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/02_Choose_the_right_streaming_configu"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - Choose the right streaming configuration

[← What counts as a streaming workload](<01_What_counts_as_a_streaming_workloa.md>) · [Continuous streaming →](<03_Continuous_streaming.md>) · section 2/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This table maps use cases to the serverless configurations that best fit them. The sections that follow on this page provide more detail on these recommendations.

| Use case | Recommended configuration | Why |
| --- | --- | --- |
| Continuous low-latency streaming ETL or transformations | [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) in continuous mode | Continuous mode is designed for always-on streams. Stream pipelining runs microbatches concurrently, improving throughput and latency. Managed state keeps recovery automatic. |
| Incremental ingestion from cloud storage | Use [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/unity-catalog) inside Lakeflow pipelines (for low latency) or in a [serverless job](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) with `Trigger.AvailableNow()` (if lower latency is acceptable). | Auto Loader tracks new files efficiently. `Trigger.AvailableNow()` processes the backlog, then exits, which fits a scheduled or on-demand cadence. |
| Managed ingestion from SaaS sources or database CDC | [Lakeflow Connect managed connectors](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) | Fully managed connectors with serverless ingestion pipelines. No code required for supported sources. |
| Streaming SQL over Delta tables | [Streaming tables](<../../07_Data_Engineering/streaming_tables.md>) | SQL-native incremental processing for append-oriented sources, with managed pipelines and refresh. |
| Periodic micro-batch processing in a notebook or job | [Serverless job](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) with [`Trigger.AvailableNow()`](<../../22_Apache_Spark/triggers.md>) | Cost-efficient when minute-level freshness is enough. Serverless compute starts quickly and exits when the batch finishes. |
