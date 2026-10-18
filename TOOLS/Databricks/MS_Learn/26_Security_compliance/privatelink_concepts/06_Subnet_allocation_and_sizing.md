---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/06_Subnet_allocation_and_sizing"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Subnet allocation and sizing

[← Classic compute plane private connectivity](<05_Classic_compute_plane_private_conn.md>) · [Azure Databricks private endpoints →](<07_Azure_Databricks_private_endpoints.md>) · section 6/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Plan your subnets in each VNet to support private connectivity and deployments.

- **Transit VNet subnets**:

  - **Private endpoint subnet**: Allocates IP addresses for all inbound private endpoints.
  - **Browser authentication workspace subnets**: Two dedicated subnets, a host or public subnet and a container or private subnet, are recommended for deploying the browser authentication workspace.
- **Workspace VNet subnets**:

  - **Workspace subnets**: Two subnets, a host or public subnet and a container or private subnet, are required for the Azure Databricks workspace deployment itself. For sizing information related to workspace subnets, see [Address space guidance](<../vnet_inject/02_VNet_configuration.md#address-space-guidance>).
  - **Classic private endpoint subnet**: An additional subnet is required to host the private endpoint for classic compute plane private connectivity.

Sizing depends on your individual implementation needs, but you can use the following as a guide:

| VNet | Subnet purpose | Recommended CIDR Range |
| --- | --- | --- |
| **Transit** | Private endpoints subnet | `/26 to /25` |
| **Transit** | Browser authentication workspace | `/28` or `/27` |
| **Workspace** | Classic private endpoint subnet | `/27` |
