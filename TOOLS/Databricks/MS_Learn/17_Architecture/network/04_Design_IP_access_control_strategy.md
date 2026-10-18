---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/04_Design_IP_access_control_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Design IP access control strategy

[← Secure cluster connectivity (SCC)](<03_Secure_cluster_connectivity_SCC.md>) · [Design data exfiltration protection →](<05_Design_data_exfiltration_protectio.md>) · section 4/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Configure IP access lists to restrict the IP addresses that can connect to Azure Databricks by checking if the user or API client is coming from a known "good" IP address range, such as a VPN or office network. Established user sessions do not work if the user switches to a "bad" IP address, such as when disconnecting from the VPN.

**IP access list levels**

- **Workspace-level IP access lists**: Applied to individual workspaces.
- **Account-level IP access lists**: Applied to all workspaces in the account and account console access.

**IP access list patterns**

- **Corporate VPN**: Allow access only from corporate VPN IP ranges.
- **Office networks**: Allow access from specific office locations.
- **Cloud provider networks**: Allow access from specific cloud regions or VPCs.
- **Hybrid approach**: Combine multiple IP ranges for different user types.

**Best practices for IP access lists**

- Start with account-level IP access lists for consistent enforcement.
- Use workspace-level lists for workspace-specific requirements.
- Document IP ranges and their purposes.
- Plan for remote work scenarios (VPN requirements).
- Test IP access lists before full enforcement.
