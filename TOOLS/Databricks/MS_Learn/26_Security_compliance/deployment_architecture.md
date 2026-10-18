---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/deployment_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Network reference architecture overview

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/)

<!-- explainer:start -->
> **From Microsoft Learn** - Standardized network security deployment patterns for Azure Databricks reference architectures.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Different organizations have different network isolation requirements. This page outlines three reference architectures for common requirements. Identify the architecture that best fits your network topology, data governance needs, and egress control policies.

## Databricks architecture

Azure Databricks operates out of a *control plane* and a *compute plane*.

- The **control plane** includes the backend services that Azure Databricks manages in your Azure Databricks account. The web application is in the control plane.
- The **compute plane** is where your data is processed. There are two types of compute planes depending on the compute that you are using.
  - For classic Azure Databricks compute, the compute resources are in your Azure subscription in what is called the *classic compute plane*. This refers to the network in your Azure subscription and its resources. Classic compute plane resources are in the same region as your workspace.
  - For serverless compute, the serverless compute resources run in a *serverless compute plane* in your Azure Databricks account. Serverless compute plane resources are in the same cloud region as your workspace's classic compute plane. You select this region when creating a workspace.

To learn more about classic compute and serverless compute, see [Compute](<../18_Compute/compute.md>). For additional architecture information, see [High-level architecture](<../17_Architecture/high_level_architecture.md>).

## Types of network connectivity

Databricks provides a secure networking environment by default, but if your organization has additional needs, you can configure network connectivity features between the different networking connections. Each architecture configures features across three types of network connectivity:

1. **Inbound: Users and applications to Azure Databricks**: You can configure features to control access and provide private connectivity between users and their Azure Databricks workspaces. See [Users to Azure Databricks networking](<front_end.md>).
2. **Classic: The control plane and the classic compute plane**: Classic compute resources, such as clusters, are deployed in your Azure subscription and connect to the control plane. You can use classic network connectivity features to deploy classic compute plane resources in your own virtual network and to enable private connectivity from the clusters to the control plane. See [Classic compute plane networking](<classic.md>).
3. **Outbound: The serverless compute plane and storage**: You can configure firewalls on your resources to allow access from the Azure Databricks serverless compute plane. See [Serverless compute plane networking](<serverless_network_security.md>).

Use the following diagram to visualize the way data flows through Databricks.

![Network connectivity overview diagram](<../_media/networking_classic_serverless_5db18b_4ce691.png>)

## Choose your network architecture

These architectures provide network security for each type of connectivity in a progression. Start with Managed security as your baseline and layer on controls as your requirements increase. Most organizations harden ingress and egress before moving to full private connectivity.

| Architecture | Description |
| --- | --- |
| [Managed security](<managed_security.md>) | Your starting point. Azure Databricks-managed infrastructure with secure defaults. Apply Unity Catalog controls on top of this baseline for data governance. |
| [Hardened connectivity](<hardened_connectivity/_index.md>) | Hardens ingress and egress on top of Managed security. Best for organizations that must have auditability and access control without eliminating public endpoints. |
| [Isolated environment](<isolated_environment/_index.md>) | Makes all access private on top of Hardened connectivity. For regulated industries (financial services, healthcare, government) with strict data exfiltration requirements. |

## Feature matrix

The following table shows which network security features apply to each architecture:

| Connectivity | Feature | Managed security | Hardened connectivity | Isolated environment |
| --- | --- | --- | --- | --- |
| Classic compute | Secure Cluster Connectivity (SCC) | check marked yes | check marked yes | check marked yes |
| Classic compute | VNet injection | check marked yes | check marked yes | check marked yes |
| Classic compute | Classic compute plane Private Link | Optional | check marked yes | check marked yes |
| Inbound | Workspace inbound Private Link | x mark no | x mark no | check marked yes |
| Inbound | Inbound Private Link for performance-intensive services | x mark no | x mark no | check marked yes |
| Inbound | Workspace IP access lists | x mark no | check marked yes | check marked yes |
| Inbound | Account-level IP access lists | x mark no | check marked yes | check marked yes |
| Inbound | OpenSharing IP access lists | x mark no | check marked yes | check marked yes |
| Outbound | Serverless egress control | x mark no | check marked yes | check marked yes |
| Outbound | Serverless Private Link (NCC private endpoints) | x mark no | check marked yes | check marked yes |
| Outbound | Serverless stable IPs | check marked yes | check marked yes | check marked yes |
| Outbound | External firewall | Optional | Optional | check marked yes |

## Additional resources

| Resource | Description |
| --- | --- |
| [Databricks security best practices](https://databricks.com/security-best-practices) | Security reference architectures, Security Analysis Tool (SAT), and the AWS security white paper. |
| [Networking costs](<cost_management.md>) | Plan and manage networking costs across Azure Databricks deployments. |
