---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/07_Schema_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Schema changes

[← Query statistics](<06_Query_statistics.md>) · [Postgres logs →](<08_Postgres_logs.md>) · section 7/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Schema changes: what changed, when, and by whom. This is what Genie reads to trace an incident back to a schema change, whether from a deploy or a manual edit.

### ddl\_history

| Column | Type | Description |
| --- | --- | --- |
| `row_position` | LONG | Ordinal position of this row within its batch. |
| `command_tag` | STRING | The type of DDL command, for example `ALTER TABLE`. |
| `object_type` / `object_name` | STRING | The kind and name of the object that changed. |
| `schema_name` | STRING | The Postgres schema the object belongs to. |
| `query_text` | STRING | The full DDL statement. Masked. See [Masked statement text](#masked-statement-text). |
| `duration_ms` | DOUBLE | How long the DDL statement took to run. |
| `userid` / `usename` | LONG / STRING | The connecting role's object ID and name. |
| `application_name` | STRING | The connecting application's name. |
| `backend_pid` | LONG | The backend process ID that ran the statement. |
| `dbid` | LONG | The database's object ID. |
| `search_path` | STRING | The session's search path at the time. |
| `ddl_json` | STRING | A structured, parsed representation of the DDL statement. Masked. See [Masked statement text](#masked-statement-text). |

Note

DDL capture has a real gap: a change made right around a compute resuming from scale-to-zero can be missed. If a schema change doesn't appear here even though you know it happened, that's the most likely reason. See [Limitations](#limitations).
