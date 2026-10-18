---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/05_Vendor_specific_configuration"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - Vendor-specific configuration

[← Configure resource attributes](<04_Configure_resource_attributes.md>) · [Troubleshooting →](<06_Troubleshooting.md>) · section 5/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Grafana Cloud

You can use the Grafana Cloud UI to obtain the OTLP **endpoint URL** and **authentication** values, then enter them in the Lakebase OpenTelemetry integration as described in [Configure the connection](#configure-the-connection).

**Connections (guided setup with connection tiles)**

1. Sign in to the [Grafana Cloud Portal](https://grafana.com/auth/sign-in/).
2. In Grafana, go to **Connections**, or expand the menu and choose **Add new connection**.
3. Search for **OpenTelemetry (OTLP)**. Follow the on-screen steps: choose **OpenTelemetry SDK**, **Other** as language and infrastructure and **OpenTelemetry Collector** as method.
4. On the **Instrumentation instructions** page, create or choose a token to use for Lakebase OpenTelemetry export.
5. Copy the connection details Grafana provides (`OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_HEADERS`).

**Map Grafana values to Lakebase**

1. **Protocol** — Use **HTTP** unless Grafana or your network requires gRPC. The Grafana Cloud OTLP gateway commonly uses OTLP over HTTP.
2. **Endpoint URL** — Use only the base OTLP URL (the value shown for `OTEL_EXPORTER_OTLP_ENDPOINT` or the gateway URL on the OpenTelemetry page). Don't append `/v1/metrics` or `/v1/logs`; Lakebase adds those paths. Hostnames often follow `https://otlp-gateway-<region>.grafana.net/otlp`; use the exact URL from your stack because region and hostname vary.
3. **Authentication** — Use the method Grafana documents for your token: **Basic** if Grafana gives a username and password (for example instance ID and token), **Bearer** for a bearer token, or **API Key** with a **custom header name** if Grafana specifies a non-default header. For Basic authentication, Grafana might provide a base64-encoded value that you need to decode before using.

For current UI labels, token formats, and architecture guidance, see [Send data to the Grafana Cloud OTLP endpoint](https://grafana.com/docs/grafana-cloud/send-data/otlp/send-data-otlp/) in the Grafana Cloud documentation.

Note

Grafana Cloud navigation and tile names can change between releases. If a control is named differently in your portal, use in-product search or the linked Grafana documentation to find OTLP **endpoint** and **authentication** for your stack.

After data lands in Grafana Cloud, use **Explore** and **Loki** to verify you are receiving metrics and logs.

### Datadog

You can send Lakebase metrics and logs to Datadog using its OTLP ingest endpoint. Datadog works best with **delta temporality** for counters and histograms. Enable the **Delta metrics** option in the Lakebase OpenTelemetry configuration.

**Find your Datadog OTLP endpoint**

The OTLP endpoint URL depends on your Datadog site. Common values:

| Datadog site | OTLP endpoint (HTTP) |
| --- | --- |
| US1 (datadoghq.com) | `https://otlp.datadoghq.com` |
| US3 (us3.datadoghq.com) | `https://otlp.us3.datadoghq.com` |
| US5 (us5.datadoghq.com) | `https://otlp.us5.datadoghq.com` |
| EU1 (datadoghq.eu) | `https://otlp.datadoghq.eu` |
| AP1 (ap1.datadoghq.com) | `https://otlp.ap1.datadoghq.com` |

For other Datadog sites, see [Datadog OTLP ingest](https://docs.datadoghq.com/opentelemetry/setup/otlp_ingest/) in the Datadog documentation.

**Map Datadog values to Lakebase**

1. **Protocol** — Use **HTTP** (OTLP over HTTP on port 4318). Datadog also supports gRPC (port 4317) if required by your network configuration.
2. **Endpoint URL** — Enter the base OTLP URL for your Datadog site (see table above). Don't append `/v1/metrics` or `/v1/logs`; Lakebase adds those paths automatically.
3. **Authentication** — Use **API Key** authentication. Enter your [Datadog API key](https://app.datadoghq.com/organization-settings/api-keys) as the value and set the header name to `DD-API-KEY`.
4. **Delta metrics** — Enable **Delta metrics** under [Advanced options](#advanced-options). Datadog expects delta temporality for counters and histograms. Without this setting, cumulative counters may produce incorrect rate calculations or duplicate counts in Datadog.

After data lands in Datadog, use **Metrics Explorer** to search for `lakebase_` metrics and **Logs** to verify logs are arriving with your configured `service.name`.

Note

Datadog applies its own naming conventions when it ingests OTLP data. For example, it may append `.count` or `.sum` to histogram metrics, or convert dots to underscores. See [Datadog OTLP metric mapping](https://docs.datadoghq.com/opentelemetry/schema_semantics/metrics_mapping/) for details on how metric names are transformed.
