---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/08_Disable_automatic_identity_managem"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Disable automatic identity management

[← Enable automatic identity management](<07_Enable_automatic_identity_manageme.md>) · [Audit automatic identity management events →](<09_Audit_automatic_identity_managemen.md>) · section 8/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is disabled:

- Users and service principals remain: They retain access but are no longer synced with your identity provider. You can manually remove or deactivate users and service principals in the account console after disabling automatic identity management.
- Groups lose membership: Groups remain in Azure Databricks, but all group members are removed.
- No sync with the identity provider: Changes in your identity provider (such as user removals or group updates) are not reflected in Azure Databricks.
- No permission inheritance: Users managed by automatic identity management cannot inherit permissions from parent groups. This affects nested group-based permission models.

If you plan to disable automatic identity management, Databricks recommends setting up SCIM provisioning in advance as a fallback. SCIM can then take over identity and group synchronization.

1. As an account admin, log in to the account console.
2. In the sidebar, click **Security**.
3. In the **Identity provider setup** tab, under **Identity management**, toggle **Automatic identity management** to **Disabled**.

## Deny identities access to your account

The account access denylist controls which identities from your identity provider are allowed to access your Azure Databricks account. Account admins can add specific users, groups, or service principals to the denylist to block their access. Denylist membership is transitive: if you deny a group, all members, including those in nested groups, are also denied.

For configuration instructions and a full description of denylist behavior, see [Deny identities access to your account](<../account_access_denylist.md>).

## Control which groups are visible in your account

By default, every group from your identity provider is visible in Azure Databricks directory search and group pickers. Group visibility filters let account admins control which groups are visible, so that only the groups you allow appear in search and can be added to policies. Whereas the denylist blocks access, group visibility filters control discoverability. Provisioning and sign-in are unchanged.

For configuration instructions and a full description of filter behavior, see [Control which groups are visible in your account](<../group_visibility_filters.md>).
