---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_roles/10_Pre_created_roles"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create Postgres roles - Pre-created roles

[← Drop a Postgres role](<09_Drop_a_Postgres_role.md>) · [System roles created by Azure Databricks →](<11_System_roles_created_by_Azure_Data.md>) · section 10/11 of [Create Postgres roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Learn how to create and manage Postgres roles to allow users to access a Lakebase database.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

After a project is created, Azure Databricks automatically creates Postgres roles for project administration and getting started.

| Role | Description | Inherited privileges |
| --- | --- | --- |
| `<project_owner_role>` | The Azure Databricks identity of the project creator (for example, `my.user@databricks.com`). This role owns the default `databricks_postgres` database and can log in and administer the project. | Member of `databricks_superuser` |
| `databricks_superuser` | An internal administrative role. Used to configure and manage access across the project. This role is granted broad privileges. | Inherits from `pg_read_all_data`, `pg_write_all_data`, and `pg_monitor`. |

Learn more about these roles' specific capabilities and privileges: [Pre-created role capabilities](<../manage_roles_permissions.md#role-capabilities>)
