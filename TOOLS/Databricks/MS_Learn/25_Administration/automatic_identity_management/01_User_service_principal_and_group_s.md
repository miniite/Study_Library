---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/01_User_service_principal_and_group_s"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - User, service principal, and group statuses

[← overview](<_index.md>) · [Automatic identity management vs SCIM provisioning →](<02_Automatic_identity_management_vs_S.md>) · section 1/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, users, service principals, and groups from Microsoft Entra ID are visible in the account console and the workspace admin settings page. Their status reflects their activity and state between Microsoft Entra ID and Azure Databricks:

| Status | Meaning |
| --- | --- |
| Inactive: No usage | For users and service principals: identity in the identity provider that has not logged into Azure Databricks yet. For groups: the group has not been added to a workspace. |
| Active | Identity is active in Azure Databricks. |
| Active: Removed From [IdP] | Previously active in Azure Databricks and has been deleted from the identity provider. Azure Databricks automatically deactivates these users during the next identity sync. Cannot log in or authenticate to APIs. |
| Deactivated | Identity is deactivated in the identity provider or Azure Databricks automatically deactivated the identity after deletion from the identity provider. Cannot log in or authenticate to APIs. |
| Denied | Identity has been added to the account access denylist. Azure Databricks sets the identity to inactive. Cannot log in, use personal access tokens, or appear in sharing dialogs. See [Deny identities access to your account](<../account_access_denylist.md>). |

The **Active: Removed From [IdP]** status label includes the name of your identity provider. For example, **Active: Removed From EntraID**.

Tip

As a security best practice, Databricks recommends revoking personal access tokens for **Deactivated** and **Active: Removed From [IdP]** users. When users are deleted from the identity provider, Azure Databricks automatically deactivates their accounts but does not automatically revoke tokens.

Identities that are managed using automatic identity management are shown as **External** in Azure Databricks. External identities cannot be updated using the Azure Databricks UI.

## Sharing and assigning permissions

When automatic identity management is enabled, you can select users and service principals from Microsoft Entra ID when sharing or assigning permissions throughout Azure Databricks.

For groups, sharing behavior differs by asset type:

- Account-level assets: Groups are available when sharing or assigning permissions to account-level assets, such as Databricks Apps, Unity Catalog objects, AI/BI dashboards, Genie Agents, and workspace assignment.
- Workspace-level assets: To share workspace-level assets (such as notebooks, jobs, SQL warehouses, alerts, and files) with groups, workspace admins must first directly add the group to the workspace.
