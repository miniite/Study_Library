---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/03_Design_cluster_policy_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Design cluster policy strategy

[← Design SQL warehouse sizing strategy](<02_Design_SQL_warehouse_sizing_strate.md>) · [Design usage policy strategy →](<04_Design_usage_policy_strategy.md>) · section 3/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

With cluster policies, Azure Databricks admins can control many aspects of the clusters that are spun up. Cluster policies are recommended for all organizations. Common patterns include:

**Cluster policy use cases**

- **Limit users to prescribed settings**: Including available instance types, Azure Databricks versions, and instance sizes.
- **Simplify user interface**: By fixing and hiding some values.
- **Control costs**: By limiting the maximum cost per cluster.
- **Enforce compliance**: By requiring external metastores or specific cluster tags to comply with corporate policies.

**Cluster policy patterns**

- **Development policy**: Small, cost-effective clusters for development and testing.
- **Production policy**: Larger, more powerful clusters with specific instance types and tags.
- **ML policy**: GPU-enabled clusters with ML runtimes.
- **Spot/preemptible policy**: Use spot instances for fault-tolerant workloads.

**Best practices for cluster policies**

- Create separate policies for different teams or use cases.
- Use cluster policies to enforce cost controls and resource limits.
- Require tags on all clusters for cost attribution.
- Simplify the UI by hiding unnecessary configuration options.
- Document cluster policy purposes and restrictions.

For detailed cluster policy configuration, see [Create and manage compute policies](<../../25_Administration/policies/_index.md>).
