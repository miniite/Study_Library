---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/workspace_strategy/03_Design_workspace_split_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 2: Design workspace strategy - Design workspace split strategy

[← Choose workspace deployment model](<02_Choose_workspace_deployment_model.md>) · [Understand workspace security modes →](<04_Understand_workspace_security_mode.md>) · section 3/6 of [Phase 2: Design workspace strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Design your Azure Databricks workspace architecture aligned with organizational structure, security requirements, and operational needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are several reasons to split a Databricks setup into different workspaces. Consider these patterns when designing your workspace architecture.

### Reasons to split workspaces

**Isolate workspaces based on data protection requirements**

For strongly regulated industries with strict data separation enforcement, isolate workspaces to simplify implementing controls for sensitive data without interfering with lower-risk workstreams.

**Isolate different business units**

Ensure that no workspace assets in Azure Databricks are shared between business units when organizational boundaries require complete isolation.

**Isolate teams with different platform needs**

If different teams require access to different sets of platform features (for example, full access to all features for a central administration team, but not for other teams or platform testing), then these teams should be separated by workspaces.

**Isolate software development lifecycle (SDLC) environments**

Separate Dev, Staging, and Prod environments if you have strict isolation requirements. For example:

- Some organizations deploy Dev/Staging/Prod environments in different virtual networks, so separate workspaces are required for each environment.
- To test new workspace settings before applying them to Prod (like enabling or restricting features), Prod must be a different workspace than Dev or Staging.
- Many enterprises also isolate these environments from a storage and compute perspective by using different storage containers, virtual networks, and Azure Databricks workspaces.

**Operate in several cloud regions**

When an organization serves users or collects data in multiple countries or geographies, regulations or internal policies might require that specific data remain in-region, which drives the need for separate workspaces deployed in each cloud region that process or store that data. Splitting workspaces per region allows teams to align Azure Databricks deployments with local storage accounts and virtual networks, while still following common enterprise standards for governance and security.

Regional workspaces also help reduce latency for interactive analytics and data applications by placing compute closer to local users and data sources, which improves user experience and query performance.

**Split to overcome resource limits**

Cloud accounts (or subscriptions) have resource limits. Deploying workspaces into different accounts is a way of ensuring sufficient resources are available for each workspace. There are also limits in each Azure Databricks workspace, such as the number of tasks that can run simultaneously or the maximum number of Azure Databricks Apps. Splitting workspaces ensures that workloads in each workspace have access to more resources.

### Cloud provider resource limits

**Azure workspace limits**

To overcome subscription-level limits (for example, maximum storage accounts or maximum request rates per second), workspaces with high resource demands should be deployed in separate Azure subscriptions.

**Important limits**

- Azure subscriptions and service limits.
- Azure Azure Databricks workspace limits.

### Considerations for split workspaces

**Collaboration limitations**

There is no notebook sharing (collaboration) across workspaces. Use Unity Catalog across workspaces to promote data sharing where possible. Code can be shared using GitHub across workspaces.

**Administrative overhead**

Administrative overhead for large numbers of workspaces can become substantial. Often, having 100+ workspaces can inadvertently lead to orphaned or unmanaged workspaces, which can pose a cost and/or exfiltration risk.

**Automation requirement**

For multiple workspaces, both setup and maintenance must be fully automated (using tools such as Terraform, cloud-specific tools, or the REST API). This is especially important for mobility purposes and disaster recovery (DR) scenarios, where rapid workspace provisioning, failover, and configuration replication across regions or clouds are critical operational requirements.

**Network infrastructure costs**

If every workspace needs to be secured at the network layer (like for data exfiltration protection), the necessary network infrastructure can get very expensive if you have hundreds of workspaces.

**Feature limitations**

Some features have limited cross-workspace support, such as serverless compute with serverless egress controls, which access Unity Catalog managed services. Certain features, such as AI features, [Azure Private Link](<../../26_Security_compliance/privatelink_concepts/_index.md>), and encryption keys, are defined at a workspace level. If the enterprise requires different security setups for other teams, the approval of these features defines the workspace split.

**SDLC and business unit matrix**

If you want to separate workspaces for Dev/Staging/Prod, and you also want to segregate business units by workspace, consider the workspace limits of the different cloud providers. The matrix can quickly lead to a large number of workspaces.
