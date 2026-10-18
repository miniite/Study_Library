---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/salesforce_data_cloud/04_Create_a_foreign_catalog"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run federated queries on Salesforce Data 360 - Create a foreign catalog

[← Create an Azure Databricks connection](<03_Create_an_Azure_Databricks_connect.md>) · [Supported pushdowns →](<05_Supported_pushdowns.md>) · section 4/5 of [Run federated queries on Salesforce Data 360](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to configure Azure Databricks Lakehouse Federation to run federated queries on Salesforce Data 360 data that is not managed by Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud](https://learn.microsoft.com/en-us/azure/databricks/query-federation/salesforce-data-cloud); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

If you use the UI to create a connection to the data source, foreign catalog creation is included and you can skip this step.

A foreign catalog mirrors a database in an external data system so that you can query and manage access to data in that database using Azure Databricks and Unity Catalog. To create a foreign catalog, you use a connection to the data source that has already been defined.

To create a foreign catalog, you can use Catalog Explorer or the `CREATE FOREIGN CATALOG` SQL command in an Azure Databricks notebook or the SQL query editor. You can also use the Databricks REST API or the Databricks CLI to create a catalog. See [POST /api/2.1/unity-catalog/catalogs](https://docs.databricks.com/api/workspace/catalogs/create) and [Unity Catalog commands](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/commands#unity-catalog-commands).

**Permissions required:** `CREATE CATALOG` permission on the metastore and either ownership of the connection or the `CREATE FOREIGN CATALOG` privilege on the connection.

### Catalog Explorer

1. In your Azure Databricks workspace, click ![Data icon.](<../../_media/dataicon_a9f16b_878c65.svg>) **Catalog** to open Catalog Explorer.
2. In the upper right, click **Create Catalog**.
3. Enter the following properties for your Salesforce Data 360 catalog.
   - **Catalog name**: A user-friendly name for the catalog.
   - **Type**: `Foreign`.
   - **Connection name**: The name of the connection the catalog will be created on.
   - **Dataspace**: A Salesforce data space.
4. Click **Create**.

### SQL

Run the following SQL command in a notebook or the SQL query editor. Items in square brackets are optional.

```sql
CREATE FOREIGN CATALOG [IF NOT EXISTS] '<catalog-name>' USING CONNECTION '<connection-name>'
OPTIONS (dataspace '<dataspace>');
```

Replace the following values:

- `<catalog-name>`:
- `<connection-name>`:
- `<dataspace>`: Salesforce data space. For example, `default`.
