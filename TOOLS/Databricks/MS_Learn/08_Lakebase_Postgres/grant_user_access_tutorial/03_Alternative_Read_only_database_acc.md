---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/grant_user_access_tutorial/03_Alternative_Read_only_database_acc"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Grant project and database access to a new user - Alternative: Read-only database access

[← Scenario: Add a data analyst with read-write access](<02_Scenario_Add_a_data_analyst_with_r.md>) · [overview ↑](<_index.md>) · section 3/3 of [Tutorial: Grant project and database access to a new user](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to grant Lakebase project and database access to users, including project permissions and Postgres roles.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/grant-user-access-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For users who only need to query data without modifying it, grant the same project permissions but use more restrictive database permissions:

### Project permissions

Grant **CAN USE** for view-and-use-only project access (e.g. connection URI, list branches). Grant **CAN MANAGE** to allow creating databases, roles, and other project operations.

### Database permissions

```sql
-- Create OAuth role
SELECT databricks_create_role('analyst@databricks.com', 'USER');

-- Grant CONNECT permission
GRANT CONNECT ON DATABASE databricks_postgres TO "analyst@databricks.com";

-- Grant USAGE on the public schema
GRANT USAGE ON SCHEMA public TO "analyst@databricks.com";

-- Grant SELECT-only access to all existing tables
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "analyst@databricks.com";

-- Grant SELECT-only access to future tables
ALTER DEFAULT PRIVILEGES IN SCHEMA public
    GRANT SELECT ON TABLES TO "analyst@databricks.com";

-- Grant USAGE on sequences (needed to view sequence values)
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO "analyst@databricks.com";
```

This grants:

- Read access to all tables
- View database structure
- Cannot modify data (no INSERT, UPDATE, DELETE)
- Cannot create tables or other objects

## Working with groups and service principals

You can follow the same process to grant access to Azure Databricks groups and service principals. Grant project permissions through the Lakebase App UI, create OAuth roles using `databricks_create_role()`, and grant database permissions. For more information, see [Groups](<../../25_Administration/groups.md>) and [Service principals](<../../25_Administration/service_principals.md>).

## Using native Postgres password roles

As an alternative to OAuth roles, you can create native Postgres password roles for applications that can't refresh tokens hourly, long-running processes, or external tools that don't support OAuth. For instructions on creating and managing password roles, see [Manage Postgres roles](<../postgres_roles/_index.md>).

## Additional resources

- [Manage project permissions](<../manage_project_permissions/_index.md>)
- [Manage Postgres roles](<../postgres_roles/_index.md>)
- [Manage permissions](<../manage_roles_permissions.md>)
- [Learn about authentication](<../authentication/_index.md>)
