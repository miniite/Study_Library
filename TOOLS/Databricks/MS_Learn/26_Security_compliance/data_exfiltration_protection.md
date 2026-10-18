---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/data_exfiltration_protection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/)

<!-- explainer:start -->
> **From Microsoft Learn** - Prevent unauthorized data transfer with network-level controls, private connectivity, and egress inspection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data exfiltration protection is a defense-in-depth approach that combines network controls with data governance controls. It applies across all three [network security architectures](<deployment_architecture.md>). This page describes how to combine network-level controls and Unity Catalog controls to prevent unauthorized data transfer in Azure Databricks deployments.

For end-to-end reference architectures that implement these controls, see [Data exfiltration protection architecture](<architecture/_index.md>).

## What is data exfiltration protection?

Data exfiltration is the unauthorized transfer of sensitive data out of your Azure Databricks environment. With data exfiltration protection you can avoid exploitation of open network paths, misconfigured storage, overly permissive egress rules, or compromised credentials. You can also prevent users with legitimate access from downloading query results or writing to an unapproved external destination.

Network controls close off the unauthorized network paths; Unity Catalog controls govern what authorized users and compute can do with the data they're permitted to reach. You need both.

**Network controls**:

- **Network isolation**: Deploy workloads in private networks with no public internet access.
- **Private connectivity**: Use Private Link to access cloud services without internet exposure.
- **Egress control**: Control outbound access using firewall or proxy-based controls.
- **Storage access policies**: Restrict which storage accounts and services workloads can reach.

**Unity Catalog controls**:

- **Standard access control**: `GRANT` and `REVOKE` permissions on catalogs, schemas, tables, and volumes.
- **Attribute-based access control (ABAC)**: Govern data access based on attributes (tags) attached to data objects, not just object identity.
- **Row filters and column masks**: Apply row-level and column-level security to restrict what users see within a table.
- **Workspace catalog bindings**: Isolate which workspaces can access which data.
- **Audit logging**: Capture all data access for monitoring and compliance.

## How it relates to each network architecture

The depth of network controls scales with the architecture you choose. Unity Catalog controls apply identically across all three architectures and govern what authorized users and compute can do with data and do not change based on your network posture.

| Architecture | Network controls |
| --- | --- |
| [Managed security](<managed_security.md>) | Customer-managed VNet, SCC, backend classic compute plane Private Link |
| [Hardened connectivity](<hardened_connectivity/_index.md>) | Adds context-based ingress, VPC endpoints, serverless egress controls, and optional firewall |
| [Isolated environment](<isolated_environment/_index.md>) | Adds inbound Private Link and required firewall for full private connectivity |

Network controls alone don't prevent authorized users from misusing access. Combine them with Unity Catalog controls for complete data exfiltration protection.

## When to implement

Implement data exfiltration protection when:

- Handling highly sensitive or regulated data (financial, healthcare, government).
- Compliance frameworks mandate egress controls (for example, SOC 2, HIPAA, PCI DSS, and FedRAMP).
- Your organization requires complete visibility into data movement.
- Industry regulations prohibit data transfer to specific regions or services.

Important

Data exfiltration protection requires multiple security layers working together: both network controls and data governance controls. No single layer is sufficient on its own.

## Security layers

Data exfiltration protection combines multiple security mechanisms. The following table summarizes each layer and its Azure implementation:

| Security layer | Purpose | Implementation | Priority |
| --- | --- | --- | --- |
| Network control | Bring your own network | VNet injection | High |
| Network isolation | Eliminate public access | Secure Cluster Connectivity (SCC) | High |
| Private connectivity | Cloud service access (private) | Private Link, private endpoints | High |
| Egress inspection | Monitor outbound traffic | Azure Firewall or third-party network virtual appliance (NVA) | High |
| Data governance | Access control and audit | Unity Catalog | High |
| Secure connectivity | Cloud service access (free) | Service endpoints with service endpoint policies | Medium |
| Serverless controls | Govern serverless egress | Network policies, serverless egress gateway (SEG), NCC | Medium |

For the full reference architectures that implement these layers on AWS and Azure, see [Data exfiltration protection architecture](<architecture/_index.md>).

## Cost considerations

Data exfiltration protection has higher networking costs than standard deployments due to the additional infrastructure required for private connectivity and traffic inspection.

| Cost factor | Description |
| --- | --- |
| Private Link | Per-hour charges per private endpoint, plus per-GB inbound and outbound data processing. |
| Service endpoints | No additional cost for the endpoint, but requires configuration. Lower-cost alternative to private endpoints where security allows. |
| Service endpoint policies | No additional cost. Use to bypass the firewall for Azure Databricks system storage (artifact, logging, system tables) to reduce data transfer costs and avoid throttling. |
| Azure Firewall or NVA | Azure Firewall: per-hour deployment plus per-GB processing. Third-party NVA: licensing plus VM compute. |
| Data transfer | Additional charges for traffic routed through the firewall, including artifact storage (up to 11 GB per cluster node). |
