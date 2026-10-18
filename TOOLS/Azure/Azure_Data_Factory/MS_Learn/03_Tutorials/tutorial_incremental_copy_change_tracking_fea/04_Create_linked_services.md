---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/04_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - Create linked services

[← Create a data factory](<03_Create_a_data_factory.md>) · [Create datasets →](<05_Create_datasets.md>) · section 4/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create linked services in a data factory to link your data stores and compute services to the data factory. In this section, you create linked services to your Azure storage account and your database in Azure SQL Database.

### Create an Azure Storage linked service

To link your storage account to the data factory:

1. In the Data Factory UI, on the **Manage** tab, under **Connections**, select **Linked services**. Then select **+ New** or the **Create linked service** button.
   ![Screenshot that shows selections for creating a linked service.](<../../_media/new_connection_button_storage_e44e6b.png>)
1. In the **New Linked Service** window, select **Azure Blob Storage**, and then select **Continue**.
1. Enter the following information:
   1. For **Name**, enter **AzureStorageLinkedService**.
   1. For **Connect via integration runtime**, select the integration runtime.
   1. For **Authentication type**, select an authentication method.
   1. For **Storage account name**, select your Azure storage account.
1. Select **Create**.

### Create an Azure SQL Database linked service

To link your database to the data factory:

1. In the Data Factory UI, on the **Manage** tab, under **Connections**, select **Linked services**. Then select **+ New**.
1. In the **New Linked Service** window, select **Azure SQL Database**, and then select **Continue**.
1. Enter the following information:
   1. For **Name**, enter **AzureSqlDatabaseLinkedService**.
   1. For **Server name**, select your server.
   1. For **Database name**, select your database.
   1. For **Authentication type**, select an authentication method. This tutorial uses SQL authentication for demonstration.
   1. For **User name**, enter the name of the user.
   1. For **Password**, enter a password for the user. Or, provide the information for **Azure Key Vault - AKV linked service**, **Secret name**, and **Secret version**.
1. Select **Test connection** to test the connection.
1. Select **Create** to create the linked service.

   ![Screenshot that shows settings for an Azure SQL Database linked service.](<../../_media/azure_sql_database_linked_service_settin_3374dc.png>)
