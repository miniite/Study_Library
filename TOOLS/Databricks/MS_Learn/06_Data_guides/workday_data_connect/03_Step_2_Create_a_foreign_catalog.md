---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/workday_data_connect/03_Step_2_Create_a_foreign_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Workday Data Connect catalog federation - Step 2: Create a foreign catalog

[← Step 1: Create a connection](<02_Step_1_Create_a_connection.md>) · [Step 3: Grant permissions and query the catalog →](<04_Step_3_Grant_permissions_and_query.md>) · section 3/4 of [Workday Data Connect catalog federation](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to use catalog federation to govern Workday Data Connect Iceberg tables in Unity Catalog and query them directly from Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect](https://learn.microsoft.com/en-us/azure/databricks/query-federation/workday-data-connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A foreign catalog mirrors the Workday Data Connect catalog in Unity Catalog so that you can use Unity Catalog to manage access to the Workday tables and query them from Azure Databricks compute.

To create a foreign catalog, you can use Catalog Explorer or the `CREATE FOREIGN CATALOG` SQL command in a notebook or the Databricks SQL query editor.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. At the top of the **Catalog** pane, click the ![Add or plus icon](<../../_media/add_icon_c563c9_5492be.png>) plus icon and select **Create a catalog** from the menu.
3. On the **Create a new catalog** dialog, enter a name for the catalog.
4. Select a **Type** of **Foreign**.
5. Select the **Connection** you created in Step 1.
6. For **Storage location**, enter the cloud storage path where Azure Databricks stores metadata for the federated tables.
7. Click **Create**.

### SQL

Run the following command in a notebook or the Databricks SQL query editor. Items in brackets are optional.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] <catalog-name>
USING CONNECTION <connection-name>
OPTIONS (storage_root '<storage-root-path>');
```

- `storage_root`: Required. An external location path that Azure Databricks can write to. Azure Databricks uses this location to store metadata for the federated tables. Workday table data isn't copied to this location.

The foreign catalog always mirrors the entire Workday Data Connect catalog that your credentials grant access to. To scope down what's visible, set a `principal_role` that grants read access to only the tables you want when you create the connection.
