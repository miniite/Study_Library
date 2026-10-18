---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/08_Postgres_logs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Postgres logs

[← Schema changes](<07_Schema_changes.md>) · [Compute metrics →](<09_Compute_metrics.md>) · section 8/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Raw Postgres log messages, including the specific error behind a failure.

### postgres\_logs

| Column | Type | Description |
| --- | --- | --- |
| `sample_seq` | LONG | Ordinal position of this row within its batch. |
| `elevel` | LONG | Internal log level encoding. |
| `severity` | STRING | The log severity, for example `ERROR` or `LOG`. |
| `sqlstate` | STRING | The Postgres SQLSTATE error code, for example `42703` for an undefined column. |
| `backend_pid` / `leader_backend_pid` | LONG | The backend process ID, and its parallel query leader's PID if applicable. |
| `userid` / `usename` | LONG / STRING | The connecting role's object ID and name. |
| `datid` / `datname` | LONG / STRING | The database's object ID and name. |
| `application_name` / `client_addr` | STRING | The connecting application's name and client address. |
| `schema_name` / `table_name` / `column_name` / `constraint_name` / `datatype_name` | STRING | The schema, table, column, constraint, or data type referenced by the error, when Postgres has one. |
| `funcname` | STRING | The function the error occurred in, if applicable. |
| `filename` / `lineno` | STRING / LONG | The Postgres source file and line the error originated from. |
| `message` | STRING | The log message text. |
| `detail` / `hint` / `context` | STRING | Additional detail, a suggested fix, and the error's context, when Postgres has them. |
| `internalquery` | STRING | An internally generated query related to the error, if applicable. |
| `statement` | STRING | The statement that triggered this log entry. Masked. See [Masked statement text](#masked-statement-text). |
| `truncated_mask` | LONG | Indicates which fields, if any, were truncated before being written. |

Note

The structured `schema_name`, `table_name`, and `column_name` fields aren't populated for every error type. A plain "column does not exist" parse error (`SQLSTATE 42703`), for example, leaves them empty even though `message` names the column directly. Don't rely on these fields being populated. Check `message` first.
