---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/admin_privileges/01_Admin_roles_at_a_glance"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin privileges in Unity Catalog - Admin roles at a glance

[← overview](<_index.md>) · [Account admins →](<02_Account_admins.md>) · section 1/4 of [Admin privileges in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about the three Databricks admin roles — account admin, workspace admin, and metastore admin — their scopes, and the Unity Catalog privileges each role controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

| Admin role | Scope | Required? | Primary purpose |
| --- | --- | --- | --- |
| Account admin | Entire Azure Databricks account | Yes | Create metastores and workspaces, link metastores to workspaces, assign admin roles |
| Workspace admin | Single workspace | Yes | Manage workspace membership, job ownership, and workspace objects; create catalogs and other top-level Unity Catalog securables |
| Metastore admin | Single Unity Catalog metastore (one per cloud region) | No (optional) | Create and govern top-level Unity Catalog securables: catalogs, connections, external locations, and other metastore objects |

Note

Account admins and metastore admins are separate roles. When an account admin creates a metastore, they become its initial metastore admin by default. They can then assign the metastore admin role to a different user, group, or service principal and relinquish it themselves.
