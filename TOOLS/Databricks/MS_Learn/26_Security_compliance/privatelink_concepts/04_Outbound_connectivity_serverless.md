---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/04_Outbound_connectivity_serverless"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Outbound connectivity (serverless)

[← Inbound connectivity (front-end)](<03_Inbound_connectivity_front_end.md>) · [Classic compute plane private connectivity →](<05_Classic_compute_plane_private_conn.md>) · section 4/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Outbound Private Link enables private connectivity from Azure Databricks serverless compute resources to your Azure resources. Unlike inbound and classic compute plane Private Link, which secure connections to Azure Databricks, outbound Private Link secures connections from serverless compute to your customer resources.

Serverless Private Link uses network connectivity configurations (NCCs), which are account-level regional constructs that manage private endpoint creation at scale. NCCs can be attached to multiple workspaces in the same region.

**Private connectivity to Azure resources**

### Private connectivity to Azure resources

Enables serverless compute to access Azure resources such as Azure Storage and Azure SQL through private endpoints without traversing the public internet. Your data traffic remains entirely within the Azure network.

See [Configure private connectivity to Azure resources](<../serverless_private_link/_index.md>).

**Private connectivity to VNet resources**

### Private connectivity to VNet resources

Enables serverless compute to access resources in your VNet, such as databases and internal services, through private endpoints via an Azure load balancer.

![Private connectivity to resources in your VPC.](<../../_media/pl_azure_cfdc63_a043a2.png>)

See [Configure private connectivity to resources in your VNet](<../pl_to_internal_network.md>).

**Key concepts for outbound connectivity**

### Key concepts for outbound connectivity

- **Network connectivity configuration (NCC)**: An account-level regional construct that manages private endpoints and controls how serverless compute accesses customer resources.
- **Private endpoint rules**: Define the specific resources that serverless compute can access privately.
- **Workspace attachment model**: NCCs can be attached to up to 50 workspaces in the same region.
- **Limits and quotas**:
  - Up to 10 NCCs per region per account
  - 100 private endpoints per region (distributed across NCCs)
  - Up to 50 workspaces per NCC
