---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_project_permissions/04_Understanding_permission_levels"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage project permissions - Understanding permission levels

[← Grant project permissions](<03_Grant_project_permissions.md>) · [overview ↑](<_index.md>) · section 4/4 of [Manage project permissions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Grant and manage permissions for Lakebase Postgres projects to control who can access and manage project resources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-project-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase Postgres uses two layers of permissions:

### Project permissions

Project permissions control platform-level actions, such as creating branches, managing computes, and managing project settings.

**Managed through**: Lakebase App UI (Project Settings > Project permissions)

**Grant to**: Azure Databricks identities, groups, and service principals

Tip

**Project permissions vs database access**: Project permissions control platform management operations (creating branches, managing computes). To manage project permissions programmatically, see [Grant permissions programmatically](<../grant_permissions_programmatically.md>). For programmatic management of project resources (branches, computes, etc.), see [Lakebase API guide](<../api_usage/_index.md>) and [Databricks CLI for Lakebase](<../cli/_index.md>).

### Database permissions

Postgres role permissions control who can access data within the database itself.

**Managed through**: Postgres SQL commands (`GRANT`, `REVOKE`)

**Grant to**: Postgres roles

Important

**These systems have no automatic synchronization.**

You can grant these permissions independently or together, depending on your organization's requirements:

- Grant both layers to users who need platform access and database access.
- Grant only project permissions to users who manage infrastructure but don't need to query data.
- Grant only database access to users who need to query data but don't need to manage Lakebase resources (they can connect using tools like `psql` with connection details).

To set up database access for users, see [Create Postgres roles](<../postgres_roles/_index.md>) and [Manage database permissions](<../manage_roles_permissions.md>). For a complete tutorial, see [Tutorial: Grant project and database access to a new user](<../grant_user_access_tutorial/_index.md>).

## Additional resources

- [Grant permissions programmatically](<../grant_permissions_programmatically.md>)
- [Manage Postgres roles](<../postgres_roles/_index.md>)
- [Manage permissions](<../manage_roles_permissions.md>)
- [Connect to your database](<../connect_overview.md>)
- [Manage projects](<../manage_projects.md>)
