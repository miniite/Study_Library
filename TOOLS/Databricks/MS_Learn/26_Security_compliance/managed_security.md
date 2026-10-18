---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/managed_security"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/managed-security"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Managed security

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/managed-security)

<!-- explainer:start -->
> **From Microsoft Learn** - Azure Databricks-managed infrastructure with secure defaults. The fastest way to deploy a workspace with strong baseline network security.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/managed-security](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/managed-security); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Managed security is the baseline network architecture. It deploys Azure Databricks into your own VNet with SCC enabled by default on classic compute. You can optionally add classic Private Link for private control-plane connectivity.

Note

Unlike [Hardened connectivity](<hardened_connectivity/_index.md>) and [Isolated environment](<isolated_environment/_index.md>), Managed security doesn't require Azure Databricks Premium tier. Enabling the optional classic compute plane Private Link is the only configuration that requires this tier.

Azure Databricks tests the platform with annual third-party penetration tests and a public bug bounty program. See the [Databricks Security Addendum](https://www.databricks.com/legal/security-addendum).

This configuration has:

- **Secure by default**: Azure Databricks enables SCC, encryption in transit, and authenticated workspace access by default.
- **Optional private control-plane connectivity**: Add classic compute plane Private Link to route classic compute traffic to the Azure Databricks control plane over a private network. Requires Azure Databricks Premium tier.
- **Customer-managed network**: Deploy into your own VNet for control over IP ranges, routing, and security groups.
- **Serverless compute**: Use serverless SQL warehouses and serverless compute for notebooks and jobs.

Use this configuration when:

- Getting started with Azure Databricks for the first time.
- Running non-regulated workloads without strict network isolation requirements.
- Preferring operational simplicity over customized network controls.
- Using serverless compute as the primary compute option.

## Required components

### Inbound

Workspace access uses standard identity and authentication. For an additional baseline control, configure a context-based ingress policy to restrict workspace and API access to your organization's networks, like corporate VPNs, office IP ranges and identities. This adds defense-in-depth without requiring private connectivity.

See [Context-based ingress control](<context_based_ingress/_index.md>).

### Outbound

Data access is governed by Unity Catalog. See [What is Unity Catalog?](<../27_Unity_Catalog/unity_catalog.md>). For an additional baseline control, you can optionally deploy an external firewall to inspect classic compute egress.

![Shield icon.](<../_media/shieldicon_c07121_a04be1.svg>) **External firewall (optional)**

Route classic compute egress through an external firewall for inspection, logging, and policy enforcement. Required in [Isolated environment](<isolated_environment/_index.md>); optional here.

Options include Azure Firewall or a third-party network virtual appliance (NVA).

Warning

Azure Databricks control plane and SCC relay connections use TLS with certificate pinning. Do not enable TLS inspection (decrypt and re-encrypt) on traffic between your clusters and the Azure Databricks control plane. Doing so causes cluster failures. See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for required endpoints.

### Classic compute

If you use classic compute, Managed security applies the following controls by default:

![Shield check icon.](<../_media/shieldcheckicon_61d993_4f9d8d.svg>) **Secure Cluster Connectivity**

Eliminates public IP addresses on cluster nodes. Enabled by default with no additional configuration required.

See [Enable secure cluster connectivity](<secure_cluster_connectivity/_index.md>).

![Info icon.](<../_media/infoicon_a0d245_573e35.svg>) **VNet injection**

Deploy Azure Databricks into your own virtual network for control over IP address ranges, routing, and network security groups. Required for classic Private Link.

See [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<vnet_inject/_index.md>).

The following control is optional:

![Link icon.](<../_media/linkicon_8e1cf4_2f4db7.svg>) **Classic compute plane Private Link** (optional)

Provides private connectivity between your VNet and the Azure Databricks control plane. REST API and SCC relay traffic between clusters and the control plane stays private instead of using the public internet. Requires Azure Databricks Premium tier and is not enabled by default.

See [Configure classic compute plane private connectivity to Azure Databricks](<private_link_standard/_index.md>).

For non-networking security controls including encryption, see [Security and compliance](<security.md>).

## Upgrade paths

| Upgrade path | When to upgrade |
| --- | --- |
| [Hardened connectivity](<hardened_connectivity/_index.md>) | If you require IP-based workspace access controls, serverless egress controls, VPC endpoints for cloud service access, or an optional external firewall for egress inspection. |
| [Isolated environment](<isolated_environment/_index.md>) | If you require private workspace access (over VPN or inbound Private Link) and a required external firewall for end-to-end network isolation. |
