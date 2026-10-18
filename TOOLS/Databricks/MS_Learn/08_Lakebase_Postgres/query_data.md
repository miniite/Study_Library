---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/query_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query your data

**Learn page** · `how-to` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to query and work with data in your Lakebase Postgres database using various tools and interfaces.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-data](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/query-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Learn how to query and work with data in your Lakebase Postgres database. Lakebase provides several methods to access and query your data, each suited for different use cases and workflows.

Note

Before querying, make sure you've [connected to your database](<connect.md>) and [obtained an OAuth token for authentication](<authentication/_index.md>).

## Query methods

Lakebase provides multiple ways to query your data:

| Method | Description |
| --- | --- |
| [Query from Lakebase SQL Editor](<sql_editor.md>) | Query directly from the Lakebase App with Postgres-native features and meta-commands. |
| [Query from SQL editor in the workspace](<query_sql_editor.md>) | Query with visualizations, dashboards, and collaboration. Connect directly or via Unity Catalog. |
| [Managing data with the tables editor](<table_editor.md>) | Visually manage data and schemas with an interactive interface. |
| [Postgres clients](<postgres_clients.md>) | Connect using standard Postgres clients like psql, DBeaver, and pgAdmin. |
| [Querying data at a point in time](<point_in_time_branching.md>) | Query your database as it existed at any point in the past using historical branches. |

Note

The **Lakebase SQL Editor** runs queries directly on your Lakebase database and includes Postgres-native features like `EXPLAIN`/`ANALYZE` and meta-commands. The **SQL Editor (Lakehouse)** offers two ways to query: (1) connect directly to Lakebase compute for full read-write access, or (2) [register your database in Unity Catalog](<register_uc/_index.md>) for read-only access with federated queries. Both methods provide collaboration features, visualizations, and scheduled queries.
