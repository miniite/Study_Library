---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_vi_d682d2/02_Configure_a_classic_virtual_networ"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network via Azure portal - Configure a classic virtual network

[← Configure an Azure Resource Manager virtual network](<01_Configure_an_Azure_Resource_Manage.md>) · [Join Azure-SSIS IR to the virtual network →](<03_Join_Azure_SSIS_IR_to_the_virtual.md>) · section 2/4 of [Join Azure-SSIS integration runtime to a virtual network via Azure portal](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn how to join Azure-SSIS integration runtime to a virtual network via Azure portal.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network-ui); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use Azure portal to configure a classic virtual network before you try to join your Azure-SSIS IR to it. 

1. Start Microsoft Edge or Google Chrome. Currently, only these web browsers support ADF UI. 

1. Sign in to the [Azure portal](https://portal.azure.com).

1. Select **More services**. Filter for and select **Virtual networks (classic)**. 

1. Filter for and select your virtual network in the list. 

1. On the **Virtual network (classic)** page, select **Properties**. 

   ![Classic virtual network resource ID](<../../_media/classic_vnet_resource_id_f1c41d.png>)

1. Select the copy button for **RESOURCE ID** to copy the resource ID for the classic virtual network to the clipboard. Save the ID from the clipboard in OneNote or a file. 

1. On the left-hand-side menu, select **Subnets**. Make sure that the number of available IP addresses in your selected subnet is greater than twice the number of your Azure-SSIS IR nodes. 

   ![Number of available addresses in the virtual network](<../../_media/number_of_available_addresses_c253f8.png>)

1. Join **MicrosoftAzureBatch** to the **Classic Virtual Machine Contributor** role for the virtual network. 

   1. On the left-hand-side menu, select **Access control (IAM)**, and select the **Role assignments** tab. 

      ![&quot;Access control&quot; and &quot;Add&quot; buttons](<../../_media/access_control_add_8637e1.png>)

   1. Select **Add**, and then **Add role assignment** from the dropdown that appears.

   1. On the **Add role assignment** page, enter **Microsoft Azure Batch** in the search box, select the role, and select **Next**.

      ![Screenshot showing search results for the &quot;Virtual Machine Contributor&quot; role.](<../../_media/add_virtual_machine_contributor_role_14c7dd.png>)

   1. On the **Members** page, under **Members** select **+ Select members**.  Then on the **Select Members** pane, search for **Microsoft Azure Batch**, and select it from the list to add it, and click **Select**. 

      ![Screenshot showing the Microsoft Azure Batch service principal.](<../../_media/add_microsoft_azure_batch_user_to_role_a_ccd43b.png>)

   1. On the **Role Assignments** page, Search for **Microsoft Azure Batch** if necessary and Confirm that you see it in the list in the **Virtual Machine Contributors** role. 

      ![Confirm Azure Batch access](<../../_media/azure_batch_in_list_d748be.png>)

1. Make sure that *Microsoft.Batch* is a registered resource provider in the Azure subscription that has the virtual network for your Azure-SSIS IR to join. For detailed instructions, see the [Register Azure Batch as a resource provider](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.
