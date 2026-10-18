---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles

**Learn page, split into 11 sections** · `concept-article` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you create a project, Lakebase creates several Postgres roles in the project:

- A Postgres role for the project owner's Azure Databricks identity (for example, `user@databricks.com`), which owns the default `databricks_postgres` database
- A `databricks_superuser` administrative role

Both of these roles are visible in the **Roles & Databases** tab when you first open your project.

The `databricks_postgres` database is created so you can connect and try out Lakebase immediately after project creation.

Several system-managed roles are also created. These are internal roles used by Azure Databricks services for management, monitoring, and data operations.

Note

Postgres roles control **database access** (who can query data). For **project permissions** (who can manage infrastructure), see [Project permissions](<../manage_project_permissions/_index.md>). For a tutorial on setting up both, see [Tutorial: Grant project and database access to a new user](<../grant_user_access_tutorial/_index.md>).

See [Pre-created roles](#roles) and [System roles](#sys-roles).

## Sections (read in order)

1. [Create Postgres roles](<01_Create_Postgres_roles.md>)
2. [Create Postgres roles - Create an OAuth role for Azure Databricks identities](<02_Create_Postgres_roles_Create_an_OA.md>)
3. [Create Postgres roles - Group-based authentication](<03_Create_Postgres_roles_Group_based.md>)
4. [Create Postgres roles - Create a native Postgres password role](<04_Create_Postgres_roles_Create_a_nat.md>)
5. [Create Postgres roles - How to obtain a password](<05_Create_Postgres_roles_How_to_obtai.md>)
6. [Create Postgres roles - How native password roles are stored](<06_Create_Postgres_roles_How_native_p.md>)
7. [View Postgres roles](<07_View_Postgres_roles.md>)
8. [Update a role](<08_Update_a_role.md>)
9. [Drop a Postgres role](<09_Drop_a_Postgres_role.md>)
10. [Pre-created roles](<10_Pre_created_roles.md>)
11. [System roles created by Azure Databricks](<11_System_roles_created_by_Azure_Data.md>)
