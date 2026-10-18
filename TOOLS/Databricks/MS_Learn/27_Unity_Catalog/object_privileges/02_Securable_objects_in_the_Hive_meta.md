---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/object_privileges/02_Securable_objects_in_the_Hive_meta"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hive metastore privileges and securable objects (legacy) - Securable objects in the Hive metastore

[← Requirements + Manage privileges on objects in the Hive metastore](<01_Requirements_Manage_privileges_on.md>) · [Privileges you can grant on Hive metastore objects →](<03_Privileges_you_can_grant_on_Hive_m.md>) · section 2/4 of [Hive metastore privileges and securable objects (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to set privileges on tables, schemas, views, functions, and subsets of these in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/table-acls/object-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The securable objects are:

- `CATALOG`: controls access to the entire data catalog.

  - `SCHEMA`: controls access to a schema.
    - `TABLE`: controls access to a managed or external table.
    - `VIEW`: controls access to SQL views.
    - `FUNCTION`: controls access to a named function.
- `ANONYMOUS FUNCTION`: controls access to [anonymous or temporary functions](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-create-function).

  Note

  `ANONYMOUS FUNCTION` objects are not supported in Databricks SQL.
- `ANY FILE`: controls access to the underlying filesystem.

  Warning

  Users granted access to `ANY FILE` can bypass the restrictions put on the catalog, schemas, tables, and views by reading from the filesystem directly.

Note

Privileges on global and local temporary views are not supported. Local temporary views are visible only within the same session, and views created in the `global_temp` schema are visible to all users sharing a cluster or SQL warehouse. However, privileges on the underlying tables and views referenced by any temporary views are enforced.
