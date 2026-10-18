---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/on_prem_network/01_Requirements_Set_up_on_premises_co"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect your Azure Databricks workspace to your on-premises network - Requirements + Set up on-premises connectivity

[← overview](<_index.md>) · [Optional configuration steps →](<02_Optional_configuration_steps.md>) · section 1/2 of [Connect your Azure Databricks workspace to your on-premises network](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/2)** - Learn how to connect your Azure Databricks workspace to your on-premises network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/on-prem-network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

Your Azure Databricks workspace must be deployed in [your own virtual network](<../vnet_inject/_index.md>), also known as VNet injection.

### Set up a transit virtual network with Azure Virtual Network Gateway

You need an Azure Virtual Network Gateway (ExpressRoute or VPN) in a transit VNet, configured using one of these methods. If you already have an appropriate gateway, skip to [Peer the Azure Databricks virtual network with the transit virtual network](#set-up-peering).

If you already have ExpressRoute set up between your on-premises network and Azure, follow the procedure in [Configure a virtual network gateway for ExpressRoute using the Azure portal](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-howto-add-gateway-portal-resource-manager).

Otherwise, follow steps 1-5 in [Configure a VNet-to-VNet VPN gateway connection by using the Azure portal](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-vnet-vnet-resource-manager-portal#to-create-a-virtual-network).

If you need assistance, contact your Microsoft account team.

### Peer the Azure Databricks virtual network with the transit virtual network

If your Azure Databricks workspace is in the same VNet as the Virtual Network Gateway, skip to [Create user-defined routes and associate them with your Azure Databricks virtual network subnets](#create-routes).

Otherwise, follow the instructions in [Peer virtual networks](<../vnet_peering.md>) to peer the Azure Databricks VNet to the transit VNet, selecting the following options:

- **Use Remote Gateways** on the Azure Databricks VNet side.
- **Allow Gateway Transit** on the Transit VNet side.

For details, see [Create a peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#create-a-peering).

Note

If your on-premises network connection to Azure Databricks does not work with the above settings, you can also select the **Allow Forwarded Traffic** option on both sides of the peering to resolve the issue.

For information about configuring VPN gateway transit for virtual network peering, see [Configure VPN gateway transit for virtual network peering](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-peering-gateway-transit).

### Create user-defined routes and associate them with your Azure Databricks virtual network subnets

After you peer the Azure Databricks VNet with the transit VNet, Azure automatically configures all routes using the transit VNet. The automatic configuration doesn't include the return route from cluster nodes to the Azure Databricks control plane. You must create these custom routes manually, using [user-defined routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#custom-routes).

1. [Create a route table](https://learn.microsoft.com/en-us/azure/virtual-network/tutorial-create-route-table-portal#create-a-route-table), enabling BGP route propagation.

   Note

   In some cases, BGP route propagation causes failures when [validating](#on-prem-test) the on-premises network connection setup. As a last resort, you can disable BGP route propagation.
2. Add user-defined routes for the following services, using the instructions in [Custom routes](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview#custom-routes).

   If [secure cluster connectivity (SCC)](<../secure_cluster_connectivity/_index.md>) is enabled for the workspace, use the SCC relay IP rather than the control plane NAT IP.

   | Source | Address prefix | Next hop type |
   | --- | --- | --- |
   | Default | Control plane NAT IP &#xNAN;**(Only if SCC is disabled)** | Internet |
   | Default | SCC relay IP &#xNAN;**(Only if SCC is enabled)** | Internet |
   | Default | Webapp IP | Internet |
   | Default | Metastore IP | Internet |
   | Default | Artifact Blob storage IP | Internet |
   | Default | Log Blob storage IP | Internet |
   | Default | Workspace storage IP (ADLS) | Internet |
   | Default | Workspace storage IP (Blob) for workspaces created before March 6, 2023. | Internet |
   | Default | Event Hubs IP | Internet |

   To get the IP addresses for each of these services, follow the instructions in [User-defined route settings for Azure Databricks](<../udr.md>).

   If the IP-based route fails when [validating the setup](#on-prem-test), you can create a service endpoint for *Microsoft.Storage* to route all workspace storage traffic through the Azure backbone. If you use this approach, you don't need to create user-defined routes for workspace storage.

   Note

   To access other PaaS Azure data services, such as Cosmos DB or Azure Synapse Analytics, from Azure Databricks, you must add user-defined routes for those services to the route table. Resolve each endpoint to its IP address using `nslookup` or an equivalent command.
3. Associate the route table with your Azure Databricks VNet public and private subnets, using the instructions in [Associate a route table to a subnet](https://learn.microsoft.com/en-us/azure/virtual-network/manage-route-table#associate-a-route-table-to-a-subnet).

   After the custom route table is associated with your Azure Databricks VNet subnets, you don't need to edit the outbound security rules in the network security group. For example, you don't need to make the outbound rule more specific, because the routes will control the actual egress.

### Validate the setup

To validate the setup:

1. Create a cluster in your Azure Databricks workspace.

   If creating a cluster fails, go through the setup instructions, trying the alternate configuration options one by one.

   If you still can't create a cluster, verify that the route table includes all required user-defined routes. If you used service endpoints rather than user-defined routes for ADLS (for workspaces created before March 6, 2023, Azure Blob Storage), check those endpoints as well.

   If you still can't create a cluster, contact your Microsoft and Databricks account teams for assistance.
2. Ping an on-premises IP from a notebook using the following command:

   ```
   %sh
   ping <IP>
   ```

For more guidance with troubleshooting, see these resources:

- [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>)
- [Resolve a problem](https://learn.microsoft.com/en-us/azure/virtual-network/diagnose-network-routing-problem#resolve-a-problem)
