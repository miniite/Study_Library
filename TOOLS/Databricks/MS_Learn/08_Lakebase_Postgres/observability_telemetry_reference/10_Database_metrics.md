---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/10_Database_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Database metrics

[← Compute metrics](<09_Compute_metrics.md>) · [Limitations →](<11_Limitations.md>) · section 10/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Per-database activity: rows changed, transactions, sessions, and vacuum health. This is where table bloat and autovacuum signals live.

### database\_counters

| Column | Type | Description |
| --- | --- | --- |
| `datid` / `datname` | LONG / STRING | The database's object ID and name. |
| `active_time_ms` / `idle_in_transaction_time_ms` / `session_time_ms` | DOUBLE | Time spent active, idle in an open transaction, and connected overall. |
| `deadlocks` | LONG | Number of deadlocks detected. |
| `rows_deleted` / `rows_fetched` / `rows_inserted` / `rows_returned` / `rows_updated` | LONG | Row-level activity for the interval. |
| `sessions_abandoned` / `sessions_established` / `sessions_fatal` / `sessions_killed` | LONG | Session lifecycle counts. |
| `shared_blks_hit` / `shared_blks_read` | LONG | Shared buffer cache activity. |
| `xact_commit` / `xact_rollback` | LONG | Committed and rolled-back transactions. |

### database\_gauges

| Column | Type | Description |
| --- | --- | --- |
| `datid` / `datname` | LONG / STRING | The database's object ID and name. |
| `numbackends` | LONG | Current number of connections to this database. |
| `size` | LONG | The database's on-disk size. |
| `oldest_frozen_xid_age` / `oldest_mxid_age` | LONG | Transaction ID and multixact ID age of the oldest unfrozen row. Rising values are the earliest signal of vacuum falling behind, well before bloat becomes visible in table size. |
