---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/06_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Deployment parameters

[← Redact PII from stored OTel traces - Deploy the solution](<05_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - PII redaction parameters →](<07_Redact_PII_from_stored_OTel_traces.md>) · section 6/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pass each parameter as a widget value in `deploy_notebook.py` or as an argument to `deploy.sh`.

| Parameter | Description | Default |
| --- | --- | --- |
| `catalog` | Unity Catalog catalog for both the raw and redacted tables. | (required) |
| `source_schema` | Schema containing the raw OTel tables. | (required) |
| `target_schema` | Schema for the redacted output tables. | (required) |
| `table_prefix` | Prefix for the OTel table names. | (required) |
| `pii_categories` | PII types to redact, comma-separated and single-quoted. | `'email','phone','ssn','credit_card','name','address'` |
| `pipeline_name` | Name for the pipeline. | `otel-pii-redaction` |
| `retention_days` | Days to retain raw data before deletion. A blank value, `0`, or `none` disables deletion. | `90` |
| `redaction_pipeline_mode` | Pipeline execution mode: `triggered` or `continuous`. | `triggered` |
| `redaction_trigger_frequency` | How often the pipeline runs (triggered mode only): `hourly`, `every 6 hours`, `daily`, or `weekly`. | `daily` |

Source tables follow the naming pattern `{catalog}.{source_schema}.{table_prefix}_otel_spans`, `{catalog}.{source_schema}.{table_prefix}_otel_logs`, and `{catalog}.{source_schema}.{table_prefix}_otel_annotations`.

**Pipeline modes:**

- **triggered**: Creates a scheduled job that runs the pipeline at the configured frequency. The pipeline processes new data each run, then stops.
- **continuous**: The pipeline runs continuously, processing new data as it arrives. Higher compute cost than triggered mode because the pipeline is always on.
