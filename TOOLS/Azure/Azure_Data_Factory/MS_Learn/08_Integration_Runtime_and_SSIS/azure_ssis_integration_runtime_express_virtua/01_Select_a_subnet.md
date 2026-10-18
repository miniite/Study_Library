---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_express_virtua/01_Select_a_subnet"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Express virtual network injection method - Select a subnet

[← overview](<_index.md>) · [Configure a custom DNS server →](<02_Configure_a_custom_DNS_server.md>) · section 1/5 of [Express virtual network injection method](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to configure a virtual network for express injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-express-virtual-network-injection); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To enable express virtual network injection, you must select a proper subnet for your Azure-SSIS IR to join:

- Don't select the GatewaySubnet, since it's dedicated for virtual network gateways.

- Make sure that the selected subnet has available IP addresses for at least two times your Azure-SSIS IR node number. These are required for us to avoid disruptions when rolling out patches/upgrades for your Azure-SSIS IR. Azure also reserves some IP addresses that can’t be used in each subnet. The first and last IP addresses are reserved for protocol compliance, while three more addresses are reserved for Azure services. For more information, see the [Subnet IP address restrictions](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/virtual-networks-faq#are-there-any-restrictions-on-using-ip-addresses-within-these-subnets) section.

- Don't use a subnet that is exclusively occupied by other Azure services (for example, Azure SQL Managed Instance, App Service, and so on).

- The selected subnet must be delegated to *Microsoft.Batch/batchAccounts* service. For more information, see the [Subnet delegation overview](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/subnet-delegation-overview) article. For detailed instructions, see the [Delegate a subnet to Azure Batch](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

## Select virtual network permissions

To enable express virtual network injection, the user creating Azure-SSIS IR must be granted the necessary RBAC permissions to join the virtual network/subnet. You have two options:

- Use the built-in *Network Contributor* role. This role comes with the _Microsoft.Network/\*_ permission, which has a larger scope than necessary.

- Create a custom role that includes only the necessary *Microsoft.Network/virtualNetworks/subnets/join/action* permission.

For detailed instructions, see the [Grant virtual network permissions](<../azure_ssis_integration_runtime_virtual_networ/_index.md>) section.

## Configure a static public IP address

If you want to use a static public IP address for the outbound traffic of your Azure-SSIS IR, so you can allow it on your firewalls, you must configure [virtual network network address translation (NAT)](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/nat-gateway/nat-overview) to set it up.
