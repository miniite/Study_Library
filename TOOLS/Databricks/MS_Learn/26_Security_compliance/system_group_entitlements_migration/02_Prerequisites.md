---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration/02_Prerequisites"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control - Prerequisites

[← Overview](<01_Overview.md>) · [Migrate a workspace →](<03_Migrate_a_workspace.md>) · section 2/5 of [Migrate workspace entitlement control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You must be a workspace admin to migrate a workspace and manage the new behavior.

Note

This change doesn't apply to Azure Government workspaces. Those workspaces aren't being migrated.

Take the following actions before the new behavior is enabled in your workspace:

- **Automation**: If you manage system group entitlements through Terraform, Workspace SCIM APIs, or custom scripts, update your workflows to target account groups, not system groups. After Azure Databricks enables the new behavior, attempts to modify system group entitlements fail.
- **Nested system groups**: If `users` or `admins` is nested as a member of another group, remove the nesting. The new behavior doesn't permit nesting.
- **SCIM sync**: If your SCIM sync deletes workspace groups it doesn't recognize, update its configuration to preserve the migration clone group (`users-clone-<TIMESTAMP>`). If the sync removes the clone group, principals migrated to it lose their entitlements.
