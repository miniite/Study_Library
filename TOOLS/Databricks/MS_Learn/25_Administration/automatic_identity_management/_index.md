---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management

**Learn page, split into 10 sections** · `feature-guide` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Automatic identity management enables you to seamlessly add users, service principals, and groups from Microsoft Entra ID into Azure Databricks. When automatic identity management is enabled, you can directly search in identity federated workspaces for users, service principals, and groups, and add them to your workspace. Azure Databricks uses Microsoft Entra ID as the source of record, so any changes to group memberships are respected in Azure Databricks.

Automatic identity management is enabled by default for accounts created after August 1, 2025.

![Add MS Entra ID group from workspace](<../../_media/seamless_onboarding_add_group_workspace_480ffb.png>)

Users can also share dashboards with any user, service principal, or group in your identity provider. When shared, those users, service principals, and members of groups are automatically added to the Azure Databricks account upon login. They are not added as members to the workspace that the dashboard is in. Users who do not have access to the workspace are granted access to a view-only copy of a dashboard published with shared data permissions. For more information on dashboard sharing, see [Share a dashboard](<../../16_Business_intelligence/share/_index.md>).

Just-in-time (JIT) provisioning is always enabled when automatic identity management is turned on, and you cannot turn it off. New users are automatically provisioned in Azure Databricks upon first login. See [Automatically provision users (JIT)](<../../26_Security_compliance/jit.md>).

Automatic identity management is not supported in non-identity federated workspaces. For more information on identity federation, see [Identity federation](<../users_groups/_index.md>).

Note

With the **Identity Attribute Control List** feature preview enabled, automatic identity management also syncs a fixed set of identity attributes, such as `title`, `department`, and `costCenter`, from your identity provider to Azure Databricks account users. These attributes are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). For more information, see [Identity attributes](<../identity_attributes.md>).

## Sections (read in order)

1. [User, service principal, and group statuses](<01_User_service_principal_and_group_s.md>)
2. [Automatic identity management vs SCIM provisioning](<02_Automatic_identity_management_vs_S.md>)
3. [Azure Databricks external ID and Microsoft Entra ID object ID](<03_Azure_Databricks_external_ID_and_M.md>)
4. [How automatic identity management matches identities](<04_How_automatic_identity_management.md>)
5. [How group membership sync works](<05_How_group_membership_sync_works.md>)
6. [Nested groups and service principals](<06_Nested_groups_and_service_principa.md>)
7. [Enable automatic identity management](<07_Enable_automatic_identity_manageme.md>)
8. [Disable automatic identity management](<08_Disable_automatic_identity_managem.md>)
9. [Audit automatic identity management events](<09_Audit_automatic_identity_managemen.md>)
10. [Known behaviors and limitations](<10_Known_behaviors_and_limitations.md>)
