---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog

**Learn page, split into 7 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes how to upgrade tables and views registered in your existing workspace-local Hive metastore to Unity Catalog.

Note

As an alternative to the table migration processes described in this article, you can use Hive metastore federation to create a catalog in Unity Catalog that mirrors your Hive metastore. See [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../../06_Data_guides/hms_federation_concepts/_index.md>).

You can upgrade a Hive table either to a *managed table* or *external table* in Unity Catalog.

- **Managed tables** are the preferred way to create tables in Unity Catalog. Unity Catalog fully manages their lifecycle, file layout, and storage. Unity Catalog also optimizes their performance automatically. Managed tables always use the [Delta](<../../21_Tables/delta/_index.md>) table format.

  Managed tables reside in a [managed storage location](<../../06_Data_guides/managed_storage.md>) that you reserve for Unity Catalog. Because of this storage requirement, you must use [CLONE](#clone) or [CREATE TABLE AS SELECT](#create-table-as-select) (CTAS) if you want to copy existing Hive tables to Unity Catalog as managed tables.
- **External tables** are tables whose data lifecycle, file layout, and storage location are not managed by Unity Catalog. Multiple data formats are supported for external tables.

  Typically you use external tables only when you also need direct access to data using non-Databricks compute (that is, not using Databricks clusters or Databricks SQL warehouses). External tables are also convenient in migration scenarios, because you can register existing data in Unity Catalog quickly without having to copy that data. This is thanks to the fact that data in external tables doesn't have to reside in reserved managed storage.

For more information about managed and external tables in Unity Catalog, see [Azure Databricks tables](<../../21_Tables/tables.md>).

## Sections (read in order)

1. [Hive to Unity Catalog migration options](<01_Hive_to_Unity_Catalog_migration_op.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Upgrade a schema or tables from the Hive metastore to Unity Catalog external tables using the upgrade wizard](<03_Upgrade_a_schema_or_tables_from_th.md>)
4. [Upgrade a Hive table to a Unity Catalog external table using SYNC](<04_Upgrade_a_Hive_table_to_a_Unity_Ca.md>)
5. [Upgrade a Hive managed table to a Unity Catalog managed table using CLONE](<05_Upgrade_a_Hive_managed_table_to_a.md>)
6. [Upgrade a Hive table to a Unity Catalog managed table using CREATE TABLE AS SELECT](<06_Upgrade_a_Hive_table_to_a_Unity_Ca.md>)
7. [Add comments to indicate that a Hive table has been migrated](<07_Add_comments_to_indicate_that_a_Hi.md>)
