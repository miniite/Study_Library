---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/serverless_network_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serverless compute plane networking

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to configure network access from serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page introduces tools to secure network access between the compute resources in the Azure Databricks serverless compute plane and customer resources.

To learn more about the control plane and the serverless compute plane, see [Network reference architecture overview](<deployment_architecture.md>).

To learn more about classic compute and serverless compute, see [Compute](<../18_Compute/compute.md>).

To control serverless traffic between Azure Databricks workspaces, see [Cross-workspace access](<cross_workspace_access.md>).

Note

Azure Databricks charges for networking costs when serverless workloads connect to customer resources, and when performance-intensive services egress data cross-region back to clients. See [Understand Databricks networking costs](<cost_management.md>).

## Serverless compute plane networking overview

Serverless compute resources run in the serverless compute plane, which is managed by Azure Databricks. Account admins can configure secure connectivity between the serverless compute plane and their resources. This network connection is labeled as 2 on the diagram below:

![Network connectivity overview diagram](<../_media/networking_serverless_7796a0_62c4c2.png>)

Connectivity between the control plane and the serverless compute plane is always over the cloud network backbone and not the public internet. For more information on configuring security features on the other network connections in the diagram, see [Networking](<network.md>).

## Identifying serverless compute traffic to enable firewall configurations

Serverless compute reaches your resources using different connectivity methods depending on the resource's location, configuration, and type.

Note

Azure Databricks uses service endpoints, private IPs, and public IPs to connect to resources based on their location, configuration, and type. These connectivity methods are generally available unless explicitly stated otherwise.

If you want to create a firewall around your resources while still allowing access from serverless compute, see [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>).

Creating a resource firewall also affects connectivity from the classic compute plane. You must also allow the networks on your resource firewalls for connections from classic compute resources.

## What is a network connectivity configuration (NCC)?

Serverless network connectivity is managed with network connectivity configurations (NCCs). NCCs are account-level regional constructs that manage private endpoint creation.

Important

Azure storage accounts that allowlist Azure Databricks serverless subnet IDs can no longer connect. To allow serverless compute to reach your storage, onboard the storage account to a network security perimeter and allowlist the `AzureDatabricksServerless` service tag. Otherwise, serverless compute returns a `403 Forbidden` error when it tries to access your storage. See [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>).

Account admins create NCCs in the account console. An NCC can be attached to one or more workspaces to manage access from serverless compute to your Azure resources.

When you add a private endpoint to an NCC, Azure Databricks creates a private endpoint request to your Azure resource. After you accept the request, Azure Databricks uses the private endpoint to access your Azure resource from the serverless compute plane. See [Configure private connectivity to Azure resources](<serverless_private_link/_index.md>).

If no private endpoint is configured, serverless compute connects to Azure storage using service endpoints and to other resources using NAT IPs. You can identify traffic from Azure Databricks service endpoints to your storage using the `AzureDatabricksServerless` service tag, which can be scoped to your region (for example, `AzureDatabricksServerless.EastUS2`). To use this tag, onboard your storage account to a network security perimeter. See [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>).

### OpenSharing NCC

NCCs can be attached to a metastore to enable private connectivity for OpenSharing SecureConnect. See [Configure private connectivity for SecureConnect](<../10_Data_sharing/secureconnect_provider/_index.md>).
