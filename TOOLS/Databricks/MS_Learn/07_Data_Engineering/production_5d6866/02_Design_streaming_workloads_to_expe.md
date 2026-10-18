---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/production_5d6866/02_Design_streaming_workloads_to_expe"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Production considerations for Structured Streaming - Design streaming workloads to expect failure

[← Reduce latency for operational streaming](<01_Reduce_latency_for_operational_str.md>) · [When a job retries →](<03_When_a_job_retries.md>) · section 2/4 of [Production considerations for Structured Streaming](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Run production Structured Streaming workloads as Lakeflow Jobs or pipelines on Azure Databricks. Configure compute, reduce latency, and recover from failures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/production); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks recommends that you always configure streaming jobs to automatically restart on failure. Some capabilities, including schema evolution, require that Structured Streaming workloads retry automatically. See [Configure Structured Streaming jobs to restart streaming queries on failure](#restart-job).

Some operations like `foreachBatch` provide at-least-once rather than exactly-once guarantees. For these operations, make sure that your processing pipeline is idempotent. See [Use foreachBatch to write to arbitrary data sinks](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/foreach).

Note

When a query restarts, the micro-batch planned during the previous run processes. If your job failed due to an out-of-memory error or you manually canceled a job due to an oversized micro-batch, you might need to scale up the compute to successfully process the micro-batch.

If you change configurations between runs, these configurations apply to the first new batch planned. See [Recover after changes in a Structured Streaming query](<../../22_Apache_Spark/checkpoints/_index.md>).
