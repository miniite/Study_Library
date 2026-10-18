---
id: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres/opentelemetry"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/08_Lakebase_Postgres"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# OpenTelemetry export

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry)

<!-- explainer:start -->
> **From Microsoft Learn** - Export Lakebase Postgres metrics and logs to an OpenTelemetry Protocol (OTLP) endpoint for your observability backend.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry](https://learn.microsoft.com/en-us/azure/databricks/oltp/projects/opentelemetry); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Beta](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

The OpenTelemetry integration sends Lakebase Postgres **metrics** and **logs** to any destination that accepts data using the [OpenTelemetry Protocol (OTLP)](https://opentelemetry.io/docs/specs/otlp/). You can use Grafana Cloud, New Relic, Datadog OTLP ingest, Honeycomb, or another OTLP-compatible backend.

This page describes how the integration works in [Lakebase](<../projects.md>) projects, how it relates to your Azure Databricks workspace and the Lakebase App, and how to configure and verify export.

## Sections (read in order)

1. [How it works](<01_How_it_works.md>)
2. [Open the OpenTelemetry configuration](<02_Open_the_OpenTelemetry_configurati.md>)
3. [Configure the connection](<03_Configure_the_connection.md>)
4. [Configure resource attributes](<04_Configure_resource_attributes.md>)
5. [Vendor-specific configuration](<05_Vendor_specific_configuration.md>)
6. [Troubleshooting](<06_Troubleshooting.md>)
