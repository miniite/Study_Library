---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/workspace_strategy/05_Example_workspace_deployments"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 2: Design workspace strategy - Example workspace deployments

[← Understand workspace security modes](<04_Understand_workspace_security_mode.md>) · [Workspace strategy recommendations →](<06_Workspace_strategy_recommendations.md>) · section 5/6 of [Phase 2: Design workspace strategy](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Design your Azure Databricks workspace architecture aligned with organizational structure, security requirements, and operational needs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/workspace-strategy); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When getting started with Azure Databricks, most organizations run a single-tenant Databricks deployment in a single cloud region. However, as your organization grows, administrators can tailor their deployments to meet their complex use cases.

**Single-tenant, single-region deployment**

- One production workspace.
- One development workspace.
- All resources in a single cloud region.

**Multi-region deployment**

- Production workspace in US region.
- Production workspace in EU region (for GDPR compliance).
- Shared development workspace.
- Unity Catalog metastore per region with D2D OpenSharing for cross-region data access.

**Multi-business unit deployment**

- One workspace per business unit (for example, Sales, Marketing, Engineering).
- Shared development workspace for all teams.
- Central Unity Catalog metastore with catalog-level segregation.

**Environment-based deployment**

- Production workspace (all business units).
- Staging workspace (pre-production testing).
- Development workspace (shared development).
- Separate networks and storage for each environment.

## Define workspace naming conventions

Establish a consistent naming convention for workspaces to improve discoverability and management.

**Recommended naming pattern**

```
{organization}-{environment}-{region}-{purpose}
```

**Examples**

- `acme-prod-us-west-analytics`
- `acme-dev-shared`
- `acme-prod-eu-west-gdpr`
- `acme-staging-us-east-dataeng`

**Best practices for workspace naming**

- Use lowercase letters and hyphens.
- Include environment designation (for example, prod, staging, dev).
- Include region for multi-region deployments.
- Include business unit or purpose when applicable.
- Keep names under 50 characters.
- Document naming conventions in your runbook.
