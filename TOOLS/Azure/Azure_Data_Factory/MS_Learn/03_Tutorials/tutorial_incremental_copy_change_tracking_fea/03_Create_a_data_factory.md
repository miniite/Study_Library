---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_incremental_copy_change_tracking_fea/03_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal - Create a data factory

[← Create a data source table in Azure SQL Database](<02_Create_a_data_source_table_in_Azur.md>) · [Create linked services →](<04_Create_linked_services.md>) · section 3/7 of [Incrementally copy data from Azure SQL Database to Blob Storage by using change tracking in the Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/7)** - Learn how to create a data factory with a pipeline that loads delta data based on change tracking information from Azure SQL Database and moves it to Azure Blob Storage.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-incremental-copy-change-tracking-feature-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open the Microsoft Edge or Google Chrome web browser. Currently, only these browsers support the Data Factory user interface (UI).
1. In the [Azure portal](https://ms.portal.azure.com/), on the left menu, select **Create a resource**.
1. Select **Analytics** > **Data Factory** :

    ![Screenshot that shows selection of a data factory in creating a resource.](<../../_media/new_azure_data_factory_menu_ceb6e2.png>)
1. On the **New data factory** page, enter **ADFTutorialDataFactory** for the name.
    
   The name of data factory must be globally unique. If you get an error that says the name that you chose is not available, change the name (for example, to **yournameADFTutorialDataFactory**) and try creating the data factory again. For more information, see [Azure Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).
   
1. Select the Azure subscription in which you want to create the data factory.
1. For **Resource Group**, take one of the following steps:

   - Select **Use existing**, and then select an existing resource group from the dropdown list.
   - Select **Create new**, and then enter the name of a resource group.   
         
   To learn about resource groups, see [Using resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).  
1. For **Version**, select **V2**.
1. For **Region**, select the region for the data factory. 

   The dropdown list displays only locations that are supported. The data stores (for example, Azure Storage and Azure SQL Database) and computes (for example, Azure HDInsight) that a data factory uses can be in other regions.
1. Select **Next: Git configuration**. Set up the repository by following the instructions in [Configuration method 4: During factory creation](<../../13_Authoring_Deployment_and_Scenarios/source_control/02_Connect_to_a_Git_repository.md#configuration-method-4-during-factory-creation>), or select the **Configure Git later** checkbox.
    ![Screenshot that shows options for Git configuration in creating a data factory.](<../../_media/new_azure_data_factory_menu_git_configur_695898.png>)
1. Select **Review + create**.     
1. Select **Create**.      

   On the dashboard, the **Deploying Data Factory** tile shows the status.

	![Screenshot of the tile that shows the status of deploying a data factory.](<../../_media/deploying_data_factory_589e73.png>)
1. After the creation is complete, the **Data Factory** page appears. Select the **Launch studio** tile to open the Azure Data Factory UI on a separate tab.
