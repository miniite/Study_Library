---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/move_table/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move tables between pipelines - Requirements

[← overview](<_index.md>) · [Move a table between pipelines →](<02_Move_a_table_between_pipelines.md>) · section 1/3 of [Move tables between pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Move a streaming table or materialized view between pipelines by reassigning its `pipelineId` to split, merge, or re-home tables across pipelines or workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are requirements for moving a table between pipelines.

- You must use Databricks Runtime 16.3 or above when running the `ALTER ...` command, and Databricks Runtime 17.2 for cross-workspace table move.
- Both source and destination pipelines must be in workspaces that share a metastore. To check the metastore, see [`current_metastore` function](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/current_metastore).
- The user account or service principal running the operation must be the run-as user of both the source and destination pipelines.
- You must be the owner of both the source and destination pipelines.
- The destination pipeline must use the default publishing mode. This enables you to publish tables to multiple catalogs and schemas.

  Alternately, both pipelines must use the legacy publishing mode and both must have the same catalog and target value in settings. For information about the legacy publishing mode, see [LIVE schema (legacy)](<../live_schema.md>).

  Legacy publishing mode pipelines are indicated in the **Summary** field of the pipeline settings UI.

Note

This feature does not support moving a pipeline using the default publishing mode to a pipeline using the legacy publishing mode.
