---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/03_Design_deployment_approach"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Design deployment approach

[← Cloud-native Infrastructure as Code tools](<02_Cloud_native_Infrastructure_as_Cod.md>) · [Design deployment patterns →](<04_Design_deployment_patterns.md>) · section 3/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Subscription and account setup

Before executing any automation or manually creating any workspace, the first step is to subscribe to Azure Databricks on your cloud provider.

**Azure subscription**

Azure Azure Databricks is a first-party Azure service. An Azure Azure Databricks workspace can be created if you have contributor access on the subscription or resource group. While a workspace can be created using standard resource deployment methods, to use Unity Catalog, an Azure Global Administrator must activate the account console for the first time.

### Bootstrap with administrative workspace

The first step before executing any automation or manually creating any workspace is to build one workspace in each required region, used solely for administrative purposes (no data platform user should have access to it).

**Main reasons for building an administrative workspace**

- **Unity Catalog APIs**: Unity Catalog APIs are primarily workspace APIs - to create catalogs, locations, and so on, a workspace is required.
- **Administrative tasks**: Used for running dashboards using system tables, running the Security Analysis Tool (SAT), and other administrative operations.
- **Automation hub**: Central location for running Terraform, Declarative Automation Bundles, and other automation tools.

- **Azure Private Link**: In Azure with Private Link, Azure Databricks recommends that you create a private web auth workspace for each region.

**Best practices for administrative workspaces**

- Create one administrative workspace per region.
- Restrict access to platform administrators only.
- Use this workspace for Unity Catalog management and system table queries.
- Deploy automation tools (for example, Declarative Automation Bundles, Terraform runners) in this workspace.
- Document the purpose and access restrictions.
