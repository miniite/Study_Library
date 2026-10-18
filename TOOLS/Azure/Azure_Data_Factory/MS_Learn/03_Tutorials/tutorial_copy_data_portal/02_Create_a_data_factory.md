---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Create a pipeline →](<03_Create_a_pipeline.md>) · section 2/6 of [Tutorial: Copy data from Azure Blob storage to a database in Azure SQL Database by using Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - This tutorial provides instructions to create a data factory with a pipeline with a copy activity to copy data from Azure Blob storage to Azure SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a data factory and start the Data Factory UI to create a pipeline in the data factory.

1. Open **Microsoft Edge** or **Google Chrome**. Currently, Data Factory UI is supported only in Microsoft Edge and Google Chrome web browsers.
2. On the left menu, select **Create a resource** > **Analytics** > **Data Factory**.
3. On the **Create Data Factory** page, under **Basics** tab, select the Azure **Subscription** in which you want to create the data factory.
4. For **Resource Group**, take one of the following steps:

    a. Select an existing resource group from the drop-down list.

    b. Select **Create new**, and enter the name of a new resource group.
    
    To learn about resource groups, see [Use resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview). 
5. Under **Region**, select a location for the data factory. Your data stores can be in a different region than your data factory, if they need to be.
6. Under **Name**, the name of the Azure data factory must be *globally unique*. If you receive an error message about the name value, enter a different name for the data factory. (for example, yournameADFDemo). For naming rules for Data Factory artifacts, see [Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).

    ![New data factory error message for duplicate name.](<../../_media/name_not_available_error_aefb0b.png>)

7. Under **Version**, select **V2**.
8. Select **Git configuration** tab on the top, and select the **Configure Git later** check box.
9. Select **Review + create**, and select **Create** after the validation is passed.
10. After the creation is finished, you see the notice in Notifications center. Select **Go to resource** to navigate to the Data factory page.
11. Select **Launch Studio** on the **Azure Data Factory Studio** tile.
