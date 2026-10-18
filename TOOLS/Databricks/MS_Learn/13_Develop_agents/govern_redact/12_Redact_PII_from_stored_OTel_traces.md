---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/12_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Implementation checklist

[← Redact PII from stored OTel traces - Reference architecture](<11_Redact_PII_from_stored_OTel_traces.md>) · [Additional resources →](<13_Additional_resources.md>) · section 12/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Before deploying to production:

- Validate `ai_mask` behavior on VARIANT columns with sample OTel span data.
- Benchmark `ai_mask` throughput to size the pipeline schedule interval.
- Define the allowlisted attribute keys that should skip redaction.
- Set up access control groups: raw access vs. redacted access.
- Configure auto-TTL for raw table retention, or a scheduled `DELETE` and `VACUUM` job for strict deletion timelines.
- Build a monitoring dashboard for pipeline health and redaction coverage.
