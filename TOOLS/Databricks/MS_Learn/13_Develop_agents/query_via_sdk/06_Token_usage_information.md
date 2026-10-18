---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/query_via_sdk/06_Token_usage_information"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Programmatic access to traces - Token usage information

[← Basic metadata properties](<05_Basic_metadata_properties.md>) · [Assessments →](<07_Assessments.md>) · section 6/9 of [Programmatic access to traces](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Search and query MLflow traces with the MLflow Python SDK, and query trace tables directly with SQL when traces are stored in Unity Catalog
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk](https://learn.microsoft.com/en-us/azure/databricks/mlflow3/genai/tracing/observe-with-traces/query-via-sdk); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

MLflow Tracing can track token usage of LLM calls, using token counts returned by LLM provider APIs.

```python
# Get aggregated token usage (if available)
token_usage = trace.info.token_usage
if token_usage:
    print(f"Input tokens: {token_usage.get('input_tokens')}")
    print(f"Output tokens: {token_usage.get('output_tokens')}")
    print(f"Total tokens: {token_usage.get('total_tokens')}")
```

How you track token usage depends on the LLM provider:

| **Scenario** | **How to track token usage** |
| --- | --- |
| [Databricks Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) | Use the OpenAI client to verify that MLflow Tracing automatically tracks token usage. |
| LLM providers with native MLflow Tracing support | See the provider's integration page under [MLflow Tracing Integrations](https://mlflow.org/docs/latest/genai/tracing/integrations/) to determine if native token tracking is supported. |
| Providers without native MLflow Tracing support | Manually log token usage using [`Span.set_attribute`](https://mlflow.org/docs/latest/api_reference/python_api/mlflow.entities.html#mlflow.entities.LiveSpan.set_attribute). See [Trace data model reference](<../manual_tracing/08_Trace_data_model_reference.md#trace-data-model-reference>). |
| Monitor multiple endpoints across your AI platform. | Use [AI Gateway usage tracking](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/03_Usage_tracking_table_schemas.md#usage-tracking-table-schemas>) for logging token usage to system tables across serving endpoints. |
