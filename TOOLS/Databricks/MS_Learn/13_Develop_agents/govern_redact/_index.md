---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/govern_redact"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Govern and redact traces in Unity Catalog

**Learn page, split into 13 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact)

<!-- explainer:start -->
> **From Microsoft Learn** - Apply UC governance to trace data and redact PII client-side before export or server-side from stored OTel spans using AI Functions and Lakeflow Pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/govern-redact); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Storing traces in Unity Catalog doubles as a compliance layer. Traces land as governed Delta tables, so they inherit the same RBAC, column masking, row filters, retention policies, and audit logging you apply to any other Unity Catalog data asset — with no additional tooling. Two approaches then let you handle PII specifically:

- **Redact before export (client-side)**: filter span inputs and outputs in your agent before MLflow ships them to the backend. Raw PII never leaves your environment.
- **Redact stored traces (server-side)**: apply `ai_mask` through a Lakeflow pipeline to OTel spans already stored in Unity Catalog, then restrict access to the raw tables. No changes to your agent code required.

Use client-side redaction when you need to guarantee sensitive values are never transmitted or persisted. Use the server-side pipeline approach when traces are already stored in Unity Catalog and you prefer not to modify your agent.

Note

MLflow redaction only affects what's recorded in the trace — the agent itself still receives and returns the original, unredacted content. To block PII from reaching a Unity Catalog-registered AI service or to enforce a central policy across your organization, use [service policies](<../../27_Unity_Catalog/service_policies/_index.md>).

## Sections (read in order)

1. [Redact PII before export](<01_Redact_PII_before_export.md>)
2. [Redact PII from stored OTel traces](<02_Redact_PII_from_stored_OTel_traces.md>)
3. [Redact PII from stored OTel traces - Prerequisites](<03_Redact_PII_from_stored_OTel_traces.md>)
4. [Redact PII from stored OTel traces - Download the assets](<04_Redact_PII_from_stored_OTel_traces.md>)
5. [Redact PII from stored OTel traces - Deploy the solution](<05_Redact_PII_from_stored_OTel_traces.md>)
6. [Redact PII from stored OTel traces - Deployment parameters](<06_Redact_PII_from_stored_OTel_traces.md>)
7. [Redact PII from stored OTel traces - PII redaction parameters](<07_Redact_PII_from_stored_OTel_traces.md>)
8. [Redact PII from stored OTel traces - What gets redacted](<08_Redact_PII_from_stored_OTel_traces.md>)
9. [Redact PII from stored OTel traces - Retention and access control](<09_Redact_PII_from_stored_OTel_traces.md>)
10. [Redact PII from stored OTel traces - Test the redaction](<10_Redact_PII_from_stored_OTel_traces.md>)
11. [Redact PII from stored OTel traces - Reference architecture](<11_Redact_PII_from_stored_OTel_traces.md>)
12. [Redact PII from stored OTel traces - Implementation checklist](<12_Redact_PII_from_stored_OTel_traces.md>)
13. [Additional resources](<13_Additional_resources.md>)
