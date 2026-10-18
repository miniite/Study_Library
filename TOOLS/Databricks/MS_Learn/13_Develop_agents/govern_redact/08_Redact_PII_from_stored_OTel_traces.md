---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/08_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - What gets redacted

[← Redact PII from stored OTel traces - PII redaction parameters](<07_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - Retention and access control →](<09_Redact_PII_from_stored_OTel_traces.md>) · section 8/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The pipeline applies `ai_mask` to the following fields:

| Table | Fields redacted |
| --- | --- |
| Spans | `attributes`, `events`, `resource.attributes` |
| Logs | `body`, `attributes`, `resource.attributes` |
| Annotations | Passthrough — no PII expected |

Non-PII fields are preserved unchanged: trace IDs, span IDs, timestamps, service names, and status codes.

`ai_mask` is LLM-backed and handles varied PII formats without requiring a separate pattern per variation — for example, phone numbers in `(555) 123-4567`, `555.123.4567`, or `+1 555-123-4567` are all recognized.
