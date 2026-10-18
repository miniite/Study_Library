---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/04_Account_admin_responsibilities"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - Account admin responsibilities

[← What are account admins?](<03_What_are_account_admins.md>) · [What are workspace admins? →](<05_What_are_workspace_admins.md>) · section 4/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

As an account admin, your responsibilities include:

- [Enabling Unity Catalog](#unity-catalog)
- [Managing identities](#identities)
- [Monitoring account usage logs](#monitoring)
- [Managing account-level settings](#account-settings)
- [Managing Databricks Previews](#previews)

### Enable Unity Catalog

Note

If your Azure Databricks account was created after November 9, 2023, your workspaces might have Unity Catalog enabled by default. For more information, see [Get started with Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

An account admin is needed to enable Unity Catalog in your account. The process involves creating a Unity Catalog metastore, which can only be done by an account admin.

For instructions on enabling Unity Catalog, see [Get started using Unity Catalog](<../../27_Unity_Catalog/get_started.md>).

### Manage identities

Account admins should sync their identity provider with Azure Databricks if applicable. See [Sync users and groups from Microsoft Entra ID using SCIM](<../scim.md>).

If you've enabled Unity Catalog for at least one workspace in your account, identities (users, groups, and service principals) should be managed in the account console. Account admins can grant permissions and assign workspaces to these identities.

For more information, see [Manage users and groups](<../users_groups/_index.md>).

### Monitor account with system tables

System tables are an Azure Databricks-hosted analytical store of your account's operational data found in the `system` catalog. Account admins can enable system tables to access audit logs, billable usage logs, lineage data, and more. See [System tables reference](<../system_tables/_index.md>).

### Manage account settings

Account admins can manage aspects of their Azure Databricks account from the account console using the **Settings** section. This includes enabling new features across the account and configuring IP access lists.

### Manage Previews

Manage Azure Databricks Previews in your workspace or an organization's workspaces. Previews provide early access to features before they are released for general availability (GA). See [Manage Azure Databricks previews](<../manage_previews.md>).
