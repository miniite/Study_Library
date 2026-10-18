---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration

**Learn page, split into 8 sections** · `best-practice` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute)

<!-- explainer:start -->
> **From Microsoft Learn** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this phase, you design compute resources and workspace settings to optimize performance, cost, and security.

Azure Databricks recommends using serverless compute as the primary option. Serverless requires no configuration, is always available, and scales automatically with workloads in seconds. Only configure classic compute manually if serverless does not support your use case.

## Sections (read in order)

1. [Design cluster sizing strategy](<01_Design_cluster_sizing_strategy.md>)
2. [Design SQL warehouse sizing strategy](<02_Design_SQL_warehouse_sizing_strate.md>)
3. [Design cluster policy strategy](<03_Design_cluster_policy_strategy.md>)
4. [Design usage policy strategy](<04_Design_usage_policy_strategy.md>)
5. [Design access control strategy](<05_Design_access_control_strategy.md>)
6. [Review workspace settings](<06_Review_workspace_settings.md>)
7. [Workspace compute recommendations](<07_Workspace_compute_recommendations.md>)
8. [Phase 8 outcomes](<08_Phase_8_outcomes.md>)
