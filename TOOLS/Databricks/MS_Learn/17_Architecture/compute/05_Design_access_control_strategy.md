---
id: "TOOLS/Databricks/MS_Learn/17_Architecture/compute/05_Design_access_control_strategy"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/17_Architecture"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Phase 8: Design compute configuration - Design access control strategy

[← Design usage policy strategy](<04_Design_usage_policy_strategy.md>) · [Review workspace settings →](<06_Review_workspace_settings.md>) · section 5/8 of [Phase 8: Design compute configuration](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/8)** - Design compute strategy and workspace configuration including cluster sizing, SQL warehouse sizing, policies, and security settings.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute](https://learn.microsoft.com/en-us/azure/databricks/lakehouse-architecture/deployment-guide/compute); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For a default Azure Databricks installation, all users can create and modify workspace objects unless an administrator enables workspace access control. Organizations that want to implement access control segregation within a workspace can enable workspace access control.

**Access control patterns**

- **Permissive (default)**: All users can create clusters, jobs, and notebooks.
- **Restricted**: Users require explicit permissions to create workspace objects.
- **Segregated**: Different teams have access to different workspace resources.

**Best practices for workspace access control**

- Enable workspace access control for production environments.
- Use groups to manage permissions rather than individual users.
- Implement least-privilege access (grant only necessary permissions).
- Review and audit workspace permissions regularly.
- Document access control policies in your runbook.

For detailed access control configuration, see [Access control lists](<../../26_Security_compliance/access_control/_index.md>).
