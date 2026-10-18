---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/securable_objects/03_Catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Unity Catalog securable objects reference - Catalog

[← Metastore](<02_Metastore.md>) · [Schema →](<04_Schema.md>) · section 3/15 of [Unity Catalog securable objects reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/15)** - Learn about securable objects in Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/securable-objects); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Within a [metastore](#metastore), a **catalog** is the first and highest-level layer for your data assets. Catalogs are [container objects](<../permissions_concepts/01_Securable_objects.md#container-objects>). A catalog contains schemas, which in turn contain tables, views, volumes, and functions.

We frequently refer to the "three-level namespace" (`catalog`.`schema`.`table`) for data in Unity Catalog. Here, the catalog is the first layer of the three-level namespace.

The following table summarizes important details about catalogs:

| Detail | Description |
| --- | --- |
| Inheritance | Privileges granted on a catalog automatically apply to all current and future schemas, tables, views, volumes, and functions within it. For example, granting `SELECT` on a catalog allows a user to read any table in that catalog (with the appropriate `USE CATALOG` and `USE SCHEMA` [usage privileges](<../permissions_concepts/02_Privileges.md#usage-privileges>)). See [Privilege inheritance](<../permissions_concepts/_index.md>). Due to inheritance, catalog-level privileges are broad. Be careful when granting them to users. |
| Usage privilege (`USE CATALOG`) | The `USE CATALOG` [usage privilege](<../permissions_concepts/02_Privileges.md#usage-privileges>) is required before a user can interact with any object in a catalog. This is regardless of what privileges they hold on child objects. |
| The `BROWSE` privilege | Granting the `BROWSE` privilege to a user on a catalog allows them to discover and view metadata for all objects in the catalog, including child schemas, tables, views, volumes, and functions, without granting access to data. `BROWSE` can be granted at the catalog level only. Databricks recommends granting `BROWSE` to the `All account users` group so users can discover data and request access as needed. |
| Workspace binding | By default, a catalog is accessible from all workspaces attached to the same metastore. You can restrict this by binding the catalog to specific workspaces, optionally as read-only. Workspace binding supersedes individual privilege grants. Even a user with an explicit `SELECT` grant cannot access an object in a catalog that is not bound to their workspace. See [Workspace-catalog binding](<../workspace_catalog_binding.md>). |

For more information about catalogs, see [What are catalogs in Azure Databricks?](<../../06_Data_guides/catalogs.md>).
