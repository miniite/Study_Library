---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost/ssis_integration_runtime_management_troublesh/04_Static_public_IP_addresses_configu"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/11_Monitoring_Troubleshooting_and_Cost"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Troubleshoot SSIS Integration Runtime management - Static public IP addresses configuration

[← Virtual network configuration](<03_Virtual_network_configuration.md>) · [overview ↑](<_index.md>) · section 4/4 of [Troubleshoot SSIS Integration Runtime management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - This article provides troubleshooting guidance for management issues of SSIS Integration Runtime (SSIS IR)
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot](https://learn.microsoft.com/en-us/azure/data-factory/ssis-integration-runtime-management-troubleshoot); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you join the Azure-SSIS IR to Azure Virtual Network, you're also able to bring your own static public IP addresses for the IR so that the IR can access data sources, which limit access to specific IP addresses. For more information, see [Join an Azure-SSIS Integration Runtime to a virtual network](<../../08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/_index.md>).

Besides the above virtual network issues, you could also meet static public IP addresses-related issue. Check the following errors for help.

### <a name="InvalidPublicIPSpecified"></a>InvalidPublicIPSpecified

This error can occur for various reasons when you start the Azure-SSIS IR:

| Error message | Solution|
|:--- |:--- |
| The provided static public IP address is already used, provide two unused ones for your Azure-SSIS Integration Runtime. | You should select two unused static public IP addresses or remove current references to the specified public IP address, and then restart the Azure-SSIS IR. |
| The provided static public IP address has no DNS name, provide two of them with DNS name for your Azure-SSIS Integration Runtime. | You can set up the DNS name of the public IP address in Azure portal, as the picture below shows. Specific steps are as follows: (1) Open Azure portal and goto the resource page of this public IP address; (2) Select the **Configuration** section and set up the DNS name, then select the **Save** button; (3) Restart your Azure-SSIS IR. |
| The provided VNet and static public IP addresses for your Azure-SSIS Integration Runtime must be in the same location. | According to the Azure Network's requirements, the static public IP address and the virtual network should be in the same location and subscription. Provide two valid static public IP addresses and restart the Azure-SSIS IR. |
| The provided static public IP address is a basic one, provide two standard ones for your Azure-SSIS Integration Runtime. | Refer to [SKUs of Public IP Address](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/ip-services/public-ip-addresses#sku) for help. |

![Azure-SSIS IR](<../../_media/setup_publicipdns_name_36aa2a.png>)

### PublicIPResourceGroupLockedDuringStart

If Azure-SSIS IR provisioning fails, all the resources that were created are deleted. However, if there's a resource delete lock at the subscription or resource group (which contains your static public IP address) level, the network resources aren't deleted as expected. To fix the error, remove the deleted lock and restart the IR.

### PublicIPResourceGroupLockedDuringStop

When you stop Azure-SSIS IR, all the network resources created in the resource group containing your public IP address will be deleted. But deletion can fail if there's a resource delete lock at the subscription or resource group (which contains your static public IP address) level. Remove the delete lock and restart the IR.

### PublicIPResourceGroupLockedDuringUpgrade

Azure-SSIS IR is automatically updated regularly. New IR nodes are created during upgrade and the old nodes will be deleted. Also, the created network resources (for example, the load balancer and the network security group) for the old nodes are deleted, and the new network resources are created under your subscription. This error means that deleting the network resources for the old nodes failed due to a delete lock at the subscription or resource group (which contains your static public IP address) level. Remove the delete lock so that we can clean up the old nodes and release the static public IP address for the old nodes. Otherwise the static public IP address can't be released and we won't be able to upgrade your IR further.

### PublicIPNotUsableDuringUpgrade

When you want to bring your own static public IP addresses, two public IP addresses should be provided. One of them will be used to create the IR nodes immediately and another one will be used during upgrade of the IR. This error can occur when the other public IP address is unusable during upgrade. Refer to  [InvalidPublicIPSpecified](#InvalidPublicIPSpecified) for possible causes.

## Resource management

### Resource tag not updated

You can apply [tags](https://learn.microsoft.com/en-us/azure/data-factory/../azure-resource-manager/management/tag-resources) to your Azure resources to logically organize them into a taxonomy. While the SSIS IR is running, changes to SSIS IR parent data factory tags won't take effective until SSIS IR is restarted.
