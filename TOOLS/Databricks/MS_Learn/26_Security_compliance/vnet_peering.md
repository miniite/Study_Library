---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_peering"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-peering"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Peer virtual networks

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-peering)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure bidirectional virtual network (VNet) peering between Azure Databricks and another Azure virtual network.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-peering](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-peering); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article shows you how to peer an Azure Databricks virtual network (VNet) with an Azure VNet.

## Overview of virtual network (VNet) peering

The default deployment of Azure Databricks is a fully managed service on Azure. Classic compute plane resources are deployed in a managed Azure Databricks virtual network (VNet). You can also choose to deploy Azure Databricks in your Azure virtual network (also known as VNet injection), see [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>).

VNet peering allows the virtual network that your Azure Databricks workspace is running to peer with another Azure virtual network. For an overview of Azure VNet peering, see [Microsoft Azure Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview).

You can peer a managed Azure Databricks VNet to another to an Azure VNet or you can peer your own Azure VNet (in a VNet-injected workspace) to another to an Azure VNet.

VNet peering requires connections in both directions. You must create a peering connection from the Databricks VNet to the remote VNet *and* a reciprocal connection from the remote VNet back to the Databricks VNet. Peering is not active until both connections show a **Connected** status.

Traffic between virtual machines in the peered virtual networks is always over the Azure network backbone and not the public internet.

## Peer an Azure Databricks virtual network to another Azure virtual network

### Initiate peering from the Databricks workspace

1. In the Azure portal, find the Azure Databricks workspace service.
2. In the **Settings** section of the sidebar, click **Virtual Network Peering**.
3. Click **+ Add peering**.
4. Enter a name.
5. Depending on the information you have about the remote virtual network, do one of the following:
   - If you know the resource ID of the remote virtual network:
     1. Select the **I know my Resource ID** checkbox.
     2. In the **Resource ID** text box, paste in the remote virtual network resource ID.
   - If you know the name of the remote virtual network:
     1. In the **Subscription** drop-down, select a subscription.
     2. In the **Virtual network** drop-down, select the remote virtual network.
6. Specify the configuration of the remote virtual network. See [Create a peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#create-a-peering) for information about the configuration fields.
7. Click **Add**.

Note

After you complete this step, the peering status shows **Initiated**, not **Connected**. The status remains **Initiated** until you create the reciprocal peering connection from the remote virtual network.

### Create reciprocal peering from the remote virtual network

To complete the peering, you must create a reciprocal connection from the remote VNet back to the Azure Databricks VNet.

1. In the Azure portal, go to the remote virtual network that you specified in the previous step.
2. In the **Settings** section of the sidebar, click **Peerings**.
3. Click **+ Add**.
4. Configure the peering connection back to the Azure Databricks-managed VNet. In the **Remote virtual network** section, select or enter the resource ID of the Azure Databricks-managed VNet.
5. Configure the remaining fields. See [Create a peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering#create-a-peering) for information about the configuration fields.
6. Click **Add**.

### Confirm both peering connections show Connected status

After you create peering connections in both directions, verify that both connections show a **Connected** status:

1. In the Azure portal, go to the Azure Databricks workspace resource. Select **Virtual Network Peerings** and verify that the peering status is **Connected**.
2. In the Azure portal, go to the remote virtual network. Select **Peerings** and verify that the reciprocal peering status is **Connected**.

Both connections must show **Connected** for traffic to flow between the networks.

## Peer your own virtual network to another Azure virtual network

You can deploy Azure Databricks in your Azure virtual network (also known as VNet injection). To set up VNet peering in a VNet-injected workspace, configure the peering in the virtual network you deployed Azure Databricks in. See [Create, change, or delete a virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-manage-peering).

## Connect an on-premises virtual network to an Azure virtual network

To connect an on-premises network to an Azure VNet, follow the steps in [Connect an on-premises network to Azure using ExpressRoute](https://learn.microsoft.com/en-us/azure/architecture/reference-architectures/hybrid-networking/expressroute).

To create a site-to-site VPN gateway connection from your on-premises network to an Azure VNet, follow the steps in [Create a Site-to-Site connection in the Azure portal](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-site-to-site-resource-manager-portal).
