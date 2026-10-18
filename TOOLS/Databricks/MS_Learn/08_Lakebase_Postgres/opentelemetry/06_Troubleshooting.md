---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/06_Troubleshooting"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - Troubleshooting

[← Vendor-specific configuration](<05_Vendor_specific_configuration.md>) · [overview ↑](<_index.md>) · section 6/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- **No data** — Confirm the OTLP URL, protocol, and credentials. Confirm the compute is not scaled to zero. Run a test query to wake the compute.
- **HTTP 404 on export** — Often means the backend doesn't accept OTLP at `{base}/v1/metrics` or `{base}/v1/logs`. Confirm vendor docs or use path overrides if your platform uses non-standard paths.
- **Validation errors when saving** — The product can test reachability of the OTLP endpoint. If validation fails, check firewall and TLS requirements, verify region URLs, and confirm that the backend supports OTLP HTTP or gRPC as selected.

For in-product metrics without external export, see [Metrics dashboard](<../metrics/_index.md>). For client-only tools that connect over Postgres, see [External monitoring tools](<../external_monitoring_tools.md>).

## Next steps

- **Monitor Lakebase projects**: Track performance, resource usage, and query analysis with built-in and external tools. See [Observability](<../monitor.md>).
- **View metrics**: Check CPU, memory, connections, and database statistics in the in-product metrics dashboard. See [Metrics dashboard](<../metrics/_index.md>).
- **Connect external monitoring tools**: Monitor your database with pgAdmin or PgHero using standard Postgres protocols. See [External monitoring tools](<../external_monitoring_tools.md>).
