---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/upgrade/04_Upgrade_tables_in_your_Hive_metast"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade an Azure Databricks workspace to Unity Catalog - Upgrade tables in your Hive metastore to Unity Catalog tables

[← Provision users, groups, and service principals to your account](<03_Provision_users_groups_and_service.md>) · [Update queries and jobs to work with your upgraded tables and paths to data →](<05_Update_queries_and_jobs_to_work_wi.md>) · section 4/9 of [Upgrade an Azure Databricks workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Learn how to upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/upgrade/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your workspace was in service before it was enabled for Unity Catalog, it has a Hive metastore that likely contains data that you want to continue to use. Databricks recommends that you upgrade the tables managed by the Hive metastore to the Unity Catalog metastore.

### Option 1: Federate, then upgrade foreign tables

The recommended approach is to first federate your Hive metastore as a foreign catalog, then upgrade the foreign tables in place. This two-step process allows you to migrate tables without data movement while preserving table history, configuration, permissions, and views.

First, federate your Hive metastore as a foreign catalog in Unity Catalog. This allows you to access your existing tables through Unity Catalog, and prepares them for upgrading.

For instructions on federating your Hive metastore, see [Hive metastore federation: enable Unity Catalog to govern tables registered in a Hive metastore](<../../06_Data_guides/hms_federation_concepts/_index.md>).

Note

If you choose not to upgrade your tables and want to continue working with the federated catalog permanently, you can do so. However, Databricks recommends completing the upgrade to take full advantage of Unity Catalog features.

After federating your Hive metastore, you can upgrade the foreign tables to Unity Catalog tables without any data movement. This workflow upgrades tables in place, preserving table history, configuration, permissions, and views.

Databricks recommends upgrading to a managed table to unlock Unity Catalog predictive optimization, which includes automatic maintenance (compaction, clustering, vacuuming) and performance improvements. To upgrade a foreign table to a Unity Catalog managed table, run the following command with `MOVE`. This converts the table in place and disables access to the source table in the external catalog:

```sql
ALTER TABLE <foreign_catalog>.<schema>.<table_name> SET MANAGED MOVE;
```

Alternatively, to upgrade a foreign table to a Unity Catalog external table, run the following command:

```sql
ALTER TABLE <foreign_catalog>.<schema>.<table_name> SET EXTERNAL;
```

After your tables are migrated and you no longer rely on federation to your external catalog, you can remove the connection to the foreign catalog:

```sql
ALTER CATALOG <foreign_catalog> DROP CONNECTION;
```

For more details on this workflow, see [Foreign tables using SQL](<../../21_Tables/convert_to_managed/_index.md>).

### Option 2: Upgrade tables directly

If you choose not to use the federation-based upgrade workflow, you can upgrade tables directly using `SYNC` or `CREATE TABLE AS SELECT`. See [Upgrade Hive tables and views to Unity Catalog](<../migrate/_index.md>).

## Grant access to upgraded or federated tables

Grant account-level users, groups, or service principals access to the new tables. See [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>).
