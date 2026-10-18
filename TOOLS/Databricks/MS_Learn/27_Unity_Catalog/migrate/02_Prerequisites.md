---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Prerequisites

[← Hive to Unity Catalog migration options](<01_Hive_to_Unity_Catalog_migration_op.md>) · [Upgrade a schema or tables from the Hive metastore to Unity Catalog external tables using the upgrade wizard →](<03_Upgrade_a_schema_or_tables_from_th.md>) · section 2/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To perform migrations, you must have:

- A workspace that has a Unity Catalog metastore and at least one Unity Catalog catalog. See [Get started with Unity Catalog](<../get_started.md>).
- Privileges on the Unity Catalog catalogs to which you are migrating tables. These privilege requirements are enumerated at the start of each procedure covered in this article.
- For migration to Unity Catalog external tables: storage credentials and external locations defined in Unity Catalog, and the `CREATE EXTERNAL TABLE` privilege on the external location.
- Access to Azure Databricks compute that meets both of the following requirements:

  - Supports Unity Catalog (SQL warehouses or compute resources that use standard or dedicated access mode).
  - Allows access to the tables in the Hive metastore.

  Because compute resources that use standard access mode are enabled for [legacy table access control](<../table_acls.md>) by default, that means that if you use that access mode, you must have table access control privileges on the Hive metastore that you are migrating from. You can grant yourself access using the following SQL command:

  ```sql
  GRANT ALL PRIVILEGES ON catalog hive_metastore TO `<user>`
  ```

  Alternatively, you can use a compute resource in dedicated access mode.

  Note

  For demos of updating compute for Unity Catalog, see:

  - [All-purpose compute](https://app.getreprise.com/launch/MXxj186/)
  - [SQL warehouses](https://app.getreprise.com/launch/V6WabBX/)

For more information about managing privileges on objects in the Hive metastore, see [Hive metastore privileges and securable objects (legacy)](<../object_privileges/_index.md>). For more information about managing privileges on objects in the Unity Catalog metastore, see [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>).

## Identify tables that are managed by the Hive metastore

To determine whether a table is currently registered in Unity Catalog, check the catalog name. Tables in the catalog `hive_metastore` are registered in the workspace-local Hive metastore. Any other catalogs listed are governed by Unity Catalog.

To view the tables in the `hive_metastore` catalog using Catalog Explorer:

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar.
2. In the catalog pane, browse to the `hive_metastore` catalog and expand the schema nodes.

You can also search for a specific table using the filter field in the Catalog pane.
