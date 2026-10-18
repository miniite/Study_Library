---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/data_lineage/04_Permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lineage in Unity Catalog - Permissions

[← Get lineage using Genie Code](<03_Get_lineage_using_Genie_Code.md>) · [Limitations →](<05_Limitations.md>) · section 4/5 of [Lineage in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Use Unity Catalog data lineage to perform impact analysis, investigate root causes, and track sensitive data flow across Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/data-lineage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lineage graphs share the same [permission model](<../permissions_concepts/_index.md>) as Unity Catalog. Tables and other data objects registered in the Unity Catalog metastore are visible only to users who have at least `BROWSE` permissions on those objects. If a user does not have the `BROWSE` or `SELECT` privilege on a table, they cannot explore its lineage.

Lineage is aggregated across all workspaces attached to a Unity Catalog metastore, so lineage captured in one workspace is visible in any other workspace that shares that metastore, as long as the user has adequate object permissions. Detailed information about workspace-level objects like notebooks and dashboards in other workspaces is masked. See [Limitations](#limitations).

For example, run the following commands for `userA`:

```sql
GRANT USE SCHEMA on lineage_data.lineagedemo to `userA@company.com`;
GRANT SELECT on lineage_data.lineagedemo.menu to `userA@company.com`;
```

When `userA` views the lineage graph for the `lineage_data.lineagedemo.menu` table, they see the `menu` table. They cannot see information about associated tables, such as the downstream `lineage_data.lineagedemo.dinner` table. The `dinner` table appears as a `masked` node to `userA`, and `userA` cannot expand the graph to reveal downstream tables from tables they do not have permission to access.

If you run the following command to grant the `BROWSE` permission to `userB`, that user can view the lineage graph for any table in the `lineage_data` schema:

```sql
GRANT BROWSE on lineage_data to `userB@company.com`;
```

Lineage users must also have specific permissions to view workspace objects like notebooks, jobs, and dashboards. Detailed information about these objects is visible only in the workspace where they were created.

For more information about managing access to securable objects in Unity Catalog, see [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>). For more information about managing access to workspace objects like notebooks, jobs, and dashboards, see [Access control lists](<../../26_Security_compliance/access_control/_index.md>).

## Retention

Lineage data displayed in Catalog Explorer is retained indefinitely. All lineage data captured after September 1, 2024 is available. For metastores created after that date, Catalog Explorer includes an **All time** option in the lineage time-range dropdown. For older metastores, the dropdown includes an **All available** option that starts from September 1, 2024. The default selection is **1 year**.

Lineage system tables (`system.access.table_lineage` and `system.access.column_lineage`) retain a rolling 1-year window of data. See [Lineage system tables reference](<../../25_Administration/lineage/_index.md>).
