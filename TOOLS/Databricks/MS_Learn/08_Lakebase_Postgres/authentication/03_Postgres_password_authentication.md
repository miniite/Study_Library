---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/authentication/03_Postgres_password_authentication"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# About authentication - Postgres password authentication

[← OAuth token authentication](<02_OAuth_token_authentication.md>) · [overview ↑](<_index.md>) · section 3/3 of [About authentication](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/3)** - Learn how to authenticate database connections using OAuth tokens or Postgres passwords, including token rotation and security considerations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/authentication); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

Password connections are disabled by default for new Lakebase projects. To enable them, see [Manage password connections](<../manage_roles/_index.md>).

Native Postgres password authentication uses traditional Postgres roles with passwords. Unlike OAuth tokens, these passwords do not expire after one hour, making them suitable for applications that cannot handle frequent credential rotation.

### When to use Postgres passwords

Use Postgres password authentication when:

- Your application or tool cannot refresh credentials every hour
- You have long-running processes that need stable credentials
- Your client library doesn't support OAuth token rotation
- You need traditional database authentication for compatibility

### How Postgres passwords work

- **Password lifetime**: Passwords do not expire automatically
- **No workspace integration**: Authentication is handled by Postgres, not Azure Databricks workspace authentication
- **Manual management**: Passwords must be manually rotated and distributed to users
- **Connection timeouts still apply**: Even though passwords don't expire, connections are still subject to 24-hour idle timeout and 3-day maximum connection life

### Security considerations

- **Password storage**: Store passwords securely using environment variables or secrets management systems
- **SSL required**: All connections must use SSL (`sslmode=require`)

### Connection pooling

Native Postgres password roles support the built-in PgBouncer connection pooler. The pooler reduces connection overhead for high-throughput applications. See [Use connection pooling](<../connection_pooling.md>).

## Additional resources

- [Quickstart: Connect to your database](<../connect_overview.md>)
- [Manage Postgres roles](<../postgres_roles/_index.md>)
- [Manage permissions](<../manage_roles_permissions.md>)
- [Query your data](<../query_data.md>)
