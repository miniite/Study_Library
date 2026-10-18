---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/cost_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Understand Databricks networking costs

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management)

<!-- explainer:start -->
> **From Microsoft Learn** - Understand data transfer and connectivity costs
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management](https://learn.microsoft.com/en-us/azure/databricks/security/network/serverless-network-security/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Data transfer and connectivity refer to moving data into and out of Databricks environments. Networking charges for serverless products only apply to customers using Azure Databricks serverless compute. Customers using classic compute manage and pay related networking costs directly to Azure. Networking charges for performance-intensive products apply to all customers, regardless of compute type. Serverless charges apply when serverless compute communicates with your resources and are billed directly by Azure.

Important

Starting April 7, 2026, configuring service endpoints requires Azure Network Security Perimeter. See [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>).

Note

When you add Azure storage accounts to a Network Security Perimeter (NSP) and configure an inbound rule that allows the `AzureDatabricksServerless` service tag, Azure Databricks sends traffic over service endpoints. This doesn't incur charges. For the complete list of supported Azure services, see [Configure a firewall for serverless compute access](<serverless_firewall_config/_index.md>). For cross-region storage access, data transfer charges still apply.

## Identify billable connections

Connection 3 in the diagram below shows Databricks serverless workloads, which run in the Databricks-managed cloud account and access your data or services. You are charged for the associated data transfer and connectivity costs.

Connection 1 in the diagram shows inbound client connections (users and applications). For performance-intensive products (Lakebase, OpenSharing SecureConnect, Zerobus, and Files API), Databricks charges for cross-region and public-internet egress back to the client. Client ingress and same-region egress are not charged. All other client access to Databricks, such as UI and API requests, is not charged. This charge is separate from any serverless networking charges and applies regardless of whether you use serverless or classic compute.

![Network connectivity overview diagram](<../_media/networking_serverless_costs_d18904_31d13c.png>)

To understand your usage, see [Billable usage system table reference](<../25_Administration/billing/_index.md>).

## Types of connectivity charges

Databricks charges for the following types of connectivity:

| Connection type | Description | Billed | Timeline |
| --- | --- | --- | --- |
| **Private Connectivity (/GB)** | See [Azure Private Link pricing](https://azure.microsoft.com/pricing/details/private-link/). | Waived until further notice | N/A |
| **Private Connectivity (/hour)** | See [Azure Private Link pricing](https://azure.microsoft.com/pricing/details/private-link/). | Yes | Billing |
| **Public Connectivity (/GB)** | See [Azure NAT Gateway pricing](https://azure.microsoft.com/pricing/details/azure-nat-gateway/). | Yes | Billing |
| **Data Transfer (/GB)** | See [Bandwith pricing](https://azure.microsoft.com/pricing/details/bandwidth/). | Yes | Billing |

For detailed pricing information, see [Data transfer and connectivity](https://www.databricks.com/product/pricing/data-transfer-connectivity).

## Cost management best practices

For practical guidance on optimizing Databricks costs while maintaining performance, see [Best practices for cost optimization](<../17_Architecture/best_practices_79a101/_index.md>).
