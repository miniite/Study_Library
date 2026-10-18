---
id: "TOOLS/Databricks/MS_Learn/26_Security_compliance/system_group_entitlements_migration/03_Migrate_a_workspace"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/26_Security_compliance"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate workspace entitlement control - Migrate a workspace

[← Prerequisites](<02_Prerequisites.md>) · [Verify the changes →](<04_Verify_the_changes.md>) · section 3/5 of [Migrate workspace entitlement control](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to migrate a workspace to the new behavior where you choose entitlements when adding principals, and how the users and admins system groups change.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration](https://learn.microsoft.com/en-us/azure/databricks/security/auth/system-group-entitlements-migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You manage the new behavior from the **New behavior: Choose entitlements when adding principals to workspaces** setting in your workspace settings.

To migrate a workspace to the new behavior:

1. As a workspace admin, log in to the Azure Databricks workspace.
2. Click your username in the top bar and select **Settings**.
3. Click the **Advanced** tab.
4. Under **Access control**, find **New behavior: Choose entitlements when adding principals to workspaces**. The status shows **Legacy behavior (action might be needed)**.

   ![Access control setting showing the workspace using the previous behavior.](<../../_media/migration_flow_2_setting_legacy_dd690f_77029a.png>)
5. Click **Manage**.
6. In the dialog, review the current entitlement grants for the `users` and `admins` groups. In **Behavior for this workspace**, select **Use new behavior**.
7. In **Clone group name**, enter a name for the group that receives the entitlements granted to `users`, or keep the default. This group preserves the entitlements of your existing principals.

   ![Manage dialog with the new behavior selected and the clone group name field.](<../../_media/migration_flow_3_modal_opt_in_3abf85_a970d1.png>)
8. Click **Save**.

   Azure Databricks migrates the entitlements on `users` to the clone group. The principals directly assigned to the workspace are added to the clone group so they retain their access. These principals include directly added users and service principals, plus any account groups assigned to the workspace.

After the migration completes, the setting shows that the workspace is on the new behavior.

![Access control setting showing the workspace on the new behavior.](<../../_media/migration_flow_5_setting_new_b39424_415380.png>)
