---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/enable_workspaces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/enable-workspaces"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Enable a workspace for Unity Catalog

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/enable-workspaces)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to enable an Azure Databricks workspace for Unity Catalog by assigning a Unity Catalog metastore.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/enable-workspaces](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/enable-workspaces); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This article explains how to enable a workspace for Unity Catalog by assigning a Unity Catalog metastore. This article applies only when you are upgrading an existing non-Unity Catalog workspace to use Unity Catalog.

Important

On November 9, 2023, Databricks started to enable new workspaces for Unity Catalog automatically, with a rollout proceeding gradually. If your workspace was enabled for Unity Catalog automatically, this article does not apply to you.

To determine if your workspace is already enabled for Unity Catalog, see [Step 1: Confirm that your workspace is enabled for Unity Catalog](<setup_uc/_index.md>).

## About enabling workspaces for Unity Catalog

Enabling Unity Catalog for a workspace means that:

- Users in that workspace can potentially access the same data that users in other workspaces in your account can access, and data stewards can manage that data access centrally, across workspaces
- Data access is audited automatically
- Identity federation is enabled for the workspace, allowing admins to [manage identities](<../25_Administration/users_groups/_index.md>) centrally using the account console and other account-level interfaces. This includes [assigning users to workspaces](<../25_Administration/users_groups/_index.md>).

To enable an Azure Databricks workspace for Unity Catalog, you assign the workspace to a [Unity Catalog metastore](<securable_objects/02_Metastore.md#metastore>). A metastore is the top-level container for data in Unity Catalog. Each metastore exposes a three-level namespace (that is, `catalog`.`schema`.`table`) by which data can be organized.

You can share a single metastore across multiple Azure Databricks workspaces in an account. Each linked workspace has the same view of the data in the metastore, and you can manage data access control across workspaces. You can create one metastore per region and attach it to any number of workspaces in that region.

## Considerations before you enable a workspace for Unity Catalog

Before you enable a workspace for Unity Catalog, you should:

- Understand the privileges of workspace admins in workspaces that are enabled for Unity Catalog, and review your existing workspace admin assignments.

  Workspace admin is a privileged role that you should distribute carefully.

  Workspace admins can manage operations for their workspace including adding users and service principals, creating clusters, and delegating other users to be workspace admins. If your workspace was enabled for Unity Catalog automatically, the workspace admin also has a number of additional privileges by default, including the ability to create most Unity Catalog object types and grant access to the ones they create. See [Admin privileges in Unity Catalog](<admin_privileges/_index.md>).

  If your workspace was not enabled for Unity Catalog automatically, then your workspace admins have no more access to Unity Catalog objects by default than any other user, but they do have the ability to perform workspace management tasks such as managing job ownership and viewing notebooks, which may give indirect access to data registered in Unity Catalog.

  Account admins can restrict workspace admin privileges using the `RestrictWorkspaceAdmins` setting. See [Restrict workspace admins](<../25_Administration/restrict_workspace_admins.md>).

  If you use workspaces to isolate user data access, you might want to use workspace-catalog bindings. Workspace-catalog bindings enable you to limit catalog access by workspace boundaries. For example, you can ensure that workspace admins and users can only access production data in `prod_catalog` from a production workspace environment, `prod_workspace`. The default is to share the catalog with all workspaces attached to the current metastore. Likewise, you can bind access to external locations such that they are accessible only from specified workspaces. See [Workspace-catalog binding](<workspace_catalog_binding.md>) and [Assign an external location to specific workspaces](<../06_Data_guides/manage_external_locations/_index.md>).
- Update any automation that has been configured to manage users, groups, and service principals, such as SCIM provisioning connectors and Terraform automation, so that they refer to account endpoints instead of workspace endpoints. See [Account-level and workspace-level SCIM provisioning](<../25_Administration/scim.md#account-workspace-scim>).
- Be aware that enabling a workspace for Unity Catalog cannot be reversed. Once you enable the workspace, you will manage users, groups, and service principals for this workspace using account-level interfaces.

## Requirements

Before you can enable your workspace for Unity Catalog, you must have a Unity Catalog metastore configured for your Azure Databricks account. See [Create a Unity Catalog metastore](<create_metastore/_index.md>).

## Enable your workspace for Unity Catalog

When you create a metastore, you are prompted to assign workspaces to that metastore, which enables those workspaces for Unity Catalog. You can also return to the account console to enable a workspace for Unity Catalog at any time.

To enable an existing workspace for Unity Catalog using the account console:

1. As an account admin, log in to the [account console](https://accounts.azuredatabricks.net).
2. Click ![Data icon.](<../_media/dataicon_a9f16b_878c65.svg>) **Catalog**.
3. Click the metastore name.
4. Click the **Workspaces** tab.
5. Click **Assign to workspace**.
6. Select one or more workspaces. You can type part of the workspace name to filter the list.
7. Scroll to the bottom of the dialog, and click **Assign**.
8. On the confirmation dialog, click **Enable**.

When the assignment is complete, the workspace appears in the metastore's **Workspaces** tab, and the metastore appears on the workspace's **Configuration** tab.

### Next steps

- [Create catalogs](<../06_Data_guides/create_catalog/_index.md>)
- [Create schemas](<../06_Data_guides/create_schema.md>)
- [Azure Databricks tables](<../21_Tables/tables.md>)
- Learn more about Unity Catalog: [What is Unity Catalog?](<unity_catalog.md>)
