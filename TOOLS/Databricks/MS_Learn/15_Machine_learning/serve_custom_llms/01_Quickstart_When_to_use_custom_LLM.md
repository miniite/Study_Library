---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms/01_Quickstart_When_to_use_custom_LLM"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving - Quickstart + When to use custom LLM serving

[← overview](<_index.md>) · [Starter notebooks →](<02_Starter_notebooks.md>) · section 1/6 of [Serve custom LLMs with Custom Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Quickstart

Import the following notebook into your workspace and click **Run all** on AI Runtime with an A10 GPU. In about 15 minutes, you have a Qwen3.5-4B endpoint that answers OpenAI-compatible chat requests.

#### Serve Qwen3.5-4B with vLLM

[Get notebook](https://docs.databricks.com/notebooks/source/machine-learning/custom-llm-serving/qwen3-5-4b.html)

Use custom LLM serving in the following cases:

- You fine-tuned an LLM on AI Runtime and want to serve it. See [the section below](#serve-a-fine-tuned-model) for an example.
- You want to serve an open model that [Foundation Model APIs](<../../12_Unity_Gateway/foundation_model_apis.md>) (FMAPI) doesn't support, like a new LLM, a speech-to-text model, or an embedding model.
- You want to change the runtime or architecture of an LLM and need control of the runtime and environment.

Don't use custom LLM serving in the following cases:

- FMAPI serves the model you need, unchanged. FMAPI is simpler to use and highly optimized.
- The model doesn't fit on a single GPU with about 80 GB of memory. For example, Qwen3.8-27B and gpt-oss-120b fit, but Kimi K3 and GLM 5.3 don't.
- You need frontier-level throughput or price per token without tuning. Performance matches open source vLLM on the same GPU.

## Requirements

Custom LLM serving has the following requirements:

- Your workspace must have [serverless GPU compute](<../ai_runtime.md>).
- You must log the model from a serverless GPU notebook. A model logged from a CPU environment packages CPU dependencies, and the GPU endpoint fails to start.
- You must have permission to create models in a Unity Catalog schema.
- You must register the model with `env_pack="databricks_model_serving"`. Custom LLM serving is built on [express deployments](<../express_deployments/_index.md>), which package the notebook's environment with the model.
- You must use MLflow 3.12 or above and `databricks-sdk` 0.102.0 or above. The AI v6 environment includes both.
