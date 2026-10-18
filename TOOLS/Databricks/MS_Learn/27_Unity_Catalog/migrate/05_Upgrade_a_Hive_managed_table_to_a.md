---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/05_Upgrade_a_Hive_managed_table_to_a"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Upgrade a Hive managed table to a Unity Catalog managed table using CLONE

[← Upgrade a Hive table to a Unity Catalog external table using SYNC](<04_Upgrade_a_Hive_table_to_a_Unity_Ca.md>) · [Upgrade a Hive table to a Unity Catalog managed table using CREATE TABLE AS SELECT →](<06_Upgrade_a_Hive_table_to_a_Unity_Ca.md>) · section 5/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use `CREATE TABLE CLONE` to upgrade managed Delta tables in your Hive metastore to managed tables in Unity Catalog. You can clone individual tables. You must use deep clones when you clone tables from the legacy Hive metastore to Unity Catalog.

For help deciding when to use `CLONE`, see [Hive to Unity Catalog migration options](#comparison-table). For more information about `CLONE`, see [Clone a table on Azure Databricks](<../../21_Tables/clone_2e9b9b/_index.md>).

### Requirements

**Data format requirements**:

- Managed Hive tables in Delta format.

**Compute requirements**:

- A compute resource that supports Unity Catalog. See [Prerequisites](#prerequisites).

**Permission requirements**:

- The `USE CATALOG` and `USE SCHEMA` privileges on the catalog and schema that you add the table to, along with `CREATE TABLE` on the schema, or you must be the owner of the catalog or schema. See [Unity Catalog privileges reference](<../privileges_reference/_index.md>).
- If your compute uses standard access mode, you need access to the tables in the Hive metastore, granted using legacy table access control. See [Prerequisites](#prerequisites).

### Upgrade process

To upgrade managed tables in your Hive metastore to managed tables in Unity Catalog:

1. In a notebook or the SQL query editor, run one of the following:

   Deep clone a managed table in the Hive metastore:

   ```sql
   CREATE OR REPLACE TABLE <uc-catalog>.<uc-schema>.<new-table>
   DEEP CLONE hive_metastore.<source-schema>.<source-table>;
   ```

   For information about additional parameters, including table properties, see [CREATE TABLE CLONE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-clone).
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

   Don't drop the old table if you are still relying on deprecation comments to help you find and update existing code that references the old table. Likewise, don't drop the old table if you performed a shallow clone. Shallow clones reference data from the source Hive table.
