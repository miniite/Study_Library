---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/migrate/03_Upgrade_a_schema_or_tables_from_th"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Upgrade Hive tables and views to Unity Catalog - Upgrade a schema or tables from the Hive metastore to Unity Catalog external tables using the upgrade wizard

[← Prerequisites](<02_Prerequisites.md>) · [Upgrade a Hive table to a Unity Catalog external table using SYNC →](<04_Upgrade_a_Hive_table_to_a_Unity_Ca.md>) · section 3/7 of [Upgrade Hive tables and views to Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to upgrade tables and views in your Azure Databricks workspace-local Hive metastore to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/migrate); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can copy complete schemas (databases) and multiple external or managed tables from your Azure Databricks default Hive metastore to the Unity Catalog metastore using the **Catalog Explorer** upgrade wizard. The upgraded tables will be external tables in Unity Catalog.

For help deciding when to use the upgrade wizard, see [Hive to Unity Catalog migration options](#comparison-table).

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

1. Click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar to open the [Catalog Explorer](<../../06_Data_guides/catalog_explorer.md>).
2. Select `hive_metastore` as your catalog and select the schema (database) that you want to upgrade.

   ![Select database](<../../_media/data_explorer_select_database_3b0585_c8a583.png>)
3. Click **Upgrade** at the top right of the schema detail view.
4. Select all of the tables that you want to upgrade and click **Next**.

   Only external tables in formats supported by Unity Catalog can be upgraded using the upgrade wizard. See [Work with external tables](<../../21_Tables/external.md>).
5. Set the destination catalog, schema (database), and owner for each table.

   Users will be able to access the newly created table in the context of their privileges on the [catalog and schema](<../../06_Data_guides/database_objects.md>).

   Table owners have all privileges on the table, including `SELECT` and `MODIFY`. If you don't select an owner, the managed tables are created with you as the owner. Databricks generally recommends that you grant table ownership to groups. To learn more about object ownership in Unity Catalog, see [Manage object ownership](<../manage_privileges/_index.md>).

   To assign the same catalog and schema to multiple tables, select the tables and click the **Set destination** button.

   To assign the same owner to multiple tables, select the tables and click the **Set owner** button.
6. Review the table configurations. To modify them, click the **Previous** button.
7. Click **Run upgrade** to run the upgrade immediately or click **Create notebook for upgrade**.

   If you create a notebook for upgrade, name your notebook and choose a path to save it. Then run the notebook.

   When the upgrade is done, each table's metadata has been copied from Hive metastore to Unity Catalog. These tables are marked as upgraded in the upgrade wizard.
8. Define fine-grained access control using the **Permissions** tab of each new table.
9. (Optional) Add comments to each upgraded Hive table that points users to the new Unity Catalog table.

   Return to the original table in the `hive.metastore` catalog to add the table comment.

   If you use the following syntax in the table comment, notebooks and SQL query editor queries that reference the deprecated Hive table will display the deprecated table name using strikethrough text, display the comment as a warning, and provide a **Quick Fix** link to Genie Code, which can update your code to reference the new table.

   ```
   This table is deprecated. Please use catalog.default.table instead of hive_metastore.schema.table.
   ```

   See [Add comments to indicate that a Hive table has been migrated](#deprecated-comment).
10. Modify your workloads to use the new tables.

    If you added a comment to the original Hive table like the one listed in the optional previous step, you can use Genie Code to help you find and modify workloads. See [Use Genie Code to update a deprecated table reference](#update-deprecated).

    Note

    If you no longer need the old tables, you can drop them from the Hive metastore. Dropping an external table does not modify the data files on your cloud tenant.
