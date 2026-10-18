---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/hive_metastore/04_Default_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Work with the legacy Hive metastore alongside Unity Catalog - Default catalog

[← Joins between Unity Catalog and Hive metastore objects](<03_Joins_between_Unity_Catalog_and_Hi.md>) · [Hive metastore database connection limits →](<05_Hive_metastore_database_connection.md>) · section 4/5 of [Work with the legacy Hive metastore alongside Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to work with the Azure Databricks workspace-level Hive metastore alongside the Unity Catalog metastore without using Hive metastore federation.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A default catalog is configured for each workspace that is enabled for Unity Catalog.

If you omit the top-level catalog name when you perform data operations, the default catalog is assumed.

The default catalog that was initially configured for your workspace depends on how your workspace was enabled for Unity Catalog:

- If your workspace was enabled for Unity Catalog automatically, the *workspace catalog* was set as the default catalog. See [Get started with Unity Catalog](<../get_started.md>).
- If your workspace was enabled for Unity Catalog manually, the `hive_metastore` catalog was set as the default catalog.

If you are transitioning from the Hive metastore to Unity Catalog within an existing workspace, it makes sense to use `hive_metastore` as the default catalog to avoid impacting existing code that references the hive metastore unless you have fully migrated off Hive metastore.

To learn how to get and switch the default catalog, see [Manage the default catalog](<../../06_Data_guides/default.md>)

## Cluster-scoped data access permissions

When you use the Hive metastore alongside Unity Catalog, data access credentials associated with the cluster are used to access Hive metastore data but not data registered in Unity Catalog.

If users access paths that are outside Unity Catalog (such as a path not registered as a table or external location) then the access credentials assigned to the cluster are used.
