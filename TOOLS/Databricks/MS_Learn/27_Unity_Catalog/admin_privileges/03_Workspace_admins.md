---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/admin_privileges/03_Workspace_admins"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin privileges in Unity Catalog - Workspace admins

[← Account admins](<02_Account_admins.md>) · [Metastore admins →](<04_Metastore_admins.md>) · section 3/4 of [Admin privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn about the three Databricks admin roles — account admin, workspace admin, and metastore admin — their scopes, and the Unity Catalog privileges each role controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Workspace admin is a highly privileged role that you should distribute carefully. Workspace admins have admin privileges within a single workspace, which includes the following key capabilities:

| Capability | Description |
| --- | --- |
| Create catalogs and other top-level Unity Catalog securables **(applies to workspaces created after November 9, 2023)** | Create catalogs, external locations, connections, and other metastore-level objects. See [Workspace admin privileges when workspaces are enabled for Unity Catalog automatically](#workspace-admins-auto) for the full list. |
| Manage workspace membership | Add users, service principals, and groups to a workspace |
| Assign the workspace admin role | Assign the workspace admin role to users, service principals, or groups |
| Manage job ownership | Control job ownership. See [Control access to a job](<../../07_Data_Engineering/privileges_e21d18/_index.md>). |
| Manage the job **Run as** setting | Configure job execution identity. See [Configure the Run as user for job runs](<../../07_Data_Engineering/privileges_e21d18/_index.md>). |
| View and manage workspace objects | Access and control notebooks, dashboards, queries, and other workspace objects. See [Access control lists](<../../26_Security_compliance/access_control/_index.md>). |

For more information, see [What are workspace admins?](<../../25_Administration/admin_concepts/05_What_are_workspace_admins.md#what-are-workspace-admins>).

Account admins can restrict workspace admin privileges using the `RestrictWorkspaceAdmins` setting. See [Restrict workspace admins](<../../25_Administration/restrict_workspace_admins.md>).

### Workspace admin privileges when workspaces are enabled for Unity Catalog automatically

If your workspace was enabled for Unity Catalog automatically (applies to all workspaces created after November 9, 2023), the workspace is attached to a metastore by default. For more information, see [Get started with Unity Catalog](<../get_started.md>). In addition, workspace admins have the following privileges on the attached metastore by default:

- `CREATE CATALOG`

- `CREATE CLEAN ROOM`

- `CREATE EXTERNAL LOCATION`
- `CREATE SERVICE CREDENTIAL`
- `CREATE STORAGE CREDENTIAL`
- `CREATE CONNECTION`
- `CREATE SHARE`
- `CREATE RECIPIENT`
- `CREATE PROVIDER`

Azure Databricks grants these privileges to an auto-generated system group named `_workspace_admins_<workspace_name>_<workspace_id>`.

Warning

If you revoke a privilege from this system group, you can't grant it back to the group. To restore the privilege, grant it to a different user, service principal, or group.

Workspace admins are the default owners of the workspace catalog, if a workspace catalog was provisioned for your workspace. Ownership of this catalog grants the following privileges:

- Manage the privileges for or transfer ownership of any object within the workspace catalog.

  This includes the ability to grant themselves read and write access to all data in the catalog (no direct access by default; granting permissions is audit-logged).
- Transfer ownership of the workspace catalog itself.

All workspace users receive the `USE CATALOG` privilege on the workspace catalog. Workspace users also receive the `USE SCHEMA`, `CREATE TABLE`, `CREATE VOLUME`, `CREATE MODEL`, `CREATE FUNCTION`, and `CREATE MATERIALIZED VIEW` privileges on the `default` schema in the catalog.

Note

The default privileges granted on the attached metastore and workspace catalog are not maintained across workspaces (if, for example, the workspace catalog is also bound to another workspace).
