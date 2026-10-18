---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Administration

**Learn page** · `landing-page` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/)

<!-- explainer:start -->
> **From Microsoft Learn** - Manage your Databricks account, workspaces, users, security, compute resources, and monitor usage across your organization.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/](https://learn.microsoft.com/en-us/azure/databricks/admin/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks provides comprehensive administration capabilities to manage your account, workspaces, identities, and resources across your organization. Use these tools to configure account settings, deploy workspaces, manage users and groups, control compute resources, and monitor usage.

## Account and workspace management

Manage your Databricks account settings, subscription, and workspace deployments across your organization.

| Feature | Description |
| --- | --- |
| [Administration concepts](<admin_concepts/_index.md>) | Core concepts and foundational information about Databricks administration privileges and responsibilities. |
| [Account administration](<account_settings.md>) | Manage your subscription, billing, serverless quotas, and account-level settings from the account console. |
| [Workspace deployment](<workspace.md>) | Create and manage workspaces using serverless or traditional deployment methods. |
| [Workspace settings](<workspace_settings.md>) | Configure workspace-level features, settings, and Databricks Previews for individual workspaces. |

## Identity and access management

Control user access, manage identities, and configure authentication across your Databricks environment.

| Feature | Description |
| --- | --- |
| [Identity management](<users_groups/_index.md>) | Manage users, groups, and service principals at the account and workspace level using SCIM provisioning. |
| [Compute policies](<policies/_index.md>) | Create policies to control compute configuration, limit resource usage, and standardize compute environments. |

## Monitoring and governance

Monitor account usage, access audit logs, and maintain visibility into your Databricks environment.

| Feature | Description |
| --- | --- |
| [Governance Hub](<governance_hub.md>) | Monitor data governance health, AI usage, and cost across your account from a single account-level UI. |
| [System tables](<system_tables/_index.md>) | Access audit logs, billable usage data, lineage information, and operational data from the `system` catalog. |
| [Audit logs](<audit_logs_05dc40/_index.md>) | View a reference of auditable events in your Azure Databricks account. |
| [Cost management](<usage.md>) | Monitor and manage costs with usage dashboards, usage policies, and billing analysis tools. |
