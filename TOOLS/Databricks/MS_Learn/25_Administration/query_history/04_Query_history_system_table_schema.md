---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/04_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - Troubleshoot overlapping column masks

[← Query history system table schema - Access masked statement text](<03_Query_history_system_table_schema.md>) · [Query history system table schema - Reading encrypted fields →](<05_Query_history_system_table_schema.md>) · section 4/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you already applied a column mask to `statement_text`, for example with an attribute-based access control (ABAC) policy, queries against `system.query.history` can fail with [`COLUMN_MASKS_FEATURE_NOT_SUPPORTED.MULTIPLE_MASKS`](https://learn.microsoft.com/en-us/azure/databricks/error-messages/error-classes). Only one column mask can apply to a column for a given user.

To resolve the conflict, you must be a metastore admin or have `MANAGE` on the table. Use [Conflicting filters and masks](<../../27_Unity_Catalog/policy_evaluation/_index.md>) to identify overlapping policies, then narrow or remove your mask on `statement_text`.
