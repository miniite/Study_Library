---
id: "TOOLS/Databricks/MS_Learn/25_Administration/default_storage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/storage/default-storage"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Default storage in Databricks

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/storage/default-storage)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to use default storage in Azure Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/storage/default-storage](https://learn.microsoft.com/en-us/azure/databricks/storage/default-storage); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how default storage on Azure Databricks works and how to create catalogs and data objects that use it.

## What is default storage?

Default storage is a fully managed object storage platform that provides ready-to-use storage in your Azure Databricks account. Some Azure Databricks features use default storage as an alternative to external storage.

Serverless workspaces use default storage for internal and workspace storage, and for the default catalog that gets created with the workspace. In serverless workspaces, you can create additional catalogs in either default storage or in your own [cloud object storage](<../06_Data_guides/cloud_storage/_index.md>).

In both classic workspaces and serverless workspaces, default storage is used by features to store things like control plane metadata, derived data, models, and other artifacts. For example, [Clean Rooms](<../10_Data_sharing/clean_rooms/_index.md>), [Data Classification](<../27_Unity_Catalog/data_classification/_index.md>), [Anomaly detection](<../27_Unity_Catalog/anomaly_detection/_index.md>), [Knowledge Assistant](<../13_Develop_agents/knowledge_assistant/_index.md>), [automated session restoration for serverless notebooks](<../20_Notebooks/notebook_compute.md#restore>), and [OpenSharing foreign table sharing](<../10_Data_sharing/create_share/_index.md>) all use a workspace's default storage. Refer to the individual feature documentation for details on what each feature stores on default storage.

Note

For information on monitoring default storage costs in your account, see [Monitor default storage costs](<default_storage_ed0254.md>).

## Requirements

- Creating catalogs on default storage is only available in [serverless workspaces](<serverless_workspaces.md>).
- By default, catalogs that use default storage are only accessible from the workspace where they are created. You can grant other workspaces access, including classic workspaces, but they must use serverless compute to access data in the catalog. See [Workspace-catalog binding](<../27_Unity_Catalog/workspace_catalog_binding.md>).
- You must have `CREATE CATALOG` privileges to create a catalog with default storage. See [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).
- If your client is using the Azure Databricks ODBC driver to access a default storage catalog from behind a firewall, you must configure your firewall to allow access to Azure Databricks regional storage gateways. For IP and domain name details for default storage, see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).

## Create a new catalog

Complete the following steps to create a new catalog using default storage:

1. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog** in the sidebar. Catalog Explorer appears.
2. Click **Create catalog**. The **Create a new catalog** dialog appears.
3. Provide a **Catalog name** that is unique in your account.
4. Select the option to **Use default storage**.
5. Click **Create**.

In serverless workspaces, you can also use the following SQL command to create a new catalog in your default storage. You do not need to specify a location for the catalog.

```sql
CREATE CATALOG [ IF NOT EXISTS ] catalog_name
    [ COMMENT comment ]
```

## Work with default storage

All interactions with default storage require serverless, Unity Catalog-enabled compute.

Resources backed by default storage use the same privilege model as other objects in Unity Catalog. You must have sufficient privileges to create, view, query, or modify data objects. See [Unity Catalog privileges reference](<../27_Unity_Catalog/privileges_reference/_index.md>).

You work with default storage by creating and interacting with managed tables and managed volumes backed by default storage. See [Unity Catalog managed tables for Delta Lake and Apache Iceberg](<../21_Tables/managed/_index.md>) and [What are Unity Catalog volumes?](<../06_Data_guides/volumes/_index.md>).

You can use Catalog Explorer, notebooks, the SQL editor, and dashboards to interact with data objects stored in default storage.

### Example tasks

The following are examples of tasks you can complete with default storage:

- Upload local files to a managed volume or to create a managed table. See [Work with files in Unity Catalog volumes](<../06_Data_guides/volume_files/_index.md>) and [Create or modify a table using file upload](https://learn.microsoft.com/en-us/azure/databricks/ingestion/create-or-modify-table).
- Query data with notebooks. See [Tutorial: Query and visualize data from a notebook](<../04_Get_started_tutorials/quick_start.md>).
- Create a dashboard. See [Create a dashboard](<../16_Business_intelligence/create_dashboard/_index.md>).
- Query data with SQL and schedule SQL queries. See [Databricks SQL editor](<../09_Data_warehousing/sql_editor.md>).
- Ingest data from an external volume to a managed table. See [Using Auto Loader with Unity Catalog](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/unity-catalog).
- Ingest data to a managed table with Fivetran. See [Connect to Fivetran](<../24_Technology_partners/fivetran.md>).
- Use BI tools to explore managed tables. See [Connect Tableau and Azure Databricks](<../24_Technology_partners/tableau/_index.md>) and [Power BI with Azure Databricks](<../24_Technology_partners/power_bi.md>).
- Run serverless notebooks. See [Serverless compute for notebooks](<../18_Compute/notebooks.md>).
- Run serverless jobs. See [Run your Lakeflow Jobs with serverless compute for workflows](<../07_Data_Engineering/run_serverless_jobs/_index.md>).
- Run model serving endpoints. See [Deploy models using Model Serving](<../15_Machine_learning/model_serving/_index.md>).
- Run serverless Lakeflow pipelines. See [Configure a serverless pipeline](<../07_Data_Engineering/serverless.md>).
- Use predictive optimization on your tables. See [Predictive optimization for Unity Catalog managed tables](<../21_Tables/predictive_optimization/_index.md>).

## Storage lifecycle after dropping an object

When you delete a managed table or volume that uses default storage, the data files are retained to allow for a 7-day recovery window. After the recovery window ends, the data files are permanently deleted (purged) within 48 hours. Storage billing continues during the recovery window and stops once the recovery window ends. For details about the data file lifecycle, billing, and recovery options, see [Object storage lifecycle in Unity Catalog](<../27_Unity_Catalog/object_storage_lifecycle/_index.md>).

## Limitations

The following limitations apply:

- Classic compute (any compute that is not serverless) cannot interact with data assets in default storage.
- OpenSharing supports sharing tables to any recipient (open or Azure Databricks), and recipients can use classic compute to access shared tables.

  - This feature is not supported in the following regions: `southcentralus`, `uksouth`, and `westus2`.
  - All other shareable assets can only be openshared with Azure Databricks recipients on the same cloud. Recipients must use serverless compute.
- Tables with partitioning enabled cannot be openshared.
- Assets that use default storage can't be openshared to external Iceberg clients.
- External Iceberg and Delta clients cannot directly access the underlying metadata, manifest list, and data files for UC tables on default storage (FileIO access is not supported). However, BI tools such as Power BI and Tableau can access Unity Catalog tables on default storage using ODBC and JDBC drivers. External clients can also access Unity Catalog volumes on default storage using the Files API.
- Default storage supports external access via Azure Databricks [ODBC](<../23_Developers/odbc.md>) and [JDBC](<../23_Developers/jdbc.md>) drivers, including the ODBC driver's [Cloud Fetch](<../23_Developers/capability.md#cloud-fetch-in-odbc>) performance optimization for queries over larger datasets. However, if you are accessing a default storage table from a workspace that has front-end Private Link enabled, your ODBC client queries that return results larger than approximately 5 MiB will fail because the Cloud Fetch optimization for default storage tables does not currently support front-end Private Link.
- Credential vending is not supported, such as when external systems connect to the Unity REST API or Iceberg REST catalog. See [Unity Catalog credential vending for external system access](<../06_Data_guides/credential_vending.md>).
