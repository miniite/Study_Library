---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/05_Infrastructure_as_Code_recommendat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Infrastructure as Code recommendations

[← Design deployment patterns](<04_Design_deployment_patterns.md>) · [Phase 7 outcomes →](<06_Phase_7_outcomes.md>) · section 5/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Recommended**

- Use an IaC tool to launch workspaces and infrastructure wherever possible.
- Use Terraform for infrastructure resources (for example, workspaces, networks, Unity Catalog, storage).
- Use Declarative Automation Bundles for data and AI workloads (for example, jobs, pipelines, notebooks, models).
- Use existing patterns available for each cloud (Terraform provider examples).
- Build one administrative workspace in each required region.
- Create reusable Terraform modules mapped to personas and use cases.
- Store IaC state in remote backends with state locking.
- Integrate IaC deployments with CI/CD pipelines.
- Document deployment patterns and module usage.
- Use consistent tagging across all resources.

**Avoid these patterns**

- Do not manually create workspaces in production (use IaC for repeatability).
- Do not store Terraform state locally (use remote backends).
- Do not deploy without plan review (enable plan approval in CI/CD).
- Do not mix IaC and manual configuration (choose one approach).
- Avoid creating snowflake workspaces with unique configurations.
