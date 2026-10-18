---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/06_Upgrade_a_Hive_table_to_a_Unity_Ca"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Upgrade a Hive table to a Unity Catalog managed table using CREATE TABLE AS SELECT

[← Upgrade a Hive managed table to a Unity Catalog managed table using CLONE](<05_Upgrade_a_Hive_managed_table_to_a.md>) · [Add comments to indicate that a Hive table has been migrated →](<07_Add_comments_to_indicate_that_a_Hi.md>) · section 6/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you cannot use or prefer not to use `CREATE TABLE CLONE` to migrate a table in your Hive metastore to a managed table in Unity Catalog, you can create a new managed table in Unity Catalog by querying the Hive table using `CREATE TABLE AS SELECT`. For information about the differences between `CREATE TABLE CLONE` and `CREATE TABLE AS SELECT`, see [Hive to Unity Catalog migration options](#comparison-table).

For a demo of upgrading a managed table using `CREATE TABLE AS SELECT`, see [Managed Tables On HMS Without SYNC](https://app.getreprise.com/launch/dyRBKBy/).

### Requirements

**Compute requirements**:

- A compute resource that supports Unity Catalog. See [Prerequisites](#prerequisites).

**Permission requirements**:

- The `USE CATALOG` and `USE SCHEMA` privileges on the catalog and schema that you add the table to, along with `CREATE TABLE` on the schema, or you must be the owner of the catalog or schema. See [Unity Catalog privileges reference](<../privileges_reference/_index.md>).
- If your compute uses standard access mode, you need access to the tables in the Hive metastore, granted using legacy table access control. See [Prerequisites](#prerequisites).

### Upgrade process

To upgrade a table in your Hive metastore to a managed table in Unity Catalog using `CREATE TABLE AS SELECT`:

1. Create a new Unity Catalog table by querying the existing table. Replace the placeholder values:

   - `<uc-catalog>`: The Unity Catalog catalog for the new table.
   - `<uc-schema>`: The Unity Catalog schema for the new table.
   - `<new-table>`: A name for the Unity Catalog table.
   - `<source-schema>`: The schema for the Hive table, such as `default`.
   - `<source-table>`: The name of the Hive table.

   #### SQL

   ```sql
   CREATE TABLE <uc-catalog>.<new-schema>.<new-table>
   AS SELECT * FROM hive_metastore.<source-schema>.<source-table>;
   ```

   #### Python

   ```python
   df = spark.table("hive_metastore.<source-schema>.<source-table>")

   df.write.saveAsTable(
     name = "<uc-catalog>.<uc-schema>.<new-table>"
   )
   ```

   #### R

   ```r
   %r
   library(SparkR)

   df = tableToDF("hive_metastore.<source-schema>.<source-table>")

   saveAsTable(
     df = df,
     tableName = "<uc-catalog>.<uc-schema>.<new-table>"
   )
   ```

   #### Scala

   ```scala
   val df = spark.table("hive_metastore.<source-schema>.<source-table>")

   df.write.saveAsTable(
     tableName = "<uc-catalog>.<uc-schema>.<new-table>"
   )
   ```

   If you want to migrate only some columns or rows, modify the `SELECT` statement.

   Note

   The commands presented here create a [managed table](<../../21_Tables/managed/_index.md>) in which data is copied into a dedicated *managed storage location*. If instead you want to create an [external table](<../../21_Tables/external.md>), where the table is registered in Unity Catalog without moving the data in cloud storage, see [Upgrade a schema or tables from the Hive metastore to Unity Catalog external tables using the upgrade wizard](#wizard-bulk). See also [Specify a managed storage location in Unity Catalog](<../../06_Data_guides/managed_storage.md>).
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

   Don't drop the old table if you are still relying on deprecation comments to help you find and update existing code that references the old table.

## Upgrade a view to Unity Catalog

After you upgrade all of a view's referenced tables to the same Unity Catalog metastore, you can [create a new view](<../../06_Data_guides/create_views.md>) that references the new tables.
