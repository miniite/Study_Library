---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_copy_data_portal_private/03_Create_an_Azure_integration_runtim"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Copy data securely from Azure Blob storage to a SQL database by using private endpoints - Create an Azure integration runtime in Data Factory Managed Virtual Network

[← Create a data factory](<02_Create_a_data_factory.md>) · [Create a pipeline →](<04_Create_a_pipeline.md>) · section 3/4 of [Copy data securely from Azure Blob storage to a SQL database by using private endpoints](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - This tutorial provides step-by-step instructions for using the Azure portal to create a data factory with a pipeline. The pipeline uses the copy activity to copy data from Azure Blob storage to an Azure SQL database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-copy-data-portal-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create an Azure integration runtime and enable Data Factory Managed Virtual Network.

1. In the Data Factory portal, go to **Manage** and select **New** to create a new Azure integration runtime.

   ![Screenshot that shows creating a new Azure integration runtime.](<../../_media/create_new_azure_ir_bdfdcb.png>)
1. On the **Integration runtime setup** page, choose what integration runtime to create based on required capabilities. In this tutorial, select **Azure, Self-Hosted** and then click **Continue**. 
1. Select **Azure** and then click **Continue** to create an Azure Integration runtime.

   ![Screenshot that shows a new Azure integration runtime.](<../../_media/azure_ir_64f92b.png>)
1. Under **Virtual network configuration (Preview)**, select **Enable**.

   ![Screenshot that shows enabling a new Azure integration runtime.](<../../_media/enable_managed_vnet_6ebd8a.png>)
1. Select **Create**.
