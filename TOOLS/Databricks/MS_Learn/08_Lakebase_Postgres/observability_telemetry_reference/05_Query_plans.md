---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/05_Query_plans"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Query plans

[← Session activity](<04_Session_activity.md>) · [Query statistics →](<06_Query_statistics.md>) · section 5/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A per-execution record of query plans, including the full plan and Neon-specific storage stats. This is the most detailed table, and typically where a slow-query investigation ends up.

### plan\_history

| Column | Type | Description |
| --- | --- | --- |
| `row_position` | LONG | Ordinal position of this row within its batch. |
| `analyze_enabled` | BOOLEAN | Whether the plan includes actual execution statistics (`EXPLAIN ANALYZE`), not just estimates. |
| `buffers_enabled` | BOOLEAN | Whether the plan includes buffer usage statistics. |
| `query_hash` | STRING | Hash identifying the query text. |
| `queryid` | LONG | Identifies the query. Matches `queryid` in `pg_stat_statements_counters` and `active_session_history`. |
| `duration_ms` | DOUBLE | How long the query took to run. |
| `total_cost` | DOUBLE | The planner's estimated cost for the query. |
| `plan_rows` | LONG | The planner's estimated row count. |
| `actual_rows` | LONG | The actual row count returned. |
| `plan_fingerprint` | LONG | Identifies this specific plan shape. Matches `plan_fingerprint` in `active_session_history`. |
| `lock_wait_time_ms` | DOUBLE | Time spent waiting on locks. |
| `planning_time_ms` | DOUBLE | Time spent planning the query, separate from execution. |
| `shared_blks_hit` / `shared_blks_read` / `shared_blks_dirtied` / `shared_blks_written` | LONG | Shared buffer cache activity for this execution. |
| `local_blks_hit` / `local_blks_read` / `local_blks_dirtied` / `local_blks_written` | LONG | Local buffer activity, for temporary tables. |
| `temp_blks_read` / `temp_blks_written` | LONG | Temporary file activity, for example from a large sort or hash. |
| `neon_getpage_count` | LONG | Number of page requests sent to the pageserver. |
| `neon_file_cache_hits` | LONG | Number of pages served from the local file cache instead of the pageserver. |
| `neon_getpage_wait_us` | LONG | Time spent waiting on pageserver page requests, in microseconds. |
| `backend_pid` | LONG | The backend process ID that ran this query. |
| `lock_wait_count` | LONG | Number of times this execution waited on a lock. |
| `userid` / `dbid` | LONG | The connecting role's and database's object IDs. |
| `query_text` | STRING | The query text. Masked. See [Masked statement text](#masked-statement-text). |
| `plan_json` | STRING | The full query plan, as JSON. Masked. See [Masked statement text](#masked-statement-text). |
| `usename` / `datname` | STRING | The connecting role's and database's names. |
| `application_name` / `client_addr` | STRING | The connecting application's name and client address. |
| `wait_events` | STRING | Wait events observed during this execution. |
| `parameters` | STRING | Bind parameters used in the query, if any. Masked. See [Masked statement text](#masked-statement-text). |
| `blocking_pids` | STRING | PIDs of sessions that blocked this execution, if any. |
| `neon_branch_id` / `neon_endpoint_id` / `neon_timeline_id` | STRING | Internal Neon identifiers for the branch, endpoint, and timeline. |
| `cpu_user_time_ms` / `cpu_sys_time_ms` | DOUBLE | CPU time consumed by this execution, split into user and system time. |
| `voluntary_csw` / `involuntary_csw` | LONG | Context switches during this execution. |
| `trace_id` / `span_id` / `trace_flags` / `service_name` | STRING / STRING / LONG / STRING | OpenTelemetry-style tracing identifiers, if the query was part of a traced request. |
| `timeline_id` | LONG | Internal timeline identifier. |
| `truncated` | BOOLEAN | Whether this row's data (for example, a large plan) was truncated before being written. |
