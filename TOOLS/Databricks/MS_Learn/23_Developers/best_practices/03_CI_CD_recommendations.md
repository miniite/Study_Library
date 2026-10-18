---
id: "TOOLS/Databricks/MS_Learn/23_Developers/best_practices/03_CI_CD_recommendations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Developer best practices on Databricks - CI/CD recommendations

[← Workspace configuration](<02_Workspace_configuration.md>) · [Bundle management →](<04_Bundle_management.md>) · section 3/6 of [Developer best practices on Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn about development and CI/CD best practices and workflows recommended by Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices](https://learn.microsoft.com/en-us/azure/databricks/developers/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Declarative Automation Bundles for CI/CD

Declarative Automation Bundles (formerly known as Databricks Asset Bundles) offer a powerful, unified approach to managing code, workflows, and infrastructure within the Databricks ecosystem and are recommended for your CI/CD pipelines.

For additional details about using bundles for CI/CD workflows, see [CI/CD workflows on Databricks](<../flows/_index.md>).

For more information about Declarative Automation Bundles, see [What are Declarative Automation Bundles?](<../bundles_ac2b9f.md>).

### Use Terraform only for external resources

Use Terraform to define the following resources:

- Cloud-level and external resources
- Admin actions that non-privileged users should not perform, such as workspace provisioning or cloud networking configuration

Use Declarative Automation Bundles for all other Databricks resources.
