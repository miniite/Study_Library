---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/inference_tables_serving_endpoints/08_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Log requests and responses for serving endpoints (legacy) - Limitations

[← Fast inference table for custom model serving endpoints](<07_Fast_inference_table_for_custom_mo.md>) · [overview ↑](<_index.md>) · section 8/8 of [Log requests and responses for serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/8)** - Log requests and responses from model serving endpoints to inference tables to monitor model quality, debug production issues, and build training data (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/inference-tables-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- Provisioned throughput workloads:
  - If you create a new model serving endpoint that uses provisioned throughput, only inference tables enabled by AI Gateway (legacy) are supported.
  - If you have an existing model serving endpoint that uses provisioned throughput and it **does not have inference tables configured**, you can update it to use inference tables enabled by AI Gateway (legacy).
  - If you have an existing model serving endpoint that uses provisioned throughput and it **has legacy inference tables configured**, you must disable the legacy inference table before you can update the endpoint to use inference tables enabled by AI Gateway (legacy).
  - After inference tables enabled by AI Gateway (legacy) are enabled, you **cannot** switch to legacy inference tables.
  - For streaming agent response logs, only ChatCompletion-compatible fields and traces are aggregated.
- Custom model workloads:
  - If you create a new model serving endpoint that serves a custom model, Databricks recommends using inference tables enabled by AI Gateway (legacy). If the legacy inference table experience is required, you can only configure your new endpoint for AI Gateway (legacy) using the REST API.
  - If you have an existing model serving endpoint that serves a custom model and it **does not have inference tables configured**, you can update it to use inference tables enabled by AI Gateway (legacy).
  - If you have an existing model serving endpoint that serves a custom model and it **has legacy inference tables configured**, you must disable the legacy inference table before you can update the endpoint to use inference tables enabled by AI Gateway (legacy).
  - After inference tables enabled by AI Gateway (legacy) are enabled, you **cannot** switch to legacy inference tables.
  - Inference table log delivery might degrade for custom model endpoints with throughput above 70 MB per second. To manage delivery at higher throughput, lower the inference table sampling rate to reduce the volume of logged requests.

- Inference tables log delivery for model serving endpoints that serve Foundation Model API workloads, external models, or agents is currently best effort. You can expect logs to be available within 1 hour of a request. Reach out to your Databricks account team for more information.
- The maximum request, response, and trace size that are logged is 1 MiB (1,048,576 bytes). Payloads that exceed this are logged as `null` and `logging_error_codes` are populated with `MAX_REQUEST_SIZE_EXCEEDED` or `MAX_RESPONSE_SIZE_EXCEEDED`.
- Inference tables for [route-optimized](<../../15_Machine_learning/route_optimization.md>) model serving endpoints are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).
- Inference table logs are not guaranteed to be populated if the model serving endpoint returns an error.
  - For custom model endpoints, logs may not be recorded for any 4xx or 5xx errors.
  - For other endpoints, logs may not be recorded for 401, 403, 429, or 500 errors.

For limitations specific to AI Gateway (legacy), see [Limitations](<../overview_serving_endpoints.md#limits>).
For general model serving endpoint limitations, see [Model Serving limits and regions](<../../15_Machine_learning/model_serving_limits.md>).
