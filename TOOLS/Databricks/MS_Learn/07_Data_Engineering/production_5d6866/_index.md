---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/production_5d6866"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Production considerations for Structured Streaming

**Learn page, split into 4 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production)

<!-- explainer:start -->
> **From Microsoft Learn** - Run production Structured Streaming workloads as Lakeflow Jobs or pipelines on Azure Databricks. Configure compute, reduce latency, and recover from failures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Run production Structured Streaming workloads as scheduled Lakeflow Jobs or Lakeflow pipelines. See [Lakeflow Jobs](<../jobs.md>) and [Spark Declarative Pipelines on Lakeflow](<../ldp.md>).

Use Lakeflow pipelines to manage orchestration, checkpoints, and recovery. Use serverless pipelines to manage and automatically scale compute resources. See [Configure a serverless pipeline](<../serverless.md>).

Configure streaming workloads that run as Lakeflow Jobs as follows:

- Remove unnecessary code from notebooks that would return results, such as `display` and `count`.
- Don't run Structured Streaming workloads using all-purpose compute. Always schedule streams as Lakeflow Jobs using jobs compute.
- Schedule Lakeflow Jobs using [`Continuous` mode](<../continuous.md>). This refers to the Azure Databricks Jobs scheduling feature, not the Structured Streaming [trigger interval](<../../22_Apache_Spark/triggers.md>).
- Don't enable autoscaling for Structured Streaming jobs. Autoscaling has limitations when reducing cluster size for streaming workloads.

Some workloads benefit from the following:

- [Configure RocksDB state store on Azure Databricks](<../rocksdb_state_store.md>)
- [Asynchronous state checkpointing for stateful queries](<../async_checkpointing.md>)
- [Asynchronous progress tracking](<../async_progress_checking.md>)

For notebooks and jobs on serverless compute, only `Trigger.AvailableNow()` and `Trigger.Once()` are supported. Databricks recommends `Trigger.AvailableNow()`. See [Streaming limitations](<../../18_Compute/limitations/_index.md>).

For continuous streaming on serverless compute, use Lakeflow pipelines in continuous mode. See [Triggered vs. continuous pipeline mode](<../pipeline_mode.md>).

## Sections (read in order)

1. [Reduce latency for operational streaming](<01_Reduce_latency_for_operational_str.md>)
2. [Design streaming workloads to expect failure](<02_Design_streaming_workloads_to_expe.md>)
3. [When a job retries](<03_When_a_job_retries.md>)
4. [When to use `awaitTermination()`](<04_When_to_use_awaitTermination.md>)
