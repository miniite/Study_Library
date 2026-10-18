---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_finetune_qwen3_5_0_8b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Supervised fine-tuning (Full) and serving of Qwen3.5-0.8B

**Learn page, split into 9 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b)

<!-- explainer:start -->
> **From Microsoft Learn** - Fine-tune the Qwen3.5-0.8B language model on AI Runtime (serverless GPU) with TRL supervised fine-tuning, then serve it behind a vLLM Model Serving endpoint.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-finetune-qwen3.5-0.8b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-finetune-qwen3.5-0.8b.html)

Fine-tune the compact open-weight **Qwen3.5-0.8B-Base** large language model on AI Runtime (serverless GPU), then deploy it behind a Model Serving endpoint. This example runs end-to-end on a single H100 GPU and shows you how to:

- Run **supervised fine-tuning (SFT)** with [TRL's `SFTTrainer`](https://huggingface.co/docs/trl/sft_trainer) on an instruction-following dataset
- Compare model responses **before and after** fine-tuning to see the effect of SFT
- Register the fine-tuned model in **Unity Catalog** for governance and deployment
- Serve the model behind a **Custom Foundation Model** endpoint running a [vLLM](https://docs.vllm.ai) OpenAI-compatible server

**Key concepts:**

- [Supervised fine-tuning (SFT)](https://huggingface.co/docs/trl/sft_trainer): Continues training a base model on curated instruction/response pairs so it follows instructions in the target style
- [TRL](https://huggingface.co/docs/trl): A library for supervised fine-tuning and reinforcement learning of language models
- [Custom Foundation Model serving](<../serve_custom_llms/_index.md>): Serves your own fine-tuned LLM weights on GPU-backed Model Serving with an OpenAI-compatible API

Note

This example requires the AI Runtime environment version 6 or above (the serving step uses vLLM and flashinfer, which ship in v6).

## Sections (read in order)

1. [Connect to serverless GPU compute + Configuration](<01_Connect_to_serverless_GPU_compute.md>)
2. [Step 1: Load base model and tokenizer](<02_Step_1_Load_base_model_and_tokeniz.md>)
3. [Step 2: Baseline inference (pre-SFT)](<03_Step_2_Baseline_inference_pre_SFT.md>)
4. [Helper functions](<04_Helper_functions.md>)
5. [Step 4: SFT fine-tuning](<05_Step_4_SFT_fine_tuning.md>)
6. [Step 6: Serve the fine-tuned model with vLLM](<06_Step_6_Serve_the_fine_tuned_model.md>)
7. [Step 7: Log and register the model](<07_Step_7_Log_and_register_the_model.md>)
8. [Step 8: Create the serving endpoint](<08_Step_8_Create_the_serving_endpoint.md>)
9. [Step 9: Query the endpoint](<09_Step_9_Query_the_endpoint.md>)
