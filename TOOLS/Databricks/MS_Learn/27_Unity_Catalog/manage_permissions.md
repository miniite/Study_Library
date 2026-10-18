---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/manage_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/manage-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage permissions on governed tags

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/manage-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to manage permissions that restrict the ability to create, manage, and use governed tags.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/manage-permissions](https://learn.microsoft.com/en-us/azure/databricks/admin/governed-tags/manage-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page explains how to grant permissions on governed tags. For an overview of governed tags, see [Governed tags](<governed_tags/_index.md>).

## Governed tag permissions overview

Governed tag permissions determine who can create, edit, assign, and delete governed tags, as well as who can assign governed tags to resources. Governed tag permissions can apply at one of two scopes:

- **Account:** If you have a permission at the account level, you have that permission on all governed tags in the account. For example, if you have MANAGE at the account level, you can manage any governed tag in the account.
- **Individual governed tag:** If you have a permission on a specific governed tag, you can only manage or assign that particular governed tag.

The following table summarizes the permissions available for managing governed tags.

| Permission | Definition | Scope |
| --- | --- | --- |
| CREATE | Create new governed tags | Account |
| MANAGE | Edit, delete, and assign permissions for governed tags | Account or individual governed tag |
| ASSIGN | Assign governed tags to Unity Catalog objects | Account or individual governed tag |

- Account admins have CREATE, MANAGE, and ASSIGN privileges on the account by default. Account admins can grant the CREATE, MANAGE, and ASSIGN privilege to other users, service principals, or groups.
- Workspace admins have CREATE on the account by default. Account admins can revoke this default by enabling the `disable-governed-tag-create` setting. See [Restrict workspace admins](<../25_Administration/restrict_workspace_admins.md>).
- Users with the CREATE privilege can add new governed tags and are automatically granted the MANAGE privilege on each governed tag they create.
- System tags cannot be updated or deleted, even by users with the MANAGE privilege. The MANAGE privilege allows only the ability to grant or revoke MANAGE and ASSIGN to other users, service principals, or groups.

The ASSIGN privilege controls who can use governed tags. This is distinct from privileges that determine whether a user can add or edit tags on specific objects. For example, the `APPLY TAG` privilege on an object is also required to assign governed tags to Unity Catalog objects.

Users can also continue to create and assign tags that are not governed.

Note

Updating governed tag permissions can take up to 30 seconds or longer to fully propagate. The UI reflects the updated permissions immediately, but permission checks may not succeed until propagation is complete.

## Assign governed tag permissions on the account

To assign governed tag permissions at the account level, you must have the MANAGE privilege at the account level. Account admins have MANAGE on the account by default.

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Shield icon.](<../_media/shieldicon_c07121_a04be1.svg>) **Govern** button.
3. In the dropdown menu, click **Governed Tags**.
4. Click the **Account Permissions** tab.
5. Click **Grant permissions**.
6. In **Principals**, select the user, service principal, or group you want to assign permissions to.
7. In **Permissions**, select the desired privileges (CREATE, MANAGE, or ASSIGN).
8. Click **Save**.

## Assign permissions on an individual governed tag

To assign permissions on an individual governed tag, you must have the MANAGE privilege on that governed tag.

1. In your Azure Databricks workspace, click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
2. Click the ![Shield icon.](<../_media/shieldicon_c07121_a04be1.svg>) **Govern** button.
3. In the dropdown menu, click **Governed Tags**.
4. Select the governed tag.
5. Click the **Permissions** tab.
6. Click **Grant permissions**.
7. In **Principals**, select the user, service principal, or group you want to assign permissions to.
8. In **Permissions**, select the desired privileges (CREATE, MANAGE, or ASSIGN).
9. Click **Save**.
