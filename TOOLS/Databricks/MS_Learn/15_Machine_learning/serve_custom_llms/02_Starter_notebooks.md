---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/serve_custom_llms/02_Starter_notebooks"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Serve custom LLMs with Custom Model Serving - Starter notebooks

[← Quickstart + When to use custom LLM serving](<01_Quickstart_When_to_use_custom_LLM.md>) · [Serve your own model →](<03_Serve_your_own_model.md>) · section 2/6 of [Serve custom LLMs with Custom Model Serving](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Serve fine-tuned and open LLMs on Model Serving with vLLM. Test the model in a serverless GPU notebook, then deploy the same command.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/serve-custom-llms); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each notebook takes one model from Hugging Face to a queried endpoint, like the [quickstart](#quickstart). Run one as is, or start from one to [serve your own model](#serve-your-own-model).

| Model | Task | Environment | Notebook GPU | Endpoint GPU |
| --- | --- | --- | --- | --- |
| [Qwen3.5-4B](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/qwen3-5-4b.html) | Chat | AI v6 or [Standard v6](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/qwen3-5-4b-standard.html) | A10 | A10G (AWS), A100 (Azure) |
| [Qwen3.8-27B](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/qwen3-8-27b-bf16.html) | Chat with tool calls | AI v6 | H100 | H100 (AWS), A100 (Azure) |
| [Gemma 4 26B-A4B](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/gemma-4-26b-a4b.html) | Chat with tool calls | AI v6 | H100 | H100 (AWS), A100 (Azure) |
| [Muse Glimmer 30B](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/muse-glimmer-30b.html) | Chat | Standard v6 | H100 | H100 (AWS), A100 (Azure) |
| [Whisper large-v3-turbo](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/whisper-large-v3-turbo.html) | Speech to text | AI v6 | A10 | A10G (AWS), A100 (Azure) |
| [Qwen3-Embedding-0.6B](https://learn.microsoft.com/en-us/azure/databricks/_extras/notebooks/source/machine-learning/custom-llm-serving/qwen3-embedding-0-6b.html) | Embeddings | AI v6 | A10 | A10G (AWS), A100 (Azure) |

AI v6 and Standard v6 are [AI Runtime environments](<../environment/_index.md>). AI v6 comes with vLLM, PyTorch, Transformers, and other common machine learning packages pre-installed and ready for use. See the [AI v6 package list](https://learn.microsoft.com/en-us/azure/databricks/release-notes/serverless/environment-version/six-gpu#ai-environment). A Standard v6 notebook installs vLLM itself, so you choose its version. Use a Standard v6 notebook when your model needs a newer vLLM or transformers than AI v6 includes, as with Muse Glimmer.
