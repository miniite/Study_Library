---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/04_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Download the assets

[← Redact PII from stored OTel traces - Prerequisites](<03_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - Deploy the solution →](<05_Redact_PII_from_stored_OTel_traces.md>) · section 4/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Download these files and import them into your workspace:

| File | Description |
| --- | --- |
| [deploy\_notebook.py](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/deploy_notebook.py) | Guided deployment notebook — interactive alternative to `deploy.sh`. |
| [deploy.sh](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/deploy.sh) | CLI deployment script. |
| [pii\_redaction\_pipeline.sql](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/pii_redaction_pipeline.sql) | The pipeline — streaming tables with `ai_mask`. |
| [unified\_view.sql](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/unified_view.sql) | Unified trace view joining spans and annotations. |
| [setup\_schema\_and\_grants.sql](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/setup_schema_and_grants.sql) | Schema creation and access control grants. |
| [pipeline\_config.json](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/pipeline_config.json) | Example pipeline configuration (reference). |
| [send\_pii\_traces.py](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/send_pii_traces.py) | Test utility that sends PII test data as OTel spans. |
| [pii\_test\_data.jsonl](https://learn.microsoft.com/en-us/azure/databricks/_extras/documents/otel-pii-redaction/pii_test_data.jsonl) | 50 lines of synthetic PII test data. |
