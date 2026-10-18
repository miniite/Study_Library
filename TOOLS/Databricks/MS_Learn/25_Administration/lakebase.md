---
id: "TOOLS/Databricks/MS_Learn/25_Administration/lakebase"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lakebase"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase system table reference

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lakebase)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn about the system.lakebase system tables, which capture Lakebase Postgres observability telemetry such as session history and query plans.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lakebase](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/lakebase); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

The Lakebase system tables are in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

Lakebase captures its observability telemetry into the `system.lakebase` schema. When the **Lakebase Observability in System Tables** preview is on for your workspace, Lakebase writes telemetry to these tables automatically. You don't create a configuration or choose a destination for it. Advanced Postgres telemetry is the first data to land here. The tables below list what each one holds.

For the detailed column reference for each table, see [Lakebase telemetry in system tables](<../08_Lakebase_Postgres/observability_telemetry_reference/_index.md>).

## Requirements

- The **Lakebase Observability in System Tables** preview enabled for your workspace. A workspace admin can turn it on from the [Previews page](<manage_previews.md>).
- A Lakebase project on AWS or Azure.

## Available tables

The `system.lakebase` schema contains the following tables:

| Table | Description |
| --- | --- |
| `active_session_history` | Sampled snapshots of active Postgres backend state, including what each session is running and waiting on. |
| `wait_event_counters` | Per-window counts and durations for Postgres wait events. |
| `plan_history` | Captured query executions and their plans. |
| `pg_stat_statements_counters` | Per-window execution statistics for normalized statements. |
| `ddl_history` | Captured top-level DDL and schema-change events. |
| `database_counters` | Per-window Postgres database counter deltas. |
| `database_gauges` | Point-in-time Postgres database values. |
| `compute_counters` | Per-window compute and host counter deltas. |
| `compute_gauges` | Point-in-time compute capacity and health values. |
| `postgres_logs` | Structured Postgres log events. |

**Table path**: These tables are located in the `system.lakebase` schema, for example `system.lakebase.active_session_history`.

For the full column reference for each table, see [Lakebase telemetry in system tables](<../08_Lakebase_Postgres/observability_telemetry_reference/_index.md>).

## Retention

The `system.lakebase` tables retain 7 days of data.

## Access

Access to system tables is governed by Unity Catalog. Users with both the account admin and metastore admin roles can read the `system.lakebase` tables and manage access to them. See [Manage privileges in Unity Catalog](<../27_Unity_Catalog/manage_privileges/_index.md>).

Access applies at the schema level, so a user who can read `system.lakebase` sees telemetry for every project in the account. A user with access queries the telemetry the way they would any Unity Catalog table.

## Related

- [Lakebase telemetry in system tables](<../08_Lakebase_Postgres/observability_telemetry_reference/_index.md>)
- [Observability](<../08_Lakebase_Postgres/monitor.md>)
