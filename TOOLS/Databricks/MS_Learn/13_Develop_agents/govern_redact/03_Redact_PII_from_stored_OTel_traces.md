---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/03_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Prerequisites

[← Redact PII from stored OTel traces](<02_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - Download the assets →](<04_Redact_PII_from_stored_OTel_traces.md>) · section 3/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Unity Catalog-enabled workspace.
- [AI Functions](<../ai_functions/_index.md>) available through a serverless SQL warehouse or serverless pipeline.
- The [Databricks CLI](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/cli/) authenticated to your workspace.
- OTel trace data in Unity Catalog tables. See [Store OpenTelemetry traces in Unity Catalog](<../trace_unity_catalog/_index.md>).
