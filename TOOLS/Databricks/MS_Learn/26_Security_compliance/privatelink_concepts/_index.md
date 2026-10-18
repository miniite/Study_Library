---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts

**Learn page, split into 7 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts)

<!-- explainer:start -->
> **From Microsoft Learn** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Private Link creates a private, secure connection between your Azure Databricks resources and your Azure services and serverless resources, ensuring your network traffic isn't exposed to the public internet.

Azure Databricks supports three types of Private Link connectivity:

- **Inbound (front-end)**: Secures connections from users to workspaces and account-level resources (for example, the account console and account-level Genie One)
- **Outbound (serverless)**: Secures connections from Azure Databricks serverless compute to your Azure resources
- **Classic (back-end)**: Secures connections from classic compute to the control plane

## Sections (read in order)

1. [Private connectivity overview](<01_Private_connectivity_overview.md>)
2. [Choose the right Private Link implementation](<02_Choose_the_right_Private_Link_impl.md>)
3. [Inbound connectivity (front-end)](<03_Inbound_connectivity_front_end.md>)
4. [Outbound connectivity (serverless)](<04_Outbound_connectivity_serverless.md>)
5. [Classic compute plane private connectivity](<05_Classic_compute_plane_private_conn.md>)
6. [Subnet allocation and sizing](<06_Subnet_allocation_and_sizing.md>)
7. [Azure Databricks private endpoints](<07_Azure_Databricks_private_endpoints.md>)
