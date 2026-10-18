---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_vi_d682d2/01_Configure_an_Azure_Resource_Manage"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network via Azure portal - Configure an Azure Resource Manager virtual network

[← overview](<_index.md>) · [Configure a classic virtual network →](<02_Configure_a_classic_virtual_networ.md>) · section 1/4 of [Join Azure-SSIS integration runtime to a virtual network via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to join Azure-SSIS integration runtime to a virtual network via Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure portal to configure an Azure Resource Manager virtual network before you try to join your Azure-SSIS IR to it.

1. Start Microsoft Edge or Google Chrome. Currently, only these web browsers support ADF UI. 

1. Sign in to the [Azure portal](https://portal.azure.com).

1. Select **More services**. Filter for and select **Virtual networks**. 

1. Filter for and select your virtual network in the list. 

1. On the left-hand-side menu, select **Subnets**:

   - Make sure that there's a proper subnet for your Azure-SSIS IR to join, see the [Select a subnet](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) section.

   - If you use express virtual network injection method, make sure that the selected subnet is delegated to Azure Batch, see the [Delegate a subnet to Azure Batch](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

1. Make sure that *Microsoft.Batch* is a registered resource provider in Azure subscription that has the virtual network for your Azure-SSIS IR to join. For detailed instructions, see the [Register Azure Batch as a resource provider](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.
