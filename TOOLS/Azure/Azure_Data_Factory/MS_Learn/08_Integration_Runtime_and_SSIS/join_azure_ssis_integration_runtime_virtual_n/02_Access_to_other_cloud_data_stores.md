---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/join_azure_ssis_integration_runtime_virtual_n/02_Access_to_other_cloud_data_stores"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Join Azure-SSIS integration runtime to a virtual network - Access to other cloud data stores

[← Access to on-premises data stores](<01_Access_to_on_premises_data_stores.md>) · [Related content →](<03_Related_content.md>) · section 2/3 of [Join Azure-SSIS integration runtime to a virtual network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn how to join Azure-SSIS integration runtime to a virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network](https://learn.microsoft.com/en-us/azure/data-factory/join-azure-ssis-integration-runtime-virtual-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If your SSIS packages access other cloud data stores/resources that allow only specific static public IP addresses and you want to secure access to those resources from Azure-SSIS IR, you can associate [public IP addresses](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/virtual-network-public-ip-address) with your Azure-SSIS IR while joining it to a virtual network and then add an IP firewall rule on the firewall of relevant resources to allow access from those IP addresses. There are two options to do this: 

- When creating Azure-SSIS IR, you can bring your own static public IP addresses and associate them with your Azure-SSIS IR via [ADF UI](<../join_azure_ssis_integration_runtime_vi_d682d2/_index.md>) or [Azure PowerShell](<../join_azure_ssis_integration_runtime_vi_289ef4/_index.md>). Only the outbound internet connectivity from your Azure-SSIS IR will use these public IP addresses and other resources in the subnet won't use them.

- You can also configure a [virtual network network address translation (NAT)](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/nat-gateway/nat-overview) in the subnet that your Azure-SSIS IR joins and all outbound internet connectivity from this subnet will use a specified public IP address.

In all cases, the virtual network can only be deployed through Azure Resource Manager deployment model.
