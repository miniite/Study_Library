---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/06_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - View the query profile for a record

[← Query history system table schema - Reading encrypted fields](<05_Query_history_system_table_schema.md>) · [Query history system table schema - Understanding scan metrics →](<07_Query_history_system_table_schema.md>) · section 6/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To navigate to a query's query profile based on a record in the query history table, do the following:

1. Identify the record of interest, then copy the record's `statement_id`.
2. Reference the record's `workspace_id` to ensure you are logged in to the same workspace as the record.
3. Click ![History icon.](<../../_media/historyicon_ea60e6_a426eb.svg>) **Query History** in the workspace sidebar.
4. In the **Statement ID** field, paste the `statement_id` on the record.
5. Click the name of a query. An overview of query metrics appears.
6. Click **See query profile**.
