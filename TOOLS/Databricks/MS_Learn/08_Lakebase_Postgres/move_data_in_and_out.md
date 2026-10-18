---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/move_data_in_and_out"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/move-data-in-and-out"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Move data in and out of Lakebase

**Learn page** · `concept-article` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/move-data-in-and-out)

<!-- explainer:start -->
> **From Microsoft Learn** - Compare the ways to move data in and out of Lakebase: logical replication, Change Data Feed, synced tables, read replicas, and pg\_dump.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/move-data-in-and-out](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/move-data-in-and-out); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase offers several ways to move data, each suited to a different destination and goal. Use this page to choose the right one.

## Compare the methods

| Method | Direction | Destination | Use it when |
| --- | --- | --- | --- |
| [Logical replication](<logical_replication.md>) | In and out | A Postgres database | You migrate an existing Postgres database into Lakebase, replicate between Lakebase databases in different regions, or stream changes to an external Postgres database. |
| [Change Data Feed](<lakebase_cdf/_index.md>) | Out | A Unity Catalog managed Delta table | You want Lakebase changes in the lakehouse for analytics, ETL, or audit. |
| [Synced tables](<sync_tables/_index.md>) | In | A Lakebase Postgres table | You want to serve lakehouse data from Postgres for low-latency reads. |
| [Read replicas](<read_replicas.md>) | Within Lakebase | A read-only compute | You want to scale read traffic without copying data. |
| [pg\_dump and pg\_restore](<pg_dump_restore.md>) | In and out | A Postgres database | You do a one-time copy or a backup, and downtime during the copy is acceptable. |

## A note on the word "replication"

Several Lakebase features use the word replication for different mechanisms. Do not confuse them:

- **Logical replication** copies row-level changes between Postgres databases.
- **Read replicas** serve reads from the same storage as the primary compute. They do not copy data.
- **Disaster recovery** copies a project's data to another region at the storage layer.

## Next steps

- **Migrate into Lakebase**: Replicate an existing Postgres database into Lakebase. See [Replicate data into Lakebase](<logical_replication_subscription.md>).
- **Store changes in the lakehouse**: Capture Lakebase changes as Delta. See [Lakebase Change Data Feed](<lakebase_cdf/_index.md>).
- **Serve lakehouse data**: Sync Unity Catalog tables into Postgres. See [Serve lakehouse data with synced tables](<sync_tables/_index.md>).
