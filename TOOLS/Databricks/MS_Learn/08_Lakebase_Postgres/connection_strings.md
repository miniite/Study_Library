---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/connection_strings"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connection-strings"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Connection strings

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connection-strings)

<!-- explainer:start -->
> **From Microsoft Learn** - Understanding Lakebase connection strings, formats, and configuration
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connection-strings](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/connection-strings); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A Lakebase connection string includes the role, hostname, and database name. For native Postgres password authentication, the connection string also includes the password. For OAuth authentication, you provide an OAuth token in place of a password. See [Obtain an OAuth token](<authentication/_index.md>).

## Connection string format

**OAuth authentication:**

```
postgresql://your-email@example.com@ep-abc-123.databricks.com/databricks_postgres?sslmode=require
             ^                      ^                         ^
       role -|                      |- hostname               |- database
```

**Native Postgres password authentication:**

```
postgresql://role_name:password@ep-abc-123.databricks.com/databricks_postgres?sslmode=require
             ^         ^        ^                         ^
       role -|         |        |- hostname               |- database
                       |
                       |- password
```

Note

The hostname includes the compute's **UID**, a system-generated identifier with an `ep-` prefix (for example, `ep-abc-123`). This is different from the compute name you provide when creating the compute. See [Compute identifiers](<manage_computes/_index.md>).

If you use connection pooling, the hostname format is different. See [Use connection pooling](<connection_pooling.md>).

## Connection string components

You can configure Postgres either with separate environment variables or with a single `DATABASE_URL`, depending on what your application or framework expects.

**To use individual components:**

```bash
PGHOST=ep-abc-123.databricks.com
PGDATABASE=databricks_postgres
PGUSER=role_name
PGPASSWORD=<your-password-or-oauth-token>
PGPORT=5432
```

**To use a single environment variable:**

```bash
DATABASE_URL="postgresql://role_name:password@ep-abc-123.databricks.com/databricks_postgres?sslmode=require"
```

## Connection security

- **SSL/TLS encryption**: Lakebase requires that all connections use SSL/TLS encryption. The `sslmode=require` parameter enforces this requirement. All connection strings provided in the Lakebase App include this parameter by default.

## Port

Lakebase uses the default Postgres port, **5432**.

## Network configuration

When connecting to your Lakebase database, consider these network requirements:

- **Classic compute connections:** To connect Classic compute to PostgreSQL, open TCP port 5432 in your network security group to your workspace IP ACL address or range.
- **Client-side firewalls:** If you have a client-side firewall, add the IP address used by Lakebase to your allowlist. To view IP addresses by region, see [IP addresses and domains for Azure Databricks services and assets](https://learn.microsoft.com/en-us/azure/databricks/resources/ip-domain-region).

## Next steps

- [Quickstart: Connect to your database](<connect_overview.md>)
- [Framework examples](<framework_examples.md>)
- [Learn about authentication](<authentication/_index.md>)
