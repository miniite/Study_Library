---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_hybrid_copy_portal/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from a SQL Server database to Azure Blob storage - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Create a pipeline →](<03_Create_a_pipeline.md>) · section 2/3 of [Copy data from a SQL Server database to Azure Blob storage](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to copy data from an on-premises data store to the cloud by using a self-hosted integration runtime in Azure Data Factory.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-hybrid-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a data factory and start the Data Factory UI to create a pipeline in the data factory.

1. Open the **Microsoft Edge** or **Google Chrome** web browser. Currently, Data Factory UI is supported only in Microsoft Edge and Google Chrome web browsers.
1. On the top menu, select **Create a resource** > **Analytics** > **Data Factory** :

   ![Data Factory selection in the &quot;New&quot; pane](<../../_media/new_azure_data_factory_menu_f661a4.png>)

1. On the **New data factory** page, under **Name**, enter **ADFTutorialDataFactory**.

   The name of the data factory must be *globally unique*. If you see the following error message for the name field, change the name of the data factory (for example, yournameADFTutorialDataFactory). For naming rules for Data Factory artifacts, see [Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).

    ![New data factory error message for duplicate name.](<../../_media/name_not_available_error_aefb0b.png>)

1. Select the Azure **subscription** in which you want to create the data factory.
1. For **Resource Group**, take one of the following steps:

   - Select **Use existing**, and select an existing resource group from the drop-down list.

   - Select **Create new**, and enter the name of a resource group.
        
     To learn about resource groups, see [Use resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).
1. Under **Version**, select **V2**.
1. Under **Location**, select the location for the data factory. Only locations that are supported are displayed in the drop-down list. The data stores (for example, Storage and SQL Database) and computes (for example, Azure HDInsight) used by Data Factory can be in other regions.
1. Select **Create**.

1. After the creation is finished, you see the **Data Factory** page as shown in the image:

    

1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Factory UI in a separate tab.
