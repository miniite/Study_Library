---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/recover_streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Recover a pipeline from streaming checkpoint failure

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming)

<!-- explainer:start -->
> **From Microsoft Learn** - Recover a pipeline from an invalid or corrupted streaming checkpoint using a full refresh, backup and backfill, or a selective checkpoint reset.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming](https://learn.microsoft.com/en-us/azure/databricks/ldp/recover-streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Recover a Lakeflow pipeline when a streaming checkpoint becomes invalid or corrupted, using a full refresh, backup and backfill, or a selective checkpoint reset.

## Sections (read in order)

1. [What is a streaming checkpoint?](<01_What_is_a_streaming_checkpoint.md>)
2. [Pipeline checkpoints](<02_Pipeline_checkpoints.md>)
3. [Example: Pipeline failure due to code change](<03_Example_Pipeline_failure_due_to_co.md>)
4. [Recovery options](<04_Recovery_options.md>)
