---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/11_System_roles_created_by_Azure_Data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - System roles created by Azure Databricks

[← Pre-created roles](<10_Pre_created_roles.md>) · [overview ↑](<_index.md>) · section 11/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 11/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Azure Databricks creates the following system roles required for internal services. You can view these roles by issuing a `\du` command from `psql` or the [Lakebase SQL Editor](<../sql_editor.md>).

| Role | Purpose |
| --- | --- |
| `cloud_admin` | Superuser role used for cloud infrastructure management |
| `databricks_control_plane` | Superuser role used by internal Databricks components for management operations |
| `databricks_monitor` | Used by internal metrics collection services |
| `databricks_replicator` | Used for database replication operations |
| `databricks_writer_<dbid>` | Per-database role used to create and manage synced tables |
| `databricks_reader_<dbid>` | Per-database role used to read tables registered in Unity Catalog |
| `databricks_gateway` | Used for internal connections for managed data serving services |

To learn how roles, privileges, and role memberships work in Postgres, use the following resources in the Postgres documentation:

- [Database Roles](https://www.postgresql.org/docs/current/user-manag.html)
- [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)

## Additional resources

- [Manage permissions](<../manage_roles_permissions.md>)
- [Connect to your project](<../connect.md>)
- [Learn about authentication](<../authentication/_index.md>)
