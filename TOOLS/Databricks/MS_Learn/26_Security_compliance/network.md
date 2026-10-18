---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/network"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Networking

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/)

<!-- explainer:start -->
> **From Microsoft Learn** - Configure secure network connectivity and security controls for Databricks workspaces, compute planes, and data access.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/](https://learn.microsoft.com/en-us/azure/databricks/security/network/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides a secure networking environment by default. You can configure additional networking features to control access to workspaces, secure connectivity between the control plane and compute planes, and protect connections to your data sources.

Note

Azure Databricks charges for networking costs when serverless workloads connect to customer resources, and when performance-intensive services egress data cross-region back to clients. See [Understand Databricks networking costs](<cost_management.md>).

## How Databricks networking fits together

Databricks networking spans three connection points, each secured independently. The features in the sections below map to these connections:

- **Users and applications to Databricks**: Control inbound access to workspaces and account-level resources with private connectivity, context-based ingress control, and IP access lists. See [Users to Azure Databricks networking](<front_end.md>).
- **The control plane and the classic compute plane**: Deploy classic compute in your own virtual network and keep control plane traffic on private networking. See [Classic compute plane networking](<classic.md>).
- **The serverless compute plane and your resources**: Govern how the Databricks-managed serverless compute plane reaches your data and services with egress controls, private connectivity, and firewall configurations. See [Serverless compute plane networking](<serverless_network_security.md>).

For the control plane and compute plane architecture behind these connections, see [Network reference architecture overview](<deployment_architecture.md>).

## Get started

Understand Databricks networking architecture and explore key concepts.

| Topic | Description |
| --- | --- |
| [Network reference architectures](<deployment_architecture.md>) | Learn about the control plane and compute plane architecture and choose a reference architecture for your network isolation requirements. |
| [Azure Private Link](<privatelink_concepts/_index.md>) | Establish private connections between your network and Databricks using Azure Private Link for enhanced security. |
| [Understand data transfer and connectivity costs](<cost_management.md>) | Learn about data transfer pricing and optimize costs for network connectivity features. |

## Connectivity

Configure secure network connections for inbound access to workspaces and outbound connectivity from compute resources.

| Topic | Description |
| --- | --- |
| [Front-end networking](<front_end.md>) | Configure network access controls for users connecting to Databricks workspaces through the web interface and APIs. |
| [Front-end Private Link](<front_end_private_connect/_index.md>) | Enable private connectivity from your corporate network to Databricks workspaces using Azure Private Link. |
| [Serverless compute plane networking](<serverless_network_security.md>) | Configure secure network access between serverless compute resources and your data sources and services. |
| [Private connectivity to Azure resources](<serverless_private_link/_index.md>) | Establish private connections from serverless compute to Azure Storage, SQL Database, and other Azure services. |
| [Private connectivity to resources in your VNet](<pl_to_internal_network.md>) | Connect serverless compute to resources running in your own VNet using private endpoints. |
| [Manage private endpoint rules](<manage_private_endpoint_rules.md>) | Configure and manage private endpoint rules for serverless compute connectivity. |
| [Classic compute plane networking](<classic.md>) | Learn about networking options for classic compute resources deployed in your virtual network. |
| [Deploy Azure Databricks in your VNet](<vnet_inject/_index.md>) | Host Databricks clusters in your own Azure VNet for enhanced network control (VNet injection). |
| [Peer virtual networks](<vnet_peering.md>) | Connect your Databricks VNet to other VNets in your Azure subscription to access additional resources. |
| [Connect a workspace to an on-premises network](<on_prem_network/_index.md>) | Extend your corporate network to Databricks using VPN or Azure ExpressRoute. |
| [Back-end Private Link](<private_link_standard/_index.md>) | Establish private connectivity between classic compute resources and the Databricks control plane. |
| [User-defined route settings](<udr.md>) | Configure user-defined routes (UDR) to control traffic flow from Databricks clusters. |
| [Update workspace network configuration](<update_workspaces.md>) | Modify networking configurations for existing workspaces. |
| [Secure cluster connectivity](<secure_cluster_connectivity/_index.md>) | Enable outbound-only connectivity from clusters to the control plane with no open inbound ports. |

## Network security

Implement security controls to restrict and monitor network access.

| Topic | Description |
| --- | --- |
| [What is serverless egress control?](<network_policies.md>) | Restrict outbound network connections from serverless compute resources to prevent data exfiltration and enforce compliance. |
| [Manage network policies for serverless egress control](<manage_network_policies/_index.md>) | Create and manage network policies that define allowed egress connections from serverless compute. |
| [IP access lists overview](<ip_access_list.md>) | Learn how to use IP access lists to control which IP addresses can access your Databricks workspaces. |
| [IP access lists for workspaces](<ip_access_list_workspace.md>) | Configure workspace-level IP access controls to restrict access from approved networks. |
| [IP access lists for the account console](<ip_access_list_account.md>) | Set account-level IP restrictions that apply across multiple workspaces for centralized security management. |
| [Configure service endpoint policies for storage access](<service_endpoints.md>) | Use Azure service endpoints to secure connectivity between Databricks and Azure Storage accounts. |
| [Enable firewall support for your workspace storage account](<firewall_support/_index.md>) | Configure Azure Storage firewall rules to allow access from Databricks classic compute resources. |
| [Configure an Azure Storage firewall for serverless compute access](<serverless_firewall_config/_index.md>) | Use stable service tags to configure Azure Storage firewall rules for serverless compute connectivity. |
| [Domain name firewall rules](<firewall_rules.md>) | Configure domain-based firewall rules to allow Databricks services through your network security controls. |
| [ARM template for firewall support](<firewall_support_arm_template.md>) | Use Azure Resource Manager templates to automate firewall configuration for workspace storage accounts. |
