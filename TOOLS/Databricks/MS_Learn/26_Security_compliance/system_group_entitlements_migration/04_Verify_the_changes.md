---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration/04_Verify_the_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control - Verify the changes

[← Migrate a workspace](<03_Migrate_a_workspace.md>) · [Considerations and best practices →](<05_Considerations_and_best_practices.md>) · section 4/5 of [Migrate workspace entitlement control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/5)** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After you complete the migration, verify that the changes applied correctly:

1. As a workspace administrator, log in to the Azure Databricks workspace.
2. Click your username in the top bar and select **Settings**.
3. Click the **Identity and access** tab.
4. Next to **Groups**, click **Manage**.
5. Verify the following:
   - The clone group exists and has the entitlements that the `users` group had before migration.
   - The clone group contains the principals that were directly added to the workspace through `users`, including directly added users, service principals, and any account groups assigned to the workspace.
   - The `users` group has no entitlements, and the `admins` group has all workspace entitlements.

Note

The clone group contains only direct members, so it might show fewer members than the `users` group, which includes everyone added through account group memberships. This doesn't mean anyone lost access. Principals who joined the workspace through an account group remain covered because that account group is added to the clone group. Workspace-local groups aren't copied because they don't grant workspace membership.
