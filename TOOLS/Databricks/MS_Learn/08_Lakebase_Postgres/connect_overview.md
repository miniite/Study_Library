---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/connect_overview"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-overview"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Quickstart

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-overview)

<!-- explainer:start -->
> **From Microsoft Learn** - Quickstart guide for connecting to your Lakebase Postgres project.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-overview](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connect-overview); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Connect to your database using OAuth tokens or Postgres passwords. For managing Lakebase infrastructure (creating projects, branches, computes), see [Project permissions](<manage_project_permissions/_index.md>).

## Choose your authentication method

Before connecting, decide which authentication method works best for your use case:

- **OAuth role:** Authenticate using your Azure Databricks identity with an OAuth token. The project owner can connect immediately. To allow other Azure Databricks identities to use OAuth authentication, create their Postgres roles using the Lakebase UI, SQL, or REST API. See [Create an OAuth role](<postgres_roles/_index.md>).
- **Native Postgres password authentication:** Authenticate using a Postgres role with a traditional database password. See [Create a native Postgres password role](<postgres_roles/_index.md>).

OAuth provides automatic credential expiration and workspace identity integration but requires token rotation for long-running applications. Postgres passwords do not expire or require rotation but lack OAuth's automatic expiration and centralized security management.

![Authentication flow](<../_media/authentication_decision_flow_80dafa_608afc.png>)

## Connect to your database

When connecting over the public internet, if you use a client-side firewall, add the IP addresses used by Lakebase to your allowlist. See [IP addresses and domains for Databricks services](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).

The examples below use `psql`, a standard Postgres client. For more about using psql to connect, see [Connect with psql](<connect_psql.md>). You can also access your database through Databricks Notebooks, the Lakebase SQL Editor, Tables Editor, or third-party tools like pgAdmin and other Postgres-compatible clients. See [Query your data](<query_data.md>) for more options.

Each project contains a default database named `databricks_postgres` that you can connect to. This database is owned by the Postgres role for your Databricks identity (for example, `user@databricks.com`), which is automatically created when you create a project. To create additional Postgres roles, see [Manage Postgres roles](<postgres_roles/_index.md>).

Note

All database connections are subject to a 24-hour idle timeout and 3-day maximum connection life. See [Connection timeouts](<authentication/01_Overview.md#connection-timeouts>).

## Connect with an OAuth role

OAuth roles let you connect using your Azure Databricks identity with token-based authentication. The project owner's OAuth role is created automatically. To allow other Azure Databricks identities to use OAuth authentication, create their Postgres roles using the Lakebase UI, SQL, or REST API. See [Create an OAuth role](<postgres_roles/_index.md>).

To generate OAuth tokens programmatically or for automated workflows, see [Obtain an OAuth token in a user-to-machine flow](<authentication/_index.md>) for interactive sessions or [Obtain an OAuth token in a machine-to-machine flow](<authentication/_index.md>) for service principals.

Important

**OAuth tokens expire after one hour.**

For applications that maintain long-running database connections, you must implement token rotation to automatically refresh credentials before they expire. Without token rotation, your application will lose database connectivity after one hour.

See [Token rotation examples](<authentication/_index.md>) for code examples.

To connect with an OAuth role:

1. From the Lakebase App, select your project and click **Connect**.
2. Select the branch, compute, and database you want to connect to, then select your Azure Databricks identity from the **OAuth roles** section of the **Role** drop-down menu.
3. Copy the `psql` connection snippet to your terminal and enter it.
4. When prompted for a password, click **Copy OAuth token** and enter it as your password:

![Connect modal with the Role drop-down open showing the OAuth roles section](<../_media/connect_oauth_efb00d_653e55.png>)

Note

**Copy OAuth Token** generates a token for your current login identity only, not for service principals or other users. To generate tokens for other identities, use the [CLI or SDK](<authentication/_index.md>).

## Connect with native Postgres password

Native Postgres password authentication lets you connect using a Postgres role with a traditional database password.

To connect with native Postgres password authentication:

1. From the Lakebase App, select your project and click **Connect**.
2. Select the branch, compute, and database you want to connect to, then select a Postgres role from the **Postgres roles** section of the **Role** drop-down menu.
3. Copy the `psql` connection snippet to your terminal and enter it to connect.

![Postgres role connection dialog](<../_media/connect_native_f7e219_9a01e7.png>)

Note

Lakebase includes a built-in connection pooler for native Postgres password roles. To reduce connection overhead for high-throughput applications, see [Use connection pooling](<connection_pooling.md>).

## Additional resources

- [Query your data](<query_data.md>)
- [Manage Postgres roles](<postgres_roles/_index.md>)
- [Manage permissions](<manage_roles_permissions.md>)
- [Learn about authentication](<authentication/_index.md>)
- [Connection strings reference](<connection_strings.md>)
- [Connection pooling](<connection_pooling.md>)
- [Framework examples](<framework_examples.md>)
