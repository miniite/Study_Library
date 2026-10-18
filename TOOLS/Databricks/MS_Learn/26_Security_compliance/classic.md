---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/classic"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Classic compute plane networking

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to secure your Azure Databricks control plane to the classic compute plane with networking security features.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces features to customize network access between the Azure Databricks control plane and the classic compute plane. By default, the classic compute plane connects to the control plane over an encrypted channel using secure cluster connectivity. To keep that traffic on private networking and off the public internet, configure the classic compute plane private connectivity features described on this page.

To learn more about the control plane and the compute plane, see [Network reference architecture overview](<deployment_architecture.md>).

To learn more about classic compute and serverless compute, see [Compute](<../18_Compute/compute.md>).

The features in this section focus on establishing and securing the connection between the Azure Databricks control plane and classic compute plane. This connection is labeled as 2 in the diagram below:

![Network connectivity overview diagram](<../_media/networking_classic_e926a5_d118a7.png>)

## Enable secure cluster connectivity

Databricks recommends that you enable secure cluster connectivity on your Azure Databricks workspaces. When secure cluster connectivity is enabled, compute resources in the classic compute plane connect to the control plane through a relay. This means customer virtual networks have no open ports and compute plane resources have no public IP addresses. This simplifies network administration by removing the need to configure ports on security groups or network peering. To learn more about deploying a workspace with secure cluster connectivity, see [Enable secure cluster connectivity](<secure_cluster_connectivity/_index.md>).

## Deploy a workspace in your own virtual network

Important

In a future release, Azure Databricks plans to deprecate classic workspaces deployed with a Azure Databricks-managed VNet. New classic workspaces will require [VNet injection](<vnet_inject/_index.md>). For the simplest quick start, use a [serverless workspace](<../25_Administration/serverless_workspaces.md>). For details, see [Classic workspace creation with a Azure Databricks-managed VNet will soon be deprecated](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#azure-managed-vnet-deprecation).

By default, every Azure Databricks deployment creates a locked [virtual network (VNet)](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) in your Azure subscription. Classic compute resources are created in that virtual network. You can choose to create a new workspace in your own customer-managed virtual network (also known as VNet injection) instead, enabling you to:

- Secure the connection from Azure Databricks to Azure storage using service endpoints or private endpoints. See [Grant your Azure Databricks workspace access to Azure Data Lake Storage](https://learn.microsoft.com/en-us/azure/databricks/archive/storage/tutorial-azure-storage#networking).
- Restrict outbound traffic from your virtual network using network security group rules.
- Secure the connection to an on-premises network from Azure Databricks, taking advantage of user-defined routes. See [Connect your Azure Databricks workspace to your on-premises network](<on_prem_network/_index.md>) and [User-defined route settings for Azure Databricks](<udr.md>).

To deploy a workspace in your own virtual network, see [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>). You can also peer the Azure Databricks virtual network with another Azure virtual network, see [Peer virtual networks](<vnet_peering.md>).

## Enable private connectivity from the control plane to the classic compute plane

Azure Private Link provides private connectivity from Azure VNets and on-premises networks to Azure services without exposing the traffic to the public network. You can enable private connectivity from the classic compute plane to Azure Databricks workspace's core services in the control plane by enabling Azure Private Link.

For more information, see [Private Link concepts](<privatelink_concepts/_index.md>).
