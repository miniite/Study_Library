---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/external_models/01_What_are_external_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# External models - What are external models?

[← overview](<_index.md>) · [Model providers →](<02_Model_providers.md>) · section 1/15 of [External models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/15)** - This article provides an overview of external models in Model Serving, its supported models and providers, and its limitations.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

You can now configure AI Gateway on model serving endpoints that serve external models. AI Gateway brings governance, monitoring, and production readiness to these model serving endpoints. See [AI governance with Unity Gateway](<../../28_AI_governance/ai_gateway.md>).

External models are third-party models hosted outside of Databricks. Supported by Model Serving, external models allow you to streamline the usage and management of various large language model (LLM) providers, such as OpenAI and Anthropic, within an organization. You can also use Model Serving as a provider to serve custom models, which offers rate limits for those endpoints. As part of this support, Model Serving offers a high-level interface that simplifies the interaction with these services by providing a unified endpoint to handle specific LLM-related requests.

In addition, Azure Databricks support for external models provides centralized credential management. By storing API keys in one secure location, organizations can enhance their security posture by minimizing the exposure of sensitive API keys throughout the system. It also helps to prevent exposing these keys within code or requiring end users to manage keys safely.

See [Tutorial: Create external model endpoints to query OpenAI models](<../../15_Machine_learning/external_models_tutorial/_index.md>) for step-by-step guidance on external model endpoint creation and querying supported models served by those endpoints using the MLflow Deployments SDK. See the following guides for instructions on how to use the Serving UI and the REST API:

- [Create custom model serving endpoints](<../../15_Machine_learning/create_manage_serving_endpoints/_index.md>)
- [Use foundation models](<../score_foundation_models/_index.md>)

## Requirements

- API key or authentication fields for the model provider.
- Databricks workspace in [External models supported regions](<../../15_Machine_learning/model_serving_limits.md#regions>).
