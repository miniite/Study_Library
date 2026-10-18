---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_project_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage project permissions

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Grant and manage permissions for Lakebase Postgres projects to control who can access and manage project resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Project permissions control who can access and manage your Lakebase project resources. Use project permissions to grant access to Azure Databricks identities, groups, and service principals for performing actions such as creating branches, managing computes, and viewing connection details.

Note

Project permissions are separate from database access permissions. Project permissions control Lakebase platform actions, while Postgres role permissions control database access. See [Understanding permission levels](#permission-levels) for more information.

For a step-by-step tutorial on granting both project and database access to users, see [Tutorial: Grant project and database access to a new user](<../grant_user_access_tutorial/_index.md>).

## Sections (read in order)

1. [Authentication architecture](<01_Authentication_architecture.md>)
2. [Default permissions](<02_Default_permissions.md>)
3. [Grant project permissions](<03_Grant_project_permissions.md>)
4. [Understanding permission levels](<04_Understanding_permission_levels.md>)
