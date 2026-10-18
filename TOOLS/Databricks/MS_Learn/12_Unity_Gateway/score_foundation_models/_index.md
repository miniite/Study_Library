---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/score_foundation_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use foundation models

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn which options are available to write query requests for supported foundation model types and how to send those requests to a model serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/score-foundation-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

In this article, you learn which options are available to write query requests for foundation models and how to send them to your model serving endpoint. You can query foundation models that are hosted by Databricks and foundation models hosted outside of Databricks.

Tip

If you're getting started and want to call an LLM, use [model services](<../model_services/_index.md>) in Unity Gateway. Model services give you governed access to foundation models served natively by Azure Databricks through a single interface, without configuring a serving endpoint. To start querying LLMs, see [Get started querying LLMs on Databricks](<../../15_Machine_learning/llm_serving_intro.md>). Use the serving-endpoint query options below when you send requests to endpoints you host yourself.

For traditional ML or Python models query requests, see [Query serving endpoints for custom models](<../../15_Machine_learning/score_custom_model_endpoints/_index.md>).

[Model Serving](<../../15_Machine_learning/model_serving/_index.md>) supports [Foundation Models APIs](<../foundation_model_apis.md>) and [external models](<../external_models/_index.md>) for accessing foundation models. Model Serving uses a unified OpenAI-compatible API and SDK for querying them. This makes it possible to experiment with and customize foundation models for production across supported clouds and providers.

Note

Requests to foundation models, both Databricks-hosted and external, are routed through [Unity Gateway](<../../28_AI_governance/ai_gateway.md>), which lets you apply rate limits, budgets, and guardrails to control cost and access.

## Sections (read in order)

1. [Query options](<01_Query_options.md>)
2. [Requirements](<02_Requirements.md>)
3. [Install packages](<03_Install_packages.md>)
4. [Foundation model types](<04_Foundation_model_types.md>)
5. [Function calling](<05_Function_calling.md>)
6. [Prompt caching](<06_Prompt_caching.md>)
