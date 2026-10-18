---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_bulk_copy_portal/03_Create_linked_services"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables in bulk by using Azure Data Factory in the Azure portal - Create linked services

[← Create a data factory](<02_Create_a_data_factory.md>) · [Create datasets →](<04_Create_datasets.md>) · section 3/6 of [Copy multiple tables in bulk by using Azure Data Factory in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Use Azure Data Factory and Copy Activity to copy data from a source data store to a destination data store in bulk.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You create linked services to link your data stores and computes to a data factory. A linked service has the connection information that the Data Factory service uses to connect to the data store at runtime. 

In this tutorial, you link your Azure SQL Database, Azure Synapse Analytics, and Azure Blob Storage data stores to your data factory. The Azure SQL Database is the source data store. The Azure Synapse Analytics is the sink/destination data store. The Azure Blob Storage is to stage the data before the data is loaded into Azure Synapse Analytics by using PolyBase. 

### Create the source Azure SQL Database linked service
In this step, you create a linked service to link your database in Azure SQL Database to the data factory. 

1. Open [Manage tab](<../../13_Authoring_Deployment_and_Scenarios/author_management_hub.md>) from the left pane.

1. On the Linked services page, select **+New** to create a new linked service.

   ![New linked service.](<../../_media/new_linked_service_496567.png>)
1. In the **New Linked Service** window, select **Azure SQL Database**, and click **Continue**. 
1. In the **New Linked Service (Azure SQL Database)** window, do the following steps: 

    a. Enter **AzureSqlDatabaseLinkedService** for **Name**.

    b. Select your server for **Server name**
    
    c. Select your database for **Database name**. 
    
    d. Enter **name of the user** to connect to your database. 
    
    e. Enter **password** for the user. 

    f. To test the connection to your database using the specified information, click **Test connection**.
  
    g. Click **Create** to save the linked service.

### Create the sink Azure Synapse Analytics linked service

1. In the **Connections** tab, click **+ New** on the toolbar again. 
1. In the **New Linked Service** window, select **Azure Synapse Analytics**, and click **Continue**. 
1. In the **New Linked Service (Azure Synapse Analytics)** window, do the following steps: 
   
    a. Enter **AzureSqlDWLinkedService** for **Name**.
     
    b. Select your server for **Server name**
     
    c. Select your database for **Database name**. 
     
    d. Enter **User name** to connect to your database. 
     
    e. Enter **Password** for the user. 
     
    f. To test the connection to your database using the specified information, click **Test connection**.
     
    g. Click **Create**.

### Create the staging Azure Storage linked service
In this tutorial, you use Azure Blob storage as an interim staging area to enable PolyBase for a better copy performance.

1. In the **Connections** tab, click **+ New** on the toolbar again. 
1. In the **New Linked Service** window, select **Azure Blob Storage**, and click **Continue**. 
1. In the **New Linked Service (Azure Blob Storage)** window, do the following steps: 

    a. Enter **AzureStorageLinkedService** for **Name**.                                                 
    b. Select your **Azure Storage account** for **Storage account name**.
    
    c. Click **Create**.
