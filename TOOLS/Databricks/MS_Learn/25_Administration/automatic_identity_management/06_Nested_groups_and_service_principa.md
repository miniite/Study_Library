---
id: "TOOLS/Databricks/MS_Learn/25_Administration/automatic_identity_management/06_Nested_groups_and_service_principa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Automatic identity management - Nested groups and service principals

[← How group membership sync works](<05_How_group_membership_sync_works.md>) · [Enable automatic identity management →](<07_Enable_automatic_identity_manageme.md>) · section 6/10 of [Automatic identity management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/10)** - Learn how Azure Databricks automatically syncs users, service principals, and groups from your identity provider without SCIM provisioning.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/automatic-identity-management/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When automatic identity management is enabled, members of nested groups inherit permissions from provisioned groups. Permissions assigned to a parent group apply to all users and service principals who belong to the group, including those added directly to the group and those who belong through nested group memberships. However, nested groups and service principals in a group are not automatically referenceable in the account, with the exception of dashboard sharing.

### Nested group visibility

Nested groups are visible in Azure Databricks. Consider a child group, `Group-C`, which is a member of a parent group, `Group-P`. If you add `Group-P` to a workspace, all identities in both `Group-P` and `Group-C` have access to the workspace. In the account admin and workspace admin UIs, `Group-C` appears as a member within `Group-P` on the group members detail page. Only the first level of nesting appears on the group detail page.

### Considerations for nested groups

- Workspace access: Nested groups and service principals do not need to be directly added to a workspace to gain access. If a parent group is added to a workspace, all members of that group can access the workspace.
- Account-level assets: Groups are available when sharing or assigning permissions to account-level assets, such as Databricks Apps, Unity Catalog objects, AI/BI dashboards, Genie Agents, and workspace assignment.
- Account group and service principal limits: Nested groups and service principals that are not directly provisioned to the account don't count toward account group limits. Only groups that are explicitly provisioned to the account count toward the limits.

For example, in Microsoft Entra ID, you have the following group structure:

- `Marketing-All` (parent group)
  - `Marketing-US` (child group)
  - `Marketing-EU` (child group)
  - `Marketing-APAC` (child group)

If a workspace admin adds `Marketing-All` to their workspace:

- Access granted: All members of `Marketing-All` and all its child groups (`Marketing-US`, `Marketing-EU`, `Marketing-APAC`) can access the workspace. For example, users and service principals in `Marketing-APAC` can authenticate and use the workspace.
- Account provisioning: Only `Marketing-All` is provisioned to the Azure Databricks account and counts toward account group limits. The child groups don't count toward limits unless you explicitly provision them.
- Account-level assets: `Marketing-All` and all its child groups (`Marketing-US`, `Marketing-EU`, `Marketing-APAC`) are available when sharing or assigning permissions to account-level assets, such as dashboards and objects in Unity Catalog.
