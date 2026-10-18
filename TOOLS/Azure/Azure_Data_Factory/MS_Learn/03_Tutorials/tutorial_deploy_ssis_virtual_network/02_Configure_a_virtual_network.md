---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_deploy_ssis_virtual_network/02_Configure_a_virtual_network"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure Azure-SSIS integration runtime to join a virtual network - Configure a virtual network

[← Prerequisites](<01_Prerequisites.md>) · [Join Azure-SSIS IR to the virtual network →](<03_Join_Azure_SSIS_IR_to_the_virtual.md>) · section 2/4 of [Configure Azure-SSIS integration runtime to join a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure Azure-SSIS integration runtime to join a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-deploy-ssis-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure portal to configure a virtual network before you try to join your Azure-SSIS IR to it.

1. Start Microsoft Edge or Google Chrome. Currently, only these web browsers support ADF UI.

1. Sign in to the [Azure portal](https://portal.azure.com).

1. Select **More services**. Filter for and select **Virtual networks**.

1. Filter for and select your virtual network in the list.

1. On the left-hand-side menu, select **Subnets**:

   - Make sure that there's a proper subnet for your Azure-SSIS IR to join, see the [Select a subnet](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_express_virtua/_index.md>) section.

   - Make sure that the selected subnet is delegated to Azure Batch, see the [Delegate a subnet to Azure Batch](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

1. Make sure that *Microsoft.Batch* is a registered resource provider in Azure subscription that has the virtual network for your Azure-SSIS IR to join. For detailed instructions, see the [Register Azure Batch as a resource provider](<../../08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_virtual_networ/_index.md>) section.
