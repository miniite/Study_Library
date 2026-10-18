---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/workspace_strategy/02_Choose_workspace_deployment_model"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 2: Design workspace strategy - Choose workspace deployment model

[← Understand workspaces](<01_Understand_workspaces.md>) · [Design workspace split strategy →](<03_Design_workspace_split_strategy.md>) · section 2/6 of [Phase 2: Design workspace strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Design your Azure Databricks workspace architecture aligned with organizational structure, security requirements, and operational needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two types of Azure Databricks workspaces available:

### Serverless workspaces

A workspace deployment in your Azure Databricks account that comes pre-configured with serverless compute and default storage to provide a completely serverless experience.

**Serverless workspace characteristics**

- **Default storage**: Cloud storage on Azure Databricks's cloud account, in the same region as the workspace.
  - You can still connect to your cloud storage from serverless workspaces.
- **Serverless compute**: Pre-configured and immediately available.
- **Fast startup**: No infrastructure provisioning required.
- **Automatic scaling**: Scales with workload demand.

### Classic workspaces

A workspace deployment in your Azure Databricks account that provisions storage and compute resources in your existing cloud account. Serverless compute and services are still available in classic workspaces.

**Classic workspace characteristics**

- **Customer-managed storage**: Storage in your cloud account.
- **Customer-managed compute**: Compute infrastructure in your cloud account.
- **Network control**: Full control over VPC/VNet configuration.
- **Flexibility**: Serverless compute can still be used alongside classic compute.

### Workspace deployment model recommendations

Use these recommendations to decide whether to deploy a serverless or classic workspace for your scenario:

- Confirm that the region you plan to use supports serverless workspaces and serverless compute if you intend to use serverless.
- Review the serverless workspace limitations to verify that they meet your requirements.
- Evaluate your primary use cases (for example autoscaling versus fine-grained cluster control) and choose serverless or classic workspaces accordingly.
- **Recommendation**: Start with serverless workspaces for operational efficiency.
- **Use classic workspaces when**: You require custom network configurations, on-premises connectivity, or specific compliance requirements.
