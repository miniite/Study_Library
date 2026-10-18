---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/move_table/03_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move tables between pipelines - Limitations

[← Move a table between pipelines](<02_Move_a_table_between_pipelines.md>) · [overview ↑](<_index.md>) · section 3/3 of [Move tables between pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Move a streaming table or materialized view between pipelines by reassigning its `pipelineId` to split, merge, or re-home tables across pipelines or workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table](https://learn.microsoft.com/en-us/azure/databricks/ldp/move-table); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are limitations for moving tables between pipelines.

- Standalone materialized views and streaming tables are not supported.
- The append once flows - Python [append\_flow(once=True)](<../ldp_python_ref_append_flow.md>) flows and SQL [INSERT INTO ONCE](<../ldp_sql_ref_create_flow/_index.md>) flows - are not supported. Their run statuses are not preserved, and they might run again in the destination pipeline. Remove or comment out append once flows from the destination pipeline to avoid running these flows again.
- Private tables or views are not supported.
- The source and destination pipelines must be pipelines. Null pipelines are not supported.
- Source and destination pipelines must either be in the same workspace, or in different workspaces that share the same metastore.
- Both source and destination pipelines must be owned by the user running the move operation.
- If the source pipeline uses the default publishing mode, the destination pipeline must also be using the default publishing mode. You can't move a table from a pipeline using the default publishing mode to a pipeline that uses the LIVE schema (legacy). See [LIVE schema (legacy)](<../live_schema.md>).
- If the source and destination pipelines are both using the LIVE schema (legacy), then they must have the same `catalog` and `target` values in settings.
