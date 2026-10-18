---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/postgres_clients"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-clients"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Postgres clients

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-clients)

<!-- explainer:start -->
> **From Microsoft Learn** - Connect to your Lakebase database using standard Postgres clients
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-clients](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/postgres-clients); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can connect to your Lakebase project using any standard PostgreSQL client or tool. This includes command-line tools like `psql` and GUI applications like pgAdmin and DBeaver.

## Authentication

For the best experience with third-party Postgres clients, we recommend using **native Postgres password authentication**. This method uses traditional Postgres roles with database passwords that don't expire hourly, making them well-suited for client tools and long-running sessions.

Important

OAuth tokens expire after one hour, requiring manual refresh for each session. For interactive tools like pgAdmin and DBeaver, this frequent refresh is impractical. Applications can [implement token rotation](<authentication/_index.md>) to automatically refresh credentials.

Postgres passwords don't expire and work with all PostgreSQL-compatible tools.

Native Postgres passwords are widely supported across all Postgres tools and clients, and they're better suited for applications that cannot refresh credentials frequently. See [Authentication overview](<authentication/01_Overview.md#overview>) for details about authentication methods.

To set up native Postgres password authentication, create a Postgres role with a password. See [Manage Postgres roles](<postgres_roles/_index.md>) for instructions.

## Available clients

Choose the Postgres client that best fits your workflow:

| Client | Description |
| --- | --- |
| [psql](<connect_psql.md>) | PostgreSQL's built-in command-line client for interactive database access. |
| [pgAdmin](<connect_pgadmin.md>) | Graphical administration tool for managing databases and running queries. |
| [DBeaver](<connect_dbeaver.md>) | Universal database management tool supporting multiple database types. |
| [PgHero](<connect_pghero.md>) | Performance monitoring dashboard for identifying slow queries. |

## Connection details

All Postgres clients require the same basic Postgres database connection information, which you can obtain from the Lakebase App:

1. Navigate to the Lakebase App and select your project
2. Click **Connect** to open the database connection modal
3. Select the branch, compute, and database you want to connect to
4. Select a Postgres role (we recommend using a native Postgres role with password authentication)
5. Copy the connection details

The connection information includes:

- **Host**: Your compute endpoint hostname (e.g., `ep-abc-123.databricks.com`)
- **Port**: `5432` (default Postgres port)
- **Database**: Your database name (e.g., `databricks_postgres`)
- **User**: Your Postgres role name
- **Password**: Your Postgres role password

When connecting over the public internet, if you use a client-side firewall, add the IP addresses used by Lakebase to your allowlist. See [IP addresses and domains for Databricks services](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).

For more information about connection strings and authentication, see [Connect to your project](<connect.md>).
