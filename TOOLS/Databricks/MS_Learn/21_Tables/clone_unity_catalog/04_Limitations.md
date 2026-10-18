---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_unity_catalog/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shallow clone for Unity Catalog tables - Limitations

[← Drop the base table for a shallow clone](<03_Drop_the_base_table_for_a_shallow.md>) · [overview ↑](<_index.md>) · section 4/4 of [Shallow clone for Unity Catalog tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Shallow clone for Unity Catalog creates Delta Lake tables with independent access control without copying data files. Supported for managed tables in Databricks Runtime 13.3 LTS and above, and external tables in Databricks Runtime 14.3 LTS and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Shallow clone is supported only for Delta Lake tables. You can't create a shallow clone of an Iceberg or other non-Delta table.
- You cannot use `CREATE OR REPLACE` to overwrite an existing shallow clone. Use `DROP TABLE` followed by `CREATE TABLE`, or use a new table name.
- Shallow clones on external tables must be external tables. Shallow clones on managed tables must be managed tables.
- You cannot share shallow clones using OpenSharing.
- You cannot nest shallow clones, meaning you cannot make a shallow clone from a shallow clone.
- For external tables, `DROP TABLE` does not remove the underlying data files, so shallow clones are not affected when the source table is dropped.
- For managed tables in Databricks Runtime 13.3 LTS and above, shallow clones of a dropped source table keep working until the source data files are deleted. See [Drop the base table for a shallow clone](#drop-table).
