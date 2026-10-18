---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_tool/02_Create_a_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data from Azure Blob storage to a SQL Database by using the Copy Data tool - Create a data factory

[← Prerequisites](<01_Prerequisites.md>) · [Use the Copy Data tool to create a pipeline →](<03_Use_the_Copy_Data_tool_to_create_a.md>) · section 2/3 of [Copy data from Azure Blob storage to a SQL Database by using the Copy Data tool](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Create an Azure Data Factory and then use the Copy Data tool to copy data from Azure Blob storage to a SQL Database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-tool); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. On the top menu, select **Create a resource** > **Analytics** > **Data Factory** :

   ![Screenshot of the New data factory creation.](<../../_media/new_azure_data_factory_menu_f661a4.png>)

1. On the **New data factory** page, under **Name**, enter **ADFTutorialDataFactory**.

   The name for your data factory must be _globally unique_. You might receive the following error message:

   ![Screenshot of the New data factory error message for duplicate name.](<../../_media/name_not_available_error_aefb0b.png>)

   If you receive an error message about the name value, enter a different name for the data factory. For example, use the name _**yourname**_**ADFTutorialDataFactory**. For the naming rules for Data Factory artifacts, see [Data Factory naming rules](<../../04_Core_Concepts/naming_rules.md>).

1. Select the Azure **subscription** in which to create the new data factory.

1. For **Resource Group**, take one of the following steps:

   a. Select **Use existing**, and select an existing resource group from the drop-down list.

   b. Select **Create new**, and enter the name of a resource group.

   To learn about resource groups, see [Use resource groups to manage your Azure resources](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview).

1. Under **version**, select **V2** for the version.

1. Under **location**, select the location for the data factory. Only supported locations are displayed in the drop-down list. The data stores (for example, Azure Storage and SQL Database) and computes (for example, Azure HDInsight) that are used by your data factory can be in other locations and regions.

1. Select **Create**.

1. After creation is finished, the **Data Factory** home page is displayed.

   

1. To launch the Azure Data Factory user interface (UI) in a separate tab, select **Open** on the **Open Azure Data Factory Studio** tile.
