---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/api_reference/01_Endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Foundation model REST API reference - Endpoints

[← overview](<_index.md>) · [Usage →](<02_Usage.md>) · section 1/6 of [Foundation model REST API reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - This article provides API reference details for Databricks Foundation Model APIs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-model-apis/api-reference); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Foundation Model APIs supports pay-per-token endpoints and provisioned throughput endpoints.

A preconfigured endpoint is available in your workspace for each pay-per-token supported model, and users can interact with these endpoints using HTTP POST requests. See [Databricks-hosted inference](<../foundation_model_overview/_index.md>) for supported models.

Provisioned throughput endpoints can be [created using the API or the Serving UI](<../deploy_prov_throughput_foundation_model_apis.md>). These endpoints support multiple models per endpoint for A/B testing, as long as both served models expose the same API format. For example, both models are chat models. See [POST /api/2.0/serving-endpoints](https://docs.databricks.com/api/workspace/servingendpoints/create) for endpoint configuration parameters.

Requests and responses use JSON, the exact JSON structure depends on an endpoint's task type. Chat and completion endpoints support streaming responses.
