---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/02_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces

[← Redact PII before export](<01_Redact_PII_before_export.md>) · [Redact PII from stored OTel traces - Prerequisites →](<03_Redact_PII_from_stored_OTel_traces.md>) · section 2/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

This approach redacts PII in OTel trace spans already stored in Unity Catalog, without modifying your agent. A [Lakeflow pipeline](<../../07_Data_Engineering/ldp.md>) reads new OTel spans incrementally, applies [`ai_mask`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_mask) to mask PII, and writes the results to a separate schema with broader access. A scheduled job handles optional retention cleanup on the raw tables.

This approach works with any OTel traces in Unity Catalog, including traces written by MLflow. See [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>).

![OTel PII redaction overview](<../../_media/otel_pii_overview_1a8fb9_f35908.png>)
