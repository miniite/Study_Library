---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/iac/06_Phase_7_outcomes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 7: Plan Infrastructure as Code approach - Phase 7 outcomes

[← Infrastructure as Code recommendations](<05_Infrastructure_as_Code_recommendat.md>) · [overview ↑](<_index.md>) · section 6/6 of [Phase 7: Plan Infrastructure as Code approach](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Design Infrastructure as Code strategy using Terraform, Declarative Automation Bundles, and cloud-native tools to automate Azure Databricks deployments.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/iac); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After completing Phase 7, you should have:

- IaC tool strategy selected (Terraform for infrastructure, Declarative Automation Bundles for workloads).
- Cloud-native IaC tool usage defined (for example, CloudFormation, ARM/Bicep).
- Subscription and account setup approach planned.
- Administrative workspace design defined (one per region).
- Deployment patterns designed (for example, workspace patterns, environment promotion, reusable modules).
- Terraform module library planned (for example, workspace, Unity Catalog, network, cluster policy modules).
- CI/CD integration strategy defined for IaC deployments.
- Remote state management strategy designed (for example, S3, Azure Blob, GCS).
- Tagging and naming standards defined for IaC-managed resources.

**Next phase**: [Phase 8: Design compute configuration](<../compute/_index.md>)

**Implementation guidance**: For step-by-step instructions to implement your IaC strategy, see [Databricks Terraform provider](<../../23_Developers/terraform/_index.md>) and [What are Declarative Automation Bundles?](<../../23_Developers/bundles_ac2b9f.md>).
