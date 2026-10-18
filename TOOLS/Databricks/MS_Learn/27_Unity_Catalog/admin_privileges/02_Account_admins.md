---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/admin_privileges/02_Account_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin privileges in Unity Catalog - Account admins

[← Admin roles at a glance](<01_Admin_roles_at_a_glance.md>) · [Workspace admins →](<03_Workspace_admins.md>) · section 2/4 of [Admin privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Learn about the three Databricks admin roles — account admin, workspace admin, and metastore admin — their scopes, and the Unity Catalog privileges each role controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Account admin is a highly privileged role that you should distribute carefully. Account admins have privileges over the entire Azure Databricks account, which includes the following key capabilities:

| Capability | Description |
| --- | --- |
| Create metastores | Create metastores and become the initial metastore admin by default |
| Create workspaces | Create and manage workspaces in the account |
| Link metastores to workspaces | Associate metastores with specific workspaces |
| Assign the account admin role | Delegate the account admin role to any user |
| Assign the workspace admin role | Grant the [workspace admin role](<03_Workspace_admins.md#workspace-admins>) to any user on any workspace in the account |
| Assign the (optional) metastore admin role | Assign the (optional) [metastore admin role](<04_Metastore_admins.md#metastore-admins>) to users, service principals, or groups |
| Grant privileges on metastores | Manage permissions at the metastore level |
| Enable OpenSharing for a metastore | Enable [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) functionality for a metastore |
| Configure storage credentials | Set up [storage credentials](<../../06_Data_guides/cloud_storage/_index.md>) for accessing cloud storage |
| Enable system tables | Enable [system tables](<../../25_Administration/system_tables/_index.md>) and control who can access them |

For more information, see [What are account admins?](<../../25_Administration/admin_concepts/03_What_are_account_admins.md#what-are-account-admins>).

To establish your first Azure Databricks account admin, see [Establish your first account admin](<../../25_Administration/admin_concepts/_index.md>).
