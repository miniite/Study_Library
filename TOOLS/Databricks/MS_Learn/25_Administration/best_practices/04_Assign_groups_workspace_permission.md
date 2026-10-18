---
id: "TOOLS/Databricks/MS_Learn/25_Administration/best_practices/04_Assign_groups_workspace_permission"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Identity best practices - Assign groups workspace permissions

[← Upgrade to identity federation](<03_Upgrade_to_identity_federation.md>) · [overview ↑](<_index.md>) · section 4/4 of [Identity best practices](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn how to migrate to identity federation, which enables you to manage all of your users, groups, and service principals in the Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/best-practices); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Now that identity federation is enabled on your workspace, you can assign the users, service principals, and groups in your account permissions on that workspace. Databricks recommends that you assign groups permissions to workspaces instead of assigning workspace permissions to users individually. All Azure Databricks identities can be assigned as members of groups, and members inherit permissions that are assigned to their group.

Note

In an upcoming release, account group membership also affects workspace object permissions. Members inherit permissions on workspace objects, such as jobs, notebooks, and folders, from all account groups of which they are a member, regardless of whether those groups are assigned to the workspace. Use the [Orphaned permissions analysis notebook](https://docs.databricks.com/auth/orphaned-permissions-analysis.html) to review permission grants in your workspaces. See [Workspace object permissions will soon be inherited from all account groups](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#workspace-permission-inheritance).

![Add workspace permissions](<../../_media/add_workspace_permissions_3bb473_426d6b.png>)

## Additional resources

- [Manage users, service principals, and groups](<../users_groups/_index.md>), learn more about the Azure Databricks identity model.
- [Sync users and groups from Microsoft Entra ID using SCIM](<../scim.md>), get started using SCIM provisioning.
- [Unity Catalog best practices](<../../27_Unity_Catalog/best_practices_4be761/_index.md>), learn how to best configure Unity Catalog.
