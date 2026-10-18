---
id: "TOOLS/Databricks/MS_Learn/21_Tables/temporary_tables/05_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Temporary tables in Databricks SQL and Databricks Runtime - Limitations

[← Storage and cleanup](<04_Storage_and_cleanup.md>) · [Additional resources →](<06_Additional_resources.md>) · section 5/6 of [Temporary tables in Databricks SQL and Databricks Runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Temporary tables in Databricks SQL and Databricks Runtime store session-scoped data without creating permanent catalog objects. Data persists for up to 7 days or until the session ends.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables](https://learn.microsoft.com/en-us/azure/databricks/tables/temporary-tables); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Temporary tables have the following limitations:

- **Schema modifications**: `ALTER TABLE` operations are not supported. To modify a temporary table's schema, replace the table.
- **Table properties**: Only the `SET TBLPROPERTIES` and `UNSET TBLPROPERTIES` clauses are supported on temporary tables (in serverless compute, Databricks Runtime 18.2 and above, and Databricks SQL 2026.15 and above).
- **Cloning**: Shallow and deep cloning are not supported.
- **Time travel**: Time travel queries are not supported.
- **Streaming**: You can't use temporary tables in streaming queries (for example, in `foreachBatch` operations).
- **API support**: Only SQL APIs are supported. DataFrame APIs are not supported.
- **Notebook multi-user access**: Only one user can interact with temporary tables in a notebook session. A second user cannot read, write, or create temporary tables in the same session.
- **Dedicated clusters**: Temporary tables aren't supported on Dedicated (single user) clusters.

- **Azure Government regions**: Temporary tables are not supported in Azure Government regions.
