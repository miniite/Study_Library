---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_unity_catalog/03_Drop_the_base_table_for_a_shallow"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shallow clone for Unity Catalog tables - Drop the base table for a shallow clone

[← Use `VACUUM` with Unity Catalog shallow clones](<02_Use_VACUUM_with_Unity_Catalog_shal.md>) · [Limitations →](<04_Limitations.md>) · section 3/4 of [Shallow clone for Unity Catalog tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Shallow clone for Unity Catalog creates Delta Lake tables with independent access control without copying data files. Supported for managed tables in Databricks Runtime 13.3 LTS and above, and external tables in Databricks Runtime 14.3 LTS and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can drop the base table of a Unity Catalog managed table even when live shallow clones still reference it. The clones keep reading until the base table's data files are deleted, which then makes them unusable. You can restore the base table with `UNDROP` during its recovery period, which defaults to 7 days and can be set at the catalog or schema level to 0 (to disable recovery) or 7 to 30 days. Configuring the recovery period is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). If you don't restore the table, an asynchronous purge process deletes its data files after the recovery period ends, so the clones can keep reading for a time after the base table is no longer recoverable. To recover a dropped base table, use [UNDROP](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-undrop-table).

Note

Some workspaces enforce drop-time protection for base tables that have shallow clones. If `DROP TABLE` on such a base table fails with the `CANNOT_DROP_BASE_TABLE_REFERENCED_BY_SHALLOW_CLONE` error, your workspace enforces this protection. To drop the base table anyway, use [`DROP TABLE ... FORCE`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-drop-table). Dropping the base table with `FORCE` breaks the referencing shallow clones. The clones fail on operations that read data or metadata (for example, `SELECT`, `INSERT`, `UPDATE`, `DESCRIBE HISTORY`, `CLONE`), but remain visible to metadata-level operations (for example, `SHOW TABLES`, `DROP TABLE`) so that you can clean them up. This protection applies only to Unity Catalog managed tables.
