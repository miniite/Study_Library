---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind/02_How_rewind_and_replay_work"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline - How rewind and replay work

[← Requirements](<01_Requirements.md>) · [Rewind a pipeline using the UI →](<03_Rewind_a_pipeline_using_the_UI.md>) · section 2/5 of [Rewind and replay a pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Rewind and replay are separate steps.

**Rewind** restores each table to the version it held at a *rewind point* and resets the streaming checkpoints that track how far each flow has read. Your transformations do not run, and no source data is reprocessed.

**Replay** happens the next time the pipeline runs. It reprocesses from the rewind point using the current pipeline definition, catches up to the present, then resumes normal incremental processing. Rewind does not start the pipeline, so start it yourself when you are ready.

The pipeline generates rewind points automatically, about once an hour, and keeps them for 7 days. A pipeline you just created has nothing to rewind to until it produces its first one.

Rewinding a dataset also rewinds everything downstream of it in the same pipeline. Rewind covers one pipeline. It does not coordinate with other pipelines or with external readers of the same tables, so manage those separately.
