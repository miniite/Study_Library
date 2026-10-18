---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_data_flow_private/03_Create_an_Azure_IR_in_Data_Factory"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform data securely by using mapping data flow - Create an Azure IR in Data Factory Managed Virtual Network

[← Create a data factory](<02_Create_a_data_factory.md>) · [Create a pipeline with a data flow activity →](<04_Create_a_pipeline_with_a_data_flow.md>) · section 3/6 of [Transform data securely by using mapping data flow](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - This tutorial provides step-by-step instructions for using Azure Data Factory to transform data with mapping data flows.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-data-flow-private); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this step, you create an Azure IR and enable Data Factory Managed Virtual Network.

1. In the Data Factory portal, go to **Manage**, and select **New** to create a new Azure IR.

   ![Screenshot that shows creating a new Azure IR.](<../../_media/create_new_azure_ir_bdfdcb.png>)
1. On the **Integration runtime setup** page, choose what integration runtime to create based on required capabilities. In this tutorial, select **Azure, Self-Hosted** and then click **Continue**. 
1. Select **Azure** and then click **Continue** to create an Azure Integration runtime.

   ![Screenshot that shows a new Azure IR.](<../../_media/azure_ir_64f92b.png>)

1. Under **Virtual network configuration (Preview)**, select **Enable**.

   ![Screenshot that shows enabling a new Azure IR.](<../../_media/enable_managed_vnet_6ebd8a.png>)

1. Select **Create**.
