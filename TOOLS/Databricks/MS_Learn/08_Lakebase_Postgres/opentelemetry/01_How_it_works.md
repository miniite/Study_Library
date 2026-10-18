---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/01_How_it_works"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - How it works

[← overview](<_index.md>) · [Open the OpenTelemetry configuration →](<02_Open_the_OpenTelemetry_configurati.md>) · section 1/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Lakebase runs a managed OpenTelemetry Collector for your project. The collector scrapes compute metrics, receives logs from your computes, and forwards them to the OTLP **endpoint** that you configure. Data reflects [branches](<../branches/_index.md>) and [computes](<../manage_computes/_index.md>) in your project: metrics and logs are associated with the active computes that serve your endpoints.

Note

If [scale to zero](<../scale_to_zero.md>) suspends a compute, that compute doesn't emit metrics or logs until it runs again. You may see gaps during idle periods. To send data after setup, ensure computes are active—for example by running a query from the [SQL editor](<../sql_editor.md>) or your application.

### Metrics

Exported metrics include:

- **Host / compute metrics** — CPU and memory usage for the compute.
- **SQL and database metrics** — Connection counts, database size, replication delay, row activity, and related database statistics. These metric names are exported with a `lakebase_` prefix (for example, `lakebase_connection_counts`).

Together, these match what you see in the in-product [metrics dashboard](<../metrics/_index.md>), exported in OTLP form.

### Exported metric names

The managed collector only forwards metrics that match its scrape and filter rules. **Host** metrics keep their original Prometheus-style names. **PostgreSQL** metrics have a **`lakebase_`** prefix on export. Your observability backend may still add or change suffixes (for example `_total`) when it converts OTLP to another format.

| Category | Included names (as sent toward OTLP) |
| --- | --- |
| **Host / compute** | Series whose names match `host_load*`, `host_cpu_seconds*`, and `host_memory*` (regular expression `^host_(load\|cpu_seconds\|memory).+`). Examples include `host_cpu_seconds_total` (CPU time by `mode`, for example `idle` vs non-idle), `host_memory_total_bytes`, `host_memory_available_bytes`, and `host_memory_cached_bytes`. Additional matching series may appear if the compute exposes them. |
| **Connections** | `lakebase_connection_counts` (labels include `datname` and session `state`, for example `active`). |
| **Database size and limits** | `lakebase_db_total_size`, `lakebase_max_cluster_size`, and `lakebase_pg_stats_userdb`. The `lakebase_pg_stats_userdb` series uses a **`kind`** label for the statistic (for example database size, row counts, deadlocks) — see the same dimensions as the in-product [metrics dashboard](<../metrics/_index.md>). |
| **Replication** | `lakebase_replication_delay_bytes`, `lakebase_replication_delay_seconds`, and any other series whose original name matched `replication_delay_*`. |
| **Local file cache (LFC)** | Every series whose original name started with `lakebase_lfc_*`. Examples include `lakebase_lfc_hits`, `lakebase_lfc_misses`, `lakebase_lfc_cache_size_limit`, and `lakebase_lfc_approximate_working_set_size_windows`. |

### Logs

When enabled, logs (errors, warnings, connection-related events, and similar messages) are forwarded to your OTLP logs pipeline. Your configured **`service.name`** resource attribute identifies the logical service for logs in the backend.

## Prerequisites

- A Lakebase project and access to the Lakebase App from your Azure Databricks workspace. See [Get started with Lakebase Postgres](<../get_started.md>).
- A supported OTLP-capable observability backend and its **base URL**, plus **credentials** (API key, bearer token, or basic auth).
- Network path from Databricks-managed infrastructure to your OTLP endpoint (for example, a public HTTPS endpoint, or a collector reachable from your cloud environment).
