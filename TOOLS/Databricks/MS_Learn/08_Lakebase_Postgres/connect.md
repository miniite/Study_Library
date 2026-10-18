---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/connect"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connect to your database

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to connect to your Lakebase Postgres project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn how to connect to your database using various clients and authentication methods. For managing Lakebase infrastructure (creating projects, branches, computes), see [Project permissions](<manage_project_permissions/_index.md>).

## Connection basics

| Topic | Description |
| --- | --- |
| [Connection quickstart](<connect_overview.md>) | Connect with OAuth or Postgres passwords. |
| [Connection strings](<connection_strings.md>) | Connection string formats, components, and network configuration. |
| [Connection pooling](<connection_pooling.md>) | Reduce connection overhead with the built-in PgBouncer pooler. |
| [Framework examples](<framework_examples.md>) | Code examples for Python, JavaScript, .NET, Go, and other languages. |
| [Authentication](<authentication/_index.md>) | OAuth tokens, Postgres passwords, token rotation, and connection timeouts. |

## Roles and permissions

Set up database access by creating Postgres roles and granting permissions:

| Topic | Description |
| --- | --- |
| [Manage Postgres roles](<postgres_roles/_index.md>) | Create OAuth and password-based Postgres roles for database access. |
| [Manage permissions](<manage_roles_permissions.md>) | Grant database permissions to Postgres roles using SQL GRANT commands. |

Note

Postgres roles control **database access** (who can query data). For **project permissions** (who can manage infrastructure), see [Manage project permissions](<manage_project_permissions/_index.md>).

## Connect an application

| Topic | Description |
| --- | --- |
| [Build applications](<build_applications.md>) | Azure Databricks Apps or external applications using Postgres drivers. |
| [Data API](<data_api/_index.md>) | Access your database over HTTP using a PostgREST-compatible REST interface. No Postgres driver required. |

## Postgres clients

Connect to your database using standard PostgreSQL client tools:

| Client | Description |
| --- | --- |
| [psql](<connect_psql.md>) | PostgreSQL's built-in command-line client for interactive database access. |
| [pgAdmin](<connect_pgadmin.md>) | Graphical administration tool for managing databases and running queries. |
| [DBeaver](<connect_dbeaver.md>) | Universal database tool supporting multiple database types. |

For more information about using Postgres clients, see [Postgres clients](<postgres_clients.md>).

## Built-in tools

Use Lakebase's built-in tools to query and manage your database:

| Tool | Description |
| --- | --- |
| [SQL Editor](<sql_editor.md>) | Run queries and manage database objects using the web-based SQL editor. |
| [Tables editor](<table_editor.md>) | View, edit, and manage data and schemas through a visual interface. |

## Private connectivity

| Topic | Description |
| --- | --- |
| [Private Link for Lakebase](<private_link.md>) | Connect to Lakebase over a private network without traversing the public internet. |

## Additional resources

- [Query your data](<query_data.md>)
- [Manage Postgres roles](<postgres_roles/_index.md>)
- [Manage permissions](<manage_roles_permissions.md>)
