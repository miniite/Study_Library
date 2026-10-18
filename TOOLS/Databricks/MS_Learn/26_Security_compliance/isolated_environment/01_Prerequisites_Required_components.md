---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/isolated_environment/01_Prerequisites_Required_components"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Isolated environment - Prerequisites + Required components

[← overview](<_index.md>) · [Implementation →](<02_Implementation.md>) · section 1/3 of [Isolated environment](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Complete network isolation with required firewall inspection and private workspace access for maximum security and strict compliance.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/isolated-environment); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Azure Azure Databricks Premium tier with a VNet-injected workspace.

- Existing VPN infrastructure or inbound Private Link connectivity.
- Firewall or network virtual appliance (NVA).

## Architecture overview

The Isolated environment architecture routes all traffic through private connections with firewall inspection:

| Traffic type | Path |
| --- | --- |
| User access | Users → VPN or inbound Private Link → Workspace |
| Classic compute → control | Compute → Classic Private Link → Azure Databricks control plane |
| Classic compute → cloud | Compute → Service endpoints or UDRs → Azure services |
| Serverless → your resources | Serverless compute → NCC private endpoints → Your Azure resources |
| Classic compute → egress | Compute → External firewall (required) → Inspected internet |

### Inbound

Workspace is reachable only over private connections: VPN, inbound Private Link, or both depending on your existing infrastructure. Customers typically select one rather than stacking them.

![Lock fill icon.](<../../_media/lockfillicon_54d079_ba6db2.svg>) **Private access settings (disable public access)**

This is the gating control that actually blocks public ingress. Without it, the workspace still accepts internet traffic even with Private Link configured. Private Link becomes an additional path, not the only path.

Set the workspace's **Public Network Access** to **Disabled** in the Azure portal. This blocks public ingress to the workspace UI and APIs.

![User shield icon.](<../../_media/usershieldicon_33a6d9_126c24.svg>) **Workspace ingress controls**

Configure workspace ingress through [context-based ingress (CBI)](<../context_based_ingress/_index.md>), the recommended ingress policy framework. CBI rules combine network source (IP ranges), identity, authentication mechanism, and access scope into a single allow/deny model, so the network-source attribute does the same job as the standalone IP access list feature, plus more.

[IP access lists](<../ip_access_list.md>) remain supported and can be configured alongside CBI. When both are configured, a request must be allowed by both controls.

**Configuration levels**:

- **Account-level CBI policies**: Apply to all workspaces attached to the policy. See [Manage account context-based ingress policies](<../manage_ingress_account.md>).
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

OpenSharing uses its own IP access lists configured on recipient objects. This is separate from workspace IP access lists and is not covered by context-based ingress. Applies to Databricks-to-Open sharing (non-Azure Databricks recipients) only.

See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../../10_Data_sharing/access_list.md>).

![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) **Inbound connectivity**

Establishes private connectivity for user access to the workspace UI and API. Users reach the workspace over VPN or inbound Private Link, never the public internet.

See [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>).

![Info icon.](<../../_media/infoicon_a0d245_573e35.svg>) **Custom DNS**

Configure private DNS to resolve Azure Databricks endpoints to private IP addresses.

Azure automatically creates private DNS zones when creating private endpoints.

### Outbound

Serverless egress controls (network policies and NCC private endpoints) are inherited from the [Hardened connectivity](<../hardened_connectivity/_index.md>) baseline. This architecture makes the external firewall, optional in Hardened, **required** for full classic compute egress inspection.

![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **External firewall (required)**

Route all egress traffic through a firewall for inspection, logging, and policy enforcement. Options include:

- Azure Firewall or third-party network virtual appliances (NVAs).

Tip

Use service endpoint policies for Azure Databricks artifact storage to bypass the firewall, reducing data transfer costs. Artifact storage alone can account for up to 11 GB downloaded per cluster node.

See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for the required Azure Databricks endpoints that firewall rules must allow.

Tip

For maximum lockdown, consider hosting a private package repository (such as JFrog Artifactory or Sonatype Nexus) for Python, R, and Maven packages. This eliminates the need for firewall rules allowing access to public package indexes like PyPI.

Warning

Azure Databricks control plane and SCC relay connections use TLS with certificate pinning. Do not enable TLS inspection (decrypt and re-encrypt) on traffic between your clusters and the Azure Databricks control plane. Doing so causes cluster failures. Configure firewall rules to allow these connections by destination FQDN or IP without TLS interception. See [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region) for required endpoints.

Important

Incorrectly configured firewall rules can break Azure Databricks capabilities. Test thoroughly in a non-production environment.

![Lock fill icon.](<../../_media/lockfillicon_54d079_ba6db2.svg>) **Data exfiltration protection**

Configure network policies and firewall controls to prevent unauthorized data exfiltration:

- Serverless egress control through [network policies](<../network_policies.md>).
- Classic compute egress through firewall/NVA.
- Private endpoint rules for approved data destinations.

See [Data exfiltration protection](<../data_exfiltration_protection.md>) for implementation guidance.

### Classic compute baseline

The classic compute baseline is inherited from [Managed security](<../managed_security.md>), and cloud service endpoints are inherited from [Hardened connectivity](<../hardened_connectivity/_index.md>). No additional classic compute components are required for this architecture.

The baseline includes VNet injection, Secure Cluster Connectivity (SCC), and classic Private Link. Cloud service endpoints include user-defined routes (UDRs), service endpoints, and private endpoints for customer-managed storage accounts.

### Egress approaches for data access

There are two approaches to handling outbound data access from compute resources:

- **NAT gateway with firewall**: Deploy a NAT gateway for outbound connectivity and route traffic through a firewall for inspection. This approach allows controlled access to external package repositories and APIs and maintains visibility into traffic patterns. Use this approach when you must access external resources but require inspection and logging.
- **No NAT gateway (fully private)**: Remove the NAT gateway entirely to eliminate all public communication from compute resources. All data access occurs through private endpoints and VPC endpoints only. This approach has the highest level of security by removing the possibility of data exfiltration through public egress paths. Use this approach when your organization prohibits any public internet communication from compute resources.
