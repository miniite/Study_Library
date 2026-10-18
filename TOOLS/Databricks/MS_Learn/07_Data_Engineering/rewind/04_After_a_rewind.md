---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind/04_After_a_rewind"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline - After a rewind

[← Rewind a pipeline using the UI](<03_Rewind_a_pipeline_using_the_UI.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Rewind and replay a pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A replay failure leaves the pipeline rewound but stopped. Fix the code or the source data and start the pipeline to retry, or rewind to a different point. The pipeline does not roll back on its own, and errors surface through standard pipeline diagnostics and the event log.

Replay only succeeds if the current pipeline definition is compatible with the restored state; rewind does not relax Structured Streaming compatibility rules. For which changes are compatible, see [Types of changes in Structured Streaming queries](<../../22_Apache_Spark/checkpoints/01_Enable_checkpointing_for_Structure.md#types-of-changes-in-structured-streaming-queries>). Materialized views follow batch semantics and tolerate broader schema changes, but still fail if a dependency is incompatible.

A rewind that fails partway can leave the pipeline partially rewound. You have two options:

1. Rewind again to the same point or a different one, and the pipeline converges on that point.
2. To force the pipeline to start a normal update despite the incomplete rewind, set `pipelines.allowUpdateAfterIncompleteRewind` to `true` and restart the pipeline.

## How far back you can rewind

Rewind points are kept for 7 days. Within that window, a rewind fails if the data it needs has already been removed. Check for these before you rely on rewind:

- `VACUUM` or a short `delta.deletedFileRetentionDuration` on your tables. See [Work with table history](<../../21_Tables/history/_index.md>).
- Source retention shorter than the window you want to rewind across, such as a Kafka topic that keeps one day.

Pipelines with several sources or long dependency chains need more retention, because every table and checkpoint has to reach back to a consistent point.
