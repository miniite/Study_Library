---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/rewind"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Rewind and replay a pipeline

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind)

<!-- explainer:start -->
> **From Microsoft Learn** - Rewind restores a Lakeflow pipeline to an earlier point in time so that you can fix a problem and reprocess only the affected data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind](https://learn.microsoft.com/en-us/azure/databricks/ldp/rewind); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). To enable it, set your pipeline to the **Preview** channel and set the `pipelines.rewind.betaEnabled` pipeline configuration to `true`. See [Requirements](#requirements).

A bad transformation, a malformed batch of source records, or an unexpected schema change can leave a pipeline's tables wrong from a known point in time forward. Rewind returns the pipeline to a point before the problem so that you can deploy a fix and reprocess only the affected data.

Rewind restores table versions, streaming source offsets, and operator state together, so replay does not skip records or write duplicates. Three operations reprocess data, and they solve different problems:

- **Rewind** is for a *recoverable* pipeline that wrote incorrect data from a known point in time, such as after a bad transformation, malformed input, or a bad code deploy. It restores table data, source offsets, and operator state to a point before the problem and reprocesses only the affected data, keeping operator state. Data before that point is untouched.
- [**Full refresh**](<../full_refresh_st.md>) rebuilds a table from all available source data and discards its current contents. Use it to recompute everything from scratch, or when a code change is not compatible with the existing state.
- [**Checkpoint reset**](<../recover_streaming/_index.md>) recovers a pipeline whose checkpoint is invalid or corrupted, or that is blocked by a checkpoint-incompatible code change. It resets the checkpoint and continues forward while preserving the table's current contents. Rewind cannot recover these cases, because it does not relax Structured Streaming compatibility rules.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [How rewind and replay work](<02_How_rewind_and_replay_work.md>)
3. [Rewind a pipeline using the UI](<03_Rewind_a_pipeline_using_the_UI.md>)
4. [After a rewind](<04_After_a_rewind.md>)
5. [Limitations](<05_Limitations.md>)
