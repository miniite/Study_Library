---
id: "TOOLS/Databricks/MS_Learn/25_Administration/legacy_features"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/legacy-features"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Disable access to legacy features in new workspaces

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/legacy-features)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to remove access to legacy features across your Databricks workspaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/legacy-features](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/legacy-features); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This setting is not available for accounts created after December 19, 2025. Accounts created after this date won't have access to legacy features by default.

This page describes how to use the **Disable legacy features** account setting so new workspaces in your account are provisioned without access to legacy features.

This setting disables the following legacy features in all new workspaces in your account:

- [DBFS root and mounts](<../06_Data_guides/dbfs.md>)
- [Hive Metastore](https://learn.microsoft.com/en-us/azure/databricks/archive/external-metastores/external-hive-metastore)
- [No-isolation shared clusters](<no_isolation_shared.md#no-isolation-shared>)
- Databricks Runtime versions prior to 13.3 LTS

Workspace admins can use workspace-level settings to disable legacy features in existing workspaces. These settings can also be used to enable the legacy features in new workspaces, if needed. See [Manage legacy features at the workspace level](#workspace).

## Requirements

If your organization uses workspace deployment automation that depends on these legacy features, this setting could break your automation.

Before disabling legacy features at the account level, adjust any scripts or internal processes for workspace creation that use DBFS root, DBFS mounts, or the Hive Metastore.

## Disable legacy features in your account

1. In the [account console](https://accounts.azuredatabricks.net), click ![User Settings Icon](<../_media/user_settings_icon_5810a7_0f23ce.png>) **Settings**.
2. Click the **Feature enablement** tab.
3. Set **Disable legacy features** to **Disabled: Legacy access features will not be available in new workspaces**.

The setting can take up to five minutes to take effect.

## Manage legacy features at the workspace level

Databricks recommends disabling legacy features at the account level. This ensures that new workspaces are created without the ability to use the legacy features by default.

If needed, a workspace admin can enable or disable these legacy features at the workspace level, even if the account-level setting is set to **Disabled**.

The following workspace-level settings can be used to manage legacy features in existing workspaces:

- [Disable DBFS root and mounts](<../06_Data_guides/disable_dbfs_root_mounts/_index.md>)
- [Disable access to the Hive metastore used by your Azure Databricks workspace](<../27_Unity_Catalog/disable_hms.md>)
- [Enforce user isolation cluster types on a workspace](<enforce_user_isolation.md>)
