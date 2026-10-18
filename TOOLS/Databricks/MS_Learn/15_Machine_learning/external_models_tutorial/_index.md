---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/external_models_tutorial"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Tutorial: Create external model endpoints to query OpenAI models

**Learn page, split into 4 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial)

<!-- explainer:start -->
> **From Microsoft Learn** - This tutorial provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/foundation-models/external-models-tutorial); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

Creating external model endpoints on Model Serving is a legacy approach. For new workloads, use [model provider services](<../../12_Unity_Gateway/model_provider_services.md>) in Unity Gateway to connect to external providers such as OpenAI and govern credentials, access, usage, and cost with Unity Catalog. See [Create and manage providers with Model Provider Services](<../../12_Unity_Gateway/create_model_provider_services/_index.md>).

This page provides step-by-step instructions for configuring and querying an external model endpoint that serves OpenAI models for completions, chat, and embeddings. You create the endpoint with the [MLflow Deployments SDK](https://mlflow.org/docs/latest/python_api/mlflow.deployments.html) and query it with the OpenAI client. For more information, see [external models](<../../12_Unity_Gateway/external_models/_index.md>).

After you create an endpoint, you can configure AI Gateway (legacy) on it to add governance features like usage tracking, payload logging, guardrails, and rate limits. All external models served through Model Serving are queried using the OpenAI-compatible API, so you can use a single client across providers. See [Configure governance on model serving endpoints (legacy)](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>).

Tip

Tell [Genie Code](<../../11_Genie/genie_code.md>) to do this for you:

```
Create a new notebook that uses the MLflow Deployments SDK to create an external model endpoint named openai-completions-endpoint that serves OpenAI's gpt-3.5-turbo-instruct model for completions, reading my OpenAI API key from a Databricks secret scope. Then send a test completion request to the endpoint and display the response.
```

If you prefer to use the Serving UI to accomplish this task, see [Create an external model serving endpoint](<../../12_Unity_Gateway/create_foundation_model_endpoints/_index.md>).

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Step 2: Create and manage an external model endpoint](<02_Step_2_Create_and_manage_an_extern.md>)
3. [Step 3: Send requests to an external model endpoint](<03_Step_3_Send_requests_to_an_externa.md>)
4. [Step 4: Compare models from a different provider](<04_Step_4_Compare_models_from_a_diffe.md>)
