---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hardened_connectivity/02_Required_components"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hardened connectivity - Required components

[← Prerequisites + Architecture overview](<01_Prerequisites_Architecture_overvie.md>) · [Implementation →](<03_Implementation.md>) · section 2/3 of [Hardened connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Hardens ingress and egress on top of Managed security with context-based ingress policies, VPC endpoints, serverless egress controls, and an optional external firewall.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Inbound

No inbound Private Link. Public internet access is restricted by context-based ingress policies and, optionally, IP access lists. Follow standard IAM for authentication. See [Authentication and access control](<../auth.md>).

![User shield icon.](<../../_media/usershieldicon_33a6d9_126c24.svg>) **Workspace ingress controls**

Configure workspace ingress through [context-based ingress (CBI)](<../context_based_ingress/_index.md>), the recommended ingress policy framework. CBI rules combine network source (IP ranges), identity, authentication mechanism, and access scope into a single allow/deny model, so the network-source attribute does the same job as the standalone IP access list feature, plus more.

[IP access lists](<../ip_access_list.md>) remain supported and can be configured alongside CBI. When both are configured, a request must be allowed by both controls.

**Configuration levels**:

- **Account-level CBI policies**: Apply to all workspaces in the account. See [Manage account context-based ingress policies](<../manage_ingress_account.md>).
- **Workspace-level IP access lists**: Apply to a single workspace. See [Configure IP access lists for workspaces](<../ip_access_list_workspace.md>).
- **Account-level IP access lists**: Apply to the account console. See [Configure IP access lists for the account console](<../ip_access_list_account.md>).

**Best practices**:

- Start broad, refine based on actual usage.
- Document IP ranges with purpose and expiration dates.
- Maintain administrator access through a known-good IP range.
- Review quarterly and remove obsolete ranges.

Warning

Ingress policies and IP access lists can lock you out of your workspace if misconfigured. Always maintain administrator access through a known-good IP range.

![Lock share icon.](<../../_media/lockshareicon_6b51b7_b73d69.svg>) **OpenSharing recipient access control**

OpenSharing uses its own IP access lists configured on recipient objects. This is separate from context-based ingress and workspace IP access lists. Applies to Databricks-to-Open sharing (non-Azure Databricks recipients) only.

See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../../10_Data_sharing/access_list.md>).

### Outbound

Serverless egress is governed by network policies and NCC private endpoints. Use Unity Catalog for data governance of outbound data access. See [What is Unity Catalog?](<../../27_Unity_Catalog/unity_catalog.md>).

![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Serverless egress control**

Configure network policies to control serverless compute outbound traffic. Define allowed destinations using IP ranges or FQDNs.

See [What is serverless egress control?](<../network_policies.md>).

![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) **Serverless Private Link (NCC private endpoints)**

Provides private connectivity from serverless compute to your resources through Private Link. Serverless data traffic stays off the public internet.

See [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>).

### Classic compute baseline

The classic compute baseline is inherited from [Managed security](<../managed_security.md>). No additional baseline components are required, but you can optionally add an external firewall to inspect classic compute egress.

The baseline includes VNet injection, Secure Cluster Connectivity (SCC), and classic Private Link.

Note

This architecture doesn't use inbound Private Link. Users access the workspace over the public internet, controlled by CBI policies. If your organization requires private workspace access, see the [Isolated environment](<../isolated_environment/_index.md>) architecture, which adds inbound Private Link or VPN-gated access.

![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) **Classic compute plane Private Link**

Provides private connectivity between your VNet and the Azure Databricks control plane. REST API and SCC relay traffic between clusters and the control plane stays private instead of using the public internet.

See [Configure classic compute plane private connectivity to Azure Databricks](<../private_link_standard/_index.md>).

![Arrows connect icon.](<../../_media/arrowsconnecticon_71446f_c78fe2.svg>) **User-defined routes**

Configure routing for cloud service access to keep traffic private and reduce costs.

Configure UDRs with service tags for Azure services. See [User-defined route settings for Azure Databricks](<../udr.md>).

![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **External firewall for classic compute (optional)**

Route classic compute egress through an external firewall for inspection, logging, and policy enforcement. Required in [Isolated environment](<../isolated_environment/_index.md>); optional here.

Options include Azure Firewall or a third-party network virtual appliance (NVA).

Warning

Azure Databricks control plane and SCC relay connections use TLS with certificate pinning. Do not enable TLS inspection (decrypt and re-encrypt) on traffic between your clusters and the Azure Databricks control plane. Doing so causes cluster failures. See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for required endpoints.
