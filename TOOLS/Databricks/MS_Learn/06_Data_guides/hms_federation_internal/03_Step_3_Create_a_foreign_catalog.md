---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/hms_federation_internal/03_Step_3_Create_a_foreign_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable Hive metastore federation for a legacy workspace Hive metastore - Step 3: Create a foreign catalog

[← Step 2: Create external locations for data in your internal legacy Hive metastore](<02_Step_2_Create_external_locations_f.md>) · [overview ↑](<_index.md>) · section 3/3 of [Enable Hive metastore federation for a legacy workspace Hive metastore](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to enable Hive metastore federation for internal Azure Databricks workspace Hive metastores. Hive metastore federation enables you to use Unity Catalog to govern tables that are registered in a Hive metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal](https://learn.microsoft.com/en-us/azure/databricks/query-federation/hms-federation-internal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

You may already have completed this step if you used the connection creation wizard in Catalog Explorer to complete Step 1. If you did not create the foreign catalog when you completed step 1, or if you used SQL to create the connection, you must follow the instructions in this section.

In this step, you use the connection that you created in step 1 to create a foreign catalog in Unity Catalog that points to the external location that you created in step 2. A [foreign catalog](<../query_federation.md>) is a securable object in Unity Catalog that mirrors a database or catalog in an external data system, enabling you to perform queries on that data in your Azure Databricks workspace, with access managed by Unity Catalog. In this case, the mirrored catalog is your data registered in a Hive metastore.

Any time a user or workflow interacts with the foreign catalog, metadata is synced from the Hive metastore.

### Requirements

**Permission requirements**:

To create the foreign catalog:

- The `CREATE CATALOG` privilege on your Unity Catalog metastore.
- Either ownership of the connection or the `CREATE FOREIGN CATALOG` privilege on the connection.
- To enter authorized paths for the foreign catalog, you must have the `CREATE FOREIGN SECURABLE` privilege on an external location that covers those paths. The owner of the external location has this privilege by default.

To work with the foreign catalog:

- Ownership of the catalog or `USE CATALOG`

**Compute requirements**:

- To create the catalog using Catalog Explorer: no compute required.
- To create the catalog using SQL: Databricks Runtime 13.3 LTS or above.
- To work with the catalog: a compute with standard access mode on Databricks Runtime 13.3 LTS, 14.3 LTS, 15.1 or above.

### Create the foreign catalog

To create a foreign catalog, you can use Catalog Explorer or the `CREATE FOREIGN CATALOG` SQL command in an Azure Databricks notebook or the SQL query editor.

See also [Manage and work with foreign catalogs](<../foreign_catalogs.md>).

Note

You can also use the Unity Catalog API. See [Create a catalog](https://docs.databricks.com/api/workspace/catalogs/create) in the Databricks REST API reference.

#### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. On the **Quick access** page, click the **Add data** button and select **Add a catalog** .
3. Enter a **Catalog name** and select a catalog **Type** of **Foreign**.
4. Select the **Connection** that you created in Step 1 from the drop-down.
5. In the **Authorized paths** field, enter paths to the cloud storage locations that you defined as external locations in Step 2. For example, `abfss://container@storageaccount.dfs.core.windows.net/demo, abfss://container@storageaccount.dfs.core.windows.net/depts/finance`.

   Authorized paths are an added layer of security for foreign catalogs backed by Hive metastore federation. See [What are authorized paths?](<../hms_federation_concepts/_index.md>).
6. In the **Storage location** field, specify a location in cloud storage where catalog metadata will be stored. For example, `abfss://container@storageaccount.dfs.core.windows.net/catalog-metadata`.
7. Click **Create**.
8. (Optional) Click **Configure** to open a wizard that walks you through granting permissions on the catalog and adding tags. You can also perform these steps later.

   See [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>) and [Apply tags to Unity Catalog securable objects](<../tags/_index.md>).
9. (Optional) Bind the catalog to specific workspaces.

   By default, catalogs can be accessed from any workspace attached to the Unity Catalog metastore (restricted by user privileges). If you want to allow access only from specific workspaces, go to the **Workspaces** tab and assign workspaces. See [Workspace-catalog binding](<../../27_Unity_Catalog/workspace_catalog_binding.md>).
10. Populate the foreign catalog with the Hive metastore metadata.

    Any time a user or workflow interacts with the foreign catalog, metadata is synced from the Hive metastore. The first interaction populates the catalog in Unity Catalog and makes its contents visible in the Catalog Explorer UI. You can populate the catalog by selecting and starting a [supported compute resource](#require) in Catalog Explorer. You must be the catalog owner (which you are by virtue of creating the catalog) or a user with the `USE CATALOG` privilege.

#### SQL

Run the following SQL command in a notebook or the SQL query editor. Items in square brackets are optional. Replace the placeholder values:

- `<catalog-name>`: Name for the catalog in Azure Databricks.
- `<connection-name>`: The name of the connection object that you created in Step 1.
- `<path1>,<path2>`: Paths to the cloud storage locations that you defined as external locations in Step 2. For example, `abfss://container@storageaccount.dfs.core.windows.net/demo, abfss://container@storageaccount.dfs.core.windows.net/depts/finance`. Authorized paths are an added layer of security for foreign catalogs backed by Hive metastore federation. See [What are authorized paths?](<../hms_federation_concepts/_index.md>). If you don't add authorized paths when you create the catalog, you can use `ALTER CATALOG` to add them later. See [ALTER CATALOG](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-alter-catalog).
- `<storage-location>`: A location in cloud storage where catalog metadata is stored. For example, `abfss://container@storageaccount.dfs.core.windows.net/catalog-metadata`.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] <catalog-name> USING CONNECTION <connection-name>
OPTIONS (
  authorized_paths '<path1>,<path2>',
  storage_root '<storage-location>'
);
```

Any time a user or workflow interacts with the federated catalog, metadata is synced from the Hive metastore.

Note

If a foreign table has a storage location on DBFS, and the DBFS mount point that backs the table has been re-mapped to a different path since the table was last accessed, access to the table will fail with the `UC_RESOLVED_DBFS_PATH_MISMATCH` error code. Use the following command to update the resolved DBFS location and fix the error:

```sql
REFRESH FOREIGN TABLE my_federated_catalog.schema.table RESOLVE DBFS LOCATION;
```

You must be an OWNER or have the MANAGE privilege on the table. See [REFRESH FOREIGN (CATALOG, SCHEMA, and TABLE)](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-refresh-foreign).
