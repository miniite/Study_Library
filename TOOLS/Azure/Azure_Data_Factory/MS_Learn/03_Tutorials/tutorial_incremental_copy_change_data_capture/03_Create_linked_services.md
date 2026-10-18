---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_data_capture/03_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC) - Create linked services

[← Prerequisites](<02_Prerequisites.md>) · [Create datasets →](<04_Create_datasets.md>) · section 3/9 of [Incrementally load data from Azure SQL Managed Instance to Azure Storage using change data capture (CDC)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - In this tutorial, you create an Azure Data Factory pipeline that copies delta data incrementally from a table in Azure SQL Managed Instance database to Azure Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-data-capture-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create linked services in a data factory to link your data stores and compute services to the data factory. In this section, you create linked services to your Azure Storage account and Azure SQL MI.

### Create Azure Storage linked service.
In this step, you link your Azure Storage Account to the data factory.

1. Click **Connections**, and click **+ New**.

   ![New connection button](<../../_media/new_connection_button_storage_c21ffe.png>)
2. In the **New Linked Service** window, select **Azure Blob Storage**, and click **Continue**.

   ![Select Azure Blob Storage](<../../_media/select_azure_storage_c88616.png>)
3. In the **New Linked Service** window, do the following steps:

   1. Enter **AzureStorageLinkedService** for **Name**.
   2. Select your Azure Storage account for **Storage account name**.
   3. Click **Save**.

   ![Azure Storage Account settings](<../../_media/azure_storage_linked_service_settings_665af6.png>)

### Create Azure SQL MI Database linked service.
In this step, you link your Azure SQL MI database to the data factory.

> **Note**
> For those using SQL MI see [here](<../../05_Connectors_and_Data_Movement/connector_azure_sql_managed_instance/02_Prerequisites.md#prerequisites>) for information regarding access via public vs private endpoint. If using private endpoint one would need to run this pipeline using a self-hosted integration runtime. The same would apply to those running SQL Server on-prem, in a VM or VNet scenarios.

1. Click **Connections**, and click **+ New**.
2. In the **New Linked Service** window, select **Azure SQL Database Managed Instance**, and click **Continue**.
3. In the **New Linked Service** window, do the following steps:

   1. Enter **AzureSqlMI1** for the **Name** field.
   2. Select your SQL server for the **Server name** field.
   4. Select your SQL database for the **Database name** field.
   5. Enter name of the user for the **User name** field.
   6. Enter password for the user for the **Password** field.
   7. Click **Test connection** to test the connection.
   8. Click **Save** to save the linked service.

   ![Azure SQL MI Database linked service settings](<../../_media/azure_sql_managed_instance_database_link_d79cdc.png>)
