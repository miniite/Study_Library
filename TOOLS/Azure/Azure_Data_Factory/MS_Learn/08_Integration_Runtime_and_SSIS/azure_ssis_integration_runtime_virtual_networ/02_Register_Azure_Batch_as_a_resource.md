---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_virtual_networ/02_Register_Azure_Batch_as_a_resource"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a virtual network for injection of Azure-SSIS integration runtime - Register Azure Batch as a resource provider

[← Compare the standard and express virtual network injection methods](<01_Compare_the_standard_and_express_v.md>) · [Grant virtual network permissions →](<03_Grant_virtual_network_permissions.md>) · section 2/4 of [Configure a virtual network for injection of Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to configure a virtual network for injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Using Azure portal, you can register Azure Batch, the underlying infrastructure for SSIS in ADF, as a resource provider in Azure subscription that has the virtual network for your Azure-SSIS IR to join. If you’ve already used Azure Batch or created Azure-SSIS IR via ADF UI in that subscription, it’s already registered. Otherwise, you can do so following these steps:

1. After selecting your virtual network in Azure portal, select the highlighted subscription on its **Overview** page.  

1. Select **Resource providers** on the left-hand-side menu.

1. Select and register *Microsoft.Batch*, if it’s not already registered.

![Confirmation of &quot;Registered&quot; status](<../../_media/batch_registered_confirmation_59a718.png>)

If you don't see *Microsoft.Batch* in the list, you can [create an empty Azure Batch account](https://learn.microsoft.com/en-us/azure/data-factory/../batch/batch-account-create-portal) in that subscription to delete later.

## Delegate a subnet to Azure Batch

If you use express virtual network injection, you must delegate the subnet, in which your Azure-SSIS IR will be injected, to Azure Batch, the underlying infrastructure for SSIS in ADF. Using Azure portal, you can do so following these steps:

1. After selecting your virtual network in Azure portal, select **Subnets** on the left-hand-side menu.

1. Select your subnet name to open its pane and make sure that it has available IP addresses for at least two times your Azure-SSIS IR node number.

1. Select *Microsoft.Batch/batchAccounts* in the **Delegate subnet to a service** dropdown menu.

1. Select the **Save** button.

![Delegate subnet to Azure Batch](<../../_media/delegate_subnet_to_batch_3b167d.png>)
