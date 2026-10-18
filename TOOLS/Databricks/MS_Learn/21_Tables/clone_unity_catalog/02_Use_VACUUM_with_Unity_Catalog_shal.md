---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_unity_catalog/02_Use_VACUUM_with_Unity_Catalog_shal"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shallow clone for Unity Catalog tables - Use `VACUUM` with Unity Catalog shallow clones

[← Create a Unity Catalog managed shallow clone](<01_Create_a_Unity_Catalog_managed_sha.md>) · [Drop the base table for a shallow clone →](<03_Drop_the_base_table_for_a_shallow.md>) · section 2/4 of [Shallow clone for Unity Catalog tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Shallow clone for Unity Catalog creates Delta Lake tables with independent access control without copying data files. Supported for managed tables in Databricks Runtime 13.3 LTS and above, and external tables in Databricks Runtime 14.3 LTS and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you use Unity Catalog tables for the source and target of a shallow clone operation, Unity Catalog manages the underlying data files to improve reliability for the source and target of the clone operation. Running `VACUUM` on the source of a shallow clone doesn't break the cloned table.

Normally, when `VACUUM` identifies valid files for a given retention threshold, only the metadata for the current table is considered. However, shallow clone support for Unity Catalog tracks the relationships between all cloned tables and the source data files, so valid files are expanded to include data files necessary for returning queries for both shallow cloned tables and the source table.

For `VACUUM` on a Unity Catalog shallow clone, a valid data file is any file within the specified retention threshold for the source table or any cloned table. Managed tables and external tables have slightly different behaviors.

This enhanced tracking of metadata changes how `VACUUM` operations affect underlying data files for the Delta Lake tables, with the following behavior:

- For managed tables, `VACUUM` operations on either the source or target of a shallow clone operation might delete data files from the source table.
- For external tables, `VACUUM` operations only remove data files from the source table when run against the source table.
- Only data files not considered valid for the source table or any shallow clone against the source are removed.
- If multiple shallow clones are defined against a single source table, running `VACUUM` on any of the cloned tables does not remove valid data files for other cloned tables.

Note

Databricks recommends that you never run `VACUUM` with a retention setting of less than 7 days to avoid corrupting ongoing long-running transactions. If you require a lower retention threshold, consider how `VACUUM` on shallow clones in Unity Catalog differs from how `VACUUM` affects other cloned tables on Azure Databricks. For more information, see [Clone a table on Azure Databricks](<../clone_2e9b9b/_index.md>).

Even if you drop a shallow cloned table, you might require `SELECT` access to that shallow cloned table to run `VACUUM` on the base table. Databricks reads the shallow clone's Delta log to verify which base table data files the clone still references before vacuuming them. Databricks maintains this link for 7 days after dropping a shallow cloned table to support the `UNDROP` operation. In standard access mode, however, this permission is not required.
