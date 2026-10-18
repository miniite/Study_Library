---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secure_cluster_connectivity/01_Secure_cluster_connectivity_overvi"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable secure cluster connectivity - Secure cluster connectivity overview

[← overview](<_index.md>) · [Enable secure cluster connectivity on a new workspace →](<02_Enable_secure_cluster_connectivity.md>) · section 1/4 of [Enable secure cluster connectivity](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about secure cluster connectivity, which provides customer VPCs with no open ports and Databricks Runtime cluster nodes with no public IP addresses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When secure cluster connectivity is enabled, customer virtual networks have no open ports and compute resources in the classic compute plane have no public IP addresses.

- Each cluster initiates a connection to the control plane secure cluster connectivity relay during cluster creation. The cluster establishes this connection using port 443 (HTTPS) and uses a different IP address than is used for the web application and REST API.
- When the control plane performs cluster administration tasks, these requests are sent to the cluster through this tunnel.

Note

All Azure Databricks network traffic between the classic compute plane VNet and the Azure Databricks control plane goes across the *Microsoft network backbone*, not the public internet. This is true even if secure cluster connectivity is disabled.

You can enable secure cluster connectivity on a new workspace or add it to an existing workspace that already uses [VNet injection](<../vnet_inject/_index.md>).
