---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/08_Phase_8_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Phase 8 outcomes

[← Workspace compute recommendations](<07_Workspace_compute_recommendations.md>) · [overview ↑](<_index.md>) · section 8/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 8, you should have:

- Compute strategy defined (serverless vs classic compute for different workloads).
- Cluster sizing strategy designed for classic compute workloads.
- SQL warehouse sizing strategy designed for BI and analytics workloads.
- Cluster policy strategy designed with policies for different teams or use cases.
- Usage policy strategy designed for serverless cost attribution.
- Usage monitoring approach defined with dashboards and alerts.
- Access control strategy designed for workspace objects.
- Workspace settings reviewed and documented for production deployment.
- Cost optimization strategy defined (for example, spot instances, autoscaling, right-sizing).

**Next phase**: [Phase 9: Design observability strategy](<../observability/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your compute configuration, see [Compute](<../../18_Compute/compute.md>).
