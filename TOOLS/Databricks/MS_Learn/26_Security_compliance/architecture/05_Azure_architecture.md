---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/architecture/05_Azure_architecture"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Data exfiltration protection architecture - Azure architecture

[← Monitoring and detection](<04_Monitoring_and_detection.md>) · [overview ↑](<_index.md>) · section 5/5 of [Data exfiltration protection architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - End-to-end AWS and Azure reference architectures that implement network-level data exfiltration protection for Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture](https://learn.microsoft.com/en-us/azure/databricks/security/network/data-exfiltration-protection/architecture); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The Azure architecture uses VNet injection, Private Link, and Azure Firewall to create a secure network perimeter around Azure Databricks workloads.

### Prerequisites

| Component | Details |
| --- | --- |
| Virtual network | Customer-managed VNet for Azure Databricks data plane deployment using [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>). |
| Subnets | Three subnets: host (public), container (private), and private endpoint subnet. |
| Firewall or NVA | Network virtual appliance (Azure Firewall or third-party) for egress inspection and policy enforcement. |
| Private DNS zones | DNS resolution for private endpoints within the virtual network. |
| Azure Key Vault | Stores customer-managed keys for DBFS, managed disks, and managed services encryption. |
| Firewall allow list | Required Azure Databricks endpoints. See [Configure domain name firewall rules](<../firewall_rules.md>). |

### Architecture components

The architecture has four main areas: network isolation, private connectivity, egress control, and serverless security.

![Shield icon.](<../../_media/shieldicon_c07121_a04be1.svg>) **Network isolation**

Deploy Azure Databricks with [Enable secure cluster connectivity](<../secure_cluster_connectivity/_index.md>) (SCC) enabled in a virtual network using [Deploy Azure Databricks in your Azure virtual network (VNet injection)](<../vnet_inject/_index.md>). You can deploy using a [hub-and-spoke topology](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke) with a centralized firewall, or an isolated (island) network topology without a hub. This configuration:

- Eliminates public IP addresses on cluster nodes.
- Requires dedicated subnet pairs per workspace (one private, one public).
- Routes control plane traffic through private endpoints.

Tip

Don't store application data in DBFS root storage. [Disable access to DBFS root and mounts in your existing Azure Databricks workspace](<../../06_Data_guides/disable_dbfs_root_mounts/_index.md>) and use [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>) instead.

![Link icon.](<../../_media/linkicon_8e1cf4_2f4db7.svg>) **Private connectivity**

Set up Private Link endpoints for customer-managed Azure storage accounts in a dedicated subnet:

- All data access occurs over the Azure network backbone.
- Private endpoints can be deployed in the Azure Databricks VNet or a peered VNet.
- As an alternative for customer-managed storage accounts, use [Configure Azure virtual network service endpoint policies for storage access from classic compute](<../service_endpoints.md>) (no additional cost).

Note

Private endpoints and service endpoint policies apply only to customer-managed Azure storage accounts. Azure Databricks-managed resources (artifact storage, log storage, and Event Hubs) cannot be placed behind private endpoints.

Configure [Configure inbound Private Link for workspaces](<../front_end_private_connect/_index.md>) for user access and browser authentication (SSO).

![Filter icon.](<../../_media/filtericon_1da994_2884a6.svg>) **Egress control**

Deploy Azure Firewall (or a third-party network virtual appliance) in a hub virtual network:

- **Application rules**: Define FQDNs accessible through the firewall (control plane, web app, and SCC relay if classic compute plane Private Link is not configured).
- **Network rules**: Define IP address, port, and protocol for endpoints that can't use FQDNs.
- **User-defined routes (UDRs)**: Route non-local traffic from Azure Databricks subnets through the firewall using a default route (`0.0.0.0/0`).

Note

When using service endpoint policies, no firewall network rules are needed for Azure Databricks service storage accounts (artifact, logging, system tables).

Service endpoints bypass the firewall for Azure Databricks system storage, reducing data transfer costs and avoiding throttling. Artifact storage alone can account for up to 11 GB downloaded per cluster node.

![Shield check icon.](<../../_media/shieldcheckicon_61d993_4f9d8d.svg>) **Serverless security**

Configure [What is serverless egress control?](<../network_policies.md>) to govern egress traffic. Use [Serverless compute plane networking](<../serverless_network_security.md>) to establish private connections between serverless compute and Azure storage accounts (ADLS Gen2).

**Optimization strategies**:

- Use service endpoints instead of Private Link where security requirements allow.
- Configure service endpoint policies to bypass firewall for Azure Databricks system storage (reduces data transfer costs and avoids throttling).
- Right-size Azure Firewall or NVA throughput based on actual requirements.
- Monitor data transfer costs through firewall appliances.

See [Understand Databricks networking costs](<../cost_management.md>) for detailed guidance.

## See also

| Resource | Description |
| --- | --- |
| [Network reference architectures](<../deployment_architecture.md>) | Network security architectures (managed, hardened, isolated). |
| [Security and compliance](<../security.md>) | Security and compliance controls beyond networking. |
