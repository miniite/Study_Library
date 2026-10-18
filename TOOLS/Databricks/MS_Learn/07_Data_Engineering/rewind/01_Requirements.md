---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline - Requirements

[← overview](<_index.md>) · [How rewind and replay work →](<02_How_rewind_and_replay_work.md>) · section 1/5 of [Rewind and replay a pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Requirement | Detail |
| --- | --- |
| Channel | The pipeline must be on the **Preview** channel. See [Configure pipelines](<../configure_pipeline/_index.md>). |
| Configuration | Set the `pipelines.rewind.betaEnabled` pipeline configuration to `true`, then run the pipeline once. Each flow becomes rewindable only after it completes an update with time travel enabled. |
| Pipeline mode | Triggered and continuous pipelines. Real-time mode is not supported. |
| Sources | Delta tables, streaming tables, Kafka, and Auto Loader. |
| Targets | Streaming tables and materialized views. |
| Flows | Streaming flows and AUTO change data capture (CDC) flows, including SCD Type 1 and SCD Type 2 targets. Stateful queries such as aggregations, joins, and deduplication are supported. |

Every flow in the pipeline must meet these requirements. While `pipelines.rewind.betaEnabled` is `true`, a pipeline containing a flow that does not qualify fails its updates. Confirm that every flow meets the requirements above before you enable it.

Note

A pipeline that has `pipelines.rewind.betaEnabled` set to `true` cannot move back to the Current channel until the Current channel is updated to a runtime that supports rewind.
