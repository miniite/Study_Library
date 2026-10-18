---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/06_Design_serverless_connectivity_NCC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Design serverless connectivity (NCC)

[← Design data exfiltration protection](<05_Design_data_exfiltration_protectio.md>) · [Azure network architecture →](<07_Azure_network_architecture.md>) · section 6/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Serverless compute resources run in the serverless compute plane, which is managed by Azure Databricks. Account admins can configure secure connectivity between the serverless compute plane and their resources using Network Connectivity Configurations (NCC).

**NCC capabilities**

- **Stable subnets**: For service endpoint-based firewall rules.
- **Private endpoints**: For private connectivity to resources that support private endpoints.

**NCC architecture**

Account admins create NCCs in the account console, and each NCC can be attached to one or more workspaces. When an NCC is attached to a workspace, serverless compute in that workspace uses the NCC's network configuration to establish secure outgoing connections to customer resources. The specific mechanism depends on the cloud provider, as described in the capabilities above.

Note

The NCC does not impact any inbound connectivity to serverless resources.

**Best practices for NCC**

- Create separate NCCs for different environments (for example, dev, staging, production).
- Create separate NCCs for different business units when isolation is required.
- Use NCCs to control serverless egress to customer resources.
- Allow-list NCC IP ranges on storage firewalls and databases.
