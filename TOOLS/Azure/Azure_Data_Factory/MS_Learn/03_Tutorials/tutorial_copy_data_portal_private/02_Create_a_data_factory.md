---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal_private/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data securely from Azure Blob storage to a SQL database by using private endpoints - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Create an Azure integration runtime in Data Factory Managed Virtual Network →](<03_Create_an_Azure_integration_runtim.md>) · section 2/4 of [Copy data securely from Azure Blob storage to a SQL database by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - This tutorial provides step-by-step instructions for using the Azure portal to create a data factory with a pipeline. The pipeline uses the copy activity to copy data from Azure Blob storage to an Azure SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a data factory and start the Data Factory UI to create a pipeline in the data factory.

1. Open Microsoft Edge or Google Chrome. Currently, only Microsoft Edge and Google Chrome web browsers support the Data Factory UI.

1. On the left menu, select **Create a resource** > **Analytics** > **Data Factory**.

1. On the **New data factory** page, under **Name**, enter **ADFTutorialDataFactory**.

   The name of the Azure data factory must be *globally unique*. If you receive an error message about the name value, enter a different name for the data factory (for example, yournameADFTutorialDataFactory). For naming rules for Data Factory artifacts, see [Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).

1. Select the Azure **subscription** in which you want to create the data factory.

1. For **Resource Group**, take one of the following steps:

    - Select **Use existing**, and select an existing resource group from the drop-down list.
    - Select **Create new**, and enter the name of a resource group. 
     
    To learn about resource groups, see [Use resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview). 

1. Under **Version**, select **V2**.

1. Under **Location**, select a location for the data factory. Only locations that are supported appear in the drop-down list. The data stores (for example, Azure Storage and SQL Database) and computes (for example, Azure HDInsight) used by the data factory can be in other regions.

1. Select **Create**.

1. After the creation is finished, you see the notice in the Notifications center. Select **Go to resource** to go to the **Data Factory** page.

1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Factory UI in a separate tab.
