---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/admin_privileges"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Admin privileges in Unity Catalog

**Learn page, split into 4 sections** · `reference` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the three Databricks admin roles — account admin, workspace admin, and metastore admin — their scopes, and the Unity Catalog privileges each role controls.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/admin-privileges); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks has [many administrator roles](<../../25_Administration/admin_concepts/_index.md>). From a Unity Catalog permissions perspective, the three most important are account admins, workspace admins, and metastore admins. Account admins and workspace admins are required for all deployments, and the metastore admin role is optional. Understanding each role's responsibilities helps you assign admins with the right scope.

- **Account admins** operate at the Azure Databricks account level. They create and link metastores and workspaces, and can assign admin roles.
- **Workspace admins** operate within a single workspace. They manage workspace membership, jobs, and workspace objects.
- **Metastore admins (optional)** operate within a single Unity Catalog metastore. They govern data access, ownership, and top-level Unity Catalog securable objects.

![Unity Catalog account and admin overview](<../../_media/unity_catalog_admin_overview_197fa0_34b083.png>)

## Sections (read in order)

1. [Admin roles at a glance](<01_Admin_roles_at_a_glance.md>)
2. [Account admins](<02_Account_admins.md>)
3. [Workspace admins](<03_Workspace_admins.md>)
4. [Metastore admins](<04_Metastore_admins.md>)
