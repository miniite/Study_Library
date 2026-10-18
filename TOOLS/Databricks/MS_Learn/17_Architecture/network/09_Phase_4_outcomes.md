---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/09_Phase_4_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Phase 4 outcomes

[← Network security controls by risk](<08_Network_security_controls_by_risk.md>) · [overview ↑](<_index.md>) · section 9/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 4, you should have:

- Network architecture designed for workspaces (customer-managed VNET).
- Secure cluster connectivity (SCC) strategy defined.
- IP access control strategy designed.
- Data exfiltration protection evaluated (for sensitive workloads).
- Private Link strategy defined (if required for compliance).
- Serverless connectivity (NCC) designed for serverless workloads.
- Cloud-specific network architecture designed (AWS/Azure/GCP).
- Hub-and-spoke network architecture evaluated.
- Network security controls aligned with risk levels.
- Subnet sizing calculated based on expected cluster sizes.

**Next phase**: [Phase 5: Design storage architecture](<../storage/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your network design, see [Networking](<../../26_Security_compliance/network.md>).
