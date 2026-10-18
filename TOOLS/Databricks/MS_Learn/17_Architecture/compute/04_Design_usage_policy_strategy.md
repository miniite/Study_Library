---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/04_Design_usage_policy_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Design usage policy strategy

[← Design cluster policy strategy](<03_Design_cluster_policy_strategy.md>) · [Design access control strategy →](<05_Design_access_control_strategy.md>) · section 4/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Usage policies consist of tags that are applied to any serverless compute activity incurred by a user assigned to the policy. The tags are logged in your billing records, allowing you to attribute select serverless usage to specific budgets.

**Usage policy use cases**

- Attribute serverless compute costs to specific departments or projects.
- Track costs for different environments (for example, dev, staging, production).
- Monitor spending against budget limits.
- Generate cost reports by business unit or cost center.

**Best practices for usage policies**

- Create usage policies for each department or project.
- Use consistent tagging schemes across all compute resources.
- Monitor budget usage through system tables and dashboards.
- Set up alerts for budget thresholds.
- Review and adjust budget allocations quarterly.

After you apply a policy to a notebook, job, or pipeline, Databricks propagates any tags in the policy to your `system.billing.usage` system table in the `custom_tags` column.

## Monitor usage and costs

Import pre-built usage dashboards into your workspaces to monitor account- and workspace-level usage.

**Usage monitoring best practices**

- Import and customize pre-built usage dashboards.
- Monitor usage trends by workspace, user, and compute type.
- Set up alerts for unusual spending patterns.
- Review usage reports monthly with finance teams.
- Use system tables for custom usage analysis.

For usage dashboard templates, see [System tables reference](<../../25_Administration/system_tables/_index.md>).
