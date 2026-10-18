---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/04_Upgrade_a_Hive_table_to_a_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Upgrade a Hive table to a Unity Catalog external table using SYNC

[← Upgrade a schema or tables from the Hive metastore to Unity Catalog external tables using the upgrade wizard](<03_Upgrade_a_schema_or_tables_from_th.md>) · [Upgrade a Hive managed table to a Unity Catalog managed table using CLONE →](<05_Upgrade_a_Hive_managed_table_to_a.md>) · section 4/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can use the `SYNC` SQL command to copy external tables in your Hive metastore to external tables in Unity Catalog. You can sync individual tables or entire schemas.

You can also use `SYNC` to copy Hive managed tables that are stored outside of Databricks workspace storage (sometimes called DBFS root) to external tables in Unity Catalog. You cannot use it to copy Hive managed tables stored in workspace storage. To copy those tables, use [CREATE TABLE CLONE](#clone) instead.

The `SYNC` command performs a write operation to each source table it upgrades to add additional table properties for bookkeeping, including a record of the target Unity Catalog external table.

`SYNC` can also be used to update existing Unity Catalog tables when the source tables in the Hive metastore are changed. This makes it a good tool for transitioning to Unity Catalog gradually.

- For a demo of using `SYNC` to upgrade external tables, see [Unity Catalog - External Table on HMS](https://app.getreprise.com/launch/m6ErK0n/).
- For a demo of using `SYNC` to upgrade managed tables, see [Unity Catalog - Managed Table on HMS](https://app.getreprise.com/launch/MXxjgN6/).

For details, see [`SYNC`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-aux-sync). For help deciding when to use the upgrade wizard, see [Hive to Unity Catalog migration options](#comparison-table).

### Requirements

**Data format requirements**:

- See [Work with external tables](<../../21_Tables/external.md>).

**Compute requirements**:

- A compute resource that supports Unity Catalog. See [Prerequisites](#prerequisites).

**Unity Catalog object and permission requirements**:

- A [storage credential](<../../06_Data_guides/cloud_storage/_index.md>) for an [Azure managed identity](<../../06_Data_guides/azure_managed_identities/_index.md>) or service principal that authorizes Unity Catalog to access the tables' location path.
- An [external location](<../../06_Data_guides/cloud_storage/_index.md>) that references the storage credential you just created and the path to the data on your cloud tenant.
- `CREATE EXTERNAL TABLE` permission on the external locations of the tables to be upgraded.

**Hive table access requirements**:

- If your compute uses standard access mode, you need access to the tables in the Hive metastore, granted using legacy table access control. See [Prerequisites](#prerequisites).

### Upgrade process

To upgrade tables in your Hive metastore to Unity Catalog external tables using `SYNC`:

1. In a notebook or the SQL query editor, run one of the following:

   Sync an external Hive table:

   ```sql
   SYNC TABLE <uc-catalog>.<uc-schema>.<new-table> FROM hive_metastore.<source-schema>.<source-table>
   SET OWNER <principal>;
   ```

   Sync an external Hive schema and all of its tables:

   ```sql
   SYNC SCHEMA <uc-catalog>.<new-schema> FROM hive_metastore.<source-schema>
   SET OWNER <principal>;
   ```

   Sync a managed Hive table that is stored outside of Databricks workspace storage:

   ```sql
   SYNC TABLE <uc-catalog>.<uc-schema>.<new-table> AS EXTERNAL FROM hive_metastore.<source-schema>.<source-table>
   SET OWNER <principal>;
   ```

   Sync a schema that contains managed Hive tables that are stored outside of Databricks workspace storage:

   ```sql
   SYNC SCHEMA <uc-catalog>.<new-schema> AS EXTERNAL FROM hive_metastore.<source-schema>
   SET OWNER <principal>;
   ```
2. Grant account-level users or groups access to the new table. See [Manage privileges in Unity Catalog](<../manage_privileges/_index.md>).
3. (Optional) Add a comment to the original Hive table that points users to the new Unity Catalog table.

   Return to the original table in the `hive.metastore` catalog to add the table comment. To learn how to add table comments using Catalog Explorer, see [Add comments to data and AI assets](<../../06_Data_guides/comments.md>). To learn how to add table comments using SQL statements in a notebook or the SQL query editor, see [COMMENT ON](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-comment).

   If you use the following syntax in the table comment, notebooks and SQL query editor queries that reference the deprecated Hive table will display the deprecated table name using strikethrough text, display the comment as a warning, and provide a **Quick Fix** link to Genie Code, which can update your code to reference the new table.

   ```
   This table is deprecated. Please use catalog.default.table instead of hive_metastore.schema.table.
   ```

   See [Add comments to indicate that a Hive table has been migrated](#deprecated-comment).
4. After the table is migrated, users should update their existing queries and workloads to use the new table.

   If you added a comment to the original Hive table like the one listed in the optional previous step, you can use Genie Code to help you find and modify workloads. See [Use Genie Code to update a deprecated table reference](#update-deprecated).
5. Before you drop the old table, test for dependencies by revoking access to it and re-running related queries and workloads.

   Don't drop the old table if you are still relying on deprecation comments to help you find and update existing code that references the old table. Likewise, don't drop the old table if that table has changed since your original sync: `SYNC` can be used to update existing Unity Catalog tables with changes from source Hive tables.
