---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Transform data using mapping data flows - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Create a pipeline with a Data Flow activity →](<03_Create_a_pipeline_with_a_Data_Flow.md>) · section 2/5 of [Tutorial: Transform data using mapping data flows](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flow
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create a data factory and open the Data Factory UX to create a pipeline in the data factory.

1. Open **Microsoft Edge** or **Google Chrome**. Currently, Data Factory UI is supported only in the Microsoft Edge and Google Chrome web browsers.
1. On the top menu, select **Create a resource** > **Analytics** > **Data Factory** :

   ![Data Factory selection in the &quot;New&quot; pane](<../../_media/new_azure_data_factory_menu_f661a4.png>)

1. On the **New data factory** page, under **Name**, enter **ADFTutorialDataFactory**.

   The name of the Azure data factory must be *globally unique*. If you receive an error message about the name value, enter a different name for the data factory. (for example, yournameADFTutorialDataFactory). For naming rules for Data Factory artifacts, see [Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).

    ![New data factory error message for duplicate name.](<../../_media/name_not_available_error_aefb0b.png>)
1. Select the Azure **subscription** in which you want to create the data factory.
1. For **Resource Group**, take one of the following steps:

    1. Select **Use existing**, and select an existing resource group from the drop-down list.

    1. Select **Create new**, and enter the name of a resource group.

    To learn about resource groups, see [Use resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).
1. Under **Version**, select **V2**.
1. Under **Region**, select a location for the data factory. Only locations that are supported are displayed in the drop-down list. Data stores (for example, Azure Storage and SQL Database) and computes (for example, Azure HDInsight) used by the data factory can be in other regions.
1. Select **Review + Create** and then select **Create**.
1. After the creation is finished, you see the notice in Notifications center. Select **Go to resource** to navigate to the Data factory page.
1. Select **Launch studio** to launch the Data Factory studio in a separate tab.
