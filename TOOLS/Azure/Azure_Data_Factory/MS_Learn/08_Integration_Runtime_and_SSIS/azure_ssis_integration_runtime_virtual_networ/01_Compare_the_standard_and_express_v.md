---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS/azure_ssis_integration_runtime_virtual_networ/01_Compare_the_standard_and_express_v"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/08_Integration_Runtime_and_SSIS"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure a virtual network for injection of Azure-SSIS integration runtime - Compare the standard and express virtual network injection methods

[← overview](<_index.md>) · [Register Azure Batch as a resource provider →](<02_Register_Azure_Batch_as_a_resource.md>) · section 1/4 of [Configure a virtual network for injection of Azure-SSIS integration runtime](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to configure a virtual network for injection of Azure-SSIS integration runtime.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration](https://learn.microsoft.com/en-us/azure/data-factory/azure-ssis-integration-runtime-virtual-network-configuration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Here’s a table highlighting the differences between standard and express virtual network injection methods:

> **Note**
> The Azure-SSIS IR starting duration usually applies to most situations. However, the actual startup time might be longer in some cases, such as if the SSIS-IR has a custom setup that requires extra processing time or uses specific node types.

| Comparison | Standard virtual network injection | Express virtual network injection |
|------------|------------------------------------|-----------------------------------|
| **Azure-SSIS IR starting duration** | Around 30 minutes. | Around 5 minutes. | 
| **Azure subscription & resource group settings** | *Microsoft.Batch* must be registered as a resource provider in the virtual network subscription.<br/><br/>Creation of a public IP address, load balancer, and network security group (NSG) must be allowed in the virtual network resource group. | *Microsoft.Batch* must be registered as a resource provider in the virtual network subscription. | 
| **Virtual network subnet** | Subnet mustn’t be dedicated to other Azure services. | Subnet mustn’t be dedicated to other Azure services.<br/><br/>Subnet must be delegated to *Microsoft.Batch/batchAccounts*. | 
| **Virtual network permission** | User creating Azure-SSIS IR must have _Microsoft.Network/virtualNetworks/\*/join_ permission. | User creating Azure-SSIS IR must have *Microsoft.Network/virtualNetworks/subnets/join/action* permission. | 
| **Static public IP addresses** | (Optional) Bring your own static public IP addresses (BYOIP) for Azure-SSIS IR. | (Optional) Configure virtual network network address translation (NAT) to set up a static public IP address for Azure-SSIS IR. | 
| **Custom DNS server** | Recommended to forward unresolved DNS requests to Azure recursive resolvers. | Recommended to forward unresolved DNS requests to Azure recursive resolvers.<br/><br/>Requires a standard custom setup for Azure-SSIS IR. | 
| **Inbound traffic** | Port *29876, 29877* must be open for TCP  traffic with *BatchNodeManagement* service tag as source. | Not required. | 
| **Outbound traffic** | Port *443* must be open for TCP traffic with *AzureCloud* service tag as destination. | Port *443* must be open for TCP traffic with *DataFactoryManagement* service tag as destination. | 
| **Resource lock** | Not allowed in the resource group. | Not allowed in the virtual network. | 
| **Azure-SSIS IRs per virtual network** | Unlimited. | Only one. | 

![Screenshot of standard and express virtual network injection methods](<../../_media/standard_express_virtual_network_injecti_8ea2ba.png>)

Your virtual network needs to be configured differently based on your injection method. If you use the express method, see the [Express virtual network injection method](<../azure_ssis_integration_runtime_express_virtua/_index.md>) article, otherwise see the [Standard virtual network injection method](<../azure_ssis_integration_runtime_standard_virtu/_index.md>) article.
