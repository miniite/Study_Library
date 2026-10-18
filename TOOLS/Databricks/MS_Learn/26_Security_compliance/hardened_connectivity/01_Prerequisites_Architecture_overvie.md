---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/hardened_connectivity/01_Prerequisites_Architecture_overvie"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Hardened connectivity - Prerequisites + Architecture overview

[← overview](<_index.md>) · [Required components →](<02_Required_components.md>) · section 1/3 of [Hardened connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Hardens ingress and egress on top of Managed security with context-based ingress policies, VPC endpoints, serverless egress controls, and an optional external firewall.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/deployment-architecture/hardened-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Prerequisites

- Azure Azure Databricks Premium tier with a VNet-injected workspace.

- List of IP ranges for workspace access control.

The Hardened connectivity architecture secures network traffic and simplifies user access:

| Traffic type | Path |
| --- | --- |
| User access | Users → Internet → CBI policy → Workspace |
| Classic compute → control | Compute → Classic Private Link → Azure Databricks control plane |
| Classic compute → cloud | Compute → Service endpoints or UDRs → Azure services |
| Serverless → your resources | Serverless compute → NCC private endpoints → Your Azure resources |
| Classic compute → egress | Compute → External firewall (optional) → Inspected internet |

Note

Workspace access is not private in this architecture. Users connect over the public internet, restricted by CBI policies. If your organization requires private workspace access, use the [Isolated environment](<../isolated_environment/_index.md>) architecture instead.
