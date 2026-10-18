---
id: "TOOLS/Databricks/MS_Learn/25_Administration/admin_concepts/05_What_are_workspace_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Databricks administration overview - What are workspace admins?

[← Account admin responsibilities](<04_Account_admin_responsibilities.md>) · [Workspace admin responsibilities →](<06_Workspace_admin_responsibilities.md>) · section 5/6 of [Databricks administration overview](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Core concepts and foundational information about Databricks administration privileges, responsibilities, and admin types.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts](https://learn.microsoft.com/en-us/azure/databricks/admin/admin-concepts); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admins have admin privileges within a single workspace. They can manage workspace-level identities, regulate compute use, and enable and delegate role-based access control ([Premium plan](https://databricks.com/product/pricing/platform-addons) only).

The account admin who creates a workspace is automatically a workspace admin in that workspace. Other account admins do not have access to the workspace by default, but they can grant themselves or any user the workspace admin role on any workspace in the account. See [Assign a user to a workspace](<../users/_index.md>).

### Assign the workspace admin role

Workspace admins are members of the `admins` [system group](<../groups.md>) in the workspace. This is a reserved group that cannot be deleted and does not support adding child groups as members.

The workspace admin role can be assigned to individual users and service principals. You cannot assign the workspace admin role to a group.

- To assign the workspace admin role to a user, see [Assign the workspace admin role to a user](<../users/_index.md>).
- To assign the workspace admin role to a service principal, see [Assign the workspace admin role to a service principal](<../manage_service_principals/03_Remove_a_service_principal_from_a.md#assign-the-workspace-admin-role-to-a-service-principal>).

### Access the admin settings

Workspace admins are the only users who have access to the workspace's admin settings page. As a workspace admin, you can access admin settings by clicking your username in the top bar of the Azure Databricks workspace and selecting **Settings**.

![Default admin settings view](<../../_media/admin_settings_af37cb_5748d9.png>)
