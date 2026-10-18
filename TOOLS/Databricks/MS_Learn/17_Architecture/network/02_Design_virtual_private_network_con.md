---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/network/02_Design_virtual_private_network_con"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 4: Design network architecture - Design virtual private network configuration

[← Understand Azure Databricks networking](<01_Understand_Azure_Databricks_networ.md>) · [Secure cluster connectivity (SCC) →](<03_Secure_cluster_connectivity_SCC.md>) · section 2/9 of [Phase 4: Design network architecture](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/9)** - Design network architecture for Azure Databricks workspaces including VPC/VNet configuration, connectivity patterns, and security controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/network); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks provides flexible networking options to align with your organization's security and compliance posture across both classic and serverless compute architectures.

### Customer-managed virtual network for classic workspaces

Azure Databricks classic workspaces are deployed within a virtual network (VNET) in your cloud environment. For maximum control, Azure Databricks recommends using customer-managed virtual networks for your classic workspaces. This model provides the greatest control over network topology, subnet ranges, and security groups, which is essential for meeting strict security and compliance requirements.

### Serverless compute (Azure Databricks-managed connectivity)

For serverless compute resources (such as serverless SQL warehouses), Azure Databricks manages the compute plane networking, offering operational simplicity and reduced administrative overhead. However, this model still provides robust control over data plane security and access:

- **Secure ingress/egress**: Features such as secure cluster connectivity and Private Link ensure private communication between your workspace, compute, and data sources, regardless of the compute model.
- **Serverless private connectivity**: Network Connectivity Configurations (NCC) enable you to define egress rules for Azure Databricks-managed serverless compute, offering granular control over where your compute plane traffic is directed.

This layered approach enables you to select the optimal balance of operational simplicity and granular network control for various workloads within your lakehouse architecture.
