---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving

**Learn page, split into 6 sections** · `how-to` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms)

<!-- explainer:start -->
> **From Microsoft Learn** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Important

This feature is in [Public Preview](https://learn.microsoft.com/en-us/azure/databricks/release-notes/release-types). Workspace admins can control access to this feature from the **Previews** page. See [Manage Azure Databricks previews](<../../25_Administration/manage_previews.md>).

This page shows how to serve your own LLM on a [Model Serving](<../custom_models/_index.md>) GPU endpoint. Any model that vLLM runs becomes a production endpoint with an OpenAI-compatible API. This is how it works:

- You run the inference server, such as [vLLM](https://docs.vllm.ai/), and choose its version and settings.
- You test the server in a [serverless GPU](<../ai_runtime.md>) notebook. A wrong flag or an out-of-memory error shows up in seconds instead of after a deployment.
- You deploy the same command and environment that you built and know works to a production serving endpoint.

## Sections (read in order)

1. [Quickstart + When to use custom LLM serving](<01_Quickstart_When_to_use_custom_LLM.md>)
2. [Starter notebooks](<02_Starter_notebooks.md>)
3. [Serve your own model](<03_Serve_your_own_model.md>)
4. [Create an endpoint](<04_Create_an_endpoint.md>)
5. [Query your endpoint](<05_Query_your_endpoint.md>)
6. [Monitor your endpoint](<06_Monitor_your_endpoint.md>)
