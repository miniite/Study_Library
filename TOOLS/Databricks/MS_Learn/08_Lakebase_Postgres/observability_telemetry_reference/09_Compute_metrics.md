---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/observability_telemetry_reference/09_Compute_metrics"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Lakebase telemetry in system tables - Compute metrics

[← Postgres logs](<08_Postgres_logs.md>) · [Database metrics →](<10_Database_metrics.md>) · section 9/11 of [Lakebase telemetry in system tables](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/11)** - Reference for the telemetry Lakebase captures into the system.lakebase system tables: how capture works, who can read it, and every table and column.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/observability-telemetry-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Compute-level resource usage: CPU, memory, disk and network I/O, and the local file cache (LFC), Lakebase's compute-side cache in front of the pageserver.

### compute\_counters

| Column | Type | Description |
| --- | --- | --- |
| `backpressure_throttling_seconds` | DOUBLE | Time the storage layer spent throttling writes in this interval. A non-zero value means write volume exceeded what storage can absorb. |
| `host_busiest_cpu_seconds` / `host_cpu_seconds` | DOUBLE | CPU time consumed, for the busiest core and in total. |
| `host_disk_read_bytes` / `host_disk_written_bytes` | DOUBLE | Disk I/O volume. |
| `host_network_receive_bytes` / `host_network_transmit_bytes` | DOUBLE | Network I/O volume. |
| `lfc_evictions` / `lfc_hits` / `lfc_misses` / `lfc_writes` | LONG | Local file cache activity for this interval. |
| `replica_lfc_redo_evictions` | LONG | Local file cache evictions caused by replica redo, if this compute is a read replica. |

### compute\_gauges

| Column | Type | Description |
| --- | --- | --- |
| `current_lsn` | LONG | The current write-ahead log position. |
| `replica_wal_replay_lsn` / `replica_wal_receive_lsn` | LONG | WAL replay and receive positions, if this compute is a read replica. |
| `max_connections` | LONG | The configured connection limit. |
| `lfc_working_set_size_5m` / `lfc_working_set_size_15m` / `lfc_working_set_size_60m` | LONG | Estimated working set size over the last 5, 15, and 60 minutes. |
| `lfc_size_limit` / `lfc_allocated` / `lfc_used` | LONG | Local file cache capacity and current usage. |
| `total_size_limit` / `total_size` | LONG | Overall storage capacity and current usage. |
| `replication_lag_bytes` / `replication_lag_time_ms` | LONG / DOUBLE | Replication lag, if this compute is a read replica. |
| `host_logical_cpus` / `host_memory_total_bytes` | DOUBLE | The compute's provisioned CPU and memory. |
