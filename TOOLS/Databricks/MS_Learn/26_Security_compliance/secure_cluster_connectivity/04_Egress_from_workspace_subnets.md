---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secure_cluster_connectivity/04_Egress_from_workspace_subnets"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable secure cluster connectivity - Egress from workspace subnets

[← Add secure cluster connectivity to an existing workspace](<03_Add_secure_cluster_connectivity_to.md>) · [overview ↑](<_index.md>) · section 4/4 of [Enable secure cluster connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about secure cluster connectivity, which provides customer VPCs with no open ports and Databricks Runtime cluster nodes with no public IP addresses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you enable secure cluster connectivity, both of your workspace subnets are private subnets because cluster nodes do not have public IP addresses.

The implementation details of network egress vary based on whether you use the default (managed) VNet or whether you use [VNet injection](<../vnet_inject/_index.md>) to provide your own VNet in which to deploy your workspace.

Important

Additional costs may be incurred due to increased egress traffic when you use secure cluster connectivity. For the most secure deployment, Microsoft and Databricks strongly recommend that you enable secure cluster connectivity.

### Egress with default (managed) VNet

If you use secure cluster connectivity with the default VNet that Azure Databricks creates, Azure Databricks automatically creates a *NAT gateway* for outbound traffic from your workspace's subnets to the Azure backbone and public network. The NAT gateway is created within the managed resource group managed by Azure Databricks. You cannot modify this resource group or any resources provisioned within it. This NAT gateway incurs additional cost.

### Egress with VNet injection

If you enable secure cluster connectivity on your workspace that uses VNet injection, Databricks recommends that your workspace has a stable egress public IP. Stable egress public IP addresses are useful because you can add them to external allow lists. For example, to connect from Azure Databricks to Salesforce with a stable outgoing IP address.

Warning

Microsoft announced that after March 31, 2026, new virtual networks will default to private configurations without outbound internet access. This requires explicit outbound connectivity methods to reach public endpoints and Microsoft services. See [this announcement](https://azure.microsoft.com/updates?id=default-outbound-access-for-vms-in-azure-will-be-retired-transition-to-a-new-method-of-internet-access) for more details. This change does not impact existing workspaces. However, new Azure Databricks workspaces deployed after this date will require a secure outbound method such as a NAT Gateway to ensure proper cluster functionality.

To provide internet connectivity for your deployments, use an [Azure NAT gateway](https://learn.microsoft.com/en-us/azure/virtual-network/nat-overview). Configure the gateway on both workspace subnets to ensure all outbound traffic routes through it with a stable egress public IP. This provides consistent outbound internet connectivity for your clusters and allows you to modify the configuration for custom egress needs. You can configure the NAT gateway using an [Azure template](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.databricks/databricks-all-in-one-template-for-vnet-injection-with-nat-gateway) or from the Azure portal.

Warning

Do not use an [egress load balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) with a workspace that has secure cluster connectivity enabled. In production systems, an egress load balancer can lead to risk of exhausting ports.

## Firewall configuration best practices

Always allowlist the provided domain names (FQDNs) for SCC relay endpoints instead of individual IP addresses. IP addresses behind these domains change periodically due to infrastructure updates.

Customers who allowlist specific IP addresses may experience service disruptions when infrastructure changes occur. If you must use IP addresses, you must regularly retrieve our latest IP addresses and keep your firewall configurations updated.
