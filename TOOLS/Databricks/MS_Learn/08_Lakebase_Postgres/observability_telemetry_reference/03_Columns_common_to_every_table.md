---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/03_Columns_common_to_every_table"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Columns common to every table

[← Access](<02_Access.md>) · [Session activity →](<04_Session_activity.md>) · section 3/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Every table below includes these columns, which identify where a row came from:

| Column | Type | Description |
| --- | --- | --- |
| `project_id` | STRING | The Lakebase project the row came from. |
| `branch_id` | STRING | The branch the row came from. |
| `endpoint_id` | STRING | The compute endpoint the row came from. |
| `compute_id` | STRING | The specific compute instance. This changes when a compute scales to zero and resumes. |
| `ts` | TIMESTAMP | When the row was recorded. |
| `compute_mode` | STRING | The compute's mode at the time, for example read-write or read-only. |

Tables with names ending in `_counters` also include a `previous_ts` column, marking the start of the interval a row's values accumulated over. These are cumulative values for that interval, not point-in-time readings. Tables ending in `_gauges` are point-in-time readings instead, and have no `previous_ts`.

The tables below list only the columns beyond these common ones.
