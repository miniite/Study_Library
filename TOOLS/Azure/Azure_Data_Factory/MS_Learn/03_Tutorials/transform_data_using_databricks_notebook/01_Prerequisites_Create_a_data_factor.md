---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/transform_data_using_databricks_notebook/01_Prerequisites_Create_a_data_factor"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory - Prerequisites + Create a data factory

[← overview](<_index.md>) · [Create linked services →](<02_Create_linked_services.md>) · section 1/4 of [Run a Databricks notebook with the Databricks Notebook Activity in Azure Data Factory](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how you can use the Databricks Notebook Activity in an Azure data factory to run a Databricks notebook against the databricks jobs cluster.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook](https://learn.microsoft.com/en-us/azure/data-factory/transform-data-using-databricks-notebook); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- **Azure Databricks workspace**. [Create a Databricks workspace](https://learn.microsoft.com/en-us/azure/databricks/scenarios/quickstart-create-databricks-workspace-portal) or use an existing one. You create a Python notebook in your Azure Databricks workspace. Then you execute the notebook and pass parameters to it using Azure Data Factory.

1. Launch **Microsoft Edge** or **Google Chrome** web browser. Currently, Data Factory UI is supported only in Microsoft Edge and Google Chrome web browsers.

1. Select **Create a resource** on the Azure portal menu, then select **Analytics** > **Data Factory** :

    ![Screenshot showing Data Factory selection in the New pane.](<../../_media/new_azure_data_factory_menu_f661a4.png>)

1. On the **Create Data Factory** page, under **Basics** tab, select your Azure **Subscription** in which you want to create the data factory.

1. For **Resource Group**, take one of the following steps:
    
    1. Select an existing resource group from the drop-down list.
    
    1. Select **Create new**, and enter the name of a new resource group.

    To learn about resource groups, see [Using resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).

1. For **Region**, select the location for the data factory.

    The list shows only locations that Data Factory supports, and where your Azure Data Factory meta data will be stored. The associated data stores (like Azure Storage and Azure SQL Database) and computes (like Azure HDInsight) that Data Factory uses can run in other regions.

1. For **Name**, enter **ADFTutorialDataFactory**.
    
    The name of the Azure data factory must be *globally unique*. If you see the following error, change the name of the data factory (For example, use **&lt;yourname&gt;ADFTutorialDataFactory**). For naming rules for Data Factory artifacts, see the [Data Factory - naming rules](<../../04_Core_Concepts/naming_rules.md>) article.

    ![Screenshot showing the Error when a name isn't available.](<../../_media/name_not_available_error_aefb0b.png>)

1. For **Version**, select **V2**.

1. Select **Next: Git configuration**, and then select **Configure Git later** check box.

1. Select **Review + create**, and select **Create** after the validation is passed. 

1. After the creation is complete, select **Go to resource** to navigate to the **Data Factory** page. Select the **Open Azure Data Factory Studio** tile to start the Azure Data Factory user interface (UI) application on a separate browser tab.

    
