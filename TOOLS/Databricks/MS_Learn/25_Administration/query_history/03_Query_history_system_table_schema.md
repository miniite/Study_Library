---
id: "TOOLS/Databricks/MS_Learn/25_Administration/query_history/03_Query_history_system_table_schema"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query history system table reference - Query history system table schema - Access masked statement text

[← Query history system table schema](<02_Query_history_system_table_schema.md>) · [Query history system table schema - Troubleshoot overlapping column masks →](<04_Query_history_system_table_schema.md>) · section 3/8 of [Query history system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - A reference guide for using the query history system table.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/query-history); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

SQL statements can contain sensitive information such as customer names, email addresses, or other personally identifiable information (PII). The `statement_text` field returns `<REDACTED>` by default. Account admins and members of the `databricks_pii_access` group can read the full query text.

To create the group and manage its membership and permissions, see [Create and manage the `databricks_pii_access` group](<../manage_groups/_index.md>).
