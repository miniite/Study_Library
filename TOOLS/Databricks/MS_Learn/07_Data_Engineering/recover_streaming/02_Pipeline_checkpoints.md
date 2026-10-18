---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/recover_streaming/02_Pipeline_checkpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover a pipeline from streaming checkpoint failure - Pipeline checkpoints

[← What is a streaming checkpoint?](<01_What_is_a_streaming_checkpoint.md>) · [Example: Pipeline failure due to code change →](<03_Example_Pipeline_failure_due_to_co.md>) · section 2/4 of [Recover a pipeline from streaming checkpoint failure](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Recover a pipeline from an invalid or corrupted streaming checkpoint using a full refresh, backup and backfill, or a selective checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines build on Structured Streaming and abstract away much of the underlying checkpoint management, offering a declarative approach. When you define a streaming table in your pipeline, there is a checkpoint state for each flow writing to the streaming table. These checkpoint locations are internal to the pipeline and are not accessible to the users.

You typically don’t need to manage or understand the underlying checkpoints for streaming tables. When you do, the right tool depends on your situation:

- **If you want to recover the pipeline to a previous version** due to a bad transformation, schema change, malformed input, or a bad code deploy: [Rewind](<../rewind/_index.md>) the pipeline. Rewind restores table data, source offsets, and operator state together to an earlier point and reprocesses only the affected data, preserving operator state. This is the recommended way to reprocess from a point in time, though Beta limitations may apply.
- **The checkpoint is corrupted, or a checkpoint-incompatible code change is blocking the pipeline**: Rewind does not recover these cases, because it does not relax Structured Streaming compatibility rules. Use one of the checkpoint-recovery methods in [Recovery options](#recovery-options):
  - **Full table refresh**: Resets the table and wipes out the existing data.
  - **Full table refresh with backup and backfill**: Back up the table before a full refresh, then backfill old data. This is expensive and should be a last resort.
  - **Reset checkpoint and continue incrementally**: Preserve existing data and reset the checkpoint for the affected streaming flows.
