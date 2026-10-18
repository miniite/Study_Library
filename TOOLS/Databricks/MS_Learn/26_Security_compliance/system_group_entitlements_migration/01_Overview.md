---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration/01_Overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control - Overview

[← overview](<_index.md>) · [Prerequisites →](<02_Prerequisites.md>) · section 1/5 of [Migrate workspace entitlement control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every workspace has two system groups: `users`, which includes all principals granted access to the workspace, and `admins`, which includes the workspace admins. Today, every principal added to a workspace inherits the entitlements granted to `users`. By default, these entitlements are:

- **Workspace access**: Create and use notebooks, jobs, pipelines, apps, and more.
- **Databricks SQL access**: Create and use dashboards, Genie Agents, alerts, and more.

After the change:

- You select each principal's entitlements when you add them. You can add principals at any access level, including consumer-only users, without them automatically inheriting authoring permissions.

  ![Add a principal to a workspace and select each entitlement explicitly.](<../../_media/migration_flow_1_add_user_dialog_a9ff74_713759.png>)
- The `users` group has no entitlements, and the `admins` group has all workspace entitlements. Neither can be changed.
- You can't nest the `users` and `admins` groups as members of other groups.

Existing principals retain their current level of access. Azure Databricks automatically migrates the entitlements previously granted to `users` to a new, workspace-local clone group with a default name of `users-clone-<TIMESTAMP>`, where `<TIMESTAMP>` is the time of migration. You can rename the group during migration and manage it like any other workspace-local group. The `admins` group doesn't require migration because it's granted all workspace entitlements automatically.

### Timeline

This will become the default behavior for all workspaces. The change happens in three phases:

- **June 15, 2026** – Opt-in available. Migrate a workspace early to test the new behavior.
- **July 27, 2026** – Auto-enabled for workspaces that haven't opted in or out. You can still opt out temporarily until enforcement.
- **September 14, 2026** – Enforced for all workspaces. Opt-out is no longer available.

For more information, see [Upcoming behavior change: Choose entitlements when adding principals to workspaces](https://learn.microsoft.com/en-us/azure/databricks/release-notes/whats-coming#system-groups-entitlements).
