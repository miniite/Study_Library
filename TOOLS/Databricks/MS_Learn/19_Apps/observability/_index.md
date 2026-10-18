---
id: "TOOLS/Databricks/MS_Learn/19_Apps/observability"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/19_Apps"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure telemetry for Databricks Apps

**Learn page, split into 4 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability)

<!-- explainer:start -->
> **From Microsoft Learn** - Send Databricks app traces, logs, and metrics to Unity Catalog tables over OpenTelemetry. Covers setup, instrumentation, queries, limits, and pricing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-apps/observability); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Apps telemetry collects traces, logs, and metrics and persists them to Unity Catalog tables using the OpenTelemetry (OTel) protocol. After you enable app telemetry, Databricks automatically captures system logs and usage events such as user login and direct API requests. You can also add custom instrumentation using the OpenTelemetry SDK for your framework.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Enable app telemetry](<02_Enable_app_telemetry.md>)
3. [Query telemetry data](<03_Query_telemetry_data.md>)
4. [Add custom instrumentation](<04_Add_custom_instrumentation.md>)
