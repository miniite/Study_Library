---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/01_Requirements_What_gets_captured"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Requirements + What gets captured

[← overview](<_index.md>) · [Access →](<02_Access.md>) · section 1/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- The **Lakebase Observability in System Tables** preview enabled for your workspace.
- A Lakebase project on AWS or Azure. See [Get a Postgres database](<../get_started.md>).

Lakebase records the signals you need to explain a slow or failing database, across the following tables:

| What's captured | Table name |
| --- | --- |
| Active sessions and wait events | `system.lakebase.active_session_history`, `system.lakebase.wait_event_counters` |
| Query plans and per-query execution stats | `system.lakebase.plan_history`, `system.lakebase.pg_stat_statements_counters` |
| Schema changes: what changed, when, and by whom | `system.lakebase.ddl_history` |
| Database statistics: size, rows read and modified, and session counts | `system.lakebase.database_counters`, `system.lakebase.database_gauges` |
| Compute resource usage: CPU, memory, cache, connections | `system.lakebase.compute_counters`, `system.lakebase.compute_gauges` |
| Raw Postgres log messages, including the error behind a failure | `system.lakebase.postgres_logs` |

Records are retained for 7 days. The rest of this page documents every column in each table. For where these tables sit among the other system tables, see [Lakebase system table reference](<../../25_Administration/lakebase.md>).
