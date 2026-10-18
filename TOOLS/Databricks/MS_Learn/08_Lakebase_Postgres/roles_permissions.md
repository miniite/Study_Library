---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/roles_permissions"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/roles-permissions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Roles and permissions

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/roles-permissions)

<!-- explainer:start -->
> **From Microsoft Learn** - Set up Postgres database access for your Lakebase project by creating roles and granting the appropriate permissions to connect and query data.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/roles-permissions](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/roles-permissions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Postgres roles control who can access your database and what actions they can perform. Before users can connect to your database, you must create Postgres roles for them and grant appropriate permissions to access data.

Note

Postgres roles control **database access** (who can query data). For **project permissions** (who can manage infrastructure), see [Project permissions](<manage_project_permissions/_index.md>).

## Set up database access

| Topic | Description |
| --- | --- |
| [Manage Postgres roles](<postgres_roles/_index.md>) | Create OAuth and password-based Postgres roles for database access. |
| [Manage permissions](<manage_roles_permissions.md>) | Grant database permissions to Postgres roles using SQL GRANT commands. |
| [Transfer object ownership](<transfer_object_ownership.md>) | Transfer ownership of tables and other Postgres objects to a Azure Databricks group role. |

## Additional resources

- [Quickstart: Connect to your database](<connect_overview.md>)
- [Learn about authentication](<authentication/_index.md>)
- [Tutorial: Grant project and database access to a new user](<grant_user_access_tutorial/_index.md>)
