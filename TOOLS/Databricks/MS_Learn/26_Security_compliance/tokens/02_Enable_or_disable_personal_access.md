---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/tokens/02_Enable_or_disable_personal_access"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor and revoke personal access tokens - Enable or disable personal access token authentication for the workspace

[← Use OAuth instead of personal access tokens](<01_Use_OAuth_instead_of_personal_acce.md>) · [Set the maximum lifetime of new personal access tokens →](<03_Set_the_maximum_lifetime_of_new_pe.md>) · section 2/5 of [Monitor and revoke personal access tokens](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Manage access authentication for Azure Databricks REST API clients using personal access tokens (PATs).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens](https://learn.microsoft.com/en-us/azure/databricks/admin/access-control/tokens); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Personal access token authentication is enabled by default for all Azure Databricks workspaces. You can change this setting in the workspace settings page.

When personal access tokens are disabled for a workspace, personal access tokens cannot be used to authenticate to Azure Databricks and workspace users and service principals cannot create new tokens. No tokens are deleted when you disable personal access token authentication for a workspace. If tokens are re-enabled later, any non-expired tokens are available for use.

If you want to disable token access for a subset of users, you can keep personal access token authentication enabled for the workspace and set fine-grained permissions for users and groups. See [Control who can create and use personal access tokens](#permissions).

Warning

[Partner Connect](<../../24_Technology_partners/partner_connect.md>) and [partner integrations](<../../24_Technology_partners/integrations.md>) require personal access tokens to be enabled on a workspace.

To disable the ability to create and use personal access tokens for the workspace:

1. Go to the [settings page](<../../25_Administration/admin_concepts/_index.md>).
2. Click the **Advanced** tab.
3. Click the **Personal Access Tokens** toggle.
4. Click **Confirm**.

   This change may take a few seconds to take effect.

You can also use the [Workspace configuration API](https://docs.databricks.com/api/workspace/workspaceconf) to disable personal access tokens for the workspace.

## Control who can create and use personal access tokens

Workspace admins can set permissions on personal access tokens to control which users, service principals, and groups can create and use tokens. For details on how to configure personal access token permissions, see [Manage personal access token permissions](<../api_access_permissions.md>).
