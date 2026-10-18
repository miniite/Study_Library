---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/move_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move tables between pipelines

**Learn page, split into 3 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table)

<!-- explainer:start -->
> **From Microsoft Learn** - Move a streaming table or materialized view between pipelines by reassigning its `pipelineId` to split, merge, or re-home tables across pipelines or workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Move streaming tables and materialized views between pipelines so the destination pipeline updates the table instead of the original. This is useful in many scenarios, including:

- Split a large pipeline into smaller ones.
- Merge multiple pipelines in a single larger one.
- Change the refresh frequency for some tables in a pipeline.
- Move tables from a pipeline that uses the legacy publishing mode to the default publishing mode. For details about the legacy publishing mode, see [Legacy publishing mode for pipelines](<../live_schema.md#legacy-publishing>). To see how you can migrate the publishing mode for an entire pipeline at once, see [Enable the default publishing mode in a pipeline](<../migrate_to_dpm.md>).
- Move tables across pipelines in different workspaces.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Move a table between pipelines](<02_Move_a_table_between_pipelines.md>)
3. [Limitations](<03_Limitations.md>)
