---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/real_time/01_How_real_time_mode_achieves_low_la"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use real-time mode in Lakeflow pipelines - How real-time mode achieves low latency

[← overview](<_index.md>) · [Configure real-time mode →](<02_Configure_real_time_mode.md>) · section 1/4 of [Use real-time mode in Lakeflow pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Configure real-time mode in Lakeflow pipelines to achieve sub-second latency for operational streaming workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time](https://learn.microsoft.com/en-us/azure/databricks/ldp/real-time); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Real-time mode differs from standard continuous processing in three key ways:

- **Long-running batches**: The system processes data as it becomes available in the source within long-running batches (default is five minutes).
- **Simultaneous stage scheduling**: All query stages are scheduled at the same time. The compute resource must have enough available task slots to cover all stages concurrently. See [Compute sizing](#compute-sizing).
- **Streaming shuffle**: Data is passed between stages as soon as it is produced, rather than waiting for an upstream stage to complete before starting the downstream stage.

The checkpoint interval (configured via `pipelines.trigger.interval`) controls how frequently state and source offsets are persisted to durable storage. Longer intervals reduce checkpointing overhead but increase recovery time after a failure and delay metrics reporting. Shorter intervals improve durability but add overhead.

## Real-time mode and continuous pipelines

Real-time mode is a specialized type of continuous trigger. Continuous mode is still required; real-time mode adds flow-level latency optimizations on top. To use real-time mode, the pipeline must first run in continuous mode. Real-time mode then applies additional optimizations at the flow level to achieve sub-second latency beyond what standard continuous processing provides.

Enabling real-time mode requires three configuration steps:

1. Set the pipeline to continuous mode.
2. Enable real-time mode at the pipeline level.
3. Define a real-time update flow.

## Requirements

| Requirement | Value |
| --- | --- |
| Compute type | Classic compute or serverless |
| Pipeline mode | Continuous |
