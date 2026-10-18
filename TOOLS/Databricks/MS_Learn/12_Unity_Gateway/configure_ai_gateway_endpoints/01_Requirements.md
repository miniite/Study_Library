---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/configure_ai_gateway_endpoints/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Configure governance on model serving endpoints (legacy) - Requirements

[← overview](<_index.md>) · [Configure AI Gateway (legacy) using the UI →](<02_Configure_AI_Gateway_legacy_using.md>) · section 1/3 of [Configure governance on model serving endpoints (legacy)](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Configure usage tracking, payload logging, rate limits, and guardrails on a model serving endpoint (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/configure-ai-gateway-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- A Databricks workspace in a region where model serving is supported. See [Model serving features availability](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

- A model serving endpoint. You can use one of the [preconfigured pay-per-token endpoints](<../foundation_model_apis.md#token-foundation-apis>) on your workspace or do the following:
  - To create an endpoint for external models, complete steps 1 and 2 of [Create an external model serving endpoint](<../create_foundation_model_endpoints/_index.md>).
  - To create an endpoint for provisioned throughput, see [On-demand provisioned throughput Foundation Model APIs](<../deploy_prov_throughput_foundation_model_apis.md>).
  - To create an endpoint for a custom model, see [Create an endpoint](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>).
- Endpoint admin operations require `CAN MANAGE` on that endpoint. See [Access control lists](<../../26_Security_compliance/access_control/_index.md>).
- On creation, the creator is granted `CAN MANAGE` on the new endpoint.
- To prevent bypassing guardrails or throughput limits, restrict endpoint creation and `CAN MANAGE` to admins, and grant other users only query permissions on approved endpoints.
