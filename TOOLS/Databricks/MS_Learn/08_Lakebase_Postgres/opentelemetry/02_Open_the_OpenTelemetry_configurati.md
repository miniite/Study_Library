---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry/02_Open_the_OpenTelemetry_configurati"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export - Open the OpenTelemetry configuration

[← How it works](<01_How_it_works.md>) · [Configure the connection →](<03_Configure_the_connection.md>) · section 2/6 of [OpenTelemetry export](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

1. Open the **Lakebase App** for your workspace and select your project.
2. Go to **Settings** for the project, then go to **Integrations**. The OpenTelemetry integration is available in the **Integrations** section.
3. Alternatively, from the **Monitoring** page, select **Export telemetry** to open the project settings where you configure OpenTelemetry.

![Lakebase project settings page showing the Integrations section with the OpenTelemetry integration card.](<../../_media/integrations_otel_445de6_f223fc.png>)

Configure connection protocol, endpoint, authentication, optional path overrides, and [resource attributes](#configure-resource-attributes) in the form.

![Lakebase OpenTelemetry configuration form showing protocol, endpoint, authentication, and resource attribute fields.](<../../_media/integrations_otel_config_form_2f6c91_4178a1.png>)

## Select data to export

Choose one or both:

- **Metrics** — Host and SQL/database metrics as described above.
- **Postgres logs** — Log stream for observability and troubleshooting.
