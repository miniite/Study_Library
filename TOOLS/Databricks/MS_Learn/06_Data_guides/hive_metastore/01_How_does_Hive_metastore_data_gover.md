---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hive_metastore/01_How_does_Hive_metastore_data_gover"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Database objects in the legacy Hive metastore - How does Hive metastore data governance work?

[← overview](<_index.md>) · [Schemas in Hive metastore →](<02_Schemas_in_Hive_metastore.md>) · section 1/5 of [Database objects in the legacy Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about differences between Unity Catalog database objects and database objects in the legacy Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore](https://learn.microsoft.com/en-us/azure/databricks/database-objects/hive-metastore); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Although Azure Databricks workspaces continue to include the built-in Hive metastore, data governance using Hive metastore is deprecated. Databricks recommends that you use Unity Catalog for all data governance. See [Work with the legacy Hive metastore alongside Unity Catalog](<../../27_Unity_Catalog/hive_metastore/_index.md>).

Enabling a workspace for Unity Catalog does not reduce your ability to work with data already registered in Hive metastore. All data objects registered in the legacy Hive metastore are surfaced in Unity Catalog interfaces in the `hive_metastore` catalog. A hybrid Hive metastore and Unity Catalog workspace can be a useful model for transitioning a longstanding Hive metastore workspace. However, the data governance and performance advantages of Unity Catalog are high, and you should fully transition your workspaces as soon as you can.

Hive metastore uses table access control (table ACLs) to manage access to database objects. Some support remains for table access control when you use compute in standard access mode. See [Hive metastore table access control (legacy)](<../../27_Unity_Catalog/table_acls.md>).

Credential passthrough is a deprecated pattern for data governance on Hive metastore database objects. This article does not address credential passthrough. See [Credential passthrough (legacy)](https://learn.microsoft.com/en-us/azure/databricks/archive/credential-passthrough/).

Note

Where this article refers to data access control in Hive metastore, it is referring to legacy table access control.

## What is the `hive_metastore` catalog?

In a workspace that is enabled for Unity Catalog, all schemas in the Hive metastore appear as children of the `hive_metastore` catalog in the Unity Catalog three-level namespace. Hive metastore does not actually use catalogs, and this construct provides an entry point to tables in the legacy Hive metastore for Unity Catalog users. Use the following syntax to query tables in the legacy Hive metastore:

```sql
SELECT * FROM hive_metastore.schema_name.table_name
```

Note

You can optionally set the `hive_metastore` catalog as the workspace default in Unity Catalog-enabled workspaces. See [Manage the default catalog](<../default.md>).
