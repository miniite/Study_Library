---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/ucx/05_Step_3_Run_the_table_migration_wor"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use the UCX utilities to upgrade your workspace to Unity Catalog - Step 3. Run the table migration workflow

[← Step 2. Run the group migration workflow](<04_Step_2_Run_the_group_migration_wor.md>) · [Additional tools →](<06_Additional_tools.md>) · section 5/6 of [Use the UCX utilities to upgrade your workspace to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn about UCX, the Databricks Labs project that helps you upgrade your non-Unity-Catalog workspace to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/ucx); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The table migration workflow upgrades tables from the Hive metastore to the Unity Catalog metastore. External tables in the Hive metastore are upgraded as external tables in Unity Catalog, using [SYNC](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-sync). Managed tables in the Hive metastore that are stored in workspace storage (also known as DBFS root) are upgraded as managed tables in Unity Catalog, using [DEEP CLONE](<../../21_Tables/clone_2e9b9b/_index.md>).

Hive managed tables must be in Delta or Parquet format to be upgraded. External Hive tables must be in one of the data formats listed in [Work with external tables](<../../21_Tables/external.md>).

### Run the preparatory commands

Table migration includes a number of preparatory tasks that you run before you run the table migration workflow. You perform these tasks using the following Databricks CLI commands:

- The `create-table-mapping` command, which creates a CSV file that maps a target Unity Catalog catalog, schema, and table to each Hive table that will be upgraded. You should review and update the mapping file before proceeding with the migration workflow.
- The `create-uber-principal` command, which creates a service principal with read-only access to all storage used by the tables in this workspace. The workflow job compute resource uses this principal to upgrade the tables in the workspace. Deprovision this service principal when you are done with your upgrade.
- (Optional) The `principal-prefix-access` command, which identifies the storage accounts and storage access credentials used by the Hive tables in the workspace.
- (Optional) The `migrate-credentials` command, which creates Unity Catalog storage credentials from the storage access credentials identified by `principal-prefix-access`.
- (Optional) The `migration locations` command, which creates Unity Catalog external locations from the storage locations identified by the assessment workflow, using the storage credentials created by `migrate-credentials`.
- (Optional) The `create-catalogs-schemas`command, which creates Unity Catalog catalogs and schemas that will hold the upgraded tables.

For details, including additional table migration workflow commands and options, see [Table migration commands](https://databrickslabs.github.io/ucx/docs/reference/commands/#table-migration-commands) in the UCX readme.

### Run the table migration

Once you've run the preparatory tasks, you can run the table migration workflow from the UCX-generated README notebook or from **Jobs & Pipelines** in the workspace UI.

The output of each workflow task is stored in Delta tables in the `$inventory_database` schema that you specify during installation. You can use these tables to perform further analysis and decision-making. You might need to run the table migration workflow multiple times to ensure that all tables are upgraded successfully.

For complete table migration instructions, see your UCX-generated README notebook and the [Table Migration Workflows](https://databrickslabs.github.io/ucx/docs/reference/workflows/#table-migration-workflows) in the UCX readme.
