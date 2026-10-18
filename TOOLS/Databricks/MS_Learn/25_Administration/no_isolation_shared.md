---
id: "TOOLS/Databricks/MS_Learn/25_Administration/no_isolation_shared"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/no-isolation-shared"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable admin protection for no isolation shared clusters in your account

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/no-isolation-shared)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable admin protection for “No isolation shared” clusters on your account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/no-isolation-shared](https://learn.microsoft.com/en-us/azure/databricks/admin/account-settings/no-isolation-shared); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This page describes how account admins can use an account-level setting to prevent internal credentials from being automatically generated for Azure Databricks workspace admins on no isolation shared clusters.

Note

Workspace admins can use the [Enforce User Isolation setting](<enforce_user_isolation.md>) to disable the use of no isolation shared clusters in a workspace.

Account admins can disable no isolation shared clusters in all new workspaces using the [Disable legacy features](<legacy_features.md>) setting.

The admin protection for No Isolation Shared clusters on your account helps protect admin accounts from sharing internal credentials in an environment that is shared with other users. Enabling this setting may impact workloads that are run by admins. See [Limitations](#limitations).

## What are no isolation shared clusters?

No isolation shared clusters are compute resources that use the legacy access mode **No isolation shared**.

No Isolation Shared clusters run arbitrary code from multiple users in the same shared environment, similar to what happens on a cloud Virtual Machine that is shared across multiple users. Data or internal credentials provisioned to that environment might be accessible to any code running within that environment.

To call Azure Databricks APIs for normal operations, access tokens are provisioned on behalf of users to these clusters. When a higher-privileged user, such as a workspace administrator, runs commands on a cluster, their higher-privileged token is visible in the same environment.

## Enable the account-level admin protection setting

To determine which clusters in a workspace will be affected by this setting, see [Find all your no isolation shared clusters (including equivalent legacy cluster modes)](#notebook).

1. As an account admin, log in to the [Account Console](https://accounts.azuredatabricks.net/login/).

   Important

   If no users in your Microsoft Entra ID tenant have yet logged in to the account console, you or another user in your tenant must log in as the first account admin. To do this, you must be a Microsoft Entra ID Global Administrator, but only when you first log in to the Azure Databricks [Account Console](https://accounts.azuredatabricks.net/login/). Upon first login, you become an Azure Databricks account admin and no longer need the Microsoft Entra ID Global Administrator role to access the Azure Databricks account. As the first account admin, you can assign users in the Microsoft Entra ID tenant as additional account admins (who can themselves assign more account admins). Additional account admins do not require specific roles in Microsoft Entra ID. See [Manage users, service principals, and groups](<users_groups/_index.md>).
2. Click **Settings** ![Settings icon](<../_media/settings_icon_4fbc28_e1b397.png>).
3. Click the **Feature enablement** tab.
4. Under **Enable Admin Protection for “No Isolation Shared” Clusters**, click the setting to enable or disable this feature.

   - If the feature is enabled, Azure Databricks prevents automatic generation of Databricks API internal credentials for Databricks workspace admins on no isolation shared clusters.
   - Changes may take up to two minutes to take effect on all workspaces.

## Limitations

When used with no isolation shared clusters or the equivalent legacy cluster modes, the following Azure Databricks features do not work if you enable admin protection for no isolation shared clusters on your account:

- [Machine Learning Runtime](<../15_Machine_learning/machine_learning.md>) workloads.
- [Workspace files](<../06_Data_guides/workspace.md>).
- [dbutils Secrets utility](<../23_Developers/databricks_utils/_index.md>).
- [dbutils Notebook utility](<../23_Developers/databricks_utils/_index.md>).
- [Delta Lake](<../21_Tables/delta/_index.md>) operations by admins that create, modify, or update data.

Other features might not work for admin users on this cluster type because these features rely on automatically generated internal credentials.

In those cases, Azure Databricks recommends that admins do one of the following:

- Use a different cluster type than no isolation shared or its [equivalent legacy cluster types](https://learn.microsoft.com/en-us/azure/databricks/archive/compute/cluster-ui-preview).
- Create a non-admin user when using no isolation shared clusters.

## Find all your no isolation shared clusters (including equivalent legacy cluster modes)

You can determine which clusters in a workspace are affected by this account-level setting.

Import the following notebook into all your workspaces and run the notebook.

#### Get a list of all no isolation shared clusters notebook

[Get notebook](https://docs.databricks.com/notebooks/source/no-isolation-shared.html)
