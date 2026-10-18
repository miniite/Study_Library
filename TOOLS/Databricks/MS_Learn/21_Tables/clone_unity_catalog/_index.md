---
id: "TOOLS/Databricks/MS_Learn/21_Tables/clone_unity_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/21_Tables"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Shallow clone for Unity Catalog tables

**Learn page, split into 4 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog)

<!-- explainer:start -->
> **From Microsoft Learn** - Shallow clone for Unity Catalog creates Delta Lake tables with independent access control without copying data files. Supported for managed tables in Databricks Runtime 13.3 LTS and above, and external tables in Databricks Runtime 14.3 LTS and above.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog](https://learn.microsoft.com/en-us/azure/databricks/tables/operations/clone-unity-catalog); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Important

Shallow clone support differs for Unity Catalog managed and external tables. For managed tables use Databricks Runtime 13.3 LTS and above, and for external tables use Databricks Runtime 14.3 LTS and above.

You can only clone Unity Catalog managed tables to Unity Catalog managed tables and Unity Catalog external tables to Unity Catalog external tables. `VACUUM` behavior differs between managed and external tables. See [Use `VACUUM` with Unity Catalog shallow clones](#vacuum).

Use shallow clone to create Unity Catalog tables with access control privileges independent from their source tables, without copying the underlying data files. Shallow clone in Unity Catalog is supported only for Delta Lake tables. You can't create a shallow clone of an Iceberg or other non-Delta table.

For information about cloning a table, see [Clone a table on Azure Databricks](<../clone_2e9b9b/_index.md>).

## Sections (read in order)

1. [Create a Unity Catalog managed shallow clone](<01_Create_a_Unity_Catalog_managed_sha.md>)
2. [Use `VACUUM` with Unity Catalog shallow clones](<02_Use_VACUUM_with_Unity_Catalog_shal.md>)
3. [Drop the base table for a shallow clone](<03_Drop_the_base_table_for_a_shallow.md>)
4. [Limitations](<04_Limitations.md>)
