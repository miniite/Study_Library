---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact/09_Redact_PII_from_stored_OTel_traces"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog - Redact PII from stored OTel traces - Retention and access control

[← Redact PII from stored OTel traces - What gets redacted](<08_Redact_PII_from_stored_OTel_traces.md>) · [Redact PII from stored OTel traces - Test the redaction →](<10_Redact_PII_from_stored_OTel_traces.md>) · section 9/13 of [Govern and redact traces in Unity Catalog](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 9/13)** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

**Raw data retention**: the deployment configures [auto time-to-live](<../../21_Tables/auto_ttl/_index.md>) on the raw OTel tables to delete trace data older than a configurable number of days (default: 90). This supports GDPR and similar data protection regulations. Set `retention_days` to `0` or `none` to manage retention separately.

Note

Exact auto-TTL deletion timing is not guaranteed. There can be a buffer of up to 6 days between row expiration and permanent deletion, plus the data retention duration (default 7 days). If your compliance requirements demand strict deletion timelines, use a scheduled job with manual `DELETE` and `VACUUM` instead.

**Access control**: the raw OTel tables contain unredacted PII and should have restricted access. Grant access to the raw source schema only to the pipeline service principal and administrators who need it for debugging or incident response. All routine analytics and observability workflows should query the redacted tables. The `setup_schema_and_grants.sql` file includes example grants. For Unity Catalog privilege details, see [Manage privileges in Unity Catalog](<../../27_Unity_Catalog/manage_privileges/_index.md>).
