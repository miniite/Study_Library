---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/manage_roles/02_Create_a_role"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Manage roles - Create a role

[← Role overview](<01_Role_overview.md>) · [Manage password connections →](<03_Manage_password_connections.md>) · section 2/4 of [Manage roles](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Create, manage, and configure database Postgres roles in Lakebase Postgres projects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/manage-roles); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use the **Add role** dialog in the Lakebase App to create either an OAuth role for a Databricks identity or a native Postgres password role.

### Create an OAuth role

OAuth roles are linked to a Azure Databricks identity (user, service principal, or group) and authenticate using OAuth tokens, which expire after one hour.

When you create a child branch, it reflects the parent's role and database state at the time of branching. After that, each branch's role state evolves independently. For groups, only workspace-level groups are supported.

Optionally grant `databricks_superuser` (inherits `pg_read_all_data`, `pg_write_all_data`, and `pg_monitor`) or standard Postgres attributes (`CREATEDB`, `CREATEROLE`, `BYPASSRLS`). See [Role attributes](https://www.postgresql.org/docs/current/role-attributes.html) in the PostgreSQL documentation.

To create an OAuth role, open the project and select **Overview** in the sidebar. Select the **Roles & Databases** tab, click **Add role**, select the **OAuth** tab, select an identity from the **Principal** dropdown, configure permissions, and click **Add**.

![Add role — OAuth tab](<../../_media/add_role_oauth_8e3776_ba2cf6.png>)

Note

You can also create OAuth roles using the `databricks_auth` extension with SQL or the REST API. See [Create Postgres roles](<../postgres_roles/_index.md>).

### Create a password role

Password roles use a static Postgres password and are not linked to a Azure Databricks identity. They are useful for applications or tools that require traditional database credentials.

The Lakebase App generates a secure password automatically. Copy it immediately after creation — it is not shown again. If you need a custom password, set it later using SQL. The same optional permissions from the OAuth role apply (`databricks_superuser`, `CREATEDB`, `CREATEROLE`, `BYPASSRLS`). Role names must be valid Postgres identifiers and cannot exceed 63 characters.

To create a password role, navigate to **Roles & Databases** > **Add role** > **Password** tab, enter a role name, configure permissions, click **Add**, and copy the generated password.

![Add role — Password tab](<../../_media/add_role_password_06f496_0bbac8.png>)

## View roles

To view all roles in a branch, navigate to your branch's **Roles & Databases** tab in the Lakebase App.

![Roles list](<../../_media/roles_list_84baf9_b1d6e2.png>)
