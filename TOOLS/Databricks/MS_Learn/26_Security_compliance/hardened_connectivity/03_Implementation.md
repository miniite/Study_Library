---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hardened_connectivity/03_Implementation"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hardened connectivity - Implementation

[← Required components](<02_Required_components.md>) · [overview ↑](<_index.md>) · section 3/3 of [Hardened connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Hardens ingress and egress on top of Managed security with context-based ingress policies, VPC endpoints, serverless egress controls, and an optional external firewall.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Start from a deployed [Managed security](<../managed_security.md>) baseline. The following phases add the ingress and egress controls that define this architecture.

### Phase 1: Inbound access control

### Configure context-based ingress policies

Configure account-level context-based ingress (CBI) policies to restrict workspace access by network source, identity, authentication mechanism, and access scope. See [Context-based ingress control](<../context_based_ingress/_index.md>) and [Manage account context-based ingress policies](<../manage_ingress_account.md>).

### Configure workspace-level IP access lists (optional)

Optionally, configure workspace-level IP access lists alongside CBI for backwards compatibility or per-workspace overrides. When both are configured, a request must be allowed by both. See [Configure IP access lists for workspaces](<../ip_access_list_workspace.md>).

### Configure account-level IP access lists

Configure account-level IP access lists to control access to the account console. See [Configure IP access lists for the account console](<../ip_access_list_account.md>).

### Configure recipient-level IP access lists

If you use OpenSharing Databricks-to-Open sharing, configure recipient-level IP access lists on each share recipient. See [Restrict OpenSharing recipient access using IP access lists (Databricks-to-Open sharing)](<../../10_Data_sharing/access_list.md>).

### Document configured IP ranges

Maintain documentation for all configured IP ranges, including justification, linked tickets, and planned review dates.

### Verify access behavior

Verify access behavior by testing sign-in from approved IP ranges and confirming that connections from non-approved IP ranges are blocked.

### Phase 2: Cloud service endpoints

### Configure user-defined routes

Configure user-defined routes (UDRs) using Azure service tags so traffic to Azure services follows your desired private or controlled egress paths. See [User-defined route settings for Azure Databricks](<../udr.md>).

### Configure service or private endpoints for storage

Configure service endpoints or private endpoints for customer-managed Azure storage accounts as required.

### Phase 3: Serverless egress controls

### Configure serverless network policies

Configure serverless network policies to restrict serverless compute outbound traffic to approved destinations using IP ranges or FQDNs. See [What is serverless egress control?](<../network_policies.md>).

### Configure NCC private endpoints

Configure NCC private endpoints for private connectivity from serverless compute to your Azure resources. See [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>).

### Test serverless egress

Test that serverless workloads can reach approved destinations and are blocked from unapproved ones.

### Phase 4 (optional): External firewall for classic compute

### Deploy an external firewall

Deploy Azure Firewall or a third-party network virtual appliance (NVA) in a hub VNet and peer it with the workspace VNet.

### Route egress through the firewall with UDRs

Configure UDRs in the workspace subnets with a default route to the firewall.

### Configure firewall rules without TLS interception

Configure firewall rules to allow required Azure Databricks endpoints without TLS interception on control plane and SCC relay traffic.

The [Azure Databricks Terraform SRA](https://github.com/databricks/terraform-databricks-sra/tree/main/azure) provides Infrastructure-as-Code templates that automate this deployment.

## Validation

After you deploy the architecture, run the following checks to confirm classic compute plane traffic stays private and that your IP access list restricts workspace access as configured.

| Check | Expected result |
| --- | --- |
| Workspace accessible from allowed IPs | check marked yes |
| Workspace blocked from unauthorized IPs | check marked yes |
| Clusters launch with SCC | check marked yes (no public IPs) |
| Data access through private connections | check marked yes |
| Package installation from private artifact repos | check marked yes |

## Troubleshooting

If a validation check fails or a workload behaves unexpectedly, use the following table to diagnose common issues.

| Issue | Cause | Resolution |
| --- | --- | --- |
| Can't access workspace | IP not in access list | Add IP to workspace list |
| Cluster fails to start | Routing or endpoint misconfiguration | Check route tables and private endpoint connectivity |
| S3/ADLS access fails | VPC endpoint or routing issue | Check endpoint configuration and security groups |
| Package installation fails | Private artifact repository unreachable | Check VNet endpoint configuration and DNS resolution for your artifact repository |
| Intermittent access issues | Dynamic IP addresses | Use VPN with static egress IP or widen IP ranges |

## Ongoing maintenance

- **IP access list management**: Review monthly, add new locations, remove obsolete ranges.
- **Endpoint monitoring**: Track private endpoint health and data transfer costs.
- **Artifact repository management**: Maintain private package mirrors and monitor availability.
- **User support**: Maintain process for IP access issues.

## Previous and next steps

| Architecture | When to choose |
| --- | --- |
| [Managed security](<../managed_security.md>) | **Previous step.** If IP-based access controls, VPC endpoints, and serverless egress controls are more than your workloads require. The baseline includes customer-managed VNet and SCC, with optional classic Private Link. |
| [Isolated environment](<../isolated_environment/_index.md>) | **Next step.** If IP-based access control proves insufficient, regulations require private workspace access, or compliance requires data exfiltration prevention. |
