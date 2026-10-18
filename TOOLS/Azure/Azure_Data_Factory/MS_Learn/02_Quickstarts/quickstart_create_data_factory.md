---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts/quickstart_create_data_factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/02_Quickstarts"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart: Create a data factory

**Learn page** · `quickstart` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create a data factory using Azure Data Factory Studio or the Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory](https://learn.microsoft.com/en-us/azure/data-factory/quickstart-create-data-factory); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**APPLIES TO:** ![](<../_media/yes_a05e1c.png>)Azure Data Factory ![](<../_media/no_3f0268.png>)Azure Synapse Analytics

> **Tip**
> [Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory) is the next generation of Azure Data Factory, with a simpler architecture, built-in AI, and new features. If you're new to data integration, start with Fabric Data Factory. Existing ADF workloads can upgrade to Fabric to access new capabilities across data science, real-time analytics, and reporting.
>
> - [Start a Fabric free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial).
> - [Upgrade from Azure Data Factory to Data Factory in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/migrate-planning-azure-data-factory).

This quickstart describes how to use either [Azure Data Factory Studio](https://adf.azure.com) or the [Azure portal UI](https://portal.azure.com) to create a data factory.

If you're new to Azure Data Factory, see the [introduction to the service](<../01_Overview_and_Migration/introduction/_index.md>) before you try this quickstart.

## Prerequisites

- If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
- Make sure that you have the required Azure roles to create a data factory. For more information, see [Roles and permissions for Azure Data Factory](<../04_Core_Concepts/concepts_roles_permissions.md>).

## Create a data factory in Azure Data Factory Studio

By using Azure Data Factory Studio, you can create a data factory in seconds:

1. Open the Microsoft Edge or Google Chrome web browser. Currently, the Data Factory UI is supported only in these browsers.

1. Go to [Azure Data Factory Studio](https://adf.azure.com) and select the **Create a new data factory** option.

1. You can use the default values for the new data factory. Or you can choose a unique name, a preferred location, and a specific subscription. When you finish with these details, select **Create**.

   ![Screenshot that shows the Azure Data Factory Studio page for creating a data factory.](<../_media/create_with_azure_data_factory_studio_6f56e5.png>)

1. After you create your data factory, you're taken to the home page of Azure Data Factory Studio where you can [get started](#related-content) using your data factory.

   ![Screenshot that shows the Azure Data Factory Studio page for a created data factory.](<../_media/azure_data_factory_studio_home_page_4ad755.png>)

## Create a data factory in the Azure portal

When you use the Azure portal to create a data factory, the creation options are more advanced:

1. Open the Microsoft Edge or Google Chrome web browser. Currently, the Data Factory UI is supported only in these browsers.

1. Go to the [page for data factories in the Azure portal](https://portal.azure.com/#browse/Microsoft.DataFactory%2FdataFactories).

1. Select **Create**.

   ![Screenshot of the Create button on the Azure portal page for data factories.](<../_media/data_factory_create_from_portal_455544.png>)

1. For **Resource group**, take one of the following steps:
   - Select an existing resource group from the dropdown list.
   - Select **Create new**, and then enter the name of a new resource group.

   To learn about resource groups, see [What is a resource group?](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/overview#resource-groups)

1. For **Region**, select a location for the data factory.

   The list shows only locations that Data Factory supports. This region is where your Data Factory metadata is stored. The associated data stores (like Azure Storage and Azure SQL Database) and computes (like Azure HDInsight) that Data Factory uses can run in other regions.

1. For **Name**, the name of the data factory must be *globally unique*. If you see an error that your name is already taken, change the name of the data factory (for example, to **\<yourname\>ADFTutorialDataFactory**) and try creating it again. To learn more about naming rules for Data Factory artifacts, see [Data Factory naming rules](<../04_Core_Concepts/naming_rules.md>).

   ![Screenshot that shows an error for a new data factory that indicates a duplicate name.](<../_media/name_not_available_error_aefb0b.png>)

1. For **Version**, select **V2**.

1. Select **Review + create**. After your configuration passes validation, select **Create**.

1. After the creation is complete, select **Go to resource**.

1. On the page for your data factory, select **Launch Studio** to open Azure Data Factory Studio. From here, you can [get started](#related-content) using your data factory.

   ![Screenshot of the home page for a data factory in the Azure portal, with the button for opening Azure Data Factory Studio highlighted.](<../_media/azure_data_factory_launch_studio_7a5764.png>)

   > **Note**
   > If the web browser is stuck at **Authorizing**, clear the **Block third-party cookies and site data** checkbox. Or keep it selected, create an exception for **login.microsoftonline.com**, and then try to open the app again.

## Related content

- Learn how to [use Azure Data Factory to copy data from one location to another](<quickstart_hello_world_copy_data_tool.md>).
- Learn how to [create a data flow by using Azure Data Factory](<data_flow_create.md>).
- Check our [list of top tutorials](<../03_Tutorials/data_factory_tutorials.md>) to get started with other Azure Data Factory topics.
