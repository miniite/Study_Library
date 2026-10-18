---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/sgc_sft_trl_deepspeed_llama_1b"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Fine-tune Llama 3.2 1B using AI Runtime

**Learn page, split into 8 sections** · `tutorial` · [↑ topic](<../_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b)

<!-- explainer:start -->
> **From Microsoft Learn** - Fully fine-tune Llama 3.2 1B with supervised fine-tuning and DeepSpeed ZeRO Stage 3 on 8 H100 GPUs on AI Runtime (serverless GPU).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ai-runtime/examples/tutorials/sgc-sft-trl-deepspeed-llama-1b); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

[Open notebook version of this page](https://docs.databricks.com/notebooks/source/sgc-examples/sgc-sft-trl-deepspeed-llama-1b.html)

Fully fine-tune a large language model with supervised fine-tuning (SFT) on Databricks AI Runtime. The notebook uses the Transformers Reinforcement Learning (TRL) library with DeepSpeed ZeRO Stage 3 optimization to efficiently train Llama 3.2 1B on a single node with 8 H100 GPUs.

**Key concepts:**

- **TRL (Transformers Reinforcement Learning)**: A library that provides tools for training language models with reinforcement learning and supervised fine-tuning.
- **DeepSpeed ZeRO Stage 3**: A memory optimization technique that partitions model parameters, gradients, and optimizer states across GPUs to enable training of large models.
- **AI Runtime**: Databricks-managed GPU compute that automatically provisions and scales GPU resources for training workloads.

For more information, see [AI Runtime](<../../18_Compute/gpu/_index.md>).

Note

This example requires the Databricks AI environment version 5 or above.

## Sections (read in order)

1. [Requirements](<01_Requirements.md>)
2. [Configure Unity Catalog and environment variables](<02_Configure_Unity_Catalog_and_enviro.md>)
3. [Create DeepSpeed ZeRO Stage 3 configuration](<03_Create_DeepSpeed_ZeRO_Stage_3_conf.md>)
4. [Define training parameters](<04_Define_training_parameters.md>)
5. [Define the distributed training function](<05_Define_the_distributed_training_fu.md>)
6. [Run the distributed training job](<06_Run_the_distributed_training_job.md>)
7. [Save the fine-tuned model and test inference](<07_Save_the_fine_tuned_model_and_test.md>)
8. [Register the model in Unity Catalog](<08_Register_the_model_in_Unity_Catalo.md>)
