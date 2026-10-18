---
id: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials/tutorial_managed_virtual_network_on_premise_s/01_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Azure/Azure_Data_Factory/MS_Learn/03_Tutorials"
tools: ["Azure_Data_Factory"]
source: "https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server"
license: "Microsoft Learn docs (MicrosoftDocs/azure-docs), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint - Prerequisites

[← overview](<_index.md>) · [Create a standard load balancer →](<02_Create_a_standard_load_balancer.md>) · section 1/8 of [Tutorial: How to access on-premises SQL Server from Data Factory Managed Virtual Network using Private Endpoint](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/8)** - This tutorial provides steps for using the Azure portal to set up Private Link Service and access on-premises SQL Server from Managed Virtual Network (VNet) using Private Endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server](https://learn.microsoft.com/en-us/azure/data-factory/tutorial-managed-virtual-network-on-premise-sql-server); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

* **Azure subscription**. If you don't have an Azure subscription, create a [free account](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn) before you begin.
* **Virtual Network**. If you don’t have a Virtual Network, create one following [Create Virtual Network](https://learn.microsoft.com/en-us/azure/data-factory/../virtual-network/quick-create-portal).
* **Virtual network to on-premises network**. Create a connection between virtual network and on-premises network either using [ExpressRoute](https://learn.microsoft.com/en-us/azure/data-factory/../expressroute/expressroute-howto-linkvnet-portal-resource-manager) or [VPN](https://learn.microsoft.com/en-us/azure/data-factory/../vpn-gateway/tutorial-site-to-site-portal). If you prefer to use a cloud virtual machine in a private network, you can do this as well. Just create a virtual network for your cloud virtual machines and a [private link to the virtual network](https://learn.microsoft.com/en-us/azure/private-link/private-link-service-overview) and you can access them as if they were on-premises machines in your private network even though they are hosted in the cloud.
* **Data Factory with Managed VNet enabled**. If you don’t have a Data Factory or Managed VNet isn't enabled, create one following [Create Data Factory with Managed VNet](<../tutorial_copy_data_portal_private/_index.md>).

## Create subnets for resources

**Use the portal to create subnets in your virtual network.**

| Subnet | Description |
|:--- |:--- |
|be-subnet |subnet for backend servers|
|fe-subnet |subnet for standard internal load balancer|
|pls-subnet|subnet for Private Link Service|

![Screenshot that shows the subnets.](<../../_media/subnets_8c4311.png>)
