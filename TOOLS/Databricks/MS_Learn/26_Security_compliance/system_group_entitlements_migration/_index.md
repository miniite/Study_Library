---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control

**Learn page, split into 5 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Migrate workspace entitlement control to select each principal's entitlements when you add them, instead of having principals inherit permissions automatically from the `users` system group. This gives you precise control over workspace access and lets you add consumer-only users without granting authoring permissions. This will become the default behavior for all workspaces. You can migrate early to test it on your own schedule.

The migration changes how the `users` and `admins` system groups work and moves existing entitlements to a new group so principals keep their current access. This page covers the new behavior, migration steps, and required pre-migration actions.

## Sections (read in order)

1. [Overview](<01_Overview.md>)
2. [Prerequisites](<02_Prerequisites.md>)
3. [Migrate a workspace](<03_Migrate_a_workspace.md>)
4. [Verify the changes](<04_Verify_the_changes.md>)
5. [Considerations and best practices](<05_Considerations_and_best_practices.md>)
