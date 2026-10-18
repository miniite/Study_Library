---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/remote_queries/03_Create_a_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query external databases using the remote_query function - Create a connection

[← Requirements](<02_Requirements.md>) · [Use the `remote_query` function →](<04_Use_the_remote_query_function.md>) · section 3/6 of [Query external databases using the remote_query function](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Learn how to use the remote\_query table-valued function to run SQL queries directly on external databases using their native syntax.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries](https://learn.microsoft.com/en-us/azure/databricks/query-federation/remote-queries); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To use the `remote_query` function, you first need to create a Unity Catalog connection to your external database. If you already have a connection created for query federation, you can reuse it.

The `remote_query` function supports connections to the following connection types:

- [MySQL](<../mysql/_index.md>)
- [PostgreSQL](<../postgresql/_index.md>)
- [Teradata](<../teradata/_index.md>)
- [Oracle](<../oracle/_index.md>)
- [Amazon Redshift](<../redshift/_index.md>)
- [Snowflake](<../snowflake.md#connection>)
- [Microsoft SQL Server](<../sql_server/_index.md>)
- [Google BigQuery](<../bigquery/_index.md>)
- [JDBC](<../jdbc_connection/_index.md>)

For information about managing existing connections, see [Manage connections for Lakehouse Federation](<../connections.md>).

## Grant connection access

To use the `remote_query` function, you must have the `USE CONNECTION` privilege on the connection (or the `MANAGE` privilege on single-user clusters).

```sql
GRANT USE CONNECTION ON CONNECTION <connection-name> TO <user-or-group>;
```
