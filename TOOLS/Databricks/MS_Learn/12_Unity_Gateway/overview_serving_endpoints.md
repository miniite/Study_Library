---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/overview_serving_endpoints"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/overview-serving-endpoints"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Governance for model serving endpoints (legacy)

**Learn page** · `overview` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/overview-serving-endpoints)

<!-- explainer:start -->
> **From Microsoft Learn** - Govern model serving endpoints with usage tracking, payload logging, rate limits, and guardrails (legacy).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/overview-serving-endpoints](https://learn.microsoft.com/en-us/azure/databricks/ai-gateway/overview-serving-endpoints); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

A new Unity Gateway experience is generally available. It is the enterprise control plane for governing LLM endpoints and coding agents with enhanced features. See [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>).

This page describes AI Gateway (legacy) for serving endpoints, which governs and monitors access to supported AI models and their associated model-serving endpoints.

## What is AI Gateway (legacy) for serving endpoints?

AI Gateway (legacy) is designed to streamline the usage and management of AI models and agents within an organization. It is a centralized service that brings governance, monitoring, and production readiness to model serving endpoints. It also allows you to run, secure, and govern AI traffic to democratize and accelerate AI adoption for your organization.

All data is logged into Delta tables in [Unity Catalog](<../27_Unity_Catalog/unity_catalog.md>).

To start visualizing insights from your AI Gateway data, download the [example AI Gateway dashboard](https://learn.microsoft.com/en-us/azure/databricks/_static/examples/ai-gateway-dashboard.lvdash.json) from GitHub. This dashboard leverages the data from the usage tracking and payload logging inference tables.

After you download the JSON file, import the dashboard into your workspace. For instructions on importing dashboards, see [Import a dashboard file](<../16_Business_intelligence/import_export.md#import>).

### Supported features

Important

The new [Unity Gateway](<../28_AI_governance/ai_gateway.md>) features a rich UI, improved observability, and expanded API coverage for LLMs, including [external models](<external_models/_index.md>) and [pay-per-token Foundation Model APIs](<foundation_model_apis.md#token-foundation-apis>). We recommend using Unity Gateway to unlock these new capabilities.

The following table defines the available AI Gateway (legacy) features and which model serving endpoint types support them.

| Feature | Definition | [External model endpoint](<external_models/_index.md>) | [Foundation Model APIs pay-per-token endpoint](<foundation_model_apis.md#token-foundation-apis>) | [Foundation Model APIs provisioned throughput endpoint](<foundation_model_apis.md#throughput>) | [Databricks agents](<../13_Develop_agents/agents.md>) | [Custom model endpoint](<../15_Machine_learning/custom_models/_index.md>) |
| --- | --- | --- | --- | --- | --- | --- |
| Available in Unity Gateway | Use enhanced Unity Gateway features. See [AI governance with Unity Gateway](<../28_AI_governance/ai_gateway.md>). | Supported | Supported | Not supported | Not supported | Not supported |
| Permission and rate limiting | Control who has access and how much access. | Supported | Supported | Supported | Not supported | Supported |
| Payload logging | Monitor and audit data being sent to model APIs using [inference tables](<inference_tables_serving_endpoints/_index.md>). | Supported | Supported | Supported | Supported | Supported |
| Usage tracking | Monitor operational usage on endpoints and associated costs using [system tables](<../25_Administration/system_tables/_index.md>). | Supported | Supported | Supported | Not supported | Supported |
| AI Guardrails | Prevent unwanted and unsafe data in requests and responses. See [AI Guardrails](#define-guardrails). | Supported | Supported | Supported | Not supported | Not supported |
| Fallbacks | Minimize production outages during and after deployment. | Supported | Not supported | Not supported | Not supported | Not supported |
| Traffic splitting | Load balance traffic across models. | Supported | Not supported | Supported | Not supported | Supported |

AI Gateway (legacy) incurs charges on an enabled feature basis. Paid features include inference tables and usage tracking. Features such as query permissions, rate limiting, fallbacks, and traffic splitting are free of charge. Any new features are subject to charge.

### AI Guardrails

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).

AI Guardrails allow users to configure and enforce data compliance at the model serving endpoint level and to reduce harmful content on any requests sent to the underlying model. Bad requests and responses are blocked and a default message is returned to the user. See [how to configure guardrails on a model serving endpoint](<configure_ai_gateway_endpoints/_index.md>).

Important

The AI Guardrails moderation service has a dependency on Foundation Model APIs pay-per-token models. This dependency limits the availability of the AI Guardrails moderation service to [regions that support Foundation Model APIs pay-per-token](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#azure-model-serving).

The following table summarizes the configurable guardrails. See [Limitations](#limits).

| Guardrail | Definition |
| --- | --- |
| Safety filtering | Safety filtering prevents your model from interacting with unsafe and harmful content, like violent crime, self-harm, and hate speech. AI Gateway safety filter is built with Meta Llama 3. Databricks uses Llama Guard 2-8b as the safety filter. To learn more about the Llama Guard safety filter and what topics apply to the safety filter, see the [Meta Llama Guard 2 8B model card](https://huggingface.co/meta-llama/Meta-Llama-Guard-2-8B#harm-taxonomy-and-policy). Meta Llama 3 is licensed under the [LLAMA 3 Community License](https://llama.meta.com/llama3/license/), Copyright © Meta Platforms, Inc. All Rights Reserved. Customers are responsible for ensuring compliance with applicable model licenses. |
| Personally identifiable information (PII) detection | Customers can detect any sensitive information such as credit card numbers for users. For this feature, AI Gateway uses [Presidio](https://microsoft.github.io/presidio/supported_entities/) to detect the following U.S. categories of PII: credit card numbers, email addresses, phone numbers, bank account numbers, and social security numbers. The PII classifier can help identify sensitive information or PII in structured and unstructured data. However, because it is using automated detection mechanisms, there is no guarantee that the service will find all sensitive information. Consequently, additional systems and protections should be employed. These classification methods are primarily scoped to U.S. categories of PII, such as U.S. phone numbers, and social security numbers. |

## Use AI Gateway (legacy)

You can configure AI Gateway (legacy) features on your model serving endpoints using the Serving UI. See [Configure governance on model serving endpoints (legacy)](<configure_ai_gateway_endpoints/_index.md>).

## Limitations

The following are limitations for endpoints with AI Gateway (legacy) enabled:

- When AI guardrails are used, the request batch size, that is an embeddings batch size, completions batch size, or the `n` parameter of chat requests, can not exceed 16.
- If you use [function calling](<function_calling/_index.md>) and specify AI guardrails, those guardrails are not applied to the requests and intermediate responses of the function. However, guardrails are applied to the final output response.
- Text-to-image workloads are not supported.
- Only usage tracking is supported for batch inference workloads on pay-per-token endpoints that have AI Gateway (legacy) features enabled. In the `endpoint_usage` system table only the rows corresponding to the batch inference request are visible.
- AI guardrails and fallbacks are not supported on custom model serving endpoints.
- For custom model serving endpoints, only workloads that are not [route-optimized](<../15_Machine_learning/route_optimization.md>) support rate limiting and usage tracking.
- Inference tables for route-optimized model serving endpoints are in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types).
- See [limitations for inference tables enabled by AI Gateway (legacy)](<inference_tables_serving_endpoints/_index.md>) for details on inference table limitations.
