---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/03_Secure_cluster_connectivity_SCC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Secure cluster connectivity (SCC)

[← Design virtual private network configuration](<02_Design_virtual_private_network_con.md>) · [Design IP access control strategy →](<04_Design_IP_access_control_strategy.md>) · section 3/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Secure cluster connectivity (SCC) has become the default recommendation and is the default deployment mode for workspaces. SCC reverses the call from control plane to compute plane:

Each cluster initiates a connection to the SCC relay in the control plane, establishing a secure communication tunnel. The control plane then sends cluster administration tasks back to the cluster through this tunnel. As a result, no open ports or public IP addresses are required on the classic compute plane nodes. All communication from the classic compute plane to the control plane is outbound.

**SCC architecture benefits**

- No public IP addresses required on compute nodes.
- No inbound ports required on compute security groups.
- Simplified network security posture.
- Reduced attack surface for compute resources.

**Best practices for SCC**

- Enable SCC for all new workspaces (default).
- Use SCC as the baseline security posture.
- SCC is compatible with Private Link and other advanced networking features.
