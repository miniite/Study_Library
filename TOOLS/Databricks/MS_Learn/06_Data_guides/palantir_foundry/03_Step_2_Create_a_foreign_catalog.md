---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/palantir_foundry/03_Step_2_Create_a_foreign_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Palantir Foundry catalog federation - Step 2: Create a foreign catalog

[← Step 1: Create a connection](<02_Step_1_Create_a_connection.md>) · [Root folder and namespace mapping →](<04_Root_folder_and_namespace_mapping.md>) · section 3/5 of [Palantir Foundry catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Palantir Foundry catalog federation lets Unity Catalog govern Palantir Foundry Iceberg tables and query them directly from cloud storage on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry](https://learn.microsoft.com/en-us/azure/databricks/query-federation/palantir-foundry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Permissions required**: `CREATE CATALOG` permission on the metastore and either ownership of the connection or the `CREATE FOREIGN CATALOG` privilege on the connection.

A foreign catalog mirrors your Palantir Foundry root folder so that you can query and manage access to its tables using Azure Databricks and Unity Catalog. To create a foreign catalog, use the connection that you created in [Step 1: Create a connection](#connection).

Create a foreign catalog by using Catalog Explorer or the `CREATE FOREIGN CATALOG` SQL command in an Azure Databricks notebook or the Databricks SQL query editor.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) **Add** icon and select **Add a catalog** from the menu.
3. Enter a **Catalog name** and select a catalog **Type** of **Foreign**.
4. Select the **Connection** that you created in [Step 1: Create a connection](#connection) from the drop-down menu.
5. For **Root folder**, enter the Palantir Foundry folder where Unity Catalog looks for schemas and tables to federate, for example `/space-name/project-name/folder-name`. See [Root folder and namespace mapping](#root-folder).
6. In the **Storage location** field, specify a writable cloud storage location that stores metadata for the Iceberg tables in this catalog. The Azure Databricks-managed service account must have read-write access to it. This location can be any storage bucket and does not need to be related to the table buckets.
7. Click **Create catalog**.
8. Assign workspace access, an owner, and privileges as prompted.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Items in square brackets are optional. Replace the placeholder values:

- `<catalog-name>`: Name for the catalog in Azure Databricks.
- `<connection-name>`: The name of the connection that you created in [Step 1: Create a connection](#connection).
- `<root-folder>`: The Palantir Foundry folder where Unity Catalog looks for schemas and tables to federate, for example `/space-name/project-name/folder-name`. See [Root folder and namespace mapping](#root-folder).
- `<storage-location>`: A writable cloud storage location that stores metadata for the Iceberg tables in this catalog. The Azure Databricks-managed service account must have read-write access to it. This location can be any storage bucket and does not need to be related to the table buckets.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] <catalog-name>
USING CONNECTION <connection-name>
OPTIONS (
  root_folder '<root-folder>',
  storage_root '<storage-location>'
);
```

Unity Catalog discovers the folders and tables under the [root folder](#root-folder):

- Palantir Foundry subfolders become Unity Catalog schemas.
- Palantir Foundry Iceberg tables become Unity Catalog foreign tables.

## Step 3: Grant permissions and query the catalog

After you set up catalog federation, users must have the appropriate Unity Catalog permissions to access federated tables:

- All users need `USE CATALOG` and `USE SCHEMA` permissions on the catalog and schema respectively.
- To read from a federated table, users need the `SELECT` permission.

For more information about Unity Catalog privileges and how to grant them, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).

After you grant permissions, users can query the foreign tables from Azure Databricks:

```sql
SELECT * FROM <catalog-name>.<schema>.<table>;
```
