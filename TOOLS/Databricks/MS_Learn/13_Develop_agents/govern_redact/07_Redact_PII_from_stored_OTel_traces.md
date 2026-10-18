---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/07_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - PII redaction parameters

[← Redact PII from stored OTel traces - Deployment parameters](<06_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - What gets redacted →](<08_Redact_PII_from_stored_OTel_traces.md>) · section 7/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

These parameters control which PII is redacted and how. Pass `pii_categories` as a deployment parameter; edit `pii_redaction_pipeline.sql` directly to override the others.

| Parameter | Description | Example |
| --- | --- | --- |
| `pii_categories` | List of PII types to detect and redact. Supported values: `email`, `phone`, `name`, `address`, `ssn`, `credit_card`, `ip_address`, `date_of_birth`. | `["email","phone","ssn","credit_card","name","address"]` |
| `redaction_mode` | How to mask PII: `mask`, `hash`, or `remove`. | `mask` |
| `mask_character` | Character used when `redaction_mode` is `mask`. | `*` |
| `fields_to_redact` | OTel fields to apply redaction to. | `["attributes", "resource.attributes", "events"]` |
| `allowlisted_keys` | Attribute keys to skip redaction — for example, technical metadata that does not carry PII. | `["service.name", "http.method", "http.status_code"]` |
| `custom_patterns` | Regex patterns for domain-specific PII not covered by `ai_mask`. | `{"employee_id": "EMP-\\d{6}", "internal_account": "ACCT-[A-Z0-9]+"}` |

For custom patterns such as employee IDs (`EMP-XXXXXX`), apply `regexp_replace` before `ai_mask` in the pipeline SQL.
