---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/secure_cluster_connectivity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable secure cluster connectivity

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about secure cluster connectivity, which provides customer VPCs with no open ports and Databricks Runtime cluster nodes with no public IP addresses.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity](https://learn.microsoft.com/en-us/azure/databricks/security/network/classic/secure-cluster-connectivity); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to use secure cluster connectivity for Azure Databricks workspaces. Secure cluster connectivity is also known as no public IP (NPIP). Serverless compute resources do not use secure cluster connectivity but also do not have public IP addresses.

Important

In a future release, Azure Databricks plans to require secure cluster connectivity for all classic workspaces. Workspaces created with `enableNoPublicIp` set to `false` will no longer be supported, and the parameter will become mandatory. For details, see [Secure cluster connectivity will soon become mandatory for classic workspaces](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#azure-scc-mandatory).

## Sections (read in order)

1. [Secure cluster connectivity overview](<01_Secure_cluster_connectivity_overvi.md>)
2. [Enable secure cluster connectivity on a new workspace](<02_Enable_secure_cluster_connectivity.md>)
3. [Add secure cluster connectivity to an existing workspace](<03_Add_secure_cluster_connectivity_to.md>)
4. [Egress from workspace subnets](<04_Egress_from_workspace_subnets.md>)
