---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/04_Session_activity"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Session activity

[← Columns common to every table](<03_Columns_common_to_every_table.md>) · [Query plans →](<05_Query_plans.md>) · section 4/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A snapshot of every active backend, sampled continuously. This is the same pattern as AWS Performance Insights or Oracle's Active Session History (ASH): if a session is doing anything, including waiting, it shows up here.

### active\_session\_history

| Column | Type | Description |
| --- | --- | --- |
| `sample_seq` | LONG | Ordinal position of this sample within its batch. |
| `pid` | LONG | The backend's process ID. |
| `datid` | LONG | The database's object ID. |
| `userid` | LONG | The connecting role's object ID. |
| `queryid` | LONG | Identifies the query being run. Matches `queryid` in `pg_stat_statements_counters`. |
| `wait_event_info` | LONG | Internal encoding of the wait event. |
| `wait_event_type` | STRING | The wait event's category, for example `Timeout` or `Lock`. |
| `wait_event` | STRING | The specific wait event, for example `PgSleep`. |
| `backend_state` | LONG | The backend's state, for example active or idle. |
| `backend_type` | LONG | The type of backend process. |
| `xact_age_ms` | LONG | How long the current transaction has been open. |
| `query_age_ms` | LONG | How long the current query has been running. |
| `blocking_pid` | LONG | The PID of a session blocking this one, if any. |
| `leader_pid` | LONG | The PID of the parallel query leader, if this backend is a parallel worker. |
| `flags` | LONG | Internal status flags. |
| `plan_fingerprint` | LONG | Links to a specific plan shape in `plan_history`. |
| `appname_hash` | LONG | A hash of the connecting application's name. |

## Wait events

Aggregated wait-event counts and time, complementing the per-sample view in `active_session_history`.

### wait\_event\_counters

| Column | Type | Description |
| --- | --- | --- |
| `wait_event_id` | LONG | Internal encoding of the wait event. |
| `wait_class_name` | STRING | The wait event's category. |
| `wait_event_name` | STRING | The specific wait event. |
| `wait_event_count` | LONG | How many times this wait event occurred in the interval. |
| `wait_event_time` | DOUBLE | Total time spent in this wait event during the interval. |
