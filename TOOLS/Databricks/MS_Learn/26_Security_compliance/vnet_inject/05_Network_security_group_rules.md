---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/vnet_inject/05_Network_security_group_rules"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Deploy Azure Databricks in your Azure virtual network (VNet injection) - Network security group rules

[← Stable egress IP addresses](<04_Stable_egress_IP_addresses.md>) · [overview ↑](<_index.md>) · section 5/5 of [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to deploy Azure Databricks in your Azure Virtual Network, also known as VNet injection.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/vnet-inject); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks auto-provisions and manages the NSG rules listed below through subnet delegation to the `Microsoft.Databricks/workspaces` service. These rules are required for workspace operation. Do not modify or delete these rules.

Note

Some rules use *VirtualNetwork* as both source and destination. Internal network policies prevent cross-cluster communication, including between workspaces in the same VNet.

Databricks recommends using a unique NSG for each workspace.

Important

Add Deny rules to NSGs attached to other networks and subnets in the same or peered VNets. Apply Deny rules for **both inbound and outbound** connections to limit traffic to and from Azure Databricks compute resources. Allow only the minimum access required for your clusters to reach necessary resources.

### Network security group rules for workspaces

This table lists the network security group rules for workspaces and includes two inbound security group rules that are added only if [secure cluster connectivity (SCC)](<../secure_cluster_connectivity/_index.md>) is disabled.

| Direction | Protocol | Source | Source Port | Destination | Dest Port | Used |
| --- | --- | --- | --- | --- | --- | --- |
| Inbound | Any | VirtualNetwork | Any | VirtualNetwork | Any | Default |
| Inbound | TCP | AzureDatabricks (service tag) **Only if SCC is disabled** | Any | VirtualNetwork | 22 | Public IP |
| Inbound | TCP | AzureDatabricks (service tag) **Only if SCC is disabled** | Any | VirtualNetwork | 5557 | Public IP |
| Outbound | TCP | VirtualNetwork | Any | AzureDatabricks (service tag) | 443, 3306, 8443-8451 | Default |
| Outbound | TCP | VirtualNetwork | Any | Storage | 443 | Default |
| Outbound | Any | VirtualNetwork | Any | VirtualNetwork | Any | Default |
| Outbound | TCP | VirtualNetwork | Any | EventHub | 9093 | Default |
| Outbound | TCP | VirtualNetwork | Any | SQL | 3306 | Default |

The outbound rule to the `AzureDatabricks` service tag (ports 443, 3306, 8443–8451) serves the following purposes:

- 443: for Azure Databricks infrastructure, cloud data sources, and library repositories
- 3306: for the metastore
- 8443: for internal calls from the Azure Databricks compute plane to the Azure Databricks control plane API, and for API calls to the workspace from within the compute plane
- 8444: for Unity Catalog logging and lineage data streaming into Azure Databricks
- 8445–8451: reserved for future use

Note

If you restrict outbound rules, Databricks recommends that you open ports 111 and 2049 to enable certain library installs.

Note

The `Sql` service tag rule for port 3306 is required for workspaces created with the current network provisioning template. Azure Databricks is in the process of removing this requirement for newly created workspaces.

Important

Azure Databricks is a Microsoft Azure first-party service that is deployed on the Global Azure Public Cloud infrastructure. All communications between components of the service, including between the public IPs in the control plane and the customer compute plane, remain within the Microsoft Azure network backbone. See also [Microsoft global network](https://learn.microsoft.com/en-us/azure/networking/microsoft-global-network).

## Expand VNet capacity

If your workspace's VNet has insufficient capacity for active cluster nodes, you have two options:

- **Update VNet configuration**: This feature is in Public Preview. See [Update workspace network configuration](<../update_workspaces.md>).
- **Expand your current CIDR range**: Contact your Azure Databricks account team to request an increase to the workspace subnet CIDR range.
