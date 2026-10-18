---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_virtual_networ/03_Grant_virtual_network_permissions"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a virtual network for injection of Azure-SSIS integration runtime - Grant virtual network permissions

[← Register Azure Batch as a resource provider](<02_Register_Azure_Batch_as_a_resource.md>) · [Related content →](<04_Related_content.md>) · section 3/4 of [Configure a virtual network for injection of Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how to configure a virtual network for injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using Azure portal, you can grant the user creating Azure-SSIS IR the necessary role-based access control (RBAC) permissions to join the virtual network/subnet. You can do so following these steps:

1. After selecting your virtual network in Azure portal, if you use standard virtual network injection, you can select **Access control (IAM)** on the left-hand-side menu. If you use express virtual network injection, you can select **Subnets** on the left-hand-side menu, select your subnet row, and then select **Manage users** on the top-side menu to open the **Access Control** page.

1. Select the **Add role assignment** button to open the **Add role assignment** page.

1. Select *Network Contributor* or your custom role in the **Role** list and select the **Next** button.

1. Select the **User, group, or service principal** option in the **Assign access to** section.

1. Select the **Select members** link to search and select the user creating Azure-SSIS IR.

1. Select the **Select**, **Next**, and **Review + assign** buttons.

![Grant virtual network permissions](<../../_media/grant_virtual_network_permissions_64304e.png>)
