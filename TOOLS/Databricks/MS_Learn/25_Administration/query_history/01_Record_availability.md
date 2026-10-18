---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/01_Record_availability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Record availability

[← overview](<_index.md>) · [Query history system table schema →](<02_Query_history_system_table_schema.md>) · section 1/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Records are typically available within one hour. Data delivery for new workspaces can take longer than this.

When the query history table uses customer-managed keys, this availability does not apply. See [Reading encrypted fields](#cmk).

## Using the query history table

The query history table includes records for queries run using SQL warehouses, serverless compute for [notebooks](<../../18_Compute/notebooks.md>) and [jobs](<../../07_Data_Engineering/run_serverless_jobs/_index.md>), and [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) that use [serverless](<../../07_Data_Engineering/serverless.md>) or [classic](<../../07_Data_Engineering/configure_compute.md>) compute. The table includes records from all workspaces in your account that are in the same region as the workspace you use to access the table.

By default, only admins have access to the system table. If you would like to share the table's data with a user or group, Databricks recommends creating a dynamic view for each user or group. See [Create a dynamic view](<../../06_Data_guides/dynamic.md>).
