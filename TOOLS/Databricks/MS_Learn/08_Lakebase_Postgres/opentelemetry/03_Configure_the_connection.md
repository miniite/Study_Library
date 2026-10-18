---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/03_Configure_the_connection"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - Configure the connection

[← Open the OpenTelemetry configuration](<02_Open_the_OpenTelemetry_configurati.md>) · [Configure resource attributes →](<04_Configure_resource_attributes.md>) · section 3/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. **Protocol** — For most vendors, **HTTP** (OTLP over HTTP, typically on port 4318) is recommended. Use **gRPC** (typically port 4317) if your backend or network requires it.
2. **Endpoint URL** — Enter the **base URL** of your collector or vendor OTLP ingest endpoint **without** appending `/v1/metrics` or `/v1/logs`. The collector appends the standard OTLP paths:

   - `/v1/metrics` for metrics
   - `/v1/logs` for logs

   **Examples:**

   - **Grafana Cloud**: use the OTLP gateway URL for your stack (often `https://otlp-gateway-<region>.grafana.net/otlp`). See Grafana Cloud OpenTelemetry documentation for your region.
   - **Datadog**: use the OTLP ingest URL for your site as described in [Datadog OpenTelemetry setup](https://docs.datadoghq.com/opentelemetry/setup/otlp_ingest/).

   Note

   If your platform expects metrics or logs on non-standard paths, use the optional **endpoint overrides** in the form (for example, custom paths for metrics or logs). Only set overrides when your vendor documentation requires it.
3. **Authentication**

   - **Bearer** — Bearer token (some vendors use a license or ingest token).
   - **Basic** — Username and password.
   - **API Key** — API key value; you can set a **custom header name** if your backend expects something other than the default (some providers use vendor-specific header names).

## Advanced options

- **Delta metrics** — Some backends expect delta temporality instead of cumulative counters. If your platform requires it, enable the option to convert cumulative metrics to delta temporality.
