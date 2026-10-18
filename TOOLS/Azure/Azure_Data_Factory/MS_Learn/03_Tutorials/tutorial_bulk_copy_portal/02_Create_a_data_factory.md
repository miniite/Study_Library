---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_bulk_copy_portal/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy multiple tables in bulk by using Azure Data Factory in the Azure portal - Create a data factory

[← End-to-end workflow](<01_End_to_end_workflow.md>) · [Create linked services →](<03_Create_linked_services.md>) · section 2/6 of [Copy multiple tables in bulk by using Azure Data Factory in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Use Azure Data Factory and Copy Activity to copy data from a source data store to a destination data store in bulk.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-bulk-copy-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Launch **Microsoft Edge** or **Google Chrome** web browser. Currently, Data Factory UI is supported only in Microsoft Edge and Google Chrome web browsers.
1. Go to the [Azure portal](https://portal.azure.com). 
1. On the top menu, select **Create a resource** > **Analytics** > **Data Factory** :

   ![Data Factory selection in the &quot;New&quot; pane](<../../_media/new_azure_data_factory_menu_f661a4.png>)
1. On the **New data factory** page, enter **ADFTutorialBulkCopyDF** for **name**. 
 
   The name of the Azure data factory must be **globally unique**. If you see the following error for the name field, change the name of the data factory (for example, yournameADFTutorialBulkCopyDF). See [Data Factory - Naming Rules](<../../04_Core_Concepts/naming_rules.md>) article for naming rules for Data Factory artifacts.
  
    ```text
    Data factory name "ADFTutorialBulkCopyDF" is not available
    ```
1. Select your Azure **subscription** in which you want to create the data factory. 
1. For the **Resource Group**, do one of the following steps:
     
   - Select **Use existing**, and select an existing resource group from the drop-down list. 
   - Select **Create new**, and enter the name of a resource group.   
         
     To learn about resource groups, see [Using resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).  
1. Select **V2** for the **version**.
1. Select the **location** for the data factory. For a list of Azure regions in which Data Factory is currently available, select the regions that interest you on the following page, and then expand **Analytics** to locate **Data Factory**: [Products available by region](https://azure.microsoft.com/global-infrastructure/services/). The data stores (Azure Storage, Azure SQL Database, etc.) and computes (HDInsight, etc.) used by data factory can be in other regions.
1. Click **Create**.
1. After the creation is complete, select **Go to resource** to navigate to the **Data Factory** page. 
   
1. Select **Open** on the **Open Azure Data Factory Studio** tile to launch the Data Factory UI application in a separate tab.
