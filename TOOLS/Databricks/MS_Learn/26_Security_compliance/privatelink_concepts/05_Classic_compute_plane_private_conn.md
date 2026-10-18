---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/privatelink_concepts/05_Classic_compute_plane_private_conn"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Private Link concepts - Classic compute plane private connectivity

[← Outbound connectivity (serverless)](<04_Outbound_connectivity_serverless.md>) · [Subnet allocation and sizing →](<06_Subnet_allocation_and_sizing.md>) · section 5/7 of [Private Link concepts](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/7)** - Concepts and architecture for private connectivity on Azure Databricks — AWS PrivateLink, Azure Private Link, and GCP Private Service Connect.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts](https://learn.microsoft.com/en-us/azure/databricks/security/network/concepts/privatelink-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Classic compute plane Private Link secures the connection from Azure Databricks clusters to the control plane. Clusters connect to the control plane for REST APIs and secure cluster connectivity relay.

Classic compute plane Private Link addresses:

- **Compliance requirements**: Helps meet strict regulatory and corporate compliance mandates that require all internal cloud traffic to remain on a private network.
- **Network perimeter hardening**: Implementing classic compute plane Private Link alongside private endpoints for Azure services lets you restrict network exposure. This reduces data exfiltration risks by ensuring that data-processing clusters have no path to unauthorized services or destinations on the public internet.

See [Configure back-end private connectivity](<../private_link_standard/_index.md>).

![Azure Private Link back-end.](<../../_media/pl_azure_be_decaad_cd07a9.png>)

Note

You can set up classic compute plane private connectivity independently. It doesn't require inbound or serverless connectivity.

## Virtual networks for private connectivity

Private connectivity uses two distinct virtual networks (VNets).

- **Transit VNet**: This VNet functions as a central hub for user connectivity and contains the inbound private endpoints required for client access to workspaces and for browser-based SSO authentication.
- **Workspace VNet**: This is a VNet you create specifically to host your Azure Databricks workspace and classic private endpoints.
