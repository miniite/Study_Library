---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/07_Azure_network_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Azure network architecture

[← Design serverless connectivity (NCC)](<06_Design_serverless_connectivity_NCC.md>) · [Network security controls by risk →](<08_Network_security_controls_by_risk.md>) · section 7/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks requires two dedicated subnets: "container" (also known as "private") and "host" (also known as "public") per deployment, with outgoing traffic from the nodes using the public subnet. You can have additional subnets in a given VNet if needed for other purposes, but you need to have the two dedicated subnets per Azure Databricks workspace.

**Subnet sizing**

The address space can range from /16 to /24 for the virtual network and from /17 to /26 for the subnets. Each node (virtual machine in an Azure Databricks cluster) uses 2 private IPs from your VNet address space.

For each subnet, Azure reserves 5 IP addresses for internal use. Some examples:

| **VNet size (CIDR)** | **Maximum subnet size (CIDR)** | **Maximum Azure Azure Databricks cluster nodes** |
| --- | --- | --- |
| /16 | /17 | 32,763 |
| /20 | /21 | 2,043 |
| /24 | /25 | 123 |

**Secure cluster connectivity**

When you enable secure cluster connectivity, both Azure Databricks workspace subnets are private subnets, since cluster nodes do not have public IP addresses.

**Service endpoints and private endpoints**

To connect to resources in your tenant, you can create a service endpoint to access Azure resources from the workspace VNet's host subnet. For a storage account in your tenant, you can create service endpoint policies to limit traffic to the designated storage account.

Alternatively, you can create a private endpoint to connect to Azure resources, providing a private connection from Azure Databricks clusters.

**Network infrastructure nodes**

For network infrastructure nodes, such as for Private Link, separate subnets are needed. Consider using smaller subnets than half of the VNet size (for example, CIDR - 2). This can be used to host all the private endpoints required by Azure Databricks workspace (for example, to storage, SQL database, or backend Private Link).

**Control plane connectivity**

For connecting to resources in the control plane (for example, storage accounts, eventhub, and hivemetastore):

- Add service endpoint to storage, SQL, and Event Hub to the region to ensure traffic goes on Azure backbone.
- To improve security, attach the service endpoint policy for storage to the workspace subnet to ensure traffic for storage goes only to the designated resources.
- For the event hub, use Azure firewall to allow only the required FQDNs of that region.

Tip

Use Unity Catalog for data design and storage. You can disable Hive metastore at the workspace level.

**NAT Gateway and firewall**

For deployments that need internet access, configure Azure NAT Gateway on the workspace's public (host) subnet to ensure all outbound traffic to the Azure backbone and public network transits through it.

If a firewall is required for data exfiltration protection, install it in a separate subnet in a hub VNet. Attach a UDR to the Azure Databricks subnet to route internet-bound traffic (0.0.0.0/0) through the firewall for inspection.

**Serverless connectivity**

For serverless compute, you can restrict access to your resources (for example, storage accounts and Azure SQL) in the following ways:

- For Azure PaaS services that support it, create a network security perimeter, associate the resources in transition access mode, and allow the regional service tag `AzureDatabricksServerless.<Region>` in an inbound access rule.
- If a storage account is associated with a network security perimeter, enable public network access from selected networks, create a resource instance network rule, and choose `Microsoft.Databricks/accessConnector` as the resource type with the appropriate scope (for example, a specific instance, or a tenant, subscription, or resource group).
- To have a private connection, create a private endpoint from serverless compute to the Azure resources that support private endpoints.
- For serverless compute, configure a network policy to restrict outbound access to external services.

For more information, see [Configure a firewall for serverless compute access](<../../26_Security_compliance/serverless_firewall_config/_index.md>).

### Sharing network resources by multiple workspaces

You can share a single VNet across multiple workspaces. In this case, create separate subnets (host and container) for each workspace. Other resources such as private endpoints and NAT Gateway can be shared across all workspaces in that VNet.

**Hub-and-spoke architecture**

You can also use a hub-and-spoke architecture where all shared resources such as private endpoints, NAT Gateway, and firewall are deployed in the hub. Each workspace is deployed in a separate spoke VNet and peered with the hub VNet. This allows for central management of shared resources.
