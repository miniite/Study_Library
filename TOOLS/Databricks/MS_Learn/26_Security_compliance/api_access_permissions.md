---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/api_access_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/api-access-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage personal access token permissions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/api-access-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Set permissions for personal access tokens and passwords. Control who can create tokens, modify tokens, use passwords to authenticate, and more.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/api-access-permissions](https://learn.microsoft.com/en-us/azure/databricks/security/auth/api-access-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article describes the how to configure permissions for Azure Databricks personal access tokens. To learn how to use credentials to authenticate to Azure Databricks, see [Authorize access to Azure Databricks resources](<../23_Developers/auth.md>). To monitor and revoke personal access tokens, see [Monitor and revoke personal access tokens](<tokens/_index.md>).

## Personal access token permissions

Workspace admins can set permissions on personal access tokens to control which users, service principals, and groups can create and use tokens. Before you can use token access control, an Azure Databricks workspace admin must enable personal access tokens for the workspace. See [Enable or disable personal access token authentication for the workspace](<tokens/_index.md>).

A workspace user can have one of the following token permissions:

- NO PERMISSIONS: User cannot create or use personal access tokens to authenticate to the Azure Databricks workspace.
- CAN USE: User can create a personal access token and use it to authenticate to the workspace.
- CAN MANAGE (workspace admins only):\*\* User can manage all workspace users' personal access tokens and permission to use them. Users in the workspace `admins` group have this permission by default and you cannot revoke it. No other users, service principals, or groups can be granted this permission.

Azure Databricks personal access token permissions are available only in the [Premium plan](https://databricks.com/product/pricing/platform-addons).

This table lists the permissions required for each token-related task:

| Task | NO PERMISSIONS | CAN USE | CAN MANAGE |
| --- | --- | --- | --- |
| Create a token |  | x | x |
| Use a token for authentication |  | x | x |
| Revoke your own token |  | x | x |
| Revoke any user's or service principal's token |  |  | x |
| List all tokens |  |  | x |
| Modify token permissions |  |  | x |

### Manage token permissions using the admin settings page

This section describes how to manage permissions using the workspace UI. You can also use the [Permissions API](https://docs.databricks.com/api/workspace/permissions) or [Databricks Terraform provider](<../23_Developers/terraform/_index.md>). When a user's CAN USE or CAN MANAGE permission is revoked, their tokens become unusable. If the permission is restored, the same tokens become usable again.

Note

The **Permissions** button is only available after at least one personal access token has been created in the workspace. If no tokens exist yet, create a token first. See [Authenticate with Azure Databricks personal access tokens (legacy)](<../23_Developers/pat/_index.md>).

1. Go to the [settings page](<../25_Administration/admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Next to **Personal Access Tokens**, click the **Permissions** button to open the token permissions editor.

   ![Manage token permissions](<../_media/token_permissions_c93819_b9277e.png>)
4. Search for and select the user, service principal, or group and choose the permission to assign.

   If the `users` group has the CAN USE permission and you want to apply more fine-grained access for non-admin users, remove the CAN USE permission from the `users` group by clicking the **X** next to the permission drop-down menu in the **users** row.
5. Click **+ Add**.
6. Click **Save**.
